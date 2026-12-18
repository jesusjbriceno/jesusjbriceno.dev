# jesusjbriceno.dev

Personal landing page for https://jesusjbriceno.dev — "Oscuro técnico": a readable dark technical one-pager with projects, about and contact, and retro/pixel art kept as an accent (pixel display face, amber caret, pixel avatar frame).

- Static HTML/CSS + minimal JS, no build step, no framework, no trackers.
- Multilingual ES/EN (switch persisted locally in `localStorage`).
- Served by nginx:1.27-alpine; deployed via Coolify on the family Hostinger VPS.

## Local preview

```bash
docker compose up -d   # serves on :8090
```

Or serve the static files directly:

```bash
python3 -m http.server 8766 --bind 127.0.0.1 --directory static
```

## Stack

- HTML/CSS/JS: `static/` (one page, one stylesheet in `static/css/site.css`, two scripts in `static/js/`).
- Font: Silkscreen (self-hosted, OFL) as pixel accent; system sans/mono for reading text.
- Contact form: posts to the n8n webhook (`static/js/contact.js`).
