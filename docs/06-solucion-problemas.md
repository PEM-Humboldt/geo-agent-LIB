# 6. Solución de problemas

El primer paso siempre es revisar la consola del navegador (F12 → *Console*) y
los bloques desplegables de las tools en el chat. Casi todos los problemas se
ven ahí.

## La app no carga

| Síntoma | Causa probable | Solución |
|---|---|---|
| Página en blanco, error de `main.js` en consola | Se abrió `index.html` con doble clic (`file://`) | Servir la carpeta: `python -m http.server 8000` |
| Se queda cargando; en consola aparece `<direccion.stac>` en la URL que falla | No se reemplazó el marcador de `catalog` en `layers-input.json` | Poner la dirección real del catálogo STAC ([04 — paso 5](04-instalacion-local.md#5-conectar-la-app-al-catálogo-stac-y-al-servidor-mcp)) |
| Se queda cargando; en consola `Failed to fetch` hacia la URL de `catalog` | El catálogo STAC raíz no responde (la app siempre lo descarga) | Verificar la URL de `catalog` con `curl`; revisar VPN o red |
| En consola: `Mixed Content … requested an insecure resource` | Página servida por HTTPS que pide algo por HTTP (catálogo, MCP) | Al publicar, todas las URLs deben ser HTTPS |
| En consola: `Failed to find a valid digest in the 'integrity' attribute` | Se editó a mano una etiqueta `<script>` con hash de integridad | Restaurar `index.html` (`git restore index.html`) |
| En consola: 404 en `_core-app-test/…` | `index.html` quedó apuntando al symlink de prueba | Volver a las URLs de jsDelivr |

## Una capa no aparece o no se ve

| Síntoma | Causa probable | Solución |
|---|---|---|
| No está en el menú de capas | `collection_id` distinto del `"id"` del JSON STAC | Comparar con `curl -s <collection_url> \| python3 -c "import json,sys; print(json.load(sys.stdin)['id'])"` |
| Está en el menú pero no se dibuja (vector) | `vector:layers` falta o está mal en el asset STAC | Corregir la colección STAC |
| Polígonos invisibles | Se usó `"layer_type": "line"` para contornos | Usar `outline_style` ([05](05-configuracion.md#nivel-asset--vector-pmtiles)) |
| Raster gris o vacío | `rescale` no corresponde al rango de valores, o TiTiler no alcanza el COG | Ajustar `rescale`; probar la URL del COG desde fuera de la red |

## El agente no responde

| Síntoma | Causa probable | Solución |
|---|---|---|
| Error 401 / *invalid API key* | Clave mal copiada o sin saldo | Revisar la clave en ⚙️ **Configuración** y el saldo en OpenRouter |
| Error 404 / *model not found* | El ID del modelo ya no existe en el proveedor | Actualizar `llm.models` ([05](05-configuracion.md#modelos-de-lenguaje-llm)) |
| Error 429 / *rate limit* | Límite de los modelos `:free` | Esperar o usar un modelo con créditos |
| Responde sin usar ninguna tool | El modelo no soporta *tool-calling* | Cambiar a un modelo con soporte de tools |

## El agente no llega a los datos

| Síntoma | Causa probable | Solución |
|---|---|---|
| Tools remotas fallan; en consola `MCP connect failed` | Servidor MCP apagado o `mcp_url` incorrecta | Levantar `python server.py` y revisar `mcp_url` |
| `list_local_datasets` responde "No hay archivos .parquet" | `data/` vacío o `DATA_DIR` apunta a otra carpeta | Revisar la línea `DATA_DIR:` al arrancar el servidor |
| Habla de datasets de EE. UU. (PAD-US, CalEnviroScreen…) | `mcp_url` apunta al servidor público de boettiger-lab, o falta | Verificar que `mcp_url` apunte al servidor local |
| Indica que los datos de Biodiversidad en cifras no están disponibles | El servidor arrancó sin `PG_DSN` | Configurar `.env` ([04](04-instalacion-local.md#opcional-base-postgres-biodiversidad-en-cifras)) |

## El agente responde, pero mal

Revisar en los bloques de tools del chat en qué paso se equivocó.

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Dataset desconocido: 'Coberturas'` | Usó el ID STAC como dataset SQL | Normal si luego se corrige; si no, reforzar la regla de los catálogos en el prompt |
| `Error SQL: … column "departamento" not found` | Inventó una columna | Usar un modelo más capaz; el prompt ya exige `get_local_schema` antes |
| Áreas absurdamente grandes | Sumó una columna de área del dato fuente | Debe usar `compute_area` o `summarize_by_category` |
| Clases invertidas (Natural ↔ Secundaria) | El parquet se generó con `--labels` mal escritos | Regenerar con `--labels "1=Natural,2=Secundaria,3=Transformada"` |

Si un error se repite con varios modelos, conviene agregar una regla concreta a
`system-prompt.md`. Si se repite solo con un modelo, el problema es el modelo.

## El ambiente de Python

| Síntoma | Causa probable | Solución |
|---|---|---|
| `ModuleNotFoundError: No module named 'duckdb'` (o `mcp`, `uvicorn`…) | El ambiente no está activado | `conda activate geoagent` (o `source .venv/bin/activate`) |
| Falla al importar después de un `git pull` | Cambiaron las dependencias | `conda env update -f environment.yml --prune` o `pip install -r requirements.txt` |
| `gdalinfo: command not found` | Falta GDAL (solo para rasters) | Usar el ambiente conda, o `sudo apt install gdal-bin` |

---

**Anterior:** [05 — Configuración](05-configuracion.md) ·
**Siguiente:** [07 — Cómo editar los repositorios](07-como-editar-los-repositorios.md)
