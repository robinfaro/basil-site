# basil-site

Launch page for **Basil 1B**, served at <https://basil.rhinelab.ai>.

Static site: everything lives in `public/index.html` (inline CSS/JS, Google Fonts only). No build step.

## Local preview

```bash
python3 -m http.server -d public 8000
```

## Deploy (Vercel)

1. Vercel dashboard → **Add New → Project** → import `robinfaro/basil-site`
   (grant the Vercel GitHub app access to this private repo if asked).
2. Leave Root Directory as `./`. Framework, build command and output directory (`public`) come from `vercel.json`.
3. Deploy. Every push to `main` redeploys; PRs get preview URLs.

## Domain (GoDaddy DNS)

1. Vercel project → **Settings → Domains** → add `basil.rhinelab.ai`.
2. GoDaddy → `rhinelab.ai` → **DNS** → add record:

   | Type  | Name  | Value                  | TTL    |
   |-------|-------|------------------------|--------|
   | CNAME | basil | `cname.vercel-dns.com` | 1 hour |

   (Use the exact target Vercel shows on the Domains page if it differs.)
3. Wait for Vercel to show the domain as *Valid*; HTTPS is issued automatically.

## Visitor analytics (Cloudflare Web Analytics)

DNS stays on GoDaddy, so the JS beacon is used (no Cloudflare proxy needed).

1. Cloudflare dashboard → **Analytics & Logs → Web Analytics → Add a site** → hostname `basil.rhinelab.ai`.
2. Choose the **JS snippet** option and copy the `token` value.
3. In `public/index.html`, the token is set at the bottom of the file (replace it there if the site is ever re-created).
4. Visits appear in Cloudflare → Web Analytics within a few minutes. Privacy-friendly: no cookies, no consent banner needed.

## Open placeholders in the page

Search `public/index.html` for `[LINK]`, `[Authors]`, `[email]`, `[phone]`, `[confirm]`,
the Uno-0.9B GSM8K note and "Report coming soon!" before launch.
