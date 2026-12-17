# DASHBOARD ANY (anymoons)

Fanpage de Any: fandubs de YouTube, contenido clandestino, redes y widget de Discord. Frontend estático en Cloudflare Pages + API en Worker + D1. Sitio: https://anymoons.pages.dev

> Repo **público**. Es un regalo para Any: el contenido es personal, no reescribir textos sin pedirle a Kael.

## DEPLOY

- **Pages**: proyecto `anymoons`. Sin build, se sube el repo tal cual.
  `npx wrangler pages deploy . --project-name=anymoons`
- **Worker**: `api-anymoons.kael-iv22.workers.dev`. Config en `wrangler.toml` de la raíz (`main = worker/worker.js`).
  `npx wrangler deploy`
- **Secreto**: `ADMIN_PASSWORD` (`npx wrangler secret put ADMIN_PASSWORD`). Nunca en el repo.
- **D1**: `anymoons-db` (`ccbf7700-3508-465d-929a-4426cea132db`), binding `DB`.
- ⚠️ `js/config.js` tiene la URL del Worker hardcodeada: si cambia el Worker, se cambia ahí.

## ARQUITECTURA

- `index.html` portada · `video.html` reproductor de clandestinos · `admin.html` panel privado. Tailwind por CDN, sin bundler.
- JS: `config.js` (API_URL) → `public.js` (vistas públicas + widget Discord) / `admin.js` (CRUD) / `video.js`.
- `worker/worker.js` es la API entera: CORS manual (`Access-Control-Allow-Headers: Content-Type, X-Admin-Password`) y todas las rutas `/api/admin/*` validan el header `X-Admin-Password` contra `env.ADMIN_PASSWORD`. No hay sesiones ni cookies.
- Tablas D1: `fandubs` (en la API se llaman "games"), `links`, `clandestine`, `config` (avatar).
- **No hay migraciones ni SQL en el repo**: el esquema vive solo en D1. Si se recrea la base, sacarlo con `npx wrangler d1 export anymoons-db --remote --output=schema.sql`.
- Miniaturas de los fandubs en `assets/`, con el título del video como nombre de archivo (`.webp`/`.jpg`).

## ENDPOINTS

Públicos: `/api/games`, `/api/clandestine`, `/api/links`, `/api/avatar`.
Admin (`X-Admin-Password`): `/api/admin/games` (GET/POST), `/api/admin/games/order`, `/api/admin/links`, `/api/admin/clandestine`, `/api/admin/avatar` (GET/POST/DELETE), `/api/admin/import`.

## GOTCHAS

- CORS manual: cualquier header nuevo (auth, uploads) hay que agregarlo a `Access-Control-Allow-Headers` o el preflight del navegador lo bloquea.
- Proyecto dormido: si no se toca en meses, verificar que el Worker siga desplegado antes de asumir que la API está viva.
- El widget de Discord consulta el estado del servidor en vivo; si Discord cambia su endpoint, la portada pierde el widget pero el resto sigue funcionando.
