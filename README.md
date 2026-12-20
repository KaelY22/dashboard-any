# Dashboard Any Moon's 🌙

Fanpage for the creator **Any Moon's** — fandubs, covers and her community, all in one place.

Official content dashboard: shows YouTube fandubs, "clandestine" content that can't be on the platform, social media links and the Discord server status. All content is managed from a **private panel** and served by an API built with Cloudflare Workers + D1.

- **Production**: https://anymoons.pages.dev
- **API**: `api-anymoons.kael-iv22.workers.dev`
- **DB**: Cloudflare D1 (`anymoons-db`)
- **Platform**: Cloudflare Pages + Worker + D1

---

## Features

- **Fandubs**: catalog of fan-dubs of YouTube videos with filters by tag.
- **Clandestine fandubs**: community-exclusive content (not platform-safe) with its own player.
- **Social media**: links to the creator's socials with recognizable icons.
- **Discord widget**: live server status (online members, invite and avatars).
- **Global avatar**: the creator's logo/profile, configurable from the panel.
- **Private admin panel**: full CRUD for fandubs, links, clandestine content and avatar.

---

## Stack

| Tool | Purpose |
|---|---|
| HTML + Tailwind CSS + vanilla JS | Frontend (Tailwind CDN, no build) |
| Cloudflare Pages | Frontend deploy |
| Cloudflare Workers | API (`api-anymoons`) |
| Cloudflare D1 | Fandubs, links, clandestine and config |

## Getting started

Frontend with no build: serve it statically or open `index.html`.

API:

```bash
# Configure secrets (once)
wrangler secret put ADMIN_PASSWORD

# Deploy the Worker (with its D1)
wrangler deploy

# Deploy the frontend to Pages
wrangler pages deploy . --project-name=anymoons
```

The worker config (D1 binding, routes) lives in `wrangler.toml`.

---

## Structure

```
├── index.html           Home: fandubs, clandestine, socials and Discord
├── video.html           Clandestine content player
├── admin.html           Private admin panel
├── css/style.css        Styles (dark with glass on the functional layer)
├── js/
│   ├── config.js        API URL
│   ├── public.js        Public views + widgets
│   ├── admin.js         Panel CRUD
│   └── video.js         Player
└── worker/
    ├── worker.js        Full API (public + admin)
    └── wrangler.toml    Deploy config
```

## Worker API

| Endpoint | What it does |
|---|---|
| `/api/games` | Public list of fandubs |
| `/api/clandestine` | Clandestine content |
| `/api/links` | Social media |
| `/api/avatar` | Global avatar |
| `/api/admin/*` | Private CRUD protected with `X-Admin-Password` |

---

## License

MIT — see [LICENSE](LICENSE).

> Made with the help of an AI coding buddy. ✨
