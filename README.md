# Ser en Expansión — Agente de IA

Agente de contenido y diseño de programas para el blog Ser en Expansión.

---

## Cómo usarlo

### Opción 1 — Render.com (gratis, online, recomendado)

1. Creá una cuenta gratis en https://render.com
2. Subí los archivos a GitHub (gratis en https://github.com)
3. En Render: "New Web Service" → conectá tu repo
4. En "Environment Variables" agregá: `ANTHROPIC_API_KEY` = tu clave
5. Deploy automático. Render te da una URL pública.

### Opción 2 — Correrlo en tu computadora

Requisitos: tener Node.js instalado (https://nodejs.org)

```bash
# 1. Descomprimí la carpeta y entrá en ella
cd ser-en-expansion-app

# 2. Instalá las dependencias
npm install

# 3. Configurá tu API key de Anthropic
# En Mac/Linux:
export ANTHROPIC_API_KEY=sk-ant-...
# En Windows:
set ANTHROPIC_API_KEY=sk-ant-...

# 4. Arrancá el servidor
npm start

# 5. Abrí en el browser: http://localhost:3000
```

---

## Cómo obtener tu API Key de Anthropic

1. Entrá a https://console.anthropic.com
2. Registrate o iniciá sesión
3. Menú izquierdo → "API Keys" → "Create Key"
4. Copiá la clave (empieza con `sk-ant-`)

---

## Archivos del proyecto

- `server.js` — Servidor Node.js (proxy seguro para la API)
- `index.html` — La aplicación completa
- `package.json` — Dependencias

---

## Funcionalidades

- **Vista previa** — Landing page de Ser en Expansión
- **Contenido** — Genera artículos, newsletters y posts con la voz del Mentor Práctico
- **Explorar ideas** — El agente piensa y propone 6 posibilidades relacionadas con tu tema
- **Programas** — Diseña cursos cortos, talleres intensivos y maestrías completas
- **Panel** — Estado del equipo y hoja de ruta del proyecto
