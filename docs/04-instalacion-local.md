# 4. Instalación local

## Requisitos

| Requisito | Para qué |
|---|---|
| [Miniconda](https://docs.conda.io/en/latest/miniconda.html) / [Miniforge](https://github.com/conda-forge/miniforge) (recomendado) **o** Python ≥ 3.11 | Crear el ambiente aislado del proyecto | 
| Git | Clonar los repositorios | 
| GDAL ≥ 3.8 | Convertir rasters a H3 (solo el paso 3a). Con conda viene incluido | 
| API key de [OpenRouter](https://openrouter.ai/keys) (ver [7.1](#71-crear-la-api-key-en-openrouter)) | Acceso al modelo de lenguaje | 

La API key se guarda solo en el navegador (`localStorage`), nunca en el repositorio ni en un servidor. Los modelos `:free` de OpenRouter tienen límites estrictos y no todos soportan *tool-calling*; para un uso continuo se recomienda cargar créditos.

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

Se usa **un solo ambiente, `geoagent`, para los dos repositorios**: el servidor MCP y la app (que solo necesita Python para `http.server`). No se recomienda instalar nada en el ambiente `base` de conda ni con el `pip` del sistema.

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
sudo apt install gdal-bin             # GDAL aparte (solo para rasters)
```

Todos los comandos siguientes asumen el ambiente activado (la terminal muestra
`(geoagent)` o `(.venv)` al inicio de la línea).

**Verificación:**

```bash
python -c "import duckdb, mcp; print('ok', duckdb.__version__)"
```

## 3. Generar los datos

El servidor sirve lo que haya en `local-mcp-server/data/`. Para la pregunta de
ejemplo hacen falta dos datasets: **coberturas** y **departamentos**.

### 3a. Coberturas (raster → H3)

Empezar con resolución h6: tarda pocos minutos y basta para probar.

```bash
python etl/tif_to_h3_parquet.py \
    --stac-item http://<direccion.stac>/collections/Coberturas/items/2020 \
    --output data/coberturas_h6.parquet \
    --resolution 6 \
    --labels "1=Natural,2=Secundaria,3=Transformada"
```

Reemplace `<direccion.stac>` por la dirección del catálogo STAC del Instituto (ver [paso 5](#5-conectar-la-app-al-catálogo-stac-y-al-servidor-mcp)).

Para el análisis definitivo, usar h8 (`--resolution 8 --parent-resolutions "6,0"`
y salida `coberturas_h8.parquet`); puede tardar horas a escala nacional.

### 3b. Departamentos (vector → H3)

Ubicar el GeoJSON de departamentos en `data_raw/` (crear la carpeta; git la ignora) y convertirlo con la misma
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
python server.py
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

## 5. Conectar la app al catálogo STAC y al servidor MCP

En `geo-agent-LIB/layers-input.json` hay que revisar dos campos:

```json
"catalog": "http://<direccion.stac>/",
"mcp_url": "http://localhost:8001/mcp",
```

- **`catalog`: hay que reemplazarlo.** La dirección del catálogo STAC no se guarda en el repositorio. En su lugar hay un marcador, `<direccion.stac>`. Cámbielo por la URL real del catálogo STAC del Instituto, que debe pedirle al equipo responsable de la infraestructura. Mientras tenga el marcador, **la app no carga**, porque siempre descarga el catálogo al arrancar.
- **`mcp_url`:** ya apunta al servidor local, no hay que cambiarlo.

> No haga *commit* de `layers-input.json` con la dirección real del catálogo. Antes de subir otros cambios de ese archivo, vuelva a dejar el marcador `<direccion.stac>`.

Para comprobar que la dirección responde (debe devolver un JSON):

```bash
curl -s http://<direccion.stac>/ | head -c 300
```

## 6. Levantar la app

En una terminal nueva, con el mismo ambiente activado:

```bash
conda activate geoagent               # o: source ../local-mcp-server/.venv/bin/activate
cd ../geo-agent-LIB
python -m http.server 8000
```

Se debe servir la carpeta **raíz** del repositorio, porque la app carga
`layers-input.json`, `system-prompt.md` y `coberturas-stac.json` desde ahí. 

Abrir <http://localhost:8000>.

**Verificación:** el mapa aparece centrado en Colombia con el menú de capas. En
la consola del navegador (F12) aparecen `[main] MCP URL: http://localhost:8001/mcp`
y `[main] Catalog loaded`.

## 7. Configurar el modelo

### 7.1 Crear la API key en OpenRouter

[OpenRouter](https://openrouter.ai) da acceso a muchos modelos (GPT, Gemini, Llama, Qwen…) con una sola API key. La app le envía las preguntas al modelo con esa clave.

1. Crear una cuenta o iniciar sesión en <https://openrouter.ai> (con correo, Google o GitHub).
2. Ir a la página de claves: <https://openrouter.ai/settings/keys>.
3. Pulsar **Create API Key** y completar:
   - **Name**: un nombre para identificarla, por ejemplo `geo-agent-local`.
   - **Credit limit**: el gasto máximo de esa clave. **Se recomienda poner siempre un límite** (por ejemplo, unos pocos dólares). Si no lo tiene y la clave se filtra, o el agente entra en un ciclo de llamadas, puede gastar todo el saldo de la cuenta.
4. Copiar la clave **de inmediato** y guardarla en un lugar seguro, como un gestor de contraseñas. Empieza por `sk-or-v1-`. Si se pierde, no se recupera: se crea una nueva.

**Créditos y modelos gratuitos.** Los modelos con sufijo `:free` no consumen saldo, pero tienen límites:

| Créditos comprados (en total) | Peticiones a modelos `:free` |
|---|---|
| Menos de 10 USD | 50 por día |
| 10 USD o más | 1000 por día |

Además, el límite es de 20 peticiones por minuto en cualquier caso. Cada pregunta al agente suele usar entre 3 y 6 peticiones (una por cada paso del ciclo, ver [03 — Arquitectura](03-arquitectura.md)), así que 50 por día alcanzan para pocas pruebas. Los créditos se compran en <https://openrouter.ai/settings/credits>.

### 7.2 Opcional: usar la clave de un proveedor (BYOK de OpenRouter)

Si el equipo ya tiene una cuenta con un proveedor de modelos (OpenAI, Anthropic, Google, Azure, AWS Bedrock, Google Vertex…), puede conectar esa clave a OpenRouter. Así, el consumo de los modelos de ese proveedor se cobra en la cuenta del proveedor, con sus propios contratos, límites y políticas de datos, en lugar de descontarse del saldo de OpenRouter.


**Qué cambia y qué no:**

- **La app no cambia.** Se sigue usando la API key de OpenRouter de la sección 7.1, el mismo endpoint y los mismos IDs de modelo de `layers-input.json`. OpenRouter decide internamente usar la clave del proveedor.
- **Solo aplica a los modelos de ese proveedor.** Una clave de Google se usa para `google/gemini-2.5-flash`, pero no para `qwen/qwen3-235b-a22b`, que sigue cobrándose con créditos de OpenRouter.
- **OpenRouter cobra un recargo** del 5 % de lo que costaría el mismo modelo en OpenRouter. Se descuenta del saldo de OpenRouter, así que la cuenta necesita créditos. Cada plan incluye un volumen mensual sin recargo: ver <https://openrouter.ai/pricing>.

**Pasos:**

1. Crear la clave en la consola del proveedor. Para Azure, Bedrock y Vertex no basta una clave simple: se necesita una configuración en JSON (recurso, región o cuenta de servicio). El formato está en la [documentación de BYOK](https://openrouter.ai/docs/use-cases/byok).
2. En OpenRouter, ir a **BYOK** (<https://openrouter.ai/integrations>), elegir el proveedor y agregar la clave.
3. En la tarjeta de la clave, revisar:
   - **This key applies to**: a qué modelos se aplica. Por defecto, a todos los modelos del proveedor.
   - **Shared capacity fallback**: qué pasa si la clave falla o llega a su límite. Por defecto, OpenRouter usa su propia capacidad y **cobra en créditos de OpenRouter**. Si todo el consumo debe ir a la cuenta del proveedor, elegir una opción *"Never use shared capacity…"*. En ese caso, cuando la clave falle, la petición falla.
4. Hacer una pregunta en geo-agent con un modelo de ese proveedor. Luego, en **Activity** de OpenRouter, revisar que la petición se atendió con la clave propia: en los metadatos de la petición aparece `provider_responses`. Un error 429 indica que se alcanzó el límite de la cuenta del proveedor.

### 7.3 Ingresar la clave en la app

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
python server.py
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
