# HodgesPodgesHobbies

The home base for build-and-upgrade planners across hobbies. Each hobby gets its own app; this site is where people find them. The first app is the **Surface RC Build Lab** (`../rc-crawler-hobbyist`; until 2026-11 it was the RC Crawler Build Lab), which is open on this computer under `/rc-crawlers/`.

The site's own pages are plain HTML: no build step, no server code, no tracking. Nothing is online yet.

## Open it

The site and the app are served together, at one address, by a small web server in Docker. Start the app first (its network must exist), then the site:

```powershell
cd ..\rc-crawler-hobbyist; docker compose up -d --no-deps --wait api web
```

```powershell
docker compose up -d
```

Then open <http://127.0.0.1:8600>. The home page is `/`, the planner is `/rc-crawlers/`, and the planner's API is `/api/`. Only this computer can reach it.

- Editing a page needs no restart: the server reads the files in this folder. Editing `deploy/*.conf` needs `docker compose restart site`.
- While the app is stopped, the site's own pages still open and `/rc-crawlers/` says the planner isn't running.
- The server answers only for the top-level `.html` pages and the `css`, `js` and `assets` folders. Everything else in this folder (this file, `docs/`, `deploy/`, `.git`) is never served.
- `py -m http.server` still shows the pages on their own, but the planner link doesn't work there.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: hero, parts cabinet of hobbies, apps, about |
| `about.html` | Who runs the site, how a planner decides a fit, what is covered (draft, fill-ins highlighted) |
| `privacy.html` | Privacy policy (draft, fill-ins highlighted) |
| `terms.html` | Terms of service (draft, fill-ins highlighted) |
| `affiliate-disclosure.html` | Affiliate disclosure (draft; says the site is in no program today) |
| `app-unavailable.html` | Shown under `/rc-crawlers/` while the app is stopped |
| `js/catalog.js` | **The list of hobbies and apps.** Edit this to add a hobby or launch an app |
| `js/cabinet.js` | Draws a drawer per hobby and the "Next on the bench" list from the catalog |
| `css/styles.css` | All styling (palette and type at the top) |
| `assets/favicon.svg` | Hex-nut mark |
| `compose.yaml`, `deploy/` | The web server: the site's pages, and the app under `/rc-crawlers/` |
| `docs/AFFILIATE_READINESS.md` | What each affiliate program asks for and what is left before applying |

## Add a hobby

Only surface RC is on the site for now. The other ranked hobbies (2026-11-17 opportunity ranking) are kept in `HODGES_UPCOMING` in `js/catalog.js`, which the site doesn't show. To put one on the site, move its entry into `HODGES_CATALOG`: it appears as a "Planned" drawer and in "Next on the bench", which stays hidden while nothing is planned. The cabinet grows a row by itself and always keeps at least one empty drawer.

## The Surface RC Build Lab on this site

The app stays its own project with its own containers. It is built to be served under `/rc-crawlers/` (its `compose.yaml` sets the path and the link back to this site), and this site's web server passes `/rc-crawlers/` and `/api/` on to it over the app's Docker network.

- In `js/catalog.js` the `rc-crawlers` entry is `"live"` with `app.url: "rc-crawlers/"`; the drawer shows **Open now** and a button to the app. The app card in `index.html` links to it as well.
- The app shows two trucks for now, the Axial SCX10 III Base Camp and the ARRMA Granite 4X4 3S BLX. Which trucks it shows is the app's `CATALOG_FOCUS_VEHICLE` setting; the wording on `index.html`, `about.html` and in `js/catalog.js` names those trucks and must be changed with it.
- A second app gets its own path the same way: a block in `deploy/nginx.conf` and an entry in `js/catalog.js`.

## About, privacy policy, terms of service and affiliate disclosure

All four are drafts, not yet in effect, and not legal advice. Before anything goes public:

- Fill in every highlighted `fill-in` item: business name, state, contact email, hosting provider, how long logs and backups are kept, the effective date, the liability cap and the court location.
- Have a lawyer review the privacy policy, the terms and the affiliate disclosure.
- The affiliate disclosure says the site is in no affiliate program, which is true today. Change it on the day a program approves the site, and never before.
- Recheck them against what each app actually collects when it launches, and again before any affiliate links go live.
- Google Fonts is disclosed in the privacy policy. Hosting the fonts on the site itself would remove that section.

## Later

- **Hosting:** the site's own pages are static, but the planner needs its server and database, so a public home needs a host that can run both (or the pages on a static host and the app beside it). Nothing is online yet; going public is a separate decision.
- **Affiliate programs:** being prepared; `docs/AFFILIATE_READINESS.md` lists what each program asks for and what is left. Nothing has been applied for, and nothing on the site links to retailers yet. Every program needs the site to be public first.

## On Vercel

The site is live at https://hodgespodgeshobbies.com (www redirects there; also thehodgespodges.vercel.app).
It is the Vercel project `thehodgespodges` (team HodgesPodges), linked to GitHub joshbizgrips/thehodgespodges_website:
every push to `main` goes live.
Since 2026-12-03 the Surface RC Build Lab is live under `/rc-crawlers/`: `rc-crawlers/` holds its built
screens (made with VITE_BASE_PATH=/rc-crawlers/ from the app repository), and `vercel.json` sends `/api/` to
the app's server on Render with the `x-origin-secret` header from the Vercel secret `PROXY_SECRET` (it must
match PROXY_SECRET on Render). The app's pages get the app's stricter security headers, the site's pages
keep `deploy/site-headers.conf`'s. To take the app offline, route `/rc-crawlers/` and `/api/` back to
`app-not-online.html`.
`.vercelignore` keeps the notes, the local server files and this README off Vercel.
