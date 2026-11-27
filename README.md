# CADENA — Sistema de Monitoreo de Fenómenos Naturales

Sistema web de monitoreo en tiempo real de fenómenos naturales y emergencias para **CADENA A.C.** (Ayuda Humanitaria en Emergencias y Desastres Naturales). Replica el formato del reporte diario interno de CADENA, automatizando la recolección de datos desde fuentes oficiales y redes sociales.

**URL en producción:** https://cadena-monitoreo-production.up.railway.app

---

## Qué hace el sistema

### Reporte diario automatizado
- Consulta las cuentas oficiales de **Protección Civil de los 32 estados** de México en Facebook y X (Twitter)
- Consulta cuentas de dependencias federales: CNPC, CONAGUA, CONAFOR, Servicio Sismológico Nacional
- Consulta medios de comunicación nacionales: Milenio, El Universal, Aristegui Noticias, Excélsior, Animal Político, Latinus
- Clasifica cada estado como: **Sin novedad / Estar en monitoreo / Intervención**
- Detecta el tipo de fenómeno: sismo, volcán, inundación, ciclón, incendio, frente frío, etc.
- Muestra progreso en tiempo real mientras escanea (Server-Sent Events)

### Mapa interactivo
- Sismos en México de las últimas 48 horas (fuente: USGS, magnitud ≥ 2.5)
- Ciclones tropicales activos con trayectoria pronosticada (fuente: NHC — National Hurricane Center)
- Radar meteorológico nacional del SMN como capa opcional
- Panel lateral con lista de sismos y ciclones
- **Botón "Analizar con IA"** en cada evento del mapa

---

## Inteligencia Artificial

### Proveedor: Groq
El sistema utiliza la **API de Groq** (https://console.groq.com) con el modelo **`openai/gpt-oss-20b`**.

Groq es un proveedor de inferencia de IA que ofrece acceso gratuito (con límites de uso) a varios modelos de lenguaje. Se eligió por:
- **Gratuito** en el plan Free (suficiente para este caso de uso)
- **Muy rápido** — latencia baja gracias a hardware especializado (LPU)
- **API compatible con OpenAI** — fácil integración

### Dónde se usa la IA

#### 1. Análisis de posts de redes sociales (`analizarPostsConIA`)
Cuando el scraper obtiene publicaciones de los perfiles de Protección Civil, en lugar de solo buscar palabras clave, se manda el lote completo de posts al modelo para que determine:
- Si el post describe un desastre, emergencia o aviso preventivo (`esDesastre: true/false`)
- Qué tipo de fenómeno es (`fenomeno: "Geológico – Sismo"`, `"Hidrometeorológico – Lluvias"`, etc.)

Esto permite capturar avisos preventivos, vigilancias meteorológicas y alertas tempranas que el sistema de palabras clave podría omitir o clasificar mal.

Si la API de Groq no está disponible (sin clave o error), el sistema cae automáticamente a un **respaldo por palabras clave** sin interrumpir el scraping.

#### 2. Análisis de eventos del mapa (`/api/analizar-evento`)
Al hacer click en "🤖 Analizar con IA" en el popup de un sismo o ciclón, el sistema:
1. Busca noticias relacionadas en **Google News RSS**
2. Manda al modelo el evento (magnitud, lugar, profundidad/vientos, coordenadas) + los titulares de noticias
3. El modelo responde con:
   - **Descripción técnica**: qué es el evento, nivel de riesgo, zonas posiblemente afectadas (2-3 oraciones)
   - **Resumen de medios**: qué están reportando los medios en 1 oración

### Configurar la clave de Groq
1. Crear cuenta en https://console.groq.com
2. Generar una API Key en el panel
3. Agregar la variable de entorno `GROQ_API_KEY=gsk_...` en Railway (o en `.env` local)

---

## Fuentes de datos

| Dato | Fuente | Endpoint |
|---|---|---|
| Sismos | USGS Earthquake Hazards Program | `earthquake.usgs.gov/fdsnws/event/1/query` |
| Ciclones activos | NHC — National Hurricane Center (NOAA) | `nhc.noaa.gov/CurrentStorms.json` |
| Trayectoria ciclones | NHC Advisory Text | `nhc.noaa.gov/...forecastAdvisory` |
| Radar meteorológico | SMN — Servicio Meteorológico Nacional | `smn.conagua.gob.mx` |
| Noticias de eventos | Google News RSS | `news.google.com/rss/search` |
| Posts de Protección Civil | Facebook (mbasic) + X/Twitter (Nitter) | Scraping |

---

## Scraping de redes sociales

### Facebook
Se usa `mbasic.facebook.com` (versión ligera de Facebook sin JavaScript), accesible sin login para páginas públicas. El sistema:
1. Obtiene cookies de sesión anónima visitando primero la página principal de mbasic
2. Accede a la página con 4 user-agents rotativos (Android, iPhone, Samsung, Redmi) para evitar bloqueos
3. Parsea los posts con Cheerio (HTML parser)

Cuando mbasic falla (login wall), cae a Puppeteer con Chromium como respaldo.

### X / Twitter
Se prueban instancias públicas de **Nitter** (frontend alternativo de Twitter sin API key) en orden hasta encontrar una que funcione. Si todas fallan, usa Puppeteer como respaldo.

---

## Tecnologías

| Componente | Tecnología |
|---|---|
| Backend | Node.js + Express |
| Scraping headless | Puppeteer Core + Chromium |
| HTML parsing | Cheerio |
| XML/RSS parsing | xml2js |
| HTTP requests | Axios |
| Mapa interactivo | Leaflet.js |
| IA | Groq API (`openai/gpt-oss-20b`) |
| Deploy | Railway (Docker) |
| Contenedor | Docker — imagen `node:18-slim` + Chromium |

---

## Estructura del proyecto

```
cadena/
├── server.js              # Backend principal (Express + scrapers + IA)
├── Dockerfile             # Imagen Docker para Railway
├── package.json
└── public/
    ├── index.html         # Página principal — reporte diario
    ├── mapa.html          # Página del mapa interactivo
    ├── mapa.js            # Lógica del mapa (Leaflet + IA popups)
    ├── styles.css         # Estilos globales
    └── Fundacion-CADENA-B.png  # Logo oficial CADENA
```

### Endpoints principales

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/scrape-todos` | SSE — scraping en tiempo real de todos los estados |
| GET | `/api/mapa-datos` | Sismos USGS + ciclones NHC para el mapa |
| GET | `/api/noticias-evento?q=` | Noticias de Google News por query |
| POST | `/api/analizar-evento` | Análisis IA de un evento del mapa |
| GET | `/api/sismos` | Sismos filtrados por México |
| GET | `/api/ciclones` | Perspectiva ciclónica NHC |
| GET | `/api/abortar` | Cancelar scraping en curso |

---

## Instalación local

```bash
# Clonar el repositorio
git clone https://github.com/diegovitela/cadena-monitoreo.git
cd cadena-monitoreo

# Instalar dependencias
npm install

# Configurar variables de entorno
# Crear archivo .env con:
# GROQ_API_KEY=gsk_tu_clave_aqui
# CHROME_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe

# Iniciar servidor
npm start
# → http://localhost:3000
```

---

## Deploy en Railway

El proyecto está configurado para Railway con Docker:

1. El `Dockerfile` instala Chromium (más ligero que Chrome completo)
2. Variable de entorno requerida en Railway: `GROQ_API_KEY`
3. Railway detecta el `Dockerfile` y hace el build automáticamente al hacer push a `main`

```
Variables de entorno en Railway:
  GROQ_API_KEY   = gsk_...   (obligatoria para funciones de IA)
  NODE_ENV       = production (automática)
  PORT           = 3000       (automática)
  CHROME_PATH    = /usr/bin/chromium (definida en Dockerfile)
```

---

## CADENA A.C.

**CADENA** (Cadena de Ayuda en Emergencias Nacionales) es una organización humanitaria judía mexicana que brinda ayuda en desastres naturales y emergencias a toda la población, sin distinción.

Sitio oficial: https://www.cadena.org.mx
