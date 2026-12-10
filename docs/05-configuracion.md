# 5. Configuración

| Archivo | Qué controla | Frecuencia de cambio |
|---|---|---|
| [`layers-input.json`](#layers-inputjson) | Capas, servidor MCP, modelos, interfaz | Cada vez que se agregan datos |
| [`system-prompt.md`](#system-promptmd) | Comportamiento del agente | Cuando el agente se equivoca de forma recurrente |
| [`index.html`](#indexhtml) | Versión de la librería | Rara vez, de forma deliberada |

La referencia completa de la librería (en inglés) está en
<https://boettiger-lab.github.io/geo-agent/docs/guide/configuration>. Aquí se
documenta lo que usa esta app.

---

## `layers-input.json`

### Campos generales

| Campo | Qué hace y qué valores acepta |
|---|---|
| `catalog` | Raíz del catálogo STAC. **Se descarga siempre al arrancar**; si falla, la app no carga. **Valores:** URL (texto) del `catalog.json` raíz, p. ej. `"https://…/stac/catalog.json"`. Debe ser HTTPS si la app se publica. **En el repositorio va el marcador `"http://<direccion.stac>/"`**: la dirección real no se guarda en el repositorio. Hay que reemplazarlo localmente (ver [04 — paso 5](04-instalacion-local.md#5-conectar-la-app-al-catálogo-stac-y-al-servidor-mcp)) y no hacer *commit* con la dirección real. |
| `titiler_url` | Servicio que convierte los COG en imágenes del mapa; debe poder leer la URL de cada COG. **Valores:** URL (texto) de un servidor TiTiler. Si se omite: `"https://titiler.nrp-nautilus.io"`. |
| `mcp_url` | Servidor MCP al que se conecta el agente. **Valores:** URL (texto) del endpoint `/mcp`, p. ej. `"http://localhost:8001/mcp"` (local) o `"https://…/mcp"` (publicado). Si se omite, se usa el servidor público de boettiger-lab (sin los datos de este proyecto). |
| `auto_approve` | Si las tools remotas se ejecutan sin pedir permiso. **Valores:** `true` (default) — se ejecutan solas · `false` — el chat pide aprobación para cada una (útil para depurar). |
| `max_tool_calls` | Cada cuántas llamadas remotas el agente se detiene a pedir confirmación para continuar. **Valores:** número entero; default `15`; `0` lo desactiva. |
| `geocoder` | Buscador de lugares. **Valores:** objeto con `provider`: `"nominatim"` (default, OpenStreetMap, sin clave) · `"photon"` (OpenStreetMap/Komoot, sin clave) · `"maptiler"` (requiere `maptiler_key`); `search_box`: `true` muestra la caja de búsqueda en el mapa, `false` (default) la oculta; opcional `endpoint` (URL de un servidor propio). |
| `geolocate` | Ubicación del dispositivo. **Valores:** objeto con `button` (`true`/`false`: botón "mi ubicación") y `agent_tool` (`true`/`false`: el agente puede pedir la ubicación). `true` a secas equivale a `{"button": true}`. |
| `sidebar` | Dónde va el chat. **Valores:** objeto con `enabled`: `true` — panel lateral · `false` (default) — ventana flotante; `chat_title`: texto del título del panel. |
| `view` | Vista inicial del mapa. **Valores:** objeto con `center: [longitud, latitud]` (números; Colombia ≈ `[-75, 4]`), `zoom` (número; ~4 país, ~7 departamento, ~11 municipio) y, opcionales, `pitch` (inclinación en grados, default `0`), `bearing` (rotación en grados, default `0`) y `globe` (`true`/`false`, default `false`). |
| `llm` | Modelos de lenguaje ofrecidos. **Valores:** objeto; ver [Modelos de lenguaje](#modelos-de-lenguaje-llm). |
| `welcome` | Mensaje inicial del chat. **Valores:** objeto con `message` (texto) y `examples` (lista de textos; cada uno es un botón que envía esa pregunta). Conviene que los ejemplos sean preguntas que la app sí puede responder con los datos cargados. |
| `links` | Enlaces en el encabezado y el pie del chat. **Valores:** objeto con `github` (URL), `docs` (URL) y `carbon` (`true`/`false`: enlace al tablero de energía de la infraestructura NRP de boettiger-lab). Cualquiera se puede omitir. |
| `collections` | Capas del mapa. **Valores:** lista de colecciones; ver [Capas](#capas-collections). |

### Modelos de lenguaje (`llm`)

```json
"llm": {
    "user_provided": true,
    "transcription_model": { "value": "gemma" },
    "default_endpoint": "https://openrouter.ai/api/v1/",
    "models": [
        { "value": "qwen/qwen3-235b-a22b", "label": "Qwen3 235B (créditos)" },
        { "value": "google/gemini-2.5-flash", "label": "Gemini Flash (créditos)" }
    ]
}
```

| Campo | Qué hace |
|---|---|
| `user_provided` | `true`: cada persona ingresa su propia API key en ⚙️ **Configuración** del chat (modo *BYOK*). La clave se guarda solo en su navegador. |
| `transcription_model` | Modelo para dictar por voz. Si se omite, no aparece el botón de micrófono. |
| `default_endpoint` | API compatible con OpenAI a la que se envían las peticiones. |
| `models[].value` | ID exacto del modelo en el proveedor (en OpenRouter, el que aparece en la página del modelo). |
| `models[].label` | Nombre que aparece en el selector. |

Criterios para elegir modelos:

- **Deben soportar *tool-calling*.** Sin eso, el agente no puede usar ninguna
  tool. En OpenRouter, filtrar por *Tools* en el listado de modelos.
- Los modelos grandes siguen mejor las reglas del prompt; los pequeños tienden
  a inventar nombres de columnas.
- Los modelos `:free` y `-exp` cambian o desaparecen con frecuencia: revisar
  periódicamente que los IDs sigan existiendo.

### Capas (`collections`)

Cada entrada de `collections` apunta a una colección STAC y elige qué *assets*
mostrar:

```json
{
    "collection_id": "Coberturas",
    "collection_url": "./coberturas-stac.json",
    "assets": [
        {
            "id": "2020",
            "display_name": "Coberturas del suelo (2020)",
            "group": "Ecosistemas Colombia",
            "visible": true,
            "colormap": "rdylgn",
            "rescale": "1,3",
            "nodata": 0,
            "legend_type": "categorical",
            "legend_label": "Grado de conservación",
            "legend_classes": [
                { "label": "Natural", "color": "#1B7A8A" },
                { "label": "Secundaria", "color": "#E8B21C" },
                { "label": "Transformada", "color": "#6B2D3E" }
            ]
        }
    ]
}
```

#### Nivel colección

| Campo | Qué hace |
|---|---|
| `collection_id` | **Debe coincidir exactamente con el `"id"` del JSON de la colección STAC.** Si no coincide, la capa no aparece y no se muestra ningún error. |
| `collection_url` | URL directa al JSON de la colección (puede ser relativa). Evita buscarla en el catálogo raíz. |
| `group` | Grupo del menú de capas: texto, u objeto `{"name": "...", "collapsed": true}`. |
| `assets` | Qué assets mostrar. Si se omite, se cargan todos los visuales. |

#### Nivel asset — raster (COG)

| Campo | Qué hace |
|---|---|
| `id` | **Obligatorio.** Clave del asset dentro de la colección STAC (en Coberturas: `"2020"`). |
| `display_name` | Nombre en el menú de capas. |
| `visible` | Si arranca encendida (default `false`). |
| `colormap` | Paleta de TiTiler (`viridis`, `reds`, `rdylgn`…). |
| `rescale` | Rango `"min,max"` de valores para la paleta. |
| `nodata` | Valor que se dibuja transparente. |
| `legend_type` | `"categorical"` para clases; si se omite, leyenda continua. |
| `legend_label` | Título de la leyenda. |
| `legend_classes` | Lista `{label, color}` para la leyenda categórica. |

#### Nivel asset — vector (PMTiles)

| Campo | Qué hace |
|---|---|
| `id`, `display_name`, `visible`, `group` | Igual que en raster. |
| `default_style` | Propiedades de pintura de MapLibre (`fill-color`, `fill-opacity`…). |
| `outline_style` | Pintura de una capa de contorno automática (`line-color`, `line-width`…). |
| `default_filter` | Filtro de MapLibre aplicado al cargar. |
| `tooltip_fields` | Atributos que se muestran al pasar el cursor. |
| `layer_type` | Solo `"line"` (para líneas) o `"circle"` (para puntos). |
| `versions`, `default_version` | Varias versiones de una misma capa con un selector. |

Dos errores que fallan sin mostrar mensaje:

- **`"layer_type": "line"` sobre polígonos**: MapLibre no dibuja nada. Para ver
  solo el borde, usar `outline_style` y `"fill-opacity": 0` en `default_style`.
- **Filtros con la sintaxis antigua** `["in", "campo", "v1", "v2"]`: se
  ignoran. Usar la forma `["match", ["get", "campo"], ["v1", "v2"], true, false]`.

---

## `system-prompt.md`

Es el texto que el agente recibe como instrucciones permanentes. geo-agent le
agrega automáticamente un resumen del catálogo de capas, así que el prompt no
necesita listar los datasets.

### Qué va en el prompt

- **Contexto de dominio que las tools no entregan.** Por ejemplo: *"Ningún
  dataset de coberturas tiene columna `departamento`: el departamento vive en
  `departamentos_h8`; cruzar por la columna `hN`"*.
- **La regla de los catálogos.** Cuál es el catálogo STAC (capas), cuál el SQL
  (parquet H3) y cuál el de Postgres, y que sus IDs no coinciden.
- **Cuándo usar mapa y cuándo SQL.** Por ejemplo: *"las preguntas de cantidad
  siempre van por SQL, nunca por `set_filter`"* (los rasters no se pueden
  filtrar).
- **Particularidades entre datasets.** Por ejemplo: nombres de departamento en
  MAYÚSCULAS y sin tildes (`QUINDIO`).
- **Estilo y límites.** Por ejemplo: *"herramienta de datos, no asesoría de
  política pública"*.

### Qué no va en el prompt

- **Listas de columnas o rutas de archivos.** Se desactualizan y contradicen a
  las tools. En su lugar, indicar *"llamar `get_local_schema` antes de escribir SQL"*.
- **Ejemplos de SQL con rutas fijas.** El modelo los copia literalmente aunque
  ya no existan.
- **Descripciones de datasets** que ya están en el catálogo STAC.

Se recomienda editarlo solo cuando el agente se equivoca *de la misma forma*
varias veces: agregar una regla concreta y repetir la misma pregunta. Antes,
revisar en los bloques de tools del chat qué hizo el agente.

---

## `index.html`

Carga la librería y sus dependencias desde CDN. Normalmente no se edita, salvo:

- **`<title>`**: el título de la pestaña del navegador.
- **La versión del core**: las cuatro URLs
  `https://cdn.jsdelivr.net/gh/boettiger-lab/geo-agent@<versión>/app/…`
  (tres CSS y `main.js`) deben tener **la misma** versión. Se recomienda usar
  un tag de release (`@vX.Y.Z`) y, antes de cambiarla, confirmar que jsDelivr
  la sirve: `curl -sI https://cdn.jsdelivr.net/gh/boettiger-lab/geo-agent@<versión>/app/main.js`
  debe responder `HTTP/2 200`.

Las librerías de terceros (MapLibre, PMTiles, h3-js, marked, DOMPurify,
highlight.js) tienen hashes de integridad (`integrity="sha384-…"`). **No se
deben editar a mano**: si el hash no coincide, el navegador bloquea el script.
Solo cambian cuando cambia la versión de esa librería, y en ese caso se copian
del `index.html` de la versión correspondiente de geo-agent.

---

**Anterior:** [04 — Instalación local](04-instalacion-local.md) ·
**Siguiente:** [06 — Solución de problemas](06-solucion-problemas.md)
