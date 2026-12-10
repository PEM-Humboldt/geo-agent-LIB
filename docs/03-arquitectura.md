# 3. Arquitectura

## Vista completa

```mermaid
flowchart TD
    subgraph Client["Navegador"]
        direction TB
        subgraph LIB["geo-agent-LIB — configuración (este repositorio)"]
            direction LR
            Index["index.html<br/>fija la versión de la librería"]
            Layers["layers-input.json<br/>capas · mcp_url · modelos · vista"]
            Prompt["system-prompt.md<br/>reglas del agente"]
        end
        subgraph GA["geo-agent — librería (código JavaScript, vía CDN)"]
            direction TB
            UI[Chat UI] --> Agent["Agente<br/>ciclo LLM + tools"]
            Agent --> Registry[Registro de tools]
            Registry -->|tools locales| MapTools["Tools del mapa<br/>show_layer, set_style, list_datasets, get_schema…"]
            Registry -->|tools remotas| MCPClient[Cliente MCP]
            MapTools --> Map[MapLibre GL]
            Catalog[Catálogo de datasets] --> Map
            Catalog --> MapTools
        end
        Index -.->|carga| GA
        Layers -.->|capas| Catalog
        Layers -.->|modelos| Agent
        Layers -.->|mcp_url| MCPClient
        Prompt -.->|instrucciones| Agent
    end

    LLM[["LLM externo<br/>OpenRouter u otro endpoint compatible con OpenAI<br/>(API key del usuario)"]]
    Agent <-->|Chat Completions API| LLM

    STAC["Catálogos STAC"]
    TiTiler["TiTiler<br/>(COG → imágenes)"]
    Catalog -.->|metadata| STAC
    Map -.->|teselas raster| TiTiler

    subgraph Server["local-mcp-server"]
        direction TB
        Tools["Tools MCP<br/>query · get_local_schema · get_stac_details<br/>compute_area · summarize_by_category<br/>join_datasets_by_h3 · register_hex_tiles"]
        Tools --> DuckDB[("DuckDB<br/>+ h3, spatial")]
        DuckDB --> Data[("data/*.parquet<br/>indexado en H3")]
        Tools --> Tiles[("tiles/*.geojson")]
        Tools -.->|opcional| PG[("PostgreSQL/PostGIS")]
    end

    MCPClient <-->|"MCP · Streamable HTTP<br/>localhost:8001/mcp"| Tools
    Tiles -.->|"GET /tiles/&lt;hash&gt;.geojson"| Map

    Raster[("Raster COG /<br/>GeoTIFF")] --> Tif[etl/tif_to_h3_parquet.py] --> Data
    Vector[("Vector GeoJSON /<br/>SHP / GPKG")] --> Vec[etl/vector_to_h3_parquet.py] --> Data
```

## Qué pasa al abrir la página

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador
    participant CDN as jsDelivr (CDN)
    participant App as geo-agent-LIB<br/>(servidor estático)
    participant STAC as Catálogos STAC
    participant MCP as local-mcp-server

    N->>App: GET index.html
    N->>CDN: geo-agent main.js + CSS (versión fijada)
    N->>App: layers-input.json, config.json (opcional), system-prompt.md
    par En paralelo
        N->>MCP: conectar a mcp_url + tools/list
    and
        N->>STAC: catálogo raíz + cada colección
    end
    Note over N: Construye el mapa y el menú de capas.<br/>El prompt final = system-prompt.md<br/>+ resumen del catálogo de capas.
```

Puntos a tener en cuenta:

- **La librería no está en este repositorio**: llega desde jsDelivr, fijada a
  una versión en `index.html`.
- **`config.json` es opcional**: solo existe en despliegues con Kubernetes,
  donde inyecta modelos y claves del lado del servidor. Si existe, sus valores
  tienen prioridad sobre `layers-input.json`.
- **El catálogo raíz (`catalog`) siempre se descarga**, aunque todas las
  colecciones tengan `collection_url`. Si esa URL no responde, la app no
  termina de cargar.
- **El MCP se conecta en segundo plano**: si el servidor no está arriba, el
  mapa carga igual, pero las tools remotas fallan hasta que se reconecte.

## Qué pasa al hacer una pregunta

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant A as Agente (navegador)
    participant L as LLM
    participant S as local-mcp-server
    participant D as DuckDB + parquet

    U->>A: ¿Cuánta cobertura natural hay en Antioquia?
    A->>L: prompt + historial + lista de tools
    L-->>A: tool_call list_local_datasets()
    A->>S: tools/call list_local_datasets
    S->>D: lee data/*.parquet
    S-->>A: coberturas_h8, departamentos_h8, …
    A->>L: resultado
    L-->>A: tool_call get_local_schema("coberturas_h8"), get_local_schema("departamentos_h8")
    A->>S: tools/call ×2
    S-->>A: columnas: h8, class_label… / h8, dpto_cnmbr…
    A->>L: resultados
    L-->>A: tool_call summarize_by_category(coberturas_h8, máscara departamentos_h8 = ANTIOQUIA)
    A->>S: tools/call
    S->>D: SEMI JOIN por h8 + GROUP BY class_label
    S-->>A: tabla: Transformada 58,7 % · Secundaria 32,0 % · Natural 9,4 %
    A->>L: resultado
    L-->>A: respuesta en texto
    A->>U: "En Antioquia la cobertura natural es de ~5.887 km² (9,4 %)…"
```

Puntos a tener en cuenta:

1. **El LLM nunca ve los datos completos**, solo resultados pequeños (tablas de
   máximo 50 filas). Por eso funciona con datasets de millones de filas.
2. **Cada paso es una ida y vuelta al LLM.** Una pregunta típica requiere de 3
   a 6 llamadas; la velocidad depende sobre todo del modelo.
3. **El orden "listar → esquema → consultar" no es casual**: lo exigen
   `system-prompt.md` y las descripciones de las tools, para que el modelo no
   invente nombres de columnas ni rutas.
4. **El cruce es por hexágono, no geométrico**: la región se convierte en el
   conjunto de hexágonos `h8` de Antioquia y se cuentan los hexágonos de
   cobertura que caen en ese conjunto.

Si la pregunta pide **ver** algo (*"mostrar las coberturas"*), el agente usa la tool local `show_layer` y el mapa pide las imágenes a TiTiler, sin pasar por el servidor MCP. Si pide ver un resultado SQL como hexágonos, el servidor lo guarda con `register_hex_tiles` y el mapa lo descarga por HTTP desde `/tiles/<hash>.geojson`.

## Dónde vive cada cosa

| Funciones | Archivo | Repositorio |
|---|---|---|
| Qué capas aparecen en el mapa y cómo se ven | `layers-input.json` → `collections` | geo-agent-LIB |
| Cómo se comporta el agente, qué reglas sigue | `system-prompt.md` | geo-agent-LIB |
| Qué modelos de lenguaje se ofrecen | `layers-input.json` → `llm.models` | geo-agent-LIB |
| A qué servidor MCP se conecta la app | `layers-input.json` → `mcp_url` | geo-agent-LIB |
| La versión de la librería | `index.html` | geo-agent-LIB |
| Qué datasets se pueden consultar por SQL | `data/*.parquet` (generados con `etl/`) | local-mcp-server |
| Qué tools existen y qué hacen | `tools.py` | local-mcp-server |
| Notas sobre la base Postgres | `pg-guide.md` | local-mcp-server |
| El mapa, el chat o el ciclo del agente | `app/*.js` | geo-agent (upstream) |

---

**Anterior:** [02 — ¿Qué es un MCP?](02-que-es-mcp.md) ·
**Siguiente:** [04 — Instalación local](04-instalacion-local.md)
