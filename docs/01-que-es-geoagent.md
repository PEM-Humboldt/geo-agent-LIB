# 1. ¿Qué es geo-agent?

## El problema

Responder una pregunta como *"¿cuánta cobertura natural hay en Antioquia?"* exige normalmente:

1. Encontrar el raster de coberturas y el límite del departamento.
2. Abrirlos en un SIG y recortar uno con el otro.
3. Calcular áreas por clase y armar una tabla.

Es trabajo de una persona experta en SIG que puede tomar bastante tiempo, en cambio  **geo-agent** permite hacer esa pregunta en un chat y recibir la respuesta (y el mapa) en segundos, porque un **agente de IA** ejecuta esos pasos.

## ¿Qué es un agente?

Un **modelo de lenguaje** (LLM, como GPT, Gemini, Llama o Claude) solo produce texto. Por sí mismo no puede abrir archivos ni calcular áreas; si se le pide una cifra, puede responder con un número plausible pero sin respaldo en los datos.

Un **agente** es un sistema que combina tres piezas:

* **El LLM** es el modelo que comprende la pregunta y decide qué hacer.
* **Las herramientas** (tools): funciones concretas que se pueden ejecutar como "mostrar esta capa" o "ejecutar este SQL".
* **El programa que conecta ambos** (app). En geo-agent es el código que corre en el navegador al abrir la página. Le envía la pregunta al LLM, ejecuta las tools que este pide y le devuelve los resultados, es el que orquesta el funcionamiento de todas las partes.
```mermaid
flowchart LR
    P["Pregunta"] --> L["El LLM decide<br/>qué hacer"]
    L -->|"pide una tool"| T["La app ejecuta<br/>la tool"]
    T -->|"resultado"| L
    L -->|"ya tiene la respuesta"| R["Respuesta"]
```

El **LLM no ejecuta nada**: solo pide una tool, con un nombre y unos parámetros. El programa del navegador la ejecuta: las tools del mapa directamente, y las de datos enviándolas al servidor MCP. Luego le devuelve el resultado al LLM, que decide el siguiente paso, hasta que puede responder. Así las cifras se calculan sobre los datos en lugar de salir de la "memoria" del modelo. El archivo [system-prompt.md](../system-prompt.md) le indica al agente que siempre las obtenga de las tools.

## Las dos clases de tools

| | Tools **del mapa** (locales) | Tools **de datos** (remotas, vía MCP) |
|---|---|---|
| Dónde se ejecutan | En el navegador | En el servidor MCP |
| Para qué | Controlar lo que se **ve** | Calcular **cifras** |
| Ejemplos | `show_layer`, `set_style`, `set_filter`, `fly_to` | `query`, `compute_area`, `summarize_by_category` |
| Las aporta | La librería geo-agent | local-mcp-server |

La forma en que las tools remotas llegan al agente se explica en
[02 — ¿Qué es un MCP?](02-que-es-mcp.md).

## Herramientas de procesamiento y almacenamiento de datos

### STAC: el catálogo de lo que se ve

[STAC](https://stacspec.org) (*SpatioTemporal Asset Catalog*) es un estándar para describir datos geoespaciales en archivos JSON: título, descripción, extensión, fechas y, sobre todo, **dónde están los archivos** (los *assets*). La app lee colecciones STAC para saber qué capas puede dibujar.

### COG y PMTiles: datos que se leen por partes

- **COG** (*Cloud-Optimized GeoTIFF*): raster organizado para leer solo la
  parte visible, sin descargar el archivo entero. El servicio TiTiler lo
  convierte en imágenes para el mapa.
- **PMTiles**: lo mismo, para datos vectoriales (polígonos, líneas, puntos).

### H3: los datos que se pueden contar

[H3](https://h3geo.org) divide el planeta en **hexágonos** de tamaños fijos (resoluciones 0 a 15). Si cada dataset se convierte a "una fila por hexágono", cruzar dos datasets se reduce a un `JOIN` por el identificador del hexágono, y el área es la suma de las áreas de los hexágonos.

| Resolución | Área por hexágono | Uso típico |
|---|---|---|
| h6 | ~36 km² | Pruebas rápidas, nivel nacional |
| h8 | ~0,74 km² | Análisis estándar |

El servidor MCP guarda los datos como archivos `.parquet` indexados en H3 y los
consulta con [**DuckDB**](https://duckdb.org/), una base de datos analítica que lee esos archivos
directamente.

## La idea más importante: dos catálogos distintos

| | Catálogo **STAC** | Catálogo **SQL** (parquet H3) |
|---|---|---|
| Para qué | Dibujar capas | Calcular cifras |
| Ejemplo de ID | `Coberturas` | `coberturas_h8` |
| Tools para explorarlo | `list_datasets`, `get_schema` | `list_local_datasets`, `get_local_schema` |
| Lo define | `layers-input.json` + colecciones STAC | Los archivos en `data/` del servidor MCP |

**La misma información existe dos veces, en dos formatos, para dos propósitos.** La capa `Coberturas` del mapa es un COG; las cifras salen del archivo `coberturas_h8.parquet`, generado a partir de ese mismo COG. Los IDs no coinciden y no tienen por qué coincidir.

Opcionalmente existe un **tercer catálogo**: una base PostgreSQL/PostGIS (la de Biodiversidad en cifras), con sus propias tools (`list_pg_tables`, `get_pg_schema`, `query_pg`). Ver la sección 3b del [README de local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server#3b-opcional-base-postgresqlpostgis-junto-a-los-parquet).

## ¿Qué es geo-agent-LIB?

La librería **geo-agent** es genérica: sirve para cualquier región y cualquier dato. Una "app" de geo-agent es un repositorio con tres archivos de configuración que la librería lee al arrancar:

| Archivo | Define |
|---|---|
| `index.html` | Qué versión de la librería se carga |
| `layers-input.json` | Qué capas, qué servidor MCP, qué modelos, qué vista inicial |
| `system-prompt.md` | Quién es el agente, qué reglas sigue, qué no debe hacer |

geo-agent-LIB es esa configuración para ecosistemas y biodiversidad de Colombia. No contiene JavaScript propio.

---

**Siguiente:** [02 — ¿Qué es un MCP?](02-que-es-mcp.md)
