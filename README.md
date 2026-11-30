# karaboga.dev

Personal site of **Cihat Karaboğa** — mobile software engineer, Türkiye.

A static site with no build step and no dependencies. Every page links one
shared stylesheet, `site.css` (tokens, header and footer, shared components);
a page's own rules sit in its `<style>` inside `@layer page`, and its script is
inline. Built for speed and SEO with semantic HTML, Open Graph + Twitter cards,
JSON-LD structured data, a sitemap and a manifest. Type is Newsreader for the
text and Sofia Sans Semi Condensed for labels (Google Fonts), with system-font
fallbacks. The design system is documented in `DESIGN.md`.

Sections: introduction with a live Istanbul clock and a drawing of the mark,
selected work as four plates (an inline SVG figure and a title block each),
notes, experience with a year strip, about, stack, and contact. Navigation stays
visible on mobile. The figures are drawings of how each project works, not
product screenshots, and they show on every device.

## Themes and language

Light ("blueline") and dark ("blueprint") follow the system preference and are
overridable from the header; the choice is stored in `localStorage` and applied
before first paint. Without JavaScript the page is the blueprint.

The page ships in English so crawlers index a complete English document.
Turkish is applied on top from an inline dictionary keyed by `data-i18n`
attributes — every value is plain text set through `textContent`. Language
resolution order is `?lang=` → `localStorage` → `navigator.language` → English,
and switching rewrites `?lang=` so a Turkish link is shareable. There is no
`hreflang`: both languages live at the same URL, so advertising them as
alternates would be a duplicate signal rather than a useful one. Separate
`/tr/` pages would be the fix if real bilingual SEO is ever needed.

Storage failures do not prevent the page from loading. Without JavaScript, all
content and navigation remain available; enhancement controls stay hidden. Email
copying works independently for `cihat@karaboga.dev` and
`cihattkaraboga@gmail.com`. It announces success, or selects the address when clipboard
access is unavailable. Reduced-motion preferences disable animation.

To add or change a string, add the `data-i18n` attribute to the element and the
matching key to the `STRINGS.tr` object — the English side is snapshotted from
the markup at load, so it never needs a second dictionary.
A keyed element is always a leaf: its text is replaced, so it cannot contain
other elements. A phrase that carries emphasis is its own key on its own `<em>`,
and a figure label that is a word is a keyed SVG `<text>`, so no translation
ever needs markup.

## Notes

`/notes/` holds write-ups from real projects, one static HTML file per note,
styled by `site.css` through `<main class="doc">` — still no build step. Each note carries
`BlogPosting` JSON-LD whose author is the home page's `#person`, so search and
AI engines attach the writing to the same entity. `WRITING.md` has the rules
every note follows (sources for every fact, real example first, versions,
limits) and the publishing checklist; start a new note by copying the latest.

`scripts/gsc.py` reads a Search Console performance export and lists leaks
(page-1 queries clicked far less than this site's norm) and gaps (queries seen
past page 1, never clicked). `scripts/indexnow.sh` pings Bing and the other
IndexNow engines after a deploy; Google picks changes up from the sitemap.

## Develop locally

Serve the folder so root-absolute paths (`/favicon.svg`, `/og.png`, …) resolve:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

## Deploy

### Docker / nginx

```bash
docker build -t karaboga-dev .
docker run --rm -p 8080:3000 karaboga-dev
```

`nginx.conf` adds gzip, long-cache headers for static assets, and wires up the
custom `404.html`. The `Dockerfile` copies an explicit list of files plus
`notes/`: a new top-level file (as `site.css` was) ships only once it is added
to that list.

### GitHub Pages

Push to GitHub, then **Settings → Pages → Source: `main` / root**. Set the
custom domain to `karaboga.dev` (this adds a `CNAME` file).

## Files

| File | Purpose |
|------|---------|
| `DESIGN.md` | Visual system and interaction principles |
| `site.css` | The shared stylesheet: tokens, header, footer, shared components, document typography |
| `index.html` | The home page — markup, its own page styles and script, SEO metadata, JSON-LD |
| `404.html` | Themed not-found page |
| `privacy.html` | Privacy policy, served at `/privacy` (site + SaaS Idea Scout Google OAuth) |
| `notes/` | Notes index and notes |
| `WRITING.md` | Rules and publishing checklist for notes |
| `scripts/gsc.py`, `scripts/indexnow.sh` | Search Console gap/leak report, IndexNow ping |
| `<key>.txt` | IndexNow ownership key, served from the root |
| `og.png` | 1200×630 social share image |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-*.png` | Icons |
| `manifest.webmanifest` | PWA manifest |
| `robots.txt`, `sitemap.xml` | Crawler directives |
| `nginx.conf`, `Dockerfile` | Container deployment |
| `og.html` | Build source for `og.png` — not deployed |
| `logo-concept.png` | Generated logo exploration — not deployed in Docker |

## Regenerate the OG image

`og.png` is a 1200×630 render of `og.html`. `og.html` is not deployed, so it
cannot link `site.css`: it repeats the blueprint colours by hand, and loads the
fonts from Google Fonts, so rendering needs a network connection. After editing
it, re-render and commit `og.png` — the `Dockerfile` `COPY`s it directly:

```bash
"${CHROME_PATH:-chrome}" --headless --window-size=1200,630 \
  --force-device-scale-factor=1 --hide-scrollbars --virtual-time-budget=5000 \
  --screenshot=og.png "file://$PWD/og.html"
```

Any Chromium works; `CHROME_PATH` is the browser binary (Brave, Chromium, Chrome).
Images are cached for 30 days, so a changed `og.png` reaches returning visitors
and social crawlers late.
