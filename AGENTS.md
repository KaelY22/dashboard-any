> **Archived** — finished, no more changes (12-25).

# DASHBOARD ANY (anymoons)

Any's fanpage: YouTube fandubs, clandestine content, socials and Discord widget. Static frontend on Cloudflare Pages + API in a Worker + D1. Site: https://anymoons.pages.dev

> **Public** repo. It's a gift for Any: the content is personal, don't rewrite texts without asking Kael.

## DEPLOY

- **Pages**: project `anymoons`. No build, the repo is uploaded as-is.
  `npx wrangler pages deploy . --project-name=anymoons`
- **Worker**: `api-anymoons.kael-iv22.workers.dev`. Config in the root `wrangler.toml` (`main = worker/worker.js`).
  `npx wrangler deploy`
- **Secret**: `ADMIN_PASSWORD` (`npx wrangler secret put ADMIN_PASSWORD`). Never in the repo.
- **D1**: `anymoons-db` (`ccbf7700-3508-465d-929a-4426cea132db`), binding `DB`.
- ⚠️ `js/config.js` has the Worker URL hardcoded: if the Worker changes, change it there.

## ARCHITECTURE

- `index.html` home · `video.html` clandestine player · `admin.html` private panel. Tailwind via CDN, no bundler.
- JS: `config.js` (API_URL) → `public.js` (public views + Discord widget) / `admin.js` (CRUD) / `video.js`.
- `worker/worker.js` is the entire API: manual CORS (`Access-Control-Allow-Headers: Content-Type, X-Admin-Password`) and all `/api/admin/*` routes validate the `X-Admin-Password` header against `env.ADMIN_PASSWORD`. No sessions or cookies.
- D1 tables: `fandubs` (called "games" in the API), `links`, `clandestine`, `config` (avatar).
- **No migrations or SQL in the repo**: the schema lives only in D1. If the database is recreated, export it with `npx wrangler d1 export anymoons-db --remote --output=schema.sql`.
- Fandub thumbnails in `assets/`, named after the video title (`.webp`/`.jpg`).

## ENDPOINTS

Public: `/api/games`, `/api/clandestine`, `/api/links`, `/api/avatar`.
Admin (`X-Admin-Password`): `/api/admin/games` (GET/POST), `/api/admin/games/order`, `/api/admin/links`, `/api/admin/clandestine`, `/api/admin/avatar` (GET/POST/DELETE), `/api/admin/import`.

## GOTCHAS

- Manual CORS: any new header (auth, uploads) must be added to `Access-Control-Allow-Headers` or the browser preflight blocks it.
- Dormant project: if untouched for months, verify the Worker is still deployed before assuming the API is alive.
- The Discord widget queries live server status; if Discord changes its endpoint, the home page loses the widget but everything else keeps working.
