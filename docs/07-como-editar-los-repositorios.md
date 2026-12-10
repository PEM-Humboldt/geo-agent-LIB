# 7. Cómo editar los repositorios

## Repositorios

| Repositorio | Se edita | Rama principal | Qué contiene |
|---|---|---|---|
| [geo-agent-LIB](https://github.com/PEM-Humboldt/geo-agent-LIB) | Sí | `main` | Configuración de la app y documentación central |
| [local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server) | Sí | `master` | Servidor MCP, ETL y datos (no versionados) |
| [geo-agent](https://github.com/boettiger-lab/geo-agent) | No (es upstream) | `main` | Librería core; se usa fijada a una versión |

Los dos repositorios propios están **acoplados por nombres**: el prompt y la
configuración de la app mencionan tools, datasets y columnas que define el
servidor. Ningún test automático detecta si dejan de coincidir; por eso existe
la [tabla de impactos](#tabla-de-impactos).

## Flujo de trabajo

1. **Preparar el ambiente** y actualizar ambos repositorios:

   ```bash
   conda activate geoagent              # o: source local-mcp-server/.venv/bin/activate
   cd local-mcp-server && git checkout master && git pull
   conda env update -f environment.yml --prune   # solo si cambió requirements.txt
   cd ../geo-agent-LIB && git checkout main && git pull
   ```

2. **Crear una rama** por tarea, con el usuario y el ticket
   (`git checkout -b <usuario>/LIB-<número>`). Si la tarea toca los dos
   repositorios, usar el mismo nombre de rama en ambos.

3. **Revisar la [tabla de impactos](#tabla-de-impactos)** antes de empezar, para
   saber qué más hay que modificar.

4. **Probar.** Con los dos repositorios levantados
   en local ([04-instalacion-local](04-instalacion-local.md)), repetir las preguntas de prueba
   (sección 8 de la instalación) y la pregunta relacionada con el cambio,
   revisando en el chat qué tools usó el agente.

5. **Documentar**: actualizar el documento de `docs/` o el README afectado.

6. **Abrir el pull request** hacia la rama principal (no hacer push directo a
   `main` ni a `master`). Si el cambio toca los dos repositorios, mencionar en
   cada PR el del otro repositorio y **fusionar primero el servidor y después
   la app**.

## Tabla de impactos

### Cambios en local-mcp-server

Las tools están en `tools.py`; la configuración, las conexiones y el arranque,
en `server.py`. La mayoría de los cambios se hacen en `tools.py`.

| Cambio | Qué más se debe revisar |
|---|---|
| Agregar una tool | `system-prompt.md` (geo-agent-LIB), si el agente debe saber cuándo usarla · tabla de tools en [02-que-es-mcp](02-que-es-mcp.md#el-servidor-local-mcp-server) |
| Renombrar o eliminar una tool | `system-prompt.md` (geo-agent-LIB), que menciona tools por nombre · documentación |
| Cambiar parámetros o salida de una tool | `system-prompt.md` (geo-agent-LIB), si describe cómo usarla |
| `query`, su parámetro `sql_query`, `get_stac_details` o los campos que devuelve `register_hex_tiles` | **No se deben cambiar**: la librería geo-agent los llama por nombre. Hacerlo rompe `get_schema`, `filter_by_query` o `add_hex_tile_layer` en el navegador |
| Agregar un dataset a `data/` | Nombre que empiece por el ID de la colección STAC · `system-prompt.md` (geo-agent-LIB), si tiene particularidades · `welcome.examples` en `layers-input.json` (geo-agent-LIB) · reiniciar el servidor |
| Renombrar o eliminar un dataset | `system-prompt.md` (geo-agent-LIB) menciona por nombre `coberturas_h6`, `coberturas_antioquia_h8` y `departamentos_h8` |
| Cambiar columnas o etiquetas de un dataset (p. ej. `dpto_cnmbr`, las clases de `class_label`) | `system-prompt.md` (geo-agent-LIB), que menciona `dpto_cnmbr`, `QUINDIO` y Natural/Secundaria/Transformada · `legend_classes` en `layers-input.json` (geo-agent-LIB) |
| Cambiar puerto, host o ruta `/mcp` | `mcp_url` en `layers-input.json` (geo-agent-LIB) · `PUBLIC_URL` en el servidor |
| Cambiar la base Postgres (tablas, vistas) | `pg-guide.md` (MCP) · sección de Postgres de `system-prompt.md` (geo-agent-LIB) |
| Cambiar dependencias de Python | Versión exacta en `requirements.txt` (MCP) · actualizar el ambiente y probar (ver [README del MCP](https://github.com/PEM-Humboldt/local-mcp-server/tree/master#5-editar-este-repositorio), sección 5) | 
| Cambiar un script de `etl/` | Regenerar los parquet afectados · si cambian columnas, ver la fila de columnas |

### Cambios en geo-agent-LIB

| Cambio | Qué más se debe revisar |
|---|---|
| Agregar o editar una capa en `layers-input.json` | Si también debe tener cifras: generar el parquet en el MCP con un nombre que empiece por el `collection_id` |
| Cambiar un `collection_id` | Renombrar los parquet del MCP que deben emparejarse con él (`get_stac_details` empareja por nombre) · `system-prompt.md`, si lo menciona |
| Cambiar `system-prompt.md` | Que toda tool, dataset y columna mencionada **exista** en el servidor |
| Cambiar `mcp_url` o `catalog` | Que el servidor o el catálogo respondan en esa URL (HTTPS si se publica) |
| Cambiar los modelos (`llm.models`) | Que soporten *tool-calling* · repetir las preguntas de prueba con cada modelo nuevo |
| Actualizar la versión del core en `index.html` | Notas de la versión de geo-agent: si cambió qué tools del MCP llama o cómo · librerías del `importmap` y sus hashes · preguntas de prueba completas |

### Cambios que vienen de geo-agent (upstream)

La librería no se edita en este proyecto; sus versiones se adoptan de forma
deliberada. Al actualizar, revisar en las notas de la versión si cambió:

- el nombre de alguna tool del mapa que menciona `system-prompt.md`
  (`show_layer`, `hide_layer`, `set_style`, `set_filter`, `list_datasets`,
  `get_schema`);
- qué tools del MCP llama la librería, o con qué parámetros (hoy: `query` y
  `get_stac_details`);
- algún campo de `layers-input.json`.

Los errores de la librería se reportan en
[boettiger-lab/geo-agent](https://github.com/boettiger-lab/geo-agent).

## Cambios que cruzan repositorios

Ejemplo: renombrar el dataset `departamentos_h8` a `departamentos_dane_h8`. Si
se cambia a la vez en los dos repositorios, cualquier instalación con solo uno
actualizado deja de funcionar. El orden seguro es **agregar, adoptar, retirar**:

1. **local-mcp-server**: generar `departamentos_dane_h8.parquet` sin eliminar el
   anterior. Pull request y fusión.
2. **geo-agent-LIB**: actualizar `system-prompt.md` al nombre nuevo y probar.
   Pull request y fusión.
3. **local-mcp-server**: eliminar el archivo anterior, en un cambio aparte.

Lo mismo aplica a las tools: primero se agrega la nueva, luego el prompt deja
de mencionar la anterior y al final se elimina.

## Lista de comprobación del pull request

- [ ] Trabajo realizado dentro del ambiente `geoagent` (conda o venv)
- [ ] Tabla de impactos revisada y el otro repositorio actualizado si hacía falta
- [ ] Preguntas de prueba repetidas, incluida la de Antioquia
- [ ] Documentación actualizada
- [ ] Sin secretos ni datos en el commit (`api_keys.txt`, `.env`, `data/`)
- [ ] `index.html` apunta al CDN con versión fija (no a `_core-app-test/`)
- [ ] Si se cambiaron dependencias: versiones exactas en `requirements.txt`

---

**Anterior:** [06 — Solución de problemas](06-solucion-problemas.md) · **Ver también:** [Glosario](glosario.md)
