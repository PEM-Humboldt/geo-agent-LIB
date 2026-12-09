# 2. ¿Qué es un MCP?

## El problema que resuelve

El agente necesita herramientas para consultar datos. Si se programaran dentro
de la app:

- Cada app tendría que reimplementar el acceso a los datos.
- Los datos tendrían que estar al alcance del navegador.  
- Cambiar una herramienta obligaría a cambiar la app.

**MCP** (*Model Context Protocol*) es un estándar abierto que separa las dos cosas: el agente vive en una aplicación (el **cliente**) y las herramientas en un programa aparte (el **servidor**). Ambos se comunican por un protocolo común, así que cualquier cliente MCP puede usar cualquier servidor MCP.

Una analogía útil: **MCP es a las herramientas de un agente lo que USB es a los periféricos de un computador**. El computador no necesita saber cómo funciona la impresora por dentro; solo habla USB.

## Las piezas

```mermaid
flowchart LR
    subgraph Nav["Navegador — geo-agent"]
        A["Agente"] <--> C["Cliente MCP"]
    end
    subgraph Servidor["Servidor MCP (local-mcp-server)"]
        T1["tool: list_local_datasets"]
        T2["tool: get_local_schema"]
        T3["tool: query"]
        T4["…"]
    end
    D[("Datos<br/>.parquet H3 (DuckDB)<br/>PostGIS opcional")]
    C <-->|"MCP: JSON-RPC sobre Streamable HTTP<br/>(en local: http://localhost:8001/mcp)"| Servidor
    Servidor --> D
```
### TOOLS

Cada tool se publica con un **nombre**, una **descripción** en lenguaje natural y la lista de **parámetros**. La descripción es lo que el LLM lee para decidir *cuándo* y *cómo* usar la tool; por eso debe ser explícita ("llamar esto antes de escribir SQL", "nunca sumar columnas de área").

## Cómo se ve una conversación MCP

El cliente (Cliente MCP) y el servidor (Servidor MCP) intercambian mensajes JSON-RPC por HTTP (transporte*Streamable HTTP*). De forma simplificada:

**1. Al arrancar, el cliente pide la lista de tools:**

```json
→ {"method": "tools/list"}
← {"tools": [
     {"name": "list_local_datasets", "description": "Lista los datasets (.parquet) disponibles…"},
     {"name": "query", "description": "Ejecuta SQL DuckDB sobre los datasets locales…",
      "inputSchema": {"properties": {"sql_query": {"type": "string"}}}},
     …
   ]}
```

geo-agent agrega esas tools a la lista que recibe el LLM, junto a las tools del mapa.

**2. Cuando el LLM pide una tool remota, el cliente la invoca:**

```json
→ {"method": "tools/call",
   "params": {"name": "summarize_by_category",
              "arguments": {"dataset_id": "coberturas_h8", "category_col": "class_label",
                            "resolution_col": "h8", "mask_dataset_id": "departamentos_h8",
                            "mask_filter_sql": "dpto_cnmbr = 'ANTIOQUIA'"}}}
← {"content": [{"type": "text",
                "text": "| class_label | celdas | area_km2 | pct |\n| Transformada | 48950 | 36932.7 | 58.7 | …"}]}
```

**3. El texto devuelto vuelve al LLM**, que lo redacta como respuesta.

## El servidor: local-mcp-server

[local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server) es un
servidor MCP escrito en Python con la librería oficial
[`mcp`](https://github.com/modelcontextprotocol/python-sdk) (FastMCP). Sus tools:

| Tool | Qué hace |
|---|---|
| `list_local_datasets` | Lista los `.parquet` disponibles en `data/` |
| `get_local_schema` | Ruta exacta y columnas de un dataset |
| `get_stac_details` | Traduce un ID del catálogo STAC (p. ej. `Coberturas`) a los parquet correspondientes |
| `query` | SQL DuckDB libre sobre una base en memoria (devuelve una vista previa de 50 filas) |
| `compute_area` | Área correcta en km² o acres, deduplicando hexágonos |
| `summarize_by_category` | Conteo, área y % por categoría, opcionalmente recortado a una región |
| `join_datasets_by_h3` | Cruza dos datasets eligiendo la resolución H3 común |
| `register_hex_tiles` | Convierte un resultado SQL en hexágonos dibujables en el mapa |
| `get_hex_tile_status` | Estado de lo anterior (compatibilidad) |
| `list_pg_tables`, `get_pg_schema`, `query_pg` | Solo si se configura Postgres (`PG_DSN`) |

El servidor corre aparte de la app porque así los datos no salen al navegador (solo viajan tablas pequeñas de resultados), el mismo servidor sirve a cualquier cliente MCP, y agregar un dataset no requiere tocar la app.

## Cómo se enlazan la app y el servidor

Con una línea en `layers-input.json`:

```json
"mcp_url": "http://localhost:8001/mcp"
```

Al cargar la página, geo-agent se conecta a esa URL, pide `tools/list` y desde ese momento el agente puede usar las tools del servidor. Si `mcp_url` no está definido, geo-agent usa el servidor público de boettiger-lab (`https://duckdb-mcp.nrp-nautilus.io/mcp`), que **no** tiene los datos de este proyecto.

## Probar el servidor sin la app

[MCP Inspector](https://github.com/modelcontextprotocol/inspector) es una interfaz web para conectarse a cualquier servidor MCP, ver sus tools y ejecutarlas a mano. Requiere Node.js:

```bash
npx @modelcontextprotocol/inspector
# Transport Type: Streamable HTTP
# URL:            http://localhost:8001/mcp
# → Connect → Tools → List Tools → elegir una → Run Tool
```

---

**Anterior:** [01 — ¿Qué es geo-agent?](01-que-es-geoagent.md) ·
**Siguiente:** [03 — Arquitectura](03-arquitectura.md)
