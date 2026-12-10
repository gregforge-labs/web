# AstroDyuti website

The public marketing, help and policy site for the AstroDyuti app, by Gregforge Labs LLC. Astro + TypeScript, built to static HTML and served by GitHub Pages at **https://astrodyuti.com**. No secrets or environment variables are needed.

## Setup

Node 24 (`.node-version`; `package.json` requires >=22.23.4) and npm.

```sh
npm ci
npm run dev        # http://127.0.0.1:4321
```

If the system Node is older, run any command through an isolated Node 24 without changing the system install:

```sh
npm exec --yes --package=node@24 -- npm run build
```

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server on port 4321 |
| `npm run check` | `astro check` (types and templates) |
| `npm run build` | Builds the site into `dist/` |
| `npm run preview` | Serves `dist/` as it will be published (`npm run preview -- stop` stops a backgrounded preview) |
| `npm run test:site` | `scripts/check-site.mjs`: pages, local links, anchors, metadata, sitemap, CNAME, `.nojekyll`, `app-ads.txt` in `dist/` |
| `npm run verify` | `check` + `build` + `test:site` (what CI runs first) |
| `npm run test:browser` | Playwright: interactions, layout, store redirects, axe accessibility. Serves `dist/` on port 4322, so build first. Uses local Google Chrome; elsewhere run `npx playwright install --with-deps chromium` and `CI=1 npm run test:browser` |
| `node scripts/prepare-assets.mjs` | Regenerates `brand-icon.webp` and `touch-icon.png` from `public/assets/app-icon.png` and copies the font licences. Outputs are tracked; normal builds do not need it |

## Layout

| Path | Purpose |
| --- | --- |
| `src/pages/` | Routes: home, FAQ, support, delete-account, `get` (store handoff), 404, `sitemap.xml`, and `[document].astro` for the policy pages |
| `src/layouts/` | `SiteLayout` (head, header, footer, structured data) and `DocumentLayout` (policy pages, table of contents from headings) |
| `src/components/`, `src/components/home/` | Shared pieces (header, footer, store links, icons, FAQ) and homepage sections |
| `src/content/documents/` | Policies and notices in Markdown with `title`, `description`, `updated`. Section IDs are kept in the Markdown so legal anchors stay stable |
| `src/data/site.ts` | Shared facts: plan allowances, languages, store links (App Store `6772030551`, Play `com.jyotishvani.app`), footer navigation |
| `src/data/faq.ts` | FAQ answers shared by the homepage and the FAQ page |
| `src/styles/` | Tokens, self-hosted fonts (Inter, Newsreader), global styles |
| `public/` | Copied unchanged to the site root (`CNAME`, `.nojekyll`, `app-ads.txt`, `robots.txt`, `assets/`) |
| `tests/`, `scripts/check-site.mjs` | Browser tests and the static output check |
| `docs/CONTENT-NOTES.md` | Where product facts come from, open content items, fact checks |

`build.format: 'file'` keeps the public `.html` URLs. `dist/` is generated and ignored; edit the source.

## Deploying

`.github/workflows/deploy.yml` runs on pull requests to `main`, pushes to `main` and manual dispatch: `npm ci`, `npm run verify`, the browser tests, then uploads `dist/` as the Pages artifact. Only pushes to `main` (and manual runs on `main`) deploy. Pages is set to **Source: GitHub Actions**: it publishes the workflow artifact, not the branch, so keep that setting.

Before pushing: `npm run verify` (and `npm run test:browser` when layout or scripts change). After pushing: confirm the run is green (`gh run list -R gregforge-labs/web --limit 3`) and spot-check the changed page on https://astrodyuti.com. To roll back, revert the commit and push, or re-run an earlier successful deploy run.

When a page's substance changes, update its `updated` date (policy Markdown) or its date in `src/pages/sitemap.xml.ts` (home, FAQ, support, delete-account). `get.html` and `404.html` are `noindex` and not in the sitemap.

### Public paths to keep

The app, the stores and AdMob may link to these:

- `/`, `/get.html` (target of the QR code; `?choose=1` shows both stores), `/faq.html`, `/support.html`, `/delete-account.html`
- `/privacy.html`, `/terms.html`, `/refund.html`, `/disclaimer.html`, `/eula.html`, `/licenses.html`, `/accessibility.html`, `/cookies.html`
- `/app-ads.txt`, `/robots.txt`, `/sitemap.xml`, `/CNAME`, `/.nojekyll`, and existing `/assets/` paths

## Domain and DNS

- `public/CNAME` pins `astrodyuti.com`; HTTPS is enforced in the Pages settings.
- Apex A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
- `www` is a CNAME to `gregforge-labs.github.io` and redirects to the apex. Keep the organisation's domain-verification TXT record.
- Legacy domains, including `gregforgelabs.com`, redirect permanently (path-preserving) to `https://astrodyuti.com`.

## Content rules

- Keep product facts in line with the app and backend; see `docs/CONTENT-NOTES.md` for sources.
- No hardcoded prices or country counts (the stores show them). Ratings, testimonials and numbers only with a verifiable source.
- The site has no analytics, ad scripts, tracking cookies or font CDN. Anything that adds tracking must also update the cookie and privacy policies.
