# §1 · Document structure & metadata — Concept-by-concept detailed explanation

> Source: `02-html-semantics.md` — §1 (concepts `HTML.01.01`–`HTML.01.08`). Each concept covers: detailed explanation, why we use it, where we use it, mistakes found in the shared file (corrected), the correct definition/sentence, and a current HTML example.

---

## 1. `HTML.01.01` — Doctype `[P0]`

**Detailed explanation**
`<!doctype html>` is the first line of a full HTML document. It is a `DocumentType` node (`Node.DOCUMENT_TYPE_NODE`, `document.doctype`) — not an element, no closing tag, renders nothing, loads nothing (no DTD is ever fetched). While parsing starts, the browser's *initial insertion mode* reads it to choose the rendering mode: **no-quirks (standards)** for `<!doctype html>`, **quirks** when missing/malformed/legacy-Transitional-without-system-ID, **limited-quirks** for XHTML 1.0 Transitional or HTML 4.01 Transitional *with* a system ID. The mode is locked for the document's lifetime (`document.compatMode` → `"CSS1Compat"` or `"BackCompat"`). Quirks changes a specific list of behaviors: percentage-height ancestor chain, table-cell sizing, `<input>` sizing, empty-inline line-height, unitless lengths, hashless colors, case-insensitive class/ID selectors, and `<p><table>` nesting. Each document boundary needs its own shell: iframes (`src`), emails, generated PDFs/previews; `srcdoc` is exempt (always no-quirks); `DOMParser` without doctype → quirks.

**Why we use it**
One line with zero network cost that puts every browser into modern, spec-compliant layout/CSS parsing and prevents "mystery CSS bugs" that are actually quirks-mode behavior.

**Where we use it**
First line of every full `text/html` document: `index.html`, server/SSR layouts, framework root templates, iframe documents loaded via `src`, email templates, print/PDF export shells, error/auth pages. **Not** in fragments, component returns, or `<template>` content.

**Mistakes found in the shared file → corrected**
- Old line 7 said "selects no-quirks mode **before parsing**" (it's decided *during* parsing, before content/CSS/layout) and "Fails: **full-height shells collapse**" (misleading — quirks resolves percentage heights *more* eagerly; collapse is a standards-mode symptom). **Fixed.**

**Correct definition / sentence**
> The doctype is a one-line declaration at the top of a full HTML page that tells the browser to render it in modern standards mode instead of legacy quirks mode. Apply `<!doctype html>` as the first line of every full `text/html` document.

**Example (current HTML)**
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Pricing — Northwind</title>
  </head>
  <body>…</body>
</html>
```
Verify in console: `document.compatMode === "CSS1Compat"`, `document.doctype.name === "html"`.

---

## 2. `HTML.01.02` — html lang `[P0]`

**Detailed explanation**
`lang` is a global attribute holding one **BCP 47** language tag on `<html>`, declaring the page's default text-processing language. It is inherited by all descendants; inline foreign text gets its own override (`<span lang="fr">…</span>`). Valid forms: `en`, `en-US`, `pt-BR`, `zh-Hans`, `sr-Latn` — not `en_US` or `English`. It is independent of `dir` (Arabic/Hebrew need `lang` *and* `dir="rtl"`). It drives screen-reader pronunciation/voice, `hyphens: auto` patterns, CJK glyph variants (Han unification), `:lang()` CSS, `<q>` quote marks, spellcheck, browser translation detection. In XHTML, `xml:lang` takes priority; `lang=""` means explicitly unknown. SPAs must update `document.documentElement.lang = locale` on locale change.

**Why we use it**
It is a **WCAG 3.1.1 (Level A)** requirement and the difference between a screen reader reading the page intelligibly vs. with the wrong phoneme set; also needed for correct hyphenation, CJK glyph shapes, and translation.

**Where we use it**
On `<html>` of every document — SSR root layouts (`<html lang={locale}>`), SPA shells (updated per locale), email HTML, iframes. On inline spans/phrases in another language. Not a substitute for `dir`, `Intl` locale, or `hreflang`.

**Mistakes found in the shared file → corrected**
- Line 226 had the escaping artifact `lang="en\\\\…\\_US"` → **fixed** to `lang="en_US"` (the valid-looking invalid example).

**Correct definition / sentence**
> `lang` declares the language of a page's text so screen readers, hyphenation, fonts, spellcheckers, and translators process it correctly.

**Example (current HTML)**
```html
<html lang="en">
  <body>
    <p>Our Paris team says <span lang="fr">bonjour</span>.</p>
  </body>
</html>
```
```js
// SPA locale switch
document.documentElement.lang = locale; // e.g. "fr-CA"
```

---

## 3. `HTML.01.03` — Head order `[P1]`

**Detailed explanation**
`<head>` is parsed top-to-bottom before `<body>`, so its order decides *when* the browser discovers critical resources. Recommended order:

1. `<meta charset="utf-8">` — must be within the **first 1024 bytes**; without it the parser may guess (Windows-1252) → mojibake.
2. `<base href>` (if used) — before any URL-bearing element, because it changes resolution of every relative URL after it.
3. `<meta name="viewport" content="width=device-width, initial-scale=1">` — mobile layout viewport before layout.
4. `<title>` — tab/bookmark/SR/SEO.
5. description, canonical, robots, Open Graph/Twitter — non-rendering metadata; keep early for crawlers/social scrapers (which don't run JS).
6. `preconnect` / `dns-prefetch` — early DNS/TLS for critical third-party origins (fonts, CDN).
7. `preload` — critical font (`as="font" type="font/woff2" crossorigin` — required, fonts are always CORS-fetched) and LCP image (`as="image" fetchpriority="high"`).
8. critical inline `<style>` + `<link rel="stylesheet">` — CSS is render-blocking; never `@import` for critical CSS (serial fetch chain).
9. `<script src defer>` / `<script type="module">` — early discovery without parser blocking; runs after parse in order. The only allowed inline head script is a tiny theme bootstrap to avoid a light/dark flash.
10. favicon, manifest, theme-color, JSON-LD — polish/identity, not render-critical.

`<meta http-equiv="Content-Security-Policy">` must precede everything it governs (no retroactive application).

**Why we use it**
Shortens the critical rendering/discovery path → faster first paint and LCP, less FOUT/FOUT/layout shift; avoids parser-blocking scripts and blocked discovery.

**Where we use it**
Every `<head>`: `index.html`, SSR/server layouts, framework root templates (Next.js `metadata`, React 19-hoisted tags), custom static templates. Less relevant/ignored in email clients.

**Mistakes found in the shared file → corrected**
- None in this concept's deep note (order table, preload rules, and failure modes are accurate).

**Correct definition / sentence**
> Head order is the sequence of metadata, preloads, styles, and scripts inside `<head>`, chosen so the browser discovers critical resources as early as possible.

**Example (current HTML)**
```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Pricing — Northwind</title>
  <meta name="description" content="Simple plans for teams of every size.">
  <link rel="canonical" href="https://example.com/pricing">
  <link rel="preconnect" href="https://cdn.example.com" crossorigin>
  <link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin>
  <link rel="preload" href="/hero.avif" as="image" fetchpriority="high">
  <link rel="stylesheet" href="/styles.css">
  <script src="/app.js" defer></script>
</head>
```

---

## 4. `HTML.01.04` — Viewport meta `[P0]`

**Detailed explanation**
`<meta name="viewport" content="width=device-width, initial-scale=1">` configures the **mobile layout viewport**. `width=device-width` sets the layout viewport to the device width in CSS pixels; `initial-scale=1` starts at zoom 1:1. Without it, mobile browsers use a ~980px layout viewport and zoom out — tiny unreadable text, desktop media queries firing, horizontal scrolling. One tag only; must be in `<head>`. Never add `maximum-scale=1` or `user-scalable=no` (blocks zoom → WCAG 1.4.4 Resize Text / 1.4.10 Reflow failures). Optional `viewport-fit=cover` only with `env(safe-area-inset-*)` padding. Mobile has two viewports: layout (CSS layout, `window.innerWidth`) and visual (`window.visualViewport`); pinch zoom scales the visual viewport. Use `100dvh`/`100svh`/`100lvh` instead of `100vh` for full-height mobile layouts, and ≥16px input font-size to avoid iOS focus-zoom (not `maximum-scale=1`). `interactive-widget=resizes-content` is a newer optional hint for virtual keyboards.

**Why we use it**
It makes responsive design actually work on phones: CSS media queries fire at device widths, text is readable at 1:1, tap targets are usable, and pinch zoom stays available.

**Where we use it**
In `<head>` of every responsive HTML page, PWA, and mobile WebView — exactly once, before content. Desktop browsers ignore it.

**Mistakes found in the shared file → corrected**
- None in this concept (rules, failures, and viewport behavior are accurate).

**Correct definition / sentence**
> The viewport meta tag tells mobile browsers to lay the page out at the device's width instead of pretending it is a ~980px desktop screen, and to start at 100% zoom.

**Example (current HTML / CSS)**
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
```css
.shell { min-height: 100dvh; } /* modern replacement for 100vh on mobile */
```

---

## 5. `HTML.01.05` — One h1 `[P0]`

**Detailed explanation**
`<h1>` is the document's top-level heading — the visible one-line answer to "what is this page about?" `h1`–`h6` encode section depth; the heading level comes from the element (or `role="heading"` + `aria-level` for custom widgets), and the HTML outline algorithm (`<section>` nesting auto-generating levels) was never implemented by browsers or screen readers. Practical convention/audits therefore favor **one `h1` per page**: the page owns it; reusable cards/modals/chrome must not emit `h1` (pass a heading level prop or use a styled non-heading). Use `h2` for major sections, `h3` for subsections, never skip levels; style with CSS, not by choosing `h4` "because it looks right". A named `<section>` uses `aria-labelledby` pointing at its heading. Clip-based visually-hidden headings still count; `display:none` removes them from the a11y tree. `h1` does **not** automatically name `<main>`. SPAs update the `h1` per route and move focus to it/`main`.

**Why we use it**
Headings are the primary navigation model for screen-reader users (NVDA/JAWS `H`, heading lists, VoiceOver rotor); reader modes and AI summarizers extract them; one `h1` gives the page a stable subject. Relevant to WCAG 1.3.1 (A), 2.4.6 (AA), axe `page-has-heading-one` / `heading-order`.

**Where we use it**
Inside `<main>` on every page/route; section headings inside content; configurable card/modal headings; styling of page title. Not on site logo/nav chrome as the page `h1`.

**Mistakes found in the shared file → corrected**
- None in this deep note. (The `section`/outline error was under `HTML.02.02` — line 536 — and was fixed to "a `section` with an accessible name becomes a named `region` landmark in the accessibility tree".)

**Correct definition / sentence**
> An `h1` is the single visible top-level heading that tells users and assistive technology what the page is about; use `h2`–`h6` for nested sections and style them with CSS instead of picking a level for its size.

**Example (current HTML)**
```html
<main id="main">
  <h1>Pricing</h1>
  <section aria-labelledby="plans-heading">
    <h2 id="plans-heading">Plans</h2>
    <h3>Starter</h3>
    <h3>Team</h3>
  </section>
</main>
```

---

## 6. `HTML.01.06` — title element `[P1]`

**Detailed explanation**
`<title>` is the document's name: in `<head>`, text-only (RCDATA — tags are literal text, entities decode), exactly one per document, exposed as `document.title`. It appears in the browser tab, bookmarks, history, search results, link previews, and is the screen reader's initial page announcement. Pattern: `Primary thing — Product`, unique per route, descriptive, front-load the unique part, ~50–60 characters, localized. It is metadata — not rendered in the body and **not** a replacement for the `h1`. SPAs must update it on navigation (and pair with focus/route announcement, since title changes alone aren't reliably announced). Social scrapers don't run JS → server-render the title and `og:title`. Modern stacks: Next.js `metadata`/`generateMetadata`, React 19 `<title>` hoisting, Vue/Unhead, Angular `Title`, SvelteKit `<svelte:head>`.

**Why we use it**
Often the first/only thing users see before opening the page; required by **WCAG 2.4.2 Page Titled (Level A)**; drives tab identification, bookmarks/history, search-result click-through, and the first SR announcement.

**Where we use it**
`<head>` of every full document: initial HTML from the server for every route, error pages (e.g. `Page not found — Northwind`), SPA route updates via `document.title`.

**Mistakes found in the shared file → corrected**
- None in this concept.

**Correct definition / sentence**
> The `<title>` element gives each page a unique, short name shown in the browser tab, bookmarks, history, and search results, and announced first by screen readers.

**Example (current HTML)**
```html
<title>Pricing — Northwind</title>
```
```js
// SPA route update
document.title = `${pageTitle} — Northwind`;
```

---

## 7. `HTML.01.07` — Favicon and manifest `[P2]`

**Detailed explanation**
The **favicon** is the small icon in tabs, bookmarks, history, and home screens. The **web app manifest** is a JSON file describing the installable app: `name`, `short_name`, `start_url`, `display`, `background_color`, `theme_color`, and `icons` (192×192 + 512×512, plus a `maskable` 512 with content inside the centered safe zone). `theme-color` tints mobile browser UI / PWA title bar. Declared set: SVG favicon (`type="image/svg+xml"`, scales at any DPI; can contain `prefers-color-scheme` styling), 32×32 PNG fallback (older/other contexts), `apple-touch-icon` 180×180 PNG (iOS home screen — iOS doesn't reliably use manifest icons), `<link rel="manifest">`. Place after critical resources in `<head>` (not render-critical, P2). Favicons are aggressively cached — rename the file to cache-bust. Relative URLs in the manifest resolve against the manifest's own URL; cross-origin manifest needs CORS. Newer manifest members: `id`, `scope`, `shortcuts`, `screenshots`, `display_override`, `monochrome` icons; frameworks automate generation (Next.js `app/icon.svg`, `app/manifest.ts`, VitePWA).

**Why we use it**
Finishes the product identity across browser chrome/OS; prevents broken/generic tab icons; enables install prompt, standalone app window, splash screen, and proper home-screen icon (PWA).

**Where we use it**
In `<head>` of every full page (after critical resources), `site.webmanifest` in the public root, icons in the public/static directory, `theme-color` meta (optionally light/dark `media` variants), PWA shells.

**Mistakes found in the shared file → corrected**
- None in this concept (SVG + PNG fallback, apple-touch-icon, maskable, caching, and manifest guidance are accurate).

**Correct definition / sentence**
> A favicon is the small site icon shown in browser tabs and bookmarks; the web app manifest is a JSON file that supplies the app's name, icons, colors, and start URL so the site can be installed and launched like an app.

**Example (current HTML/JSON)**
```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon-32.png" sizes="32x32" type="image/png">
<link rel="apple-touch-icon" href="/apple-touch-icon.png" sizes="180x180">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0f172a">
```
```json
{
  "name": "Northwind",
  "short_name": "Northwind",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0f172a",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

---

## 8. `HTML.01.08` — Comments and hidden content `[P1]`

**Detailed explanation**
HTML comments (`<!-- … -->`) are real DOM nodes (`nodeType === 8`) that **ship in the response** — visible in View Source, the network tab, scrapers, and AI agents. Rule: comments are never private and never a security boundary; keep only build-time/license notes, strip static commented-out markup in production (version control is the archive). Caveat for current SSR frameworks: don't strip *runtime* comments post-render — React streaming/Suspense (`<!--$?-->`, `<!--$-->`, `<!--/$-->`) and Vue fragment anchors use comment markers for hydration.

"Hidden content" has distinct native mechanisms, not interchangeable:

| Mechanism | Rendered? | In a11y tree? | Focusable? | Use for |
|---|---|---|---|---|
| `<!-- comment -->` | No | No | No | Build-time notes only |
| `<template>` | No | No | No | Runtime markup cloned by JS (`.content` fragment) |
| `hidden` | No | No | No | Content not shown until revealed |
| `hidden="until-found"` | No, until found | No until revealed | No until revealed | Collapsible content that must stay findable (Ctrl+F/fragment); fires `beforematch` |
| `inert` | Yes | No | No | Off-canvas/background content while visible |
| `display: none` | No | No | No | Visual hiding |
| `visibility: hidden` | No (space kept) | No | No | Hide while preserving layout |
| `aria-hidden="true"` | Yes | No | **Yes unless removed** | Decorative content only; never focusables |
| `opacity: 0` / off-screen | Yes | Often yes | Often yes | Never for closed menus |

Key rules: `[hidden]` is only a UA `display:none` rule and author CSS can override it (add `[hidden]{display:none!important}` or avoid conflicting display rules). Closed off-canvas menus hidden only by `opacity`/`transform` remain focusable and duplicated in the a11y tree — use `hidden`, `display:none`, or `inert`. `aria-hidden` never goes on focusable content. `template.content` is a `DocumentFragment`: `document.querySelectorAll` doesn't see inside it; use `template.content.querySelector(...)`.

**Why we use it**
Prevents secret/stale-data leakage and response bloat; keeps focus, tab order, and the accessibility tree correct (no phantom tab stops or duplicate landmarks); `<template>` avoids building unused DOM; correct hidden state is part of UI state management.

**Where we use it**
Build pipeline (strip static comments; keep legal ones deliberately), UI state (menus, dialogs, drawers, accordions, tabs), runtime templates (table rows, web components), decorative icons (`aria-hidden`), background content behind modals/drawers (`inert`), findable collapsibles (`hidden="until-found"` + `beforematch`).

**Mistakes found in the shared file → corrected**
- No factual errors here. **Optional improvement (not applied):** the Apply bullet "Strip HTML comments in the production build" should add: *strip build-time static comments only; never strip framework runtime/hydration comment markers on SSR output.*

**Correct definition / sentence**
> HTML comments are notes that remain visible in the page's source, so they must never hold secrets or stale copy; hidden content is UI that exists but should not be shown or interacted with, and it must use the correct native mechanism (`hidden`, `inert`, `<template>`, or `aria-hidden` for decorative content only) rather than CSS-only tricks.

**Example (current HTML)**
```html
<template id="row-template">
  <tr><td></td><td></td></tr>
</template>

<div hidden>Not shown until revealed</div>
<div hidden="until-found">Findable collapsible content</div>
<div inert>Visible but not focusable or announced</div>
```
