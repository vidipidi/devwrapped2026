# DevWrapped 2026 — Developer Wrapped

Turn your GitHub, GitLab or LeetCode year into a shareable Wrapped story, poster and Developer ID card.

**Live site:** https://vidipidi.github.io/devwrapped2026/

## What it does

- Type a public username — no login, no password
- Fetches real public profile data from GitHub, GitLab and LeetCode APIs
- Generates a Wrapped story flow, downloadable posters (1080×1350, 3 styles), a 1080×1920 story card and a flippable Developer ID card
- Copy-ready LinkedIn share post generated from your real stats
- Deep links: `?platform=github&user=USERNAME` (also `gitlab`, `leetcode`)

## How it works

- Single static page (`index.html`) — vanilla HTML, CSS and JavaScript, no build step
- Data comes only from public APIs; nothing is stored on a server
- If a platform API is unreachable or a profile is private, the page shows an honest error — it never invents numbers

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Hosted on GitHub Pages from the `main` branch (root folder). Push to `main` to update the live site.

## SEO

- Semantic HTML with a single clear heading hierarchy
- Meta description, canonical URL, Open Graph and Twitter cards
- JSON-LD structured data (WebApplication + FAQ)
- `robots.txt` and `sitemap.xml` at the site root
- PWA manifest for installability

## Privacy

Public profiles only. No accounts, no tracking cookies, no data leaves your browser except the API calls needed to fetch the username you entered.

## License

MIT — see `LICENSE`.
