# CADENA — Sistema de Monitoreo de Fenómenos Naturales

Sistema web de monitoreo en tiempo real de fenómenos naturales y emergencias para **CADENA A.C.** (Ayuda Humanitaria en Emergencias y Desastres Naturales). Replica el formato del reporte diario interno de CADENA, automatizando la recolección de datos desde fuentes oficiales y redes sociales de Protección Civil.

**URL en producción:** https://cadena-monitoreo-production.up.railway.app

---

## ¿Qué hace el sistema?

### Reporte diario automatizado
- Consulta las cuentas oficiales de **Protección Civil de los 32 estados** de México en Facebook y X (Twitter)
- Consulta cuentas de dependencias federales: CNPC, CONAGUA, CONAFOR, Servicio Sismológico Nacional
- Consulta medios de comunicación nacionales: Milenio, El Universal, Aristegui Noticias, Excélsior, Animal Político, Latinus
- Clasifica cada estado como: **Sin novedad / Estar en monitoreo / Intervención**
- Detecta el tipo de fenómeno: sismo, volcán, inundación, ciclón, incendio, frente frío, etc.
- Muestra el progreso en tiempo real mientras escanea (tecnología Server-Sent Events)

### Mapa interactivo
- Sismos en México de las últimas 48 horas (fuente: USGS, magnitud ≥ 2.5)
- Ciclones tropicales activos con trayectoria pronosticada (fuente: NHC — National Hurricane Center)
- Radar meteorológico nacional del SMN como capa opcional
- Panel lateral con lista de sismos y ciclones
- **Botón "🤖 Analizar con IA"** en cada evento del mapa

---

## Inteligencia Artificial

### Proveedor: Groq
El sistema utiliza la **API de Groq** (https://console.groq.com) con el modelo **`openai/gpt-oss-20b`**.

Groq es un servicio de inteligencia artificial en la nube que permite consultar modelos de lenguaje (como ChatGPT, pero con una API diferente). Se eligió Groq porque:
- **Es gratuito** en el plan Free — sin tarjeta de crédito para empezar
- **Es muy rápido** — usa hardware especializado llamado LPU que da respuestas casi instantáneas
- **Tiene buena capacidad** — el modelo analiza textos en español con precisión

### ¿Dónde se usa la IA en el sistema?

#### 1. Análisis de publicaciones de redes sociales
Cuando el sistema descarga las publicaciones de las páginas de Protección Civil, en lugar de solo buscar palabras como "sismo" o "inundación", manda todo el texto al modelo de IA para que decida:
- Si el post habla de un desastre, emergencia o aviso preventivo
- Qué tipo de fenómeno es (Geológico – Sismo, Hidrometeorológico – Lluvias, etc.)

Esto es más inteligente que las palabras clave porque entiende el contexto. Si la IA no está disponible, el sistema usa palabras clave como respaldo automáticamente.

#### 2. Análisis de eventos en el mapa
Al hacer click en **"🤖 Analizar con IA"** dentro del popup de un sismo o ciclón, el sistema:
1. Busca noticias relacionadas en Google News
2. Manda al modelo la información del evento (magnitud, lugar, profundidad) + los titulares encontrados
3. La IA responde con:
   - **Descripción técnica**: qué significa el evento, nivel de riesgo, zonas afectadas
   - **Resumen de medios**: qué están reportando los periódicos en una oración

### ¿Cómo obtener la clave de Groq? (GROQ_API_KEY)

1. Ve a **https://console.groq.com** y crea una cuenta gratuita
2. En el menú izquierdo click en **"API Keys"**
3. Click en **"Create API Key"**, dale un nombre (ej: `cadena`)
4. Copia la clave — empieza con `gsk_...`
5. Agrégala como variable de entorno `GROQ_API_KEY` (ver sección de Railway más abajo)

---

## Fuentes de datos

| Dato | Fuente | Dirección |
|---|---|---|
| Sismos | USGS Earthquake Hazards Program (EUA) | `earthquake.usgs.gov` |
| Ciclones activos | NHC — National Hurricane Center (NOAA) | `nhc.noaa.gov` |
| Radar meteorológico | SMN — Servicio Meteorológico Nacional | `smn.conagua.gob.mx` |
| Noticias de eventos | Google News RSS | `news.google.com/rss/search` |
| Posts de Protección Civil | Facebook (mbasic) + X/Twitter (Nitter) | Scraping automático |

---

## Tecnologías utilizadas

| Para qué | Qué se usa |
|---|---|
| Servidor web | Node.js + Express |
| Navegador automático (scraping) | Puppeteer Core + Chromium |
| Leer HTML de páginas | Cheerio |
| Leer archivos XML/RSS | xml2js |
| Hacer peticiones HTTP | Axios |
| Mapa interactivo | Leaflet.js |
| Inteligencia Artificial | Groq API — modelo `openai/gpt-oss-20b` |
| Servidor en la nube | Railway |
| Contenedor del servidor | Docker |

---

## Estructura de archivos

```
cadena/
├── server.js                   ← Servidor principal: rutas, scrapers e IA
├── Dockerfile                  ← Configuración para Railway/Docker
├── package.json                ← Lista de dependencias del proyecto
├── README.md                   ← Esta documentación
└── public/                     ← Archivos que ve el navegador
    ├── index.html              ← Página del reporte diario
    ├── mapa.html               ← Página del mapa interactivo
    ├── mapa.js                 ← Lógica del mapa (Leaflet + botón IA)
    ├── styles.css              ← Estilos visuales
    └── Fundacion-CADENA-B.png  ← Logo oficial de CADENA
```

---

## Guía de instalación desde cero (para principiantes)

Esta guía asume que nunca has programado. Sigue cada paso en orden.

---

### Paso 1 — Instalar Visual Studio Code

Visual Studio Code (VS Code) es el editor de código donde vas a ver y modificar los archivos del proyecto.

1. Ve a **https://code.visualstudio.com**
2. Click en el botón azul **"Download for Windows"**
3. Abre el archivo `.exe` descargado y sigue el instalador (Next → Next → Install)
4. Al terminar, abre VS Code desde el escritorio

---

### Paso 2 — Instalar Node.js

Node.js es el motor que ejecuta el servidor de este proyecto.

1. Ve a **https://nodejs.org**
2. Descarga la versión **LTS** (la que dice "Recommended For Most Users")
3. Abre el instalador y sigue los pasos (todo en Next → Install)
4. Para verificar que se instaló correctamente, abre VS Code, ve al menú **Terminal → New Terminal** y escribe:
   ```
   node --version
   ```
   Debe aparecer algo como `v18.20.0`

---

### Paso 3 — Instalar Git

Git es el sistema que permite guardar versiones del código y subirlo a GitHub.

1. Ve a **https://git-scm.com/download/win**
2. Descarga el instalador y ábrelo
3. En todas las pantallas deja las opciones por defecto y click en **Next**
4. Para verificar, en la terminal de VS Code escribe:
   ```
   git --version
   ```
   Debe aparecer algo como `git version 2.43.0`

---

### Paso 4 — Instalar GitHub CLI

GitHub CLI permite conectar tu computadora con GitHub desde la terminal.

1. Ve a **https://cli.github.com**
2. Click en **Download for Windows**
3. Instala con las opciones por defecto
4. En la terminal de VS Code escribe:
   ```
   gh --version
   ```
   Debe aparecer la versión instalada

---

### Paso 5 — Descargar el proyecto

En la terminal de VS Code escribe estos comandos uno por uno (presiona Enter después de cada uno):

```bash
git clone https://github.com/ohmexico-code/Cadena-Monitoreo.git
cd Cadena-Monitoreo
npm install
```

- `git clone` descarga el proyecto a tu computadora
- `cd Cadena-Monitoreo` entra a la carpeta del proyecto
- `npm install` descarga todas las librerías que el proyecto necesita

---

### Paso 6 — Configurar la clave de IA (Groq)

1. Crea tu clave gratuita en **https://console.groq.com** (ver sección anterior)
2. En VS Code, crea un archivo nuevo llamado `.env` en la raíz del proyecto
3. Escribe dentro:
   ```
   GROQ_API_KEY=gsk_tu_clave_aqui
   CHROME_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe
   ```
4. Guarda el archivo con **Ctrl + S**

> ⚠️ El archivo `.env` contiene claves privadas. **Nunca lo subas a GitHub.**

---

### Paso 7 — Iniciar el servidor

En la terminal escribe:
```bash
npm start
```

Debe aparecer:
```
✅  CADENA Monitoreo — http://localhost:3000
```

Abre tu navegador y ve a **http://localhost:3000** — verás la aplicación funcionando.

Para detener el servidor presiona **Ctrl + C** en la terminal.

---

## Subir cambios a GitHub

Cada vez que modifiques archivos y quieras guardarlos en GitHub:

```bash
git add .
git commit -m "Descripción de lo que cambiaste"
git push origin main
```

- `git add .` marca todos los archivos modificados
- `git commit -m "..."` guarda una versión con un mensaje descriptivo
- `git push` sube los cambios a GitHub

---

## Deploy en Railway (publicar en internet)

Railway es el servicio en la nube donde está publicada la aplicación. Cuando haces push a GitHub, Railway actualiza la app automáticamente.

### Configurar por primera vez

1. Ve a **https://railway.app** y crea una cuenta (puedes usar GitHub)
2. Click en **"New Project" → "Deploy from GitHub repo"**
3. Selecciona el repositorio `Cadena-Monitoreo`
4. Railway detecta el `Dockerfile` y hace el build solo

### Agregar la clave de Groq en Railway

1. En tu proyecto de Railway, click en el servicio
2. Tab **"Variables"**
3. Click en **"New Variable"**
4. Nombre: `GROQ_API_KEY` — Valor: tu clave `gsk_...`
5. Click en **"Add"** — Railway redespliega automáticamente

### Variables de entorno en Railway

```
GROQ_API_KEY   = gsk_...          (obligatoria para las funciones de IA)
NODE_ENV       = production        (Railway la pone automáticamente)
PORT           = 3000              (Railway la pone automáticamente)
CHROME_PATH    = /usr/bin/chromium (definida en el Dockerfile)
```

---

## Endpoints de la API

Estas son las rutas del servidor que se pueden consultar:

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/scrape-todos` | Inicia el scraping de todos los estados en tiempo real |
| GET | `/api/mapa-datos` | Devuelve sismos (USGS) y ciclones (NHC) para el mapa |
| GET | `/api/noticias-evento?q=texto` | Busca noticias en Google News |
| POST | `/api/analizar-evento` | Análisis IA de un sismo o ciclón |
| GET | `/api/sismos` | Lista de sismos recientes en México |
| GET | `/api/ciclones` | Perspectiva ciclónica NHC |
| GET | `/api/abortar` | Cancela el scraping en curso |

---

## Sobre CADENA A.C.

**CADENA** (Cadena de Ayuda en Emergencias Nacionales) es una organización humanitaria judía mexicana fundada para brindar ayuda en desastres naturales y emergencias a toda la población mexicana, sin distinción de religión, origen o condición.

Sitio oficial: **https://www.cadena.org.mx**
