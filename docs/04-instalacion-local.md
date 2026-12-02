# 4. Instalación local

## 0. Requisitos

| Requisito | Para qué | Cómo comprobarlo |
|---|---|---|
| [Miniconda](https://docs.conda.io/en/latest/miniconda.html) / [Miniforge](https://github.com/conda-forge/miniforge) (recomendado) **o** Python ≥ 3.11 | Crear el ambiente aislado del proyecto | `conda --version` o `python3 --version` |
| Git | Clonar los repositorios | `git --version` |
| GDAL ≥ 3.8 | Convertir rasters a H3 (solo el paso 3a). Con conda viene incluido | `gdalinfo --version` |
| API key de [OpenRouter](https://openrouter.ai/keys) | Acceso al modelo de lenguaje | Se crea en la web de OpenRouter |
| Navegador moderno | Usar la app | — |

La API key se guarda solo en el navegador (`localStorage`), nunca en el
repositorio ni en un servidor. Los modelos `:free` de OpenRouter tienen límites
estrictos y no todos soportan *tool-calling*; para un uso continuo se
recomienda cargar créditos.

## 1. Clonar los dos repositorios

Clonarlos uno al lado del otro:

```bash
mkdir geo-agent-completo && cd geo-agent-completo
git clone https://github.com/PEM-Humboldt/local-mcp-server.git
git clone https://github.com/PEM-Humboldt/geo-agent-LIB.git
```

```
geo-agent-completo/
├── geo-agent-LIB/       ← la app
└── local-mcp-server/    ← el servidor de datos
```

## 2. Crear el ambiente e instalar el servidor MCP

Se usa **un solo ambiente, `geoagent`, para los dos repositorios**: el servidor
MCP y la app (que solo necesita Python para `http.server`). No se recomienda
instalar nada en el ambiente `base` de conda ni con el `pip` del sistema.

### Opción A — conda (recomendada)

`environment.yml` instala Python 3.13, GDAL y las dependencias exactas en un
solo paso:

```bash
cd local-mcp-server
conda env create -f environment.yml   # una sola vez; tarda unos minutos
conda activate geoagent
```

### Opción B — venv

Esta opción usa el Python ya instalado. El ambiente queda en la carpeta `.venv/` del
repositorio (ignorada por git):

```bash
cd local-mcp-server
python3 -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
pip install -r requirements.txt       # versiones exactas probadas
pip install -e . --no-deps            # el servidor, en modo editable
sudo apt install gdal-bin             # GDAL aparte (solo para rasters)
```

Todos los comandos siguientes asumen el ambiente activado (la terminal muestra
`(geoagent)` o `(.venv)` al inicio de la línea).

**Verificación:**

```bash
python -c "import geoagent_mcp, duckdb; print('ok', duckdb.__version__)"
pytest -q          # → 7 passed
```

## 3. Generar los datos

El servidor sirve lo que haya en `local-mcp-server/data/`. Para la pregunta de
ejemplo hacen falta dos datasets: **coberturas** y **departamentos**.

### 3a. Coberturas (raster → H3)

Empezar con resolución h6: tarda pocos minutos y basta para probar.

```bash
python etl/tif_to_h3_parquet.py \
    --stac-item http://172.191.168.255:8082/collections/Coberturas/items/2020 \
    --output data/coberturas_h6.parquet \
    --resolution 6 \
    --labels "1=Natural,2=Secundaria,3=Transformada"
```

Para el análisis definitivo, usar h8 (`--resolution 8 --parent-resolutions "6,0"`
y salida `coberturas_h8.parquet`); puede tardar horas a escala nacional.

### 3b. Departamentos (vector → H3)

Ubicar el GeoJSON de departamentos en `data_raw/` y convertirlo con la misma
resolución que las coberturas, para poder cruzarlos:

```bash
python etl/vector_to_h3_parquet.py \
    --source data_raw/departamentos.geojson \
    --output data/departamentos_h6.parquet \
    --resolution 6 --parent-resolutions "0" \
    --keep-columns dpto_cnmbr,dpto_ccdgo
```

**Verificación:**

```bash
python -c "
import duckdb
print(duckdb.sql(\"SELECT class_label, COUNT(*) FROM 'data/coberturas_h6.parquet' GROUP BY 1\"))"
```

Debe mostrar las tres clases: Natural, Secundaria y Transformada.

Más opciones (humedales, páramos, datos continuos, archivos locales) en el
[README de local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server#2-convertir-datos-a-h3).

## 4. Levantar el servidor MCP

```bash
python -m geoagent_mcp
```

```
DATA_DIR: /…/local-mcp-server/data
TILES_DIR: /…/local-mcp-server/tiles
Datasets encontrados: 2 → ['coberturas_h6', 'departamentos_h6']
Postgres: deshabilitado (PG_DSN no definido)
Sirviendo MCP en http://127.0.0.1:8001/mcp
```

Dejar esta terminal abierta.

**Verificación** (en otra terminal): pedir la lista de tools como lo haría la app.

```bash
curl -s -X POST http://localhost:8001/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | grep -o '"name":"[a-z_0-9]*"'
```

Deben aparecer `list_local_datasets`, `query`, `compute_area`, etc.

## 5. Conectar la app al servidor

En `geo-agent-LIB/layers-input.json`, verificar que `mcp_url` apunte al
servidor local (ya viene así en el repositorio):

```json
"mcp_url": "http://localhost:8001/mcp",
```

## 6. Levantar la app

En una terminal nueva, con el mismo ambiente activado:

```bash
conda activate geoagent               # o: source ../local-mcp-server/.venv/bin/activate
cd ../geo-agent-LIB
python -m http.server 8000
```

Se debe servir la carpeta **raíz** del repositorio, porque la app carga
`layers-input.json`, `system-prompt.md` y `coberturas-stac.json` desde ahí. Abrir `index.html` con
doble clic (`file://`) no funciona.

Abrir <http://localhost:8000>.

**Verificación:** el mapa aparece centrado en Colombia con el menú de capas. En
la consola del navegador (F12) aparecen `[main] MCP URL: http://localhost:8001/mcp`
y `[main] Catalog loaded`.

## 7. Configurar el modelo

1. En el panel del chat, abrir ⚙️ **Configuración**.
2. Pegar la API key de OpenRouter. El endpoint por defecto ya es
   `https://openrouter.ai/api/v1/`.
3. Elegir un modelo de la lista.

## 8. Probar la conexión

| Pregunta | Resultado esperado |
|---|---|
| *"¿Qué datasets puedes consultar con SQL?"* | El agente llama `list_local_datasets` y nombra `coberturas_h6` y `departamentos_h6` |
| *"Muéstrame la capa de coberturas"* | Llama `show_layer` (local) y la capa se enciende |
| *"¿Cuánta cobertura natural hay en Antioquia?"* | Llama `get_local_schema` y luego `summarize_by_category` o `query`; responde con km² y % por clase |

En el chat, cada llamada a una tool aparece como un bloque desplegable con los
argumentos y el resultado. Es la mejor forma de entender (y depurar) lo que
hace el agente. Si la última pregunta devuelve cifras, el sistema completo
funciona. Si algo falla, ver [06 — Solución de problemas](06-solucion-problemas.md).

---

## Opcional: base Postgres (Biodiversidad en cifras)

Las preguntas sobre especies y registros biológicos usan una base
PostgreSQL/PostGIS. Para habilitarla, en `local-mcp-server/`:

```bash
cp .env.example .env
# editar .env y definir:
# PG_DSN=postgresql://<usuario_solo_lectura>:<contraseña>@<host>:<puerto>/<base>
python -m geoagent_mcp
# → Postgres: conectado, N tablas/vistas legibles
```

Usar **siempre** un rol de solo lectura. Sin `PG_DSN`, el servidor funciona
igual pero sin las tools `*_pg`.

## Opcional: probar cambios en la librería geo-agent

Para probar cambios en un clon local de `geo-agent` sin publicarlos:

```bash
cd geo-agent-LIB
ln -s ../geo-agent/app _core-app-test
```

En `index.html`, reemplazar temporalmente las cuatro URLs
`cdn.jsdelivr.net/gh/boettiger-lab/geo-agent@<versión>/app/…` por
`_core-app-test/…`. **Revertir ese cambio antes de hacer commit**: con el
symlink, la app publicada no carga.

---

**Anterior:** [03 — Arquitectura](03-arquitectura.md) ·
**Siguiente:** [05 — Configuración](05-configuracion.md)
