# Sancho

**Sancho** es un wrapper para [streamrip](https://github.com/nathom/streamrip) que permite **descargar y gestionar música para múltiples usuarios** desde una interfaz web moderna.  
Cada usuario tiene su propia carpeta con _symlinks_ hacia una carpeta global, evitando duplicados y optimizando el uso de espacio.

---

## ✨ Características

- 🎵 **Descarga de música** desde múltiples fuentes usando _streamrip_.
- 👥 **Soporte multiusuario** con carpetas personales y enlaces simbólicos a la biblioteca global.
- 📁 **Evita duplicados** mediante un sistema de enlaces simbólicos.
- 🌐 **Interfaz web SPA** construida con **Svelte + SvelteKit**.
- ⚡ **Backend en Go** usando **Gin**, **golang-migrate** y **sqlc**.
- 🗄️ **Base de datos SQLite** ligera y sin dependencias externas.
- 🐳 **Despliegue en Docker** con un solo contenedor.
- 🔒 Control de acceso por usuario.

---

## 📦 Requisitos

- [Docker](https://www.docker.com/)
- (Opcional para desarrollo) [Go](https://go.dev/) >= 1.22
- (Opcional para desarrollo) [Node.js](https://nodejs.org/) >= 20 y [pnpm](https://pnpm.io/)

---

## 🚀 Instalación

### Ejecutar Sancho con Docker

```bash
#!/bin/bash
docker run -d -p 5400:5400 \
  --name=sancho \
  --volume /folder/to/config:/data \
  --volume /folder/to/libraries:/sancho \
  --env QOBUZ_PASSWORD_OR_TOKEN="your_qobuz_token" \
  --env QOBUZ_USER_ID="qobuz_app_id" \
  --restart=unless-stopped \
  alebdc/sancho:latest
```

---

## API

| Route | What it does |
| --- | --- |
| `GET /api/search?q=&source=` | Search; `source` is `qobuz` or `deezer` (optional) |
| `POST /api/downloads` | Download a track; optional `source` field in the body |
| `GET /api/users/:username/tracks` | User tracks, with `quality` and `codec` |
| `GET /api/tracks?user=&artist=&album=&quality_below=` | Filter tracks (all optional) |
| `POST /api/library/check` | `{"user":"andres","isrcs":["..."]}`: `owned`, `in_library` or `missing` (max 500) |
| `GET /api/downloads?user=&status=&limit=` | Download history, newest first (limit 50, max 500) |
| `GET /api/source`, `PUT /api/source` | Read or change the default source: `{"source":"deezer"}` |
| `PUT /api/credentials` | `{"source":"qobuz","user_id":"..","token":".."}` or `{"source":"deezer","arl":".."}` |
| `POST /api/tracks/:id/upgrade` | `{"id":"<search id>","source":"qobuz"}`: replace the file if the quality is better |

Quality levels: 4 FLAC >96kHz, 3 FLAC >48kHz, 2 other FLAC, 1 lossy >=320kbps, 0 lower lossy.

Environment variables: `SANCHO_SOURCE` (`qobuz` by default, or `deezer`), `DEEZER_ARL`, `SANCHO_API_KEY`.

With `SANCHO_API_KEY` set, every `/api` route needs `X-API-Key: <key>` or `Authorization: Bearer <key>` (the web UI does not send it).

Changes made with `PUT /api/source` and `PUT /api/credentials` last until the container restarts.

Downloads run one at a time.
