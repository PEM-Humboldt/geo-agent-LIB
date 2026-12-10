# geo-agent-LIB

**Un mapa enlazado a colecciones STAC con el que se puede conversar.** Se
escribe una pregunta en lenguaje natural —*"¿cuánta cobertura natural hay en
Antioquia?"*— y un agente de inteligencia artificial decide qué datos
consultar, ejecuta el análisis (SQL sobre datos geoespaciales) y responde con
cifras y con capas en el mapa.

```
Usuario: ¿Cuánta cobertura natural hay en Antioquia?
Agente:  [consulta los datasets disponibles → cruza coberturas con departamentos]
         En Antioquia (~63.020 km²) la cobertura es:
           Transformada  36.933 km²  (58,7 %)
           Secundaria    20.190 km²  (32,0 %)
           Natural        5.887 km²  ( 9,4 %)
```

Este repositorio es la **app configurada** y el **punto de entrada a toda la
documentación**. Está construida sobre
[geo-agent](https://github.com/boettiger-lab/geo-agent) (boettiger-lab), una
librería de código abierto que aporta el mapa, el chat y el agente, y se
complementa con un servidor MCP propio del Instituto Humboldt,
[local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server), que se
alimenta con los datos del STAC del Instituto.

## Las tres piezas

```mermaid
flowchart LR
    U(("Usuario"))
    subgraph Navegador
        APP["<b>geo-agent-LIB</b> (este repo)<br/>configuración: capas, prompt, modelos"]
        CORE["<b>geo-agent</b> (librería, vía CDN)<br/>mapa + chat + agente"]
    end
    LLM[["Modelo de lenguaje<br/>(OpenRouter)"]]
    MCP["<b>local-mcp-server</b><br/>SQL sobre datos H3<br/>(+ Postgres opcional)"]
    STAC[("Catálogo STAC<br/>capas visuales")]

    U <--> CORE
    APP -->|Configura| CORE
    CORE <-->|Razonamiento| LLM
    CORE <-->|MCP: consultas| MCP
    CORE -->|Capas del mapa| STAC
```

| Pieza | Qué aporta | Dónde vive |
|---|---|---|
| **geo-agent-LIB** | *Qué* datos se muestran, *cómo* se comporta el agente, qué modelos se ofrecen. Solo configuración: no hay JavaScript propio. | Este repositorio |
| **geo-agent** | El *motor*: mapa MapLibre, interfaz de chat, ciclo del agente, cliente MCP. | [boettiger-lab/geo-agent](https://github.com/boettiger-lab/geo-agent), cargado desde CDN |
| **local-mcp-server** | Los *datos consultables*: ejecuta SQL (DuckDB) sobre los datasets indexados en hexágonos H3. | [PEM-Humboldt/local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server) |

## Inicio rápido

Requisitos: [conda](https://docs.conda.io/en/latest/miniconda.html) (o Python
≥ 3.11 para usar venv), Git y una API key de [OpenRouter](https://openrouter.ai/keys).
Todo se instala dentro de **un ambiente aislado** llamado `geoagent`, que
sirve para los dos repositorios.

```bash
# 1. Servidor MCP (terminal 1)
git clone https://github.com/PEM-Humboldt/local-mcp-server.git
cd local-mcp-server
conda env create -f environment.yml    # una sola vez (incluye GDAL)
conda activate geoagent
# generar o copiar los datasets en data/ (ver docs/04-instalacion-local.md, paso 3)
python server.py                       # → http://127.0.0.1:8001/mcp

# 2. La app (terminal 2)
git clone https://github.com/PEM-Humboldt/geo-agent-LIB.git
cd geo-agent-LIB
# editar layers-input.json: reemplazar <direccion.stac> en "catalog" por la
# dirección del catálogo STAC (ver docs/04-instalacion-local.md, paso 5)
conda activate geoagent
python -m http.server 8000             # → http://localhost:8000
```

Abrir <http://localhost:8000>, pegar la API key en ⚙️ **Configuración** del chat
y hacer una pregunta. La guía completa, con verificaciones
en cada paso, está en [docs/04-instalacion-local.md](docs/04-instalacion-local.md).

## Documentación

Se recomienda leerla en orden.

| # | Documento | Responde a |
|---|---|---|
| 1 | [¿Qué es geo-agent?](docs/01-que-es-geoagent.md) | ¿Qué problema resuelve? ¿Qué es un agente? ¿Qué son STAC y H3? |
| 2 | [¿Qué es un MCP?](docs/02-que-es-mcp.md) | ¿Cómo consulta datos el agente? ¿Qué es una *tool*? |
| 3 | [Arquitectura](docs/03-arquitectura.md) | ¿Qué pasa, paso a paso, cuando se hace una pregunta? |
| 4 | [Instalación local](docs/04-instalacion-local.md) | ¿Cómo levantarlo en local y verificar que funciona? |
| 5 | [Configuración](docs/05-configuracion.md) | ¿Qué significa cada campo de `layers-input.json`? ¿Cómo escribir el prompt? |
| 6 | [Solución de problemas](docs/06-solucion-problemas.md) | No carga, no responde, responde mal… |
| 7 | [Cómo editar los repositorios](docs/07-como-editar-los-repositorios.md) | ¿Cómo hacer un cambio? ¿Si se cambia algo en un repositorio, qué se debe cambiar en el otro? |
| — | [Glosario](docs/glosario.md) | STAC, COG, PMTiles, H3, MCP, DuckDB, BYOK… |

## Estructura del repositorio

```
geo-agent-LIB/
├── index.html            ← página: carga el core de geo-agent desde CDN (versión fijada)
├── layers-input.json     ← capas del mapa, URL del MCP, modelos LLM, vista inicial
├── system-prompt.md      ← instrucciones del agente: dominio, reglas, estilo
├── coberturas-stac.json  ← colección STAC de Coberturas (servida por la misma app)
├── docs/                 ← documentación (ver la tabla de arriba)
├── k8s/                  ← manifiestos de Kubernetes (heredados de la plantilla, sin adaptar)
├── .github/workflows/    ← despliegue a GitHub Pages
└── AGENTS.md             ← contexto para asistentes de IA que editen este repositorio
```

## Créditos y licencia

Creado a partir de la plantilla
[geo-agent-template](https://github.com/boettiger-lab/geo-agent-template) de
boettiger-lab; el core [geo-agent](https://github.com/boettiger-lab/geo-agent)
se distribuye bajo Apache 2.0.

La documentación completa de la librería original (en inglés) está en
<https://boettiger-lab.github.io/geo-agent/>.
