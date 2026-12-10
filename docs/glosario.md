# Glosario

| Término | Qué es | Dónde aparece |
|---|---|---|
| **Agente** | Un LLM al que se le dan herramientas (*tools*) y que decide en un ciclo cuáles usar hasta poder responder. | [01-que-es-geoagent](01-que-es-geoagent.md#qué-es-un-agente) |
| **Asset** | Cada archivo descrito dentro de una colección STAC (un COG, un PMTiles, un parquet). Se identifica por una clave, p. ej. `"2020"`. | `layers-input.json` → `assets[].id` |
| **BYOK** | *Bring Your Own Key*: cada persona usa su propia API key del LLM, guardada solo en su navegador. | `llm.user_provided: true` |
| **CDN** | Red de distribución de contenido. geo-agent se carga desde jsDelivr, fijado a una versión. | `index.html` |
| **COG** | *Cloud-Optimized GeoTIFF*: raster organizado para leerse por partes a través de internet. | Capa de Coberturas |
| **Colección STAC** | JSON que describe un conjunto de datos: título, extensión, licencia y sus assets. | `layers-input.json` → `collections` |
| **CORS** | Mecanismo del navegador que exige que un servidor autorice peticiones desde otra dirección (otro puerto cuenta). | Servidor MCP |
| **DuckDB** | Base de datos analítica que consulta archivos parquet directamente, sin importarlos. | local-mcp-server |
| **ETL** | *Extract, Transform, Load*: preparar datos. Aquí, convertir rasters y vectores a parquet H3. | `local-mcp-server/etl/` |
| **FastMCP** | Parte de la librería oficial de Python para escribir servidores MCP. | `server.py` (local-mcp-server) |
| **geo-agent** | Librería de boettiger-lab que aporta el mapa, el chat y el agente. | CDN |
| **geo-agent-LIB** | La app de este repositorio: la configuración de geo-agent para Colombia. | Este repo |
| **H3** | Sistema de Uber que divide el planeta en hexágonos jerárquicos (resoluciones 0–15). | Datos SQL |
| **h6, h8…** | Columna con el identificador del hexágono H3 en esa resolución (h6 ≈ 36 km², h8 ≈ 0,74 km²). | Parquet |
| **JSON-RPC** | Formato de mensajes petición/respuesta que usa MCP. | [02-que-es-mcp](02-que-es-mcp.md#cómo-se-ve-una-conversación-mcp) |
| **LLM** | *Large Language Model*: modelo de lenguaje (Qwen, Gemini, Llama, Claude…). | `llm.models` |
| **MapLibre GL** | Librería de mapas web que dibuja las capas. | Navegador |
| **MCP** | *Model Context Protocol*: estándar para conectar agentes con herramientas que viven en otro programa. | [02-que-es-mcp](02-que-es-mcp.md) |
| **MCP Inspector** | Herramienta web para conectarse a un servidor MCP y probar sus tools a mano. | [02-que-es-mcp](02-que-es-mcp.md#probar-el-servidor-sin-la-app) |
| **Mixed content** | Bloqueo del navegador cuando una página HTTPS pide recursos por HTTP. | [06-solucion-problemas](06-solucion-problemas.md#la-app-no-carga) |
| **OpenRouter** | Servicio que da acceso a muchos LLM con una sola API key. | `llm.default_endpoint` |
| **Parquet** | Formato de archivo de tablas, por columnas y comprimido. | `data/*.parquet` |
| **PMTiles** | Archivo único de teselas vectoriales que se lee por partes a través de internet. | Capas vectoriales |
| **PostGIS** | Extensión geoespacial de PostgreSQL. | Base de Biodiversidad en cifras |
| **Prompt de sistema** | Instrucciones permanentes que recibe el agente. | `system-prompt.md` |
| **SEMI JOIN** | Cruce SQL que conserva las filas de una tabla que tienen pareja en otra, sin duplicarlas. Así se recorta un dataset a una región. | [03-arquitectura](03-arquitectura.md#qué-pasa-al-hacer-una-pregunta) |
| **SRI** | *Subresource Integrity*: hash que garantiza que un script del CDN no fue alterado. | `index.html` (`integrity=`) |
| **STAC** | *SpatioTemporal Asset Catalog*: estándar JSON para catalogar datos geoespaciales. | `catalog`, `collections` |
| **Streamable HTTP** | Transporte de MCP sobre HTTP que usa local-mcp-server. | `/mcp` |
| **TiTiler** | Servicio que convierte un COG en imágenes (teselas) para el mapa. | `titiler_url` |
| **Tool** | Función que el agente puede pedir que se ejecute. Puede ser local (mapa) o remota (MCP). | [01-que-es-geoagent](01-que-es-geoagent.md#las-dos-clases-de-tools) |
| **Tool-calling** | Capacidad de un LLM de pedir tools en un formato estructurado. Sin ella no hay agente. | Elección de modelos |
