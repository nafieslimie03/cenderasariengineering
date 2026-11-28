# AGENTS.md

## Architecture
- Plain static site with no framework and no build step. Netlify publishes `public/` directly (see `netlify.toml`).
- `public/index.html` is the whole site: markup, inline `<script>` logic, and base64-embedded images (about 5 MB).
- Styling comes from the Tailwind CDN script (`cdn.tailwindcss.com`) with an inline `tailwind.config` for brand colours. Icons come from the Lucide UMD build on unpkg.

## Key behaviours
- The B2B inquiry form (`#b2b-inquiry-form`) does not post to a server. It builds a text brief and opens `wa.me` (WhatsApp) with it. Netlify Forms is not used.
- Services, team, certificates and FAQ content are defined as JS arrays inside the inline script and rendered on the client.

## Conventions / notes
- Edit `public/index.html` in place. If you add more pages, put them in `public/`.
- To make the page smaller later, you could pull the embedded base64 images out into `public/img/` and serve them through the Netlify Image CDN.
