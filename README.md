# Ribhli demo pages (public)

Static, zero-build demo of the Ribhli marketplace web surfaces, hosted on
GitHub Pages. The full source, database schema, tests and docs live in the
private repo `stev199/ribhli` — this repo only publishes the two public pages.

| Page | URL | What it is |
|---|---|---|
| Buyer | https://stev199.github.io/ribhli-web/buyer.html | COD order + tracking page (mock data, RTL Arabic) |
| Admin | https://stev199.github.io/ribhli-web/admin.html | Operations console (demo mode; connect to a Supabase project via the ⚙ button) |

Both pages are self-contained single HTML files (inline CSS/JS, no build step,
no backend calls unless a Supabase project is configured in the admin console).

## Android APK

Built on GitHub Actions from the private source repo, published here for a
no-login download: https://github.com/stev199/ribhli-web/releases/tag/build-latest
(app login: any Algerian phone 05/06/07 + 8 digits, OTP code `123456` —
demo/mock mode).
