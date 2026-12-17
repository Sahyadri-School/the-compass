# The Compass — website

Online magazine of the Community Mathematics Centre, Schools of the Krishnamurti Foundation India (KFI).

The core site is `index.html` plus its script, `assets/main.js` — no build step, runs on GitHub Pages as is. A few supporting pages (submissions, 404) and files (SEO, housekeeping) sit alongside it; see the folder layout below.

## Folder layout

```
the-compass/
├── .github/
│   ├── workflows/deploy-pages.yml    ← builds & deploys to Pages, runs checks
│   ├── workflows/check-pdf-links.yml ← weekly: checks issue PDFs are still reachable
│   └── ISSUE_TEMPLATE/               ← bug report & content suggestion forms
├── .pages.yml                     ← Pages CMS config (see "Adding a new issue")
├── index.html
├── manifest.json                  ← web app manifest (name, icons, theme color) for "Add to Home Screen"
├── assets/
│   ├── main.js                    ← index.html's script, loaded with `defer`
│   ├── og-image.jpg               ← social-preview image for index.html's og:image
│   ├── icon-192.png, icon-512.png ← manifest.json's icons
│   └── apple-touch-icon.png       ← iOS "Add to Home Screen" icon
├── submit.html                   ← "Write for us" submissions page
├── 404.html                      ← styled not-found page
├── robots.txt
├── sitemap.xml
├── CONTRIBUTING.md                ← workflow notes for editors
├── README.md
├── scripts/
│   ├── build-issues-index.js      ← combines data/issues/* into data/issues.json
│   ├── build-previews.js          ← renders every page of each PDF to JPEGs (at deploy)
│   ├── build-issue-pages.js       ← writes issues/<id>.html, one per issue (at deploy)
│   ├── build-sitemap.js           ← regenerates sitemap.xml to include them (at deploy)
│   ├── build-feed.js              ← writes feed.xml, the RSS feed (at deploy)
│   └── check-pdf-links.js         ← checks issue PDFs are still reachable
├── data/
│   ├── issues.json                ← GENERATED — don't edit directly, see below
│   └── issues/                    ← the real source: one file per issue
│       ├── 3-3.json
│       ├── 3-2.json
│       └── …
├── pdfs/                         ← magazine PDFs go here
│   ├── The-Compass-Vol-3-3.pdf
│   ├── The-Compass-Vol-3-2.pdf
│   └── …
├── previews/                     ← GENERATED at deploy from the PDFs; not in git (see "Covers and previews")
├── issues/                       ← GENERATED at deploy by build-issue-pages.js; not in git (see "Per-issue pages, sitemap, and RSS feed")
├── feed.xml                      ← GENERATED at deploy by build-feed.js; not in git
└── covers/                       ← not used by default (see below); only for hand-added cover overrides
    └── vol-3-3.jpg
```

PDF file names must match the `file` entries in the `ISSUES` list near the bottom of `index.html`.

## Repo hygiene

- `main` is protected against force-pushes and deletion.
- Site deploys are handled by `.github/workflows/deploy-pages.yml` — GitHub Pages is set to "Deploy from GitHub Actions" in **Settings → Pages**, not "Deploy from a branch".
- Every push runs a `checks` job first: an internal-link checker and a Lighthouse CI report (accessibility/performance). Both are informational — neither blocks a deploy — so check the Actions run summary occasionally for anything they flag.
- Issue templates live in `.github/ISSUE_TEMPLATE/` — bug reports and content-correction suggestions get a structured form; the config also points people submitting *articles* to `submit.html` instead.
- **`.github/workflows/check-pdf-links.yml`** runs every Monday (and on demand, via the Actions tab) and checks that every issue's PDF is actually being served — it requests each file's address and flags anything that fails or comes back as a web page instead of a PDF. The PDFs live in the `pdfs/` folder and are deployed with the site, so this mostly catches a file missing from a deploy or a wrong file name in an issue's entry; it would equally catch a broken link if an issue were ever pointed at an external host (e.g. Google Drive) instead. If anything is broken, it automatically opens a GitHub issue listing which ones, and closes that issue automatically once everything passes again on a later run.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for the day-to-day editing workflow.

## Publishing on GitHub Pages

1. Create a new public repository on GitHub (for example `the-compass`).
2. Add all the files in this repo — `index.html`, `assets/main.js`, `submit.html`, `404.html`, `robots.txt`, `sitemap.xml`, `README.md` — plus the `pdfs` folder (see the note on large files below).
3. In the repository, open **Settings → Pages**. Under "Build and deployment", choose **GitHub Actions** as the source (the workflow at `.github/workflows/deploy-pages.yml` handles the rest — no branch/folder to pick).
4. After a minute or two the site is live at `https://<your-username>.github.io/the-compass/`.

## Large PDF files: important

GitHub has file-size limits that matter for a magazine archive:

- **Uploading through the GitHub website is limited to 25 MB per file.** A 45 MB PDF must be added with **GitHub Desktop** or the `git` command line instead.
- GitHub warns about files over 50 MB and **refuses files over 100 MB**.
- **Every version of a PDF stays in git's history.** Replacing an issue with a corrected PDF adds its full size to the repository again (the old copy remains in history). Fine for the odd correction; avoid re-uploading large files repeatedly. Total across all current issues: about 100 MB.
- Don't use Git LFS for the PDFs: GitHub Pages doesn't serve LFS files.
- A GitHub Pages site should stay under about 1 GB in total.

If issues grow past 100 MB, or the archive gets close to 1 GB, attach the PDFs to a **GitHub Release** instead (each file there can be up to 2 GB) and put the release download link in the `file` field. Downloads still work; the progress bar just changes to a "Starting download…" indicator, because the browser can't measure files hosted on a different address.

## Adding a new issue

Issue data lives in `data/issues.json` (not in `index.html` anymore), so there are two ways to add one:

### Option A — Pages CMS (recommended, no code editing)

This repo ships a `.pages.yml` config for [Pages CMS](https://pagescms.org), a free, open-source editor that works directly against a GitHub repo — it's just a web form, no code involved.

📄 **[docs/how-to-add-an-issue.pdf](docs/how-to-add-an-issue.pdf)** — a one-page printable guide for anyone on the editorial team doing this without touching code or GitHub directly.

1. Go to [app.pagescms.org](https://app.pagescms.org) and sign in with GitHub.
2. Install the Pages CMS GitHub App on this repo (first time only).
3. Open the repo — it'll pick up `.pages.yml` automatically.
4. Click **"Magazine issues"**, then **Add**.
5. Fill in the form — every field has a short explanation underneath it saying exactly what to type or upload. In short:
   - **Volume number** and **Issue number** — which volume this belongs to, and which issue within it (1st, 2nd, 3rd…).
   - **Month published** and **Year published** — pick from the dropdown / type the year.
   - **Issue code** — just Volume, a dash, Issue number (e.g. Volume 3 Issue 4 → `3-4`).
   - **Upload the issue (PDF)** — click to upload the actual magazine PDF.
6. Click **Save**. That's it — the new issue publishes automatically and is usually visible on the website within a minute or two.

You don't need a cover image — the site takes the cover (and a preview of the contents pages) straight from your PDF when it publishes.

You don't need to worry about the order you add issues in: the website automatically sorts by year and month, so whichever issue is dated latest is shown as the current issue — even if it wasn't the last one you added. Pages CMS's own "Magazine issues" list is sorted the same way (newest first) automatically too, so what you see while browsing there matches what visitors see on the site.

### Option B — edit the JSON by hand

Add a new file under `data/issues/`, named after the issue's code (e.g. `data/issues/3-4.json`):

```json
{ "id":"3-4", "volume":3, "number":4, "month":"October", "year":2026, "file":"pdfs/The-Compass-Vol-3-4.pdf", "size":"", "cover":"" }
```

- `size` — leave empty and the site reads the real file size once it's online, or type it yourself (`"45 MB"`).
- `cover` — leave empty and the cover is taken from the PDF's first page (automatic). Only set it to override that with your own image, e.g. `"covers/vol-3-4.jpg"` (an A4-shaped image around 600 × 850 px works well). The Preview viewer works either way.
- Put the PDF itself in the `pdfs/` folder with the matching file name.

**Don't edit `data/issues.json` directly** — it's a generated file, combined automatically from everything in `data/issues/` by `scripts/build-issues-index.js`, which runs on every push (see `.github/workflows/deploy-pages.yml`). Direct edits to `data/issues.json` get overwritten the next time anything deploys. Always add or edit the individual files under `data/issues/` instead — whether by hand or through Pages CMS.

Issues can be added in any order — the website works out which is the current one automatically. Pages CMS's own "Magazine issues" list also sorts newest-first automatically, since each issue is its own file (that's what enables the sorting — see the comments at the top of `.pages.yml` for the technical reasoning if you're curious).

## Covers and previews

Each issue's cover on the site is **page 1 of its PDF**, and clicking a cover (there's a small "Preview" tag on it) opens a viewer where visitors can **read the entire issue**, page by page, without downloading the 10–20 MB file first.

- **Page numbers match the printed ones.** These magazines number the front matter in roman numerals (the cover is unnumbered) and start the body at page 1, so the viewer shows "Cover", "Page iii (front matter)", then "Page 1 of 206", … — which means "page 39" in the printed contents is page 39 in the viewer.
- **Getting around:** the ‹ › buttons, the left/right arrow keys, swiping on a phone, Home/End for the first/last page, and a **Go to page** box (type a printed page number, e.g. from the contents).
- The one way to *save* an issue is still the **Download** button.

**Nothing needs uploading.** `scripts/build-previews.js` renders every page of every PDF to a JPEG during the deploy (about 1,600 pages, ~110 MB; measured at about 35 seconds on GitHub's servers), so the viewer always matches the current PDF — including a corrected re-upload — and the images stay out of git. Visitors only load the pages they actually look at (~60 KB each). It works out where the body starts by reading the printed page numbers in the footers, and falls back to plain 1…N numbering if it can't.

- **It's cached.** The deploy re-renders only when a PDF (or the script) changes; an ordinary edit reuses the cached images, so it costs seconds, not a minute. The cache is saved only after a fully successful render.
- **If generation ever fails** the deploy still goes ahead: the site just keeps the old drawn placeholder covers and shows no Preview tag.
- **It roughly doubles the size of the published site** (about 100 MB of PDFs plus about 110 MB of page images; the compressed upload GitHub reports is about 190 MB). That's comfortably inside GitHub Pages' 1 GB limit. If it ever needs to shrink, `PAGE_WIDTH` and `JPEG_OPTS` at the top of the script trade sharpness for size (at 640 px wide the images would be about 20% smaller).
- **Issues hosted on another site** (a `file` that's a full `https://…` address) aren't rendered — they keep the drawn cover and have no viewer.
- **Trying it on your own computer** needs poppler (`sudo apt-get install poppler-utils`, or `brew install poppler`) and about 110 MB of disk space:

  ```
  node scripts/build-previews.js
  node scripts/build-issues-index.js --with-previews
  python3 -m http.server 8000
  ```

  ⚠️ The `--with-previews` run adds preview fields to `data/issues.json`. Those must **not** be committed (the images don't exist in git) — run `git checkout data/issues.json` before you commit.

## Per-issue pages, sitemap, and RSS feed

Besides the single-page site at `index.html`, every issue also gets its own small, plain HTML page — `issues/<id>.html` (e.g. `issues/3-3.html`) — with a title, description, a direct download link, and a "Copy citation" button. It exists because `index.html` is a JavaScript single-page app: without it, search engines (and anyone sharing a link to one specific issue) would never see anything more than the site's one shared title and description. These pages need no JavaScript to show their content, so they're fully crawlable.

- **`scripts/build-issue-pages.js`** writes `issues/<id>.html` for every issue, plus `issues/index.html` listing them all. Runs at deploy time, from `data/issues.json` — like `previews/`, the `issues/` folder is generated and not in git.
- **`scripts/build-sitemap.js`** regenerates `sitemap.xml` to list the site's static pages plus every issue page. Unlike `issues/`, `sitemap.xml` **is** committed (it's small and has no per-deploy noise like timestamps), the same way `data/issues.json` is — so don't hand-edit it either; add a static entry in the script itself, or an issue the normal way.
- **`scripts/build-feed.js`** writes `feed.xml`, an RSS feed with one item per issue (newest first), each linking to that issue's own page above. Linked from `<head>` in `index.html` (so feed readers can auto-discover it) and from the footer ("Subscribe to new issues by RSS"). Generated at deploy time, not in git.
- **Copy citation** — the issue pages' citation button, and a matching one in the in-page preview viewer's footer (page-aware: it names the page you're looking at), both copy a plain-text citation ending in that issue's `issues/<id>.html` URL. The two are built separately (one at deploy time in Node, one in the browser) but produce identical text — see the matching comments on `citeText()` in `scripts/build-issue-pages.js` and `assets/main.js`.

To try any of this locally:

```
node scripts/build-issues-index.js --with-previews
node scripts/build-issue-pages.js
node scripts/build-sitemap.js
node scripts/build-feed.js
python3 -m http.server 8000
```

⚠️ Same caution as above: `git checkout data/issues.json` before committing if you ran this locally, and don't commit anything this leaves under `issues/` or `feed.xml` either (both are gitignored for exactly this reason).

## Search

The Archive section has a search box that filters issues live by volume, month, year, or article title — driven entirely by the `data/issues.json` data, no extra setup needed. A match on an article title shows which one(s) matched under that issue ("Found in: ...").

Article titles aren't hand-entered: `build-issues-index.js` extracts them automatically at deploy time from each issue's own "Articles in this issue" table of contents (every issue has one, in its first dozen or so pages), using `pdftotext` (poppler-utils — the same dependency `build-previews.js` already needs, now installed unconditionally in the deploy workflow rather than only when the previews cache misses). This is best-effort: real two-column magazine layouts occasionally garble a handful of titles out of dozens — an acceptable trade for not needing anyone to transcribe nine issues' worth of contents by hand. The same list is also shown as a "Contents" section on each issue's own page (`issues/<id>.html`), both for visitors and for search engines.

If you'd rather set an issue's article list by hand (to fix a garbled title, or because extraction didn't find anything for it), add an `"articles": ["Title one", "Title two", ...]` array to its file under `data/issues/` — a hand-set list always wins over automatic extraction.

## Write for us

`submit.html` is a standalone page with submission guidelines for teachers and students who want to contribute. It's linked from the main nav ("Write for us") and the footer. Edit the topics list, guidelines, and the contact email directly in that file — it's independent of `index.html` and needs no build step either.

## Testing on your own computer

**Don't just double-click `index.html`** — the issue list is loaded from `data/issues.json` at runtime, and browsers block that kind of file access on pages opened straight from disk, so you'd see "No issues published yet" even though there are issues. Serve the folder from a local web address instead: run this in the folder and open `http://localhost:8000`:

```
python3 -m http.server 8000
```

(Note: `data/issues.json` is generated from `data/issues/` by `scripts/build-issues-index.js` — if you've added or edited an issue file locally, run `node scripts/build-issues-index.js` first so the preview reflects it. On the live site that step happens automatically on every deploy.)

## License

This repo carries two separate licenses, since the code and the magazine content are different kinds of thing:

- **The website's code** (HTML/CSS/JS) — [MIT](LICENSE). Reuse it for your own site freely. The MIT license covers the code only, not the magazine content below; `LICENSE` is kept as the unmodified standard MIT text so GitHub can recognize it.
- **The magazine content** (issues, articles, PDFs) — [CC BY-NC-SA 4.0](LICENSE-CONTENT.md). Teachers and students can freely download, print, share, and build on it with credit, for non-commercial use.

The CC license is also linked in the site's footer and on the submissions page, so contributors and readers see it without having to dig through this repo.

## What's inside

- 3D brass compass: three.js. The case turns as you scroll, and the needle swings and settles back to north.
- Antique world map: d3 and Natural Earth data, drawn with engraved coastlines and portolan rhumb lines.
- Fonts: Cormorant Garamond (headings) and Source Sans 3 (body text), from Google Fonts.
- Accessibility: works with keyboard and screen readers, and respects the "reduce motion" setting. If 3D isn't available, a flat compass is shown instead.
- Dyslexia-friendly font: an "Aa" button in the nav (next to the theme toggle) switches all text to [OpenDyslexic](https://opendyslexic.org/), self-hosted in `fonts/` (SIL Open Font License — see `fonts/OpenDyslexic-LICENSE.txt`). The choice is remembered in `localStorage`, and the font files (~460 KB) only download if someone switches it on. The logo and hero title keep their normal typeface, like the issue covers.
- Fluid sizing: the root font size scales smoothly with screen width (13px → 16px between 320px and 375px wide, full size above that). Since all text and icon/image sizes are in `rem`, everything scales together on very narrow phones instead of jumping at breakpoints — typical phones (375px+) are unaffected.
- Cover previews: covers come from each PDF's first page, and clicking one opens a page-by-page viewer for the whole issue (see "Covers and previews" above). Reading position is remembered per issue via `localStorage`, so reopening one resumes where you left off instead of starting over at the cover.
- "New" badge: on a return visit where the current issue has changed since the last one that browser saw (tracked via `localStorage`), the hero shows a small "New" badge next to the current issue. Never shown on a first-ever visit (nothing to compare against), and never twice for the same issue.
- Issue downloads: each issue has a **Download** button. Issues hosted on another site (like Google Drive) skip the in-page progress bar, since browsers don't let a page read files from other sites' servers, and fall back to a normal browser download.
- Dark mode: a toggle in the nav (moon/sun icon) switches the site's reading chrome — nav, sections, footer, forms — between light and dark. It defaults to the visitor's OS preference and remembers their choice via `localStorage`. The hero (compass + map) stays the same in both themes by design, like a book's cover art.
- Print stylesheet: printing `index.html`, `submit.html`, or any `issues/<id>.html` page (e.g. the browser's Print dialog, or Print to PDF) drops the nav, the animated compass/map, theme/font toggles, and the JS download buttons (or the "Copy citation" button, on an issue page — the citation text itself still prints), resets dark-theme colors to plain black-on-white, and prints real URLs after links (e.g. the contact email) since the underline alone doesn't survive onto paper.
- SEO: see "Per-issue pages, sitemap, and RSS feed" above — a plain page per issue, a sitemap listing them, and an RSS feed, all generated at deploy time so search engines and feed readers see real content behind `index.html`'s single-page app.
- Add to Home Screen: `manifest.json` (linked from `index.html` and `submit.html`) plus an `apple-touch-icon`, so bookmarking the site on a phone shows the compass mark instead of a generic icon.
- Dyslexia-friendly font and dark/light theme both carry over to every page — `404.html` and the per-issue pages (`issues/<id>.html`) read the same `localStorage` choices as `index.html`, even though neither has a toggle of its own.
