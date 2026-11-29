# Ochieng & Co Ltd website

Plain static website for **Ochieng & Co Ltd**, a UK holding company. Built for Cloudflare Pages (free plan): HTML, CSS, and a few small SVG assets. No framework, no build step, no JavaScript trackers, no external fonts.

## Local preview

Serve the repository root (the output directory) with any static file server:

```bash
# Python
python3 -m http.server 8080

# Node (if preferred)
npx --yes serve -l 8080 .
```

Open [http://localhost:8080](http://localhost:8080).

## Cloudflare Pages deploy

| Setting | Value |
| --- | --- |
| Framework preset | None |
| Build command | *(leave empty / none)* |
| Build output directory | `/` (repository root) |
| Root directory | `/` (default) |

### Via Cloudflare dashboard

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → connect this GitHub repository.
2. Set **Build command** to empty (no build).
3. Set **Build output directory** to `/` (or `.` / leave as the project root, depending on the UI).
4. Deploy. Cloudflare will publish the static files as-is and honour `_headers`.

### Via Wrangler (optional)

```bash
npx wrangler pages deploy . --project-name=ochieng-and-co
```

No build command is required. Upload the repository root.

## Site contents

- `index.html` — home page
- `404.html` — custom not-found page
- `styles.css` — styles
- `favicon.svg` / `og.svg` — wordmark favicon and Open Graph image
- `robots.txt`, `sitemap.xml` — crawl hints
- `_headers` — security headers for Cloudflare Pages (HSTS, CSP, Referrer-Policy, X-Content-Type-Options, and related)

## Licence

MIT — see [LICENSE](LICENSE).
