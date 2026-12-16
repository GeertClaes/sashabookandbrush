# sashabookandbrush

Personal site for [@sashabookandbrush](https://instagram.com/sashabookandbrush), live at [sashabookandbrush.com](https://sashabookandbrush.com): books, art, affiliate links, and a work-with-me page that points to Instagram.

**Goodreads is the diary; this site is the shop window.** She rates and logs progress on Goodreads. The site does not write back. The full TBR stays off the public Books page.

See [Plan.md](Plan.md) for remaining go-live and account work, and [WebsiteBuildPlan.md](WebsiteBuildPlan.md) for what is already in the repo.

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

```bash
npm run build
npm run preview
```

## Environment configuration

Secrets never go in git. There are three places to set them.

| Where | What it is for |
| --- | --- |
| `.env` in this repo (copy from `.env.example`) | Local `npm run dev` / `npm run admin` only |
| **Workers & Pages → sashabookandbrush → Settings → Variables and secrets → Production** | Live site, `/admin` API, Overview rebuild status |
| **Cron Worker** (this repo: `workers/rebuild-pages/`; live name `pages-cron-deploy`) | The daily rebuild trigger only |

After you change Pages variables, trigger a **new production deploy**. Functions and the build only see new values on the next build.

Cloudflare also injects `CF_PAGES` and `CF_PAGES_BRANCH` during Pages builds. Do not set those yourself.

### Local `.env`

```bash
cp .env.example .env
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `ADMIN_PASSWORD` | No | Password for local `/admin`. If empty, the local API is open on this machine only |
| `PUBLIC_ADMIN_URL` | No | Local editor API. Default `http://127.0.0.1:8787` |
| `ADMIN_PORT` | No | Port for `npm run admin`. Default `8787` |
| `PUBLIC_FORMSPREE_ID` | No | Shop waitlist form id (the part after `/f/` on Formspree). Without it, Shop links to Instagram |

Do not put GitHub or Cloudflare tokens in `.env` unless you are debugging Pages Functions locally.

### Cloudflare Pages (production)

**Workers & Pages** → click **sashabookandbrush** (the GitHub-connected Pages project, not the account list) → **Settings** → **Variables and secrets** → **Production**.

Mark tokens as **Secret**.

#### GitHub (admin saves)

1. On GitHub, open **Settings → Developer settings → Personal access tokens → Fine-grained tokens** (your user settings, not the repo).
2. Resource owner: the user who owns `GeertClaes/sashabookandbrush`. Repository access: **Only select repositories** → this repo.
3. Permissions: **Contents → Read and write**. Optional: **Actions → Read and write**, so Overview → **Sync now** can start the workflow directly. Without that, Sync now commits a small request file and the workflow starts from that push.
4. Also in the repo: **Settings → Actions → General → Workflow permissions → Read and write** (CSV import Action commits back).

| Variable | Example | Purpose |
| --- | --- | --- |
| `ADMIN_GITHUB_TOKEN` | `github_pat_…` | Admin saves and cover uploads |
| `GITHUB_REPO` | `GeertClaes/sashabookandbrush` | Repo the admin API commits to |
| `GITHUB_BRANCH` | `main` | Branch to commit to |

The Goodreads shelf is pulled by the **Sync Goodreads** GitHub Action (23:15 UTC). That commits `src/data/goodreads-live.json` only when the shelf changes. The Pages build does not call Goodreads: Cloudflare's build network is rejected with HTTP 403. The 00:00 UTC cron Worker then rebuilds `main` and publishes the committed file.

The profile page is behind an AWS WAF JS challenge, so `scripts/sync-goodreads.mjs` drives headless Chromium (`playwright-core`) to fetch it instead of plain `curl`. The workflow installs that browser itself (`npx playwright install --with-deps chromium`). To run `npm run sync:goodreads` or the local admin's **Sync now** on your own machine, install it once with `npx playwright install chromium`.

#### Cloudflare Access (lock `/admin` to Google)

1. [Zero Trust](https://one.dash.cloudflare.com) → **Access** → **Applications** → **Add an application** → **Self-hosted**.
2. Domain `sashabookandbrush.com`, path `/admin*`. Repeat for `*.pages.dev`, or turn off preview deployments so `/admin` is not public there.
3. Identity: **Google**. Policy: allow Sasha’s Gmail and yours.
4. Copy the application **AUD** and team domain (`something.cloudflareaccess.com`).

| Variable | Example | Purpose |
| --- | --- | --- |
| `CF_ACCESS_TEAM_DOMAIN` | `your-team.cloudflareaccess.com` | Validates the Access JWT |
| `CF_ACCESS_AUD` | the AUD tag from the Access app | Same |
| `ADMIN_EMAILS` | `sasha@gmail.com,you@gmail.com` | Extra allow-list after Google sign-in |

#### Overview rebuild status (optional)

Needed only if `/admin` → **Overview** should show “Site is live” / “Rebuild in progress”. Saves and Goodreads sync work without these.

**Account ID:** [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages**. Copy **Account ID** from the right sidebar.

**API token:**

1. **Manage account → Account API tokens** → **Create Token**.
2. **Start from scratch** (this UI’s name for a custom token).
3. Scope the policy to the **KWOKAH account**, not only the `sashabookandbrush.com` domain. Pages APIs are account-level.
4. **Developer Platform** (or search `Pages`) → **Cloudflare Pages → Read**.
5. **Review token** → create → copy the secret once.

| Variable | Example | Purpose |
| --- | --- | --- |
| `CF_ACCOUNT_ID` | `a8451fd1…` | Account that owns the Pages project |
| `CF_API_TOKEN` | the token you just created | Lists recent Pages deployments |
| `CF_PAGES_PROJECT` | `sashabookandbrush` | Only set this if the Pages project name is different |

#### Shop waitlist (optional)

| Variable | Purpose |
| --- | --- |
| `PUBLIC_FORMSPREE_ID` | Same as local. Set on Pages if you want the live Shop form |

`PUBLIC_` variables are baked into the static HTML at **build** time.

### Cron Worker (Goodreads rebuild)

This is a **separate** Worker from the Pages project. It only needs one secret.

1. Pages project → **Settings → Builds → Deploy hooks** → hook for `main`. Copy the URL. Do not put it in the repo.
2. Deploy the Worker from this repo (once):

```bash
npx wrangler deploy --config workers/rebuild-pages/wrangler.toml
npx wrangler secret put CLOUDFLARE_PAGES_DEPLOY_HOOK --config workers/rebuild-pages/wrangler.toml
```

| Variable | Where | Purpose |
| --- | --- | --- |
| `CLOUDFLARE_PAGES_DEPLOY_HOOK` | Worker secret (`wrangler secret put`) | POSTed daily so Pages rebuilds `main` |

Do not add the deploy-hook URL to the Pages env vars list.

### Quick check

| You want | Must be set |
| --- | --- |
| Local site | none |
| Local `/admin` | `npm run admin`; optional `ADMIN_PASSWORD` |
| Live `/admin` saves | Access app + `ADMIN_GITHUB_TOKEN`, `GITHUB_REPO`, `CF_ACCESS_TEAM_DOMAIN`, `CF_ACCESS_AUD` |
| Goodreads log on Overview | The Sync Goodreads Action commits it. Optional GitHub secret `CLOUDFLARE_PAGES_DEPLOY_HOOK` (the same deploy-hook URL) publishes that commit immediately |
| Live rebuild spinner on Overview | `CF_ACCOUNT_ID` + `CF_API_TOKEN` |
| Nightly currently-reading publish | Worker secret `CLOUDFLARE_PAGES_DEPLOY_HOOK`, and the Sync Goodreads Action on `main` |
| Shop email waitlist | `PUBLIC_FORMSPREE_ID` on Pages (and locally if you test it) |

## How to update content

You do not need to touch the page templates for ordinary updates.

### Add or edit a book

1. Create or edit a file in `src/content/books/` (one markdown file per book).
2. Fill in the frontmatter:

```yaml
---
title: "Fourth Wing"
author: "Rebecca Yarros"
cover: "fourth-wing.jpg"
note: "A short personal note — a couple of sentences is enough."
rating: 5
genre: "Romantasy"
status: "read"
featured: true
order: 1
isbn: "9781649374042"
dateRead: "2024-06-12"
---
```

Leave `bookshop` / `amazon` out unless you need a special-edition URL. Buy buttons are built from ISBN plus the IDs in `src/data/site.json`.

3. Put the cover image in `src/assets/covers/` and set `cover` to the filename. Astro will optimize it.
4. Set `featured: true` to show it on the home page (aim for 4–9).
5. `status` is `read` or `currently-reading`. Use `order` only as a fallback; the Books page sorts by date, rating, title, and so on.
6. Rebuild or refresh the dev server.

Each book also gets a page at `/books/<filename>` (for example `/books/fourth-wing`) with the note, rating, publisher/year, added and read dates, a page-length phrase, rereads, ISBN, and buy buttons. Cards on Home and Books link there.

The Books page (`/recommendations`) has three views: a five-star wall, the full library (shelf, rating, genre, year, search), and series stacks. Genres are generated from these files. On small screens the view tabs are icon-only.

### Import from Goodreads

Copy-paste will not work for hundreds of books. Goodreads has an official CSV export (desktop browser only):

1. Log in at [goodreads.com](https://www.goodreads.com) on a computer.
2. Go to **My Books** → **Import and export** (under Tools in the left sidebar). Direct: [goodreads.com/review/import](https://www.goodreads.com/review/import).
3. Click **Export Library** and wait for the download link (a large shelf can take a few minutes).
4. Save the file as `data/export.csv` (or `data/goodreads_library_export.csv`) in this repo.
5. Run:

```bash
npm run import:goodreads
```

That imports **read books with a rating of 1–5** plus anything on the **currently-reading** shelf (Goodreads allows more than one). TBR/`to-read` rows stay off the site. Existing files are **merged**, not rewritten: notes, covers, `featured`, custom affiliate URLs, and curated slugs are kept. ISBN, dates, rating, and shelf status update from Goodreads.

On Windows, extra flags after `npm run` can get eaten by npm. Prefer:

```bash
npm run import:goodreads
node scripts/import-goodreads.mjs --check
node scripts/import-goodreads.mjs --skip-covers
node scripts/import-goodreads.mjs --missing-covers
node scripts/import-goodreads.mjs --min-rating=4
node scripts/import-goodreads.mjs "C:\path\to\export.csv"
npm run sync:goodreads
```

`npm run sync:goodreads` reads the public Goodreads profile (currently reading and progress) and the public to-read widget (a short TBR) into `src/data/goodreads-live.json` without a CSV. Production runs that script from GitHub Actions, not from the Cloudflare build. Shelf RSS feeds now return HTTP 404.

Then refresh the Books page. Shelf, rating, genre, year read, and sort are independent. Covers are downloaded into `src/assets/covers/` so Astro can optimize them. Review HTML such as `<br/>` is turned into real line breaks.

### Library editor (`/admin`)

Rate books on Goodreads. The studio editor at `/admin` is for a public note, a featured home card, a cover, a painting, a recommended tool, the About portrait, a CSV drop, or a CSV download of the books on the site. Tabs are **Overview**, **Books**, **Art**, **Tools**, and **Pages**. You can delete a painting or a tool (with a confirm). Books stay until a CSV import removes them. The page is not in the public nav — bookmark [sashabookandbrush.com/admin](https://sashabookandbrush.com/admin).

On the live site, Cloudflare Access asks for **Google sign-in** before `/admin` opens. Saves commit to GitHub; Pages rebuilds (usually about a minute). A CSV upload writes `data/export.csv`, then [`.github/workflows/import-csv.yml`](.github/workflows/import-csv.yml) runs `import-goodreads.mjs --skip-covers` and commits library files.

Set Access, GitHub, and optional rebuild-status variables as described in [Environment configuration](#environment-configuration). API writes fail closed until Access and the GitHub token are set.

**Overview** is a status line (live site and the last Goodreads sync), a short to-do list, and the last few saves. **Sync now** fetches the shelf: on this computer it runs immediately; on the live site it starts the Sync Goodreads Action. Shelf titles and the full log sit behind Details and Show all. CSV import and a Download CSV of the site library are at the bottom of Books. The download uses the same columns as a Goodreads export, including My Rating. Saves hit GitHub immediately; the public site updates when Pages finishes rebuilding (usually about a minute).

Locally:

```bash
npm run dev
npm run admin
```

Open **http://127.0.0.1:4321/admin** (the site). `npm run admin` is only the save API on port 8787 — opening that URL in a browser now redirects to the studio. Optional `ADMIN_PASSWORD` in `.env`.

### Add or edit art

1. Create a file in `src/content/art/` (one markdown file per piece).
2. Fill in the frontmatter:

```yaml
---
title: "Mountain study"
medium: "Acrylic"
image: "mountain-study.jpg"
note: "A short note about the piece."
featured: true
order: 1
---
```

3. Put the photo in `src/assets/art/` and point `image` at that filename. Leave `image` out until you have one — the card uses a branded placeholder until the photo is up.
4. Set `featured: true` to show it on the home page.

### Add or edit art supplies

The usual way is **Studio editor → Tools** at `/admin` (title, brand, category, note, affiliate links, featured, order). You can still edit files directly:

1. Create a file in `src/content/supplies/` (one markdown file per item).
2. Fill in the frontmatter:

```yaml
---
title: "Liquitex Basics acrylics"
brand: "Liquitex"
category: "Paint"
note: "Why this one earns a spot on the desk."
amazon: "https://www.amazon.co.uk/dp/EXAMPLE?tag=YOUR-TAG-21"
shop: "https://www.jacksonsart.com/..."
shopLabel: "Jackson's"
featured: true
order: 1
---
```

3. `amazon` is the primary button. `shop` / `shopLabel` are optional (Jackson's, Cass Art, etc.).
4. Set `featured: true` to show it on the home page.

### Dark mode

The sun/moon button in the header toggles light and dark. The choice is saved in the browser. Dark mode uses `public/images/SashaHeroDark.jpg` for the home hero and About photo.

### Affiliate links

Buy buttons are built from ISBN plus IDs in `src/data/site.json`:

- `affiliates.bookshopUkId` — Bookshop.org UK (primary)
- `affiliates.amazonTag` — Amazon.co.uk Associates tracking ID (usually ends in `-21`)

Leave those blank until the accounts exist; buttons hide when there is no ISBN and no override. Amazon links go to `amazon.co.uk`. Per-book `bookshop` / `amazon` fields are optional — only add them for special editions. Buttons show on book pages and featured home cards, not on the full list.

The footer already includes an affiliate disclosure.

### Currently reading

The home shelf and progress % come from the public Goodreads profile (`npm run sync:goodreads`). That also writes a short “Up next” TBR teaser from the public shelf widget. The full library (ratings, reviews, covers) still needs a CSV import.

`npm run build` runs the shelf sync first, then Astro. On Cloudflare Pages (`CF_PAGES=1`) the sync does not call Goodreads. It copies the committed `src/data/goodreads-live.json` into the site. Locally, and in GitHub Actions, it fetches the profile and widget. If Goodreads is down, the last shelf is kept.

### Cloudflare Pages

The production site is static. A new shelf is published only when Pages rebuilds.

The **Sync Goodreads** Action (`.github/workflows/sync-goodreads.yml`) fetches the profile and widget at 23:15 UTC from GitHub's runners, which Goodreads allows. **Sync now** on `/admin` starts that same Action. It commits `src/data/goodreads-live.json` when currently reading or up next changes. A Sync now click also records the check in Recent when the shelf is already up to date. The nightly run stays quiet in that case. A commit made with the Actions token does not start a new Actions run.

Build command: `npm run build`. Create the deploy hook and Worker secret as in [Environment configuration](#environment-configuration) → **Cron Worker**.

The Worker runs daily at 00:00 UTC (`0 0 * * *`) and POSTs that hook, so the committed shelf goes live about 45 minutes after the fetch. Free Pages is 500 builds/month; the daily cron is about 30. Do not `wrangler deploy` with a different Worker `name` — that would create a duplicate.

To publish a manual run immediately, add the same deploy-hook URL as a GitHub Actions secret named `CLOUDFLARE_PAGES_DEPLOY_HOOK`. Without that secret, wait for the 00:00 UTC cron. Do not add a second scheduled Action that calls the hook.

CSV can also be uploaded on `/admin`. That commits `data/export.csv`; GitHub Actions imports it with `--skip-covers` and Pages rebuilds again. New covers can be added in the editor afterwards, or run `node scripts/import-goodreads.mjs --missing-covers` locally.

### Site copy and stats

Edit `src/data/site.json` for:

- Hero text, About bio, Art page copy
- Instagram URL and Goodreads profile
- Shop placeholder copy
- Follower / library stats on About

`offers` and `packages` in that file are unused for now. `/work` is Instagram-only.

### Shop waitlist

Create a form at [Formspree](https://formspree.io) and set `PUBLIC_FORMSPREE_ID` as in [Environment configuration](#environment-configuration). Until that is set, Shop links to Instagram. Collaborations also go through Instagram (`/work`).

### Favicon and share card

The mark is a cream tile, navy book, gold italic **S**, and a diagonal brush (`public/favicon.svg`, `public/icon.svg`, `public/images/og.svg`). Cover and art placeholders use the same drawing.

After editing those SVGs, regenerate the PNGs:

```bash
node scripts/render-brand-assets.mjs
```

## Docker (home server)

```bash
docker compose up --build -d
```

The site is served on port **8080**. Production is Cloudflare Pages; this compose file is only a home-server fallback.

## Design

Warm, bookish palette: cream background (`#F5EFE4`), burgundy primary, forest green secondary, rust accent. Headings use Fraunces; body uses DM Sans. Header and footer wordmark: `SashaBook&Brush`.

## Prerequisites

To develop or run this project locally you need:

| Tool | Version | Why |
| --- | --- | --- |
| [Node.js](https://nodejs.org) | `>=22.23.4` | Required by Astro 7. The repo is developed against current Node LTS |
| npm | `>=9.6.5` | Ships with Node; used for all scripts below |
| git | any recent version | This repo is the content/data store — see [Architecture](#architecture) |
| curl | any recent version | `scripts/sync-goodreads.mjs` shells out to `curl`/`curl.exe` to fetch Goodreads pages. Present by default on macOS, Linux, and Windows 10 1803+/11 |

Optional, only if you touch the pieces that need them:

| Tool | When |
| --- | --- |
| [Wrangler](https://developers.cloudflare.com/workers/wrangler/) (via `npx wrangler`, no global install needed) | Deploying or managing the cron Worker in `workers/rebuild-pages/` (see [Environment configuration](#environment-configuration)) |
| [Docker](https://www.docker.com) + Docker Compose | Running the [home-server fallback](#docker-home-server) |

No database, no separate backend server to install — see below.

## Architecture

A quick technical map for anyone picking this repo up. For a more detailed map of the codebase's modules and the conventions/gotchas worth knowing before changing code — written for an AI coding agent, but useful to any contributor — see [AGENTS.md](AGENTS.md).

### No database — GitHub is the data store

Every book, painting, tool, and piece of site copy is a file in this repo (markdown with frontmatter under `src/content/`, JSON under `src/data/`). There is no database to provision, patch, or back up: git history *is* the audit log, and reverting a bad edit is `git revert`. The `/admin` editor writes directly to `main` using GitHub's Git Data API (blobs → trees → commits → refs) rather than a simpler "update one file" call, so a single save can touch several files atomically in one commit.

### Static site, two small backends

- **Public site**: [Astro](https://astro.build) generates the whole thing (currently ~290 pages) as static HTML at build time. [Cloudflare Pages](https://pages.cloudflare.com) serves the output; there's no server rendering a request live.
- **Admin API (production)**: `functions/admin/api/*` are Cloudflare Pages Functions — small, individually-deployed handlers behind `/admin/api/*` that read and write repo files via GitHub's REST/Git Data API. [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/) gates `/admin*` with Google sign-in before any of this is reachable.
- **Admin API (local dev)**: `scripts/admin-server.mjs` is a standalone Node HTTP server (`npm run admin`) that mirrors the same endpoints by writing to the local filesystem directly. This means the admin UI can be developed fully offline, without Wrangler or a Cloudflare account. The two backends share one set of pure "what should this save do" functions under `functions/admin/api/_lib/` (field validation, YAML templating, the create/update/delete decision for a painting or tool, the featured-board/reorder plan, the activity-log entry) — each backend is just a thin adapter translating that plan into GitHub API calls or direct filesystem writes. Build/deploy status is the one thing that's necessarily different locally: there's no real Cloudflare deployment to report on, so it's always a fixed "local editor" placeholder. See [AGENTS.md](AGENTS.md) for the shared-logic pattern in more detail.

### Automation: GitHub Actions + one tiny cron Worker

- [`.github/workflows/sync-goodreads.yml`](.github/workflows/sync-goodreads.yml) fetches the public Goodreads profile and to-read widget on a 23:15 UTC schedule, and also on-demand when **Sync now** is clicked in `/admin`. This has to run from GitHub's own runners (or locally): Goodreads blocks Cloudflare's build network with an HTTP 403. It commits `src/data/goodreads-live.json` and `src/data/activity-log.json` when anything changed.
- [`.github/workflows/import-csv.yml`](.github/workflows/import-csv.yml) imports a Goodreads CSV export dropped via the admin UI's CSV upload.
- `workers/rebuild-pages/` is a separate, minimal Cloudflare Worker with its own daily cron (00:00 UTC) that POSTs the Pages deploy hook, publishing whatever the Goodreads Action most recently committed to `main`.

### Admin UI: one hand-rolled page, no framework

[`src/pages/admin.astro`](src/pages/admin.astro) is a single Astro page with a large vanilla-JS `<script>` (bundled by Vite, not `is:inline`, so it can `import` from `src/lib/`) — there's no React/Vue/Svelte in this project, intentionally, to keep the shipped JS minimal. The page itself is the shell, the content-collection queries, and the stateful wiring (which book/painting/tool is being edited, drag-reorder); everything that doesn't need that shared state lives in `src/lib/admin-*.js` modules instead — step panels and the Recent timeline, the Copy/Pages tab, book search/queues/featured board, and the ordered art/tool list renderer. Other pure logic the admin page and the public site both need (affiliate link building, series grouping, Goodreads HTML parsing) lives in plain `src/lib/*` modules. All of it is factored out specifically so it can be unit tested — see Tooling below and [AGENTS.md](AGENTS.md) for a fuller map of what lives where.

### Directory map

| Path | What's there |
| --- | --- |
| `src/pages`, `src/components`, `src/layouts` | The public site and the admin page |
| `src/content/{books,art,supplies}` | Markdown content collections, one file per item |
| `src/data` | JSON config and data (`site.json`, `goodreads-live.json`, `activity-log.json`) |
| `src/lib` | Shared TS/JS logic used by pages/components (including `admin-*.js`, the admin page's extracted modules), unit-tested with Vitest |
| `functions/admin/api` | Cloudflare Pages Functions behind `/admin/api/*`; `_lib/` holds the pure save-planning logic shared with `scripts/admin-server.mjs` |
| `scripts` | Node CLI scripts (Goodreads sync/import, local admin server, brand asset rendering) and their shared `scripts/lib/` |
| `workers/rebuild-pages` | The standalone daily-cron Worker that triggers a Pages rebuild |
| `.github/workflows` | Scheduled/triggered automation (Goodreads sync, CSV import, CI) |

### Tooling

- **Lint**: [Oxlint](https://oxc.rs) (`npm run lint`) covers `.js`/`.ts` files and the embedded JS/TS inside `.astro` files (frontmatter + `<script>` blocks) — it does not lint Astro's template/markup syntax, which isn't supported yet upstream.
- **Format**: [Oxfmt](https://oxc.rs) (`npm run format`, `npm run format:check`) covers `.js`/`.ts` files only. It deliberately excludes `.astro` files: Oxfmt has no native Astro formatter of its own — Astro support means delegating to the existing `prettier-plugin-astro` under the hood, which pulls Prettier back in as a dependency. We chose not to do that, so `.astro` files aren't auto-formatted today (their JS *is* still linted by Oxlint, just not reformatted). Content markdown, JSON data, CSS, and Worker config are also intentionally left out of the formatter's scope.
- **Tests**: [Vitest](https://vitest.dev) (`npm run test`) covers the pure modules under `src/lib/`, `scripts/lib/`, and `functions/admin/api/_lib/` — things like affiliate-link building, series grouping, Goodreads HTML parsing, and the activity/deployment-status merge logic that the admin Overview page depends on.
- **CI**: [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs `npm run lint`, `npm run format:check`, `npm run test`, and `npm run build:ci` on every push to `main` and on pull requests. `build:ci` is a plain `astro build` with no Goodreads prestep — it catches Astro compile/template errors without depending on a real network call to Goodreads, which the full `npm run build` (used in production) makes.
- **Dependency updates**: [Dependabot](.github/dependabot.yml) opens weekly PRs for npm and GitHub Actions dependencies, grouping minor/patch bumps together to cut down on noise.

### Build pipeline

`npm run build` runs `node scripts/sync-goodreads.mjs --allow-fail` and then `astro build`. On Cloudflare's own build network (`CF_PAGES=1`), the sync step is a no-op that just republishes the `src/data/goodreads-live.json` already committed by the GitHub Action — it does not call Goodreads itself, since Cloudflare's IPs are blocked. Locally and in GitHub Actions, the same script does the real fetch. `--allow-fail` means a Goodreads outage degrades to "keep the last known shelf" instead of failing the whole build.


The favicon and share image use a navy book and gold **S** on a cream tile (see above). The home hero and About photo use `public/images/SashaHero.jpg` in light mode and `public/images/SashaHeroDark.jpg` in dark mode.