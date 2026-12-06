# bookengine

Turn a folder of Markdown chapters into a clean two-pane web book: the table of contents on the left, the chapter on the right. No build step and no server code. It's a static site, so it runs on GitHub Pages or any static host.

**Features:** collapsible Parts in the table of contents · light and dark themes · a shareable link for every chapter and section · syntax highlighting with Copy buttons · ←/→ page turns · a mobile layout · print styles · optional maths (MathJax) · a small plugin API for interactive widgets.

```
my-book/
  index.html             small; loads the engine
  book.json              title, author, options
  chapters/
    chapters.json        reading order and Part dividers
    home.md              the opening page
    01-introduction.md
    02-....md
  images, assets/ ...    anything the chapters reference
```

The engine (`bookengine.js` + `bookengine.css`) lives in this repo. Each book loads a pinned release of it from jsDelivr, so one engine serves any number of books and an engine change never reaches a book until that book opts in.

## Start a book

1. Copy the [`template/`](template) folder into a new repo.
2. In `index.html`, set the `<title>`, the description `<meta>` and the favicon. Those lines are shown in link previews before any JavaScript runs.
3. Edit `book.json` and write your chapters.
4. Publish. On GitHub: Settings → Pages → deploy from the main branch, root folder.

## Preview on your machine

Keep the engine and your books side by side in one folder, then run a web server in that folder:

```
~/books/
  bookengine/          ← a clone of this repo
  my-book/
  another-book/
```
```bash
cd ~/books
python3 -m http.server 8000
# open http://localhost:8000/my-book/
```

On `localhost`, a book looks for the engine in a sibling `../bookengine/` folder first. Your edits to the engine and to your books show up together on reload, before anything is published. If there's no sibling folder, the book quietly uses its pinned release from the CDN instead, and the browser console shows one harmless 404 for the folder it tried first.

On a published site, books always use the pinned release.

You need internet either way: the Markdown renderer and syntax highlighter come from CDNs. Opening `index.html` directly as a file won't work, because browsers block `fetch()` from `file://` pages.

## book.json

| Key | Meaning |
|---|---|
| `title` | **Required.** Shown in the header and browser tab |
| `copyright` | Footer text |
| `author`, `description` | Fill the author and description meta tags if `index.html` doesn't |
| `homeLabel` | TOC label for `home.md` (default `"Preface"`) |
| `homeUrl` | Your site's book list. Shown as a labelled **All books** link, with a stacks icon, on the right of the header and in the footer. Omitted, there is no such link. (The logo and the title always link to the book's own preface.) |
| `homeLinkText` | Text of that link (default `All books`). |
| `logo` | Header logo image. An `.svg` is inlined, so `stroke="currentColor"` follows the theme's accent colour. Default: an open-book icon |
| `palette` | The book's default colour palette: `moss` (default), `harbor`, `lagoon`, `sepia`, `heather` or `clay`; see [Theming](#theming) |
| `paletteMenu` | `false` hides the **Colours** menu, so the book always uses its own palette (default `true`) |
| `theme` | Colour and font overrides; see [Theming](#theming) |
| `fonts` | A Google Fonts stylesheet URL to use instead of the default Inter + JetBrains Mono, or `false` to load no webfonts |
| `themeColor` | Mobile browser bar colour (default: the palette's accent) |
| `math` | `true` loads MathJax for `$…$` and `$$…$$`. Leave it off unless you need it: it's about 1 MB |
| `highlightLanguages` | Extra highlight.js languages beyond the common set, e.g. `["django"]` for Jinja, `["dockerfile", "nginx"]` |
| `codeCopy` | `false` hides the Copy button on code blocks |
| `diagramExport` | `false` hides the Copy/PNG/SVG buttons on diagrams |
| `styles` | Extra stylesheets, loaded after the theme |
| `scripts` | Plugin scripts, loaded **in order** before the first chapter renders |

Paths are relative to the book. Full `https://` URLs also work. Any other keys (`year`, `version`, …) are ignored, so you can keep notes there.

## chapters.json

An array in reading order. Each entry is one of:

```json
"01-introduction.md"                                  // title read from the file's first "# " heading
{ "file": "02-setup.md", "title": "Setup" }           // title given here instead
{ "separator": "Part II · Applications" }             // starts a collapsible Part
```

`home.md` is always first and isn't listed.

## Writing chapters

- **Title.** The first `# ` heading becomes the chapter's title in the TOC and the prev/next buttons.
- **Links between chapters.** Write ordinary Markdown links to the file: `[setup](02-setup.md)`, or to a section: `[ports](02-setup.md#opening-ports)`. They're rewritten to work in the reader.
- **Links within a chapter.** `[see below](#some-heading)` scrolls to that heading.
- **Section ids.** Each heading gets an id from its text, lowercased with spaces turned into hyphens. Hovering a heading shows a `#` link to copy.
- **Images.** Paths are relative to the book root, not to `chapters/`, because the page is `index.html`. So write `![Cover](cover.jpg)` or `assets/diagram.png`. Resize large images first: 1600px wide is plenty.
- **Placeholders.** Put `<like_this>` text in backticks. Bare angle brackets are read as HTML tags and disappear.
- **HTML.** Raw HTML is allowed. That's how plugin containers like `<div id="calc1"></div>` are placed.

## Links

| URL | Opens |
|---|---|
| `…/my-book/` or `…/my-book/#/` | `home.md` |
| `…/my-book/#/02-setup` | `chapters/02-setup.md` |
| `…/my-book/#/02-setup/opening-ports` | That chapter, scrolled to a section |

The address comes from the file name, so **renaming a chapter file breaks existing links to it**. Settle file names before sharing.

## Diagrams

The engine has no diagram library; draw diagrams as **inline SVG** in the Markdown. Style them with the engine's colour variables (`var(--accent)`, `var(--text)`, `var(--bg-soft)`, …) so they follow the light/dark theme automatically. Wrap each in a `figure` so the engine can attach export controls:

```html
<figure class="diagram">
<svg viewBox="0 0 680 300" style="width:100%;height:auto;max-width:680px" role="img" aria-label="describe the diagram">
<style>.box{ fill:var(--bg-soft); stroke:var(--accent); } .t{ fill:var(--text); font-family:var(--sans); }</style>
<rect class="box" x="20" y="20" width="200" height="60" rx="8"/><text class="t" x="120" y="55" text-anchor="middle">hello</text>
</svg>
</figure>
```

**Keep the whole `<svg>…</svg>` free of blank lines** — a blank line splits it into separate Markdown blocks and breaks rendering.

On hover, each diagram shows **Copy / PNG / SVG** buttons: Copy puts a PNG on the clipboard (to paste into slides or notes), and PNG/SVG download the file. The engine inlines the current theme's colours and a background into the exported file, so it is self-contained and matches the theme you exported from. Set `"diagramExport": false` in `book.json` to hide these buttons.

Add a caption with `<figcaption>` inside the `figure`, after the `</svg>`. The engine shows it in a smaller, dimmer style with a bold **Figure:** label in front, so a caption never reads like a line of body text. Write only the caption itself; the label is added for you.

## Theming

### Palettes

The quickest way to change a book's colours is a named palette in `book.json`:

```json
"palette": "harbor"
```

| Palette | Look | Accent (light / dark) |
|---|---|---|
| `moss` | Greens (the default) | `#5a9e2f` / `#8ed158` |
| `harbor` | Slate blue | `#2f639e` / `#83addd` |
| `lagoon` | Teal | `#247a78` / `#58d1cd` |
| `sepia` | Warm paper and amber | `#91642b` / `#d3a260` |
| `heather` | Muted plum | `#6f3598` / `#c199de` |
| `clay` | Warm grey with a terracotta accent | `#9e492f` / `#dd9984` |

Each palette sets every colour variable below, in both light and dark mode, so diagrams drawn with the variables recolour with it. A palette name the engine doesn't know falls back to `moss`, with a warning in the browser console.

**Readers can choose their own.** A **Colours** menu at the bottom of the table of contents lists every palette, plus **Book default**. A reader's choice is remembered and applies to every book on the site, the same way the light/dark choice does; choosing **Book default** goes back to the palette in `book.json`. Set `"paletteMenu": false` to hide the menu for a book that must keep its own colours.

The template's `index.html` applies the right palette before the page first paints, so readers see no flash of the default green.

### Overriding variables

Every colour and both font stacks are CSS variables in `bookengine.css`. Override any of them per book with `theme`; it applies on top of the book's own palette, so you can fine-tune it. Because those overrides were chosen for that palette, they switch off while a reader is using a different one from the menu. The `--` prefix is optional:

```json
"theme": {
  "light": { "accent": "#1f6feb", "accent-dim": "#9cc2ff", "accent-glow": "rgba(31,111,235,0.13)" },
  "dark":  { "accent": "#58a6ff", "accent-dim": "#1f4f8f", "accent-glow": "rgba(88,166,255,0.15)" }
}
```

| Variables | What they colour |
|---|---|
| `bg`, `bg-soft` | Page background, callouts and code blocks |
| `panel`, `panel-hover` | The chapter card, buttons |
| `border`, `border-soft` | Lines and outlines |
| `text`, `text-dim`, `text-faint` | Body text, secondary text, hints |
| `accent`, `accent-dim`, `accent-glow` | Links, logo, active chapter, focus rings |
| `mono`, `sans` | Font stacks; pair with `fonts` to load the faces |

For anything beyond variables, add your own stylesheet with `styles`.

## Plugins

A plugin is a script listed in `scripts`. It registers hooks that run each time a chapter is rendered:

```js
// After one particular chapter renders
BookEngine.onChapter("08-pbkdf2.md", ({ el, file, book }) => {
  // el: the rendered chapter <article>; book: the parsed book.json
});

// After every chapter renders
BookEngine.onChapter(({ el, file }) => { /* ... */ });
```

Chapters are re-rendered on every visit, so hooks run each time and should rebuild their widget from scratch. Style widgets with the theme variables above and they will follow light/dark automatically.

The *Concise Book on Cryptographic Hashes* is a full example: its `assets/hashcalc.js`, `book.js` and `hashcalc.css` add a live hash calculator to each chapter.

## Releasing a new engine version

1. Change `bookengine.js` / `bookengine.css` and update `VERSION` at the top of `bookengine.js`.
2. Preview a few books against it locally (see [Preview on your machine](#preview-on-your-machine)).
3. Commit and push, then create a tag for that commit, either way:
   - **On GitHub:** the repo's **Releases** → **Draft a new release** → **Choose a tag** → type `1.1.0` → **Create new tag** → **Publish release**.
   - **From the command line:**
     ```bash
     git tag 1.1.0
     git push origin main --tags
     ```
4. In each book's `index.html`, change the version in the `ENGINE` URL to `@1.1.0`, then commit.

Some rules:

- **Never move or reuse a tag.** jsDelivr caches tagged files permanently.
- **Don't point books at `@main`.** Branch URLs are cached for hours, so readers would get unpredictable versions.
- **Use plain version numbers as tags** (`1.1.0`, not `v1.1.0`), so the tag and the URL match exactly.

## Pinned libraries (1.0.0)

| Library | Version | Loaded |
|---|---|---|
| marked | 18.1.0 | always |
| highlight.js | 11.11.1 | always (+ `highlightLanguages`) |
| github-markdown-css | 5.8.1 | always |
| MathJax | 3.2.2 | only with `"math": true` |
| Inter, JetBrains Mono | Google Fonts | unless `fonts` says otherwise |

Upgrading any of these is an engine release like any other.

## Changelog

**1.0.9**: Interactive **Check your understanding** quizzes. A chapter's ```quiz block now renders as a collapsed panel ("Show quiz questions") with radio options per question; a **Check answers** button marks each option right or wrong, reveals the explanation inline, and shows a score. Backward compatible: chapters without a quiz block, and books that still use the static quiz format with a separate answers chapter, are unchanged.

**1.0.8**: New reader palette **Cobalt (blue)**, a saturated royal blue, alongside the existing Harbor, Lagoon, Sepia, Heather and Clay. Set a book's default with `"palette": "cobalt"` in `book.json`, or pick it from the palette menu in the left pane.

**1.0.7**: The header **logo** now links to the book's own preface, like the title, so a book's own logo never takes the reader away. `homeUrl` gets its own labelled link instead: **All books**, with a stacks icon, on the right of the header (icon only on phones) and again in the footer. `homeLinkText` changes its text.

**1.0.6**: A **Colours** menu at the bottom of the table of contents lets readers pick any palette, or go back to the book's default. The choice is remembered across all books on the site. `"paletteMenu": false` hides it. The template's `index.html` snippet now also applies the reader's choice before first paint; `bump-bookengine.sh` refreshes it in each book.

**1.0.5**: Named colour palettes, chosen per book with `"palette"` in `book.json`: `moss` (default), `harbor`, `lagoon`, `sepia`, `heather`, `clay`. `theme` overrides now apply on top of the palette. The mobile browser bar follows the palette's accent unless `themeColor` is set. The template's `index.html` applies the palette before first paint. Fixed the next/previous button hover text in dark mode, which was hard-coded green.

**1.0.4**: Figure captions (`<figcaption>` inside a `figure`) now render smaller and dimmer than body text, with a bold **Figure:** label in front, so they are easy to tell apart from the main text.

**1.0.3** — Diagrams (sizable inline SVGs) now show **Copy / PNG / SVG** export buttons on hover, mirroring the code Copy button. The exported file inlines the current theme's colours and a background so it is self-contained. Disable with `"diagramExport": false`.

**1.0.2** — The header logo and title are now separate links: the logo goes to `homeUrl` (your book list), and the **title** goes to the book's own preface. Previously both went to `homeUrl`, so clicking the title left the book.

## Licence

MIT. See [LICENSE](LICENSE).
