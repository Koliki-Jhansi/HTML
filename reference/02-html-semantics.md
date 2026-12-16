# D02 · HTML \& semantics — 6 sections · 50 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Document structure \& metadata — 8

* `HTML.01.01` **Doctype** \[P0] · Why: selects no-quirks mode before parsing; without it current browsers use quirks, where percentage heights, table/form sizing, line-height, and some CSS parsing differ. Apply: `<!doctype html>` as the first line of every full `text/html` document. Fails: full-height shells collapse, icon spans gain phantom height, tables and inputs size differently — bugs that are not CSS bugs.
* `HTML.01.02` **html lang** \[P0] · Why: drives pronunciation, translation, and hyphenation. Apply: `<html lang="en">`, update on locale change. Fails: screen reader reads English text with the wrong phoneme set.
* `HTML.01.03` **Head order** \[P1] · Why: parser order affects first paint. Apply: charset → viewport → title → description → preloads → styles → scripts (defer). Fails: font preload after the stylesheet that requests it.
* `HTML.01.04` **Viewport meta** \[P0] · Why: without it mobile renders at 980px and zooms out. Apply: `width=device-width, initial-scale=1`; never disable zoom. Fails: unreadable 8px text on a phone.
* `HTML.01.05` **One h1** \[P0] · Why: the page's subject and the anchor for heading navigation. Apply: one h1 matching the page purpose; h2 for sections, no skipped levels. Fails: six h1s from reused card components.
* `HTML.01.06` **title element** \[P1] · Why: tab labels, bookmarks, and SR announcement. Apply: `Primary thing — Product`; unique per route. Fails: every tab reads "App".
* `HTML.01.07` **Favicon and manifest** \[P2] · Why: polish and PWA identity. Apply: SVG favicon plus PNG fallback, `site.webmanifest`, theme-color. Fails: broken image icon in every tab.
* `HTML.01.08` **Comments and hidden content** \[P1] · Why: commented markup still ships. Apply: strip build-time comments; use `<template>` or `hidden` for runtime content. Fails: secrets or stale copy exposed in source.

### Deep note — `HTML.01.01` Doctype

**What it is.** `<!doctype html>` is a `DocumentType` node (`Node.DOCUMENT\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_TYPE\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_NODE`), not an element and not a tag. It becomes `document.doctype`, has no closing tag, loads nothing, and renders nothing. Its one job is to select the document's rendering mode: **no-quirks mode** (the spec name for "standards mode") instead of **quirks mode**. For the short form, `document.doctype` exposes `name === "html"`, `publicId === ""`, and `systemId === ""`; the modern form is ASCII case-insensitive, so `<!DOCTYPE html>` is identical. The mode lives on the `Document` for its lifetime: layout, CSS parsing, selector matching, and a few DOM/parser decisions all consult it later.

**Origin.** In the late 1990s browsers had to keep legacy pages working while adopting CSS2, so they used the presence and shape of the doctype as a proxy for author intent: no doctype or an ancient one meant "legacy page"; a strict or modern one meant "standards-aware author". Sites had also come to rely on shrink-wrapped images in table cells, so browsers implementing the spec's new behavior introduced a third mode — **limited-quirks** ("almost standards") — to keep just that behavior. HTML5 standardized the three modes and reduced the doctype to a pure switch. For `text/html`, legacy identifiers are pattern-matched only; no DTD is ever fetched or parsed.

**Syntax and legacy form.** In the HTML syntax, `<!doctype html>` is ASCII case-insensitive, needs one or more ASCII whitespace after `DOCTYPE`, and ends with `>`. Authoring conformance allows exactly two modern forms: `<!doctype html>` and `<!DOCTYPE html SYSTEM "about:legacy-compat">` (for generators that cannot emit the short string). Both select no-quirks and expose an empty `publicId`. Legacy `PUBLIC`/`SYSTEM` strings are compared ASCII case-insensitively against the parser's mode lists and never downloaded. A malformed doctype — missing name, EOF inside it, an abrupt `>` inside an identifier, a missing quote — turns on the tokenizer's **force-quirks flag** and selects quirks.

**What it does not do.** It is not an HTML5 feature switch, does not fetch a DTD, does not set the charset (`<meta charset>`), language (`<html lang>`), viewport, or title, and does not validate markup or make parsing strict — tag-soup recovery still happens in no-quirks. HTML-shaped markup served as `text/html` always uses the HTML parser; XHTML served as `application/xhtml+xml` uses the XML parser, which is always no-quirks and does not require a doctype. It does not directly affect SEO, and it belongs only in full documents — never in fragments, component partials, or `<template>` content.

**How the mode is chosen.** The HTML parser decides in its **"initial" insertion mode**, before any CSS is parsed or layout runs:

1. A UTF-8 BOM is stripped; ASCII whitespace is ignored; comments are inserted. A doctype can follow them.
2. The first other token must be a DOCTYPE. Anything else — text, a start tag, a `<script>`, a server warning or PHP notice leading the response — is a parse error and sets quirks mode (except in `iframe srcdoc`).
3. For a DOCTYPE token, the parser records a `DocumentType` node, then applies the rules below. The `iframe srcdoc` exemption and the parser's **cannot-change-mode flag** (used for `text/plain` and other non-HTML parses) can skip the switch.
4. The mode is then fixed. A later doctype is a parse error and ignored, and adding, removing, or replacing `document.doctype` from JavaScript after load cannot change the mode.

|DOCTYPE / situation|Mode|
|-|-|
|`<!doctype html>` or `<!doctype html SYSTEM "about:legacy-compat">`|no-quirks|
|No DOCTYPE in a normal `text/html` document|quirks|
|Malformed DOCTYPE (force-quirks), or name is not `html`|quirks|
|Ancient public ID (HTML 3.2, HTML 4.0 Transitional/Frameset, Netscape/IE-era IDs), or HTML 4.01 Transitional/Frameset with no system ID|quirks|
|XHTML 1.0 Transitional/Frameset, or HTML 4.01 Transitional/Frameset with a non-empty system ID|limited-quirks|
|`iframe srcdoc`|switching skipped; stays no-quirks even without a doctype|
|`application/xhtml+xml`|XML parser; always no-quirks|

The identifier lists are long and historical; `<!doctype html>` matches none of them, so the short form is the reliable choice in every browser from IE6 onward. Legacy Transitional/Frameset doctypes are a gamble between limited-quirks and full quirks. Edge case: an explicit empty system identifier (`SYSTEM ""`) is still empty rather than missing, so HTML 4.01 Transitional with it lands quirks.

**The three modes.**

|Mode|Legacy name|`document.compatMode`|What it keeps|
|-|-|-|-|
|**Quirks**|quirks mode|`"BackCompat"`|full legacy behavior set|
|**Limited-quirks**|almost standards mode|`"CSS1Compat"`|line-height quirks + legacy table-cell image sizing|
|**No-quirks**|standards mode|`"CSS1Compat"`|modern spec behavior|

`compatMode` cannot distinguish limited-quirks from no-quirks — both return `"CSS1Compat"`. Detect limited-quirks by inspecting `document.doctype.publicId` / `systemId`, running the image-in-cell test below, or watching Firefox's console warning.

**What changes in quirks mode.** The standardized set is mostly CSS and layout, plus selector matching and one parser behavior. "Quirks" is not "anything goes": these are specific, specified deviations.

**CSS parsing quirks.**

|Quirk|What it does|
|-|-|
|Unitless lengths|A bare number is accepted as `px` on a fixed property list: `width`, `height`, `min-width`, `max-width`, `min-height`, `max-height`, `margin`/`margin-\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*`, `padding`/`padding-\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*`, `border-\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*-width`/`border-width`, `font-size`, `letter-spacing`, `word-spacing`, `text-indent`, `top`/`right`/`bottom`/`left`, `vertical-align`, `border-spacing`, `background-position`, and `clip`.|
|Hashless hex colors|`FF0000` is accepted as `#ff0000` only for `color`, `background-color`, and `border-\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*-color`/`border-color`.|

Neither applies inside shorthands such as `background`, or functional notations such as `calc()` and `color-mix()`. Both are accepted for those properties inside `@supports` but rejected by `CSS.supports()` — a spec'd inconsistency to remember when feature detection disagrees with the stylesheet.

**Layout and line-box quirks.**

|Quirk|Effect|
|-|-|
|Percentage height calculation|A percentage `height` on a static/relative/sticky element walks the containing-block chain past ancestors with `height: auto` to the nearest non-auto height (or the initial containing block). The classic "`height: 100%` works in quirks, collapses in standards."|
|`html` fills viewport|An `html` element with `height: auto` is stretched to at least the viewport height minus its margins.|
|`body` fills `html`|A normal-flow, non-floated, non-inline-level `body` with `height: auto` is stretched to at least its parent's content-box height minus margins. Together with the previous rule this is why full-height backgrounds and shells differ.|
|Table-cell height box sizing|`display: table-cell` acts as `box-sizing: border-box` for `height`, `min-height`, and `max-height` **only**; width remains content-box.|
|Table-cell width calculation|In an auto-width table cell, inline images get no soft wrap opportunity before or after them, changing intrinsic widths.|
|Table-cell `nowrap` width|A `td`/`th` with `nowrap` and a non-zero width gets a larger minimum width (`max(width, min-content)`).|
|Collapsing table|A `table` with no rows, row groups, caption, or columns gets `height: 0` and no border.|
|Line-height calculation|An empty inline box with zero padding/border in the inline axis and no text (or only collapsed whitespace) acts as `line-height: 0` for line-box height. **Also in limited-quirks.**|
|Blocks ignore line-height|A block containing only inline-level content ignores its own `line-height` when computing minimal line-box height — the "strut" is not created. **Also in limited-quirks.**|
|Text-decoration in tables|`text-decoration` does not propagate into table elements.|
|Tables inherit color from body|Table elements take the body's used `color` as their initial color instead of inheriting normally.|

**Selector and DOM quirks.** In quirks mode, class and ID selectors match ASCII case-insensitively (`.Foo` matches `class="foo"`, `#Bar` matches `id="bar"`), and `document.getElementsByClassName()` is case-insensitive too; `querySelector()` follows selector matching, while `getElementById()` stays case-sensitive. The **bare `:active`/`:hover` quirk**: in quirks mode a compound selector made only of `:active` and/or `:hover` — no type, attribute, class, ID, or other pseudo-class, not inside a functional pseudo — does not match elements that are not links. `div:hover` and `a:hover` are unaffected. None of this applies in limited-quirks.

**One parser difference.** `<p><table>`: in no-quirks mode a `<table>` start tag closes an open `<p>`; in quirks mode the `<p>` stays open and the table nests inside it. That is the only parse-tree difference in the HTML parser; everything else about tag-soup recovery is the same in all modes.

**The box-model correction.** "Quirks mode switches the box model to `border-box`" describes **IE 5.5 quirks**, not today's browsers wholesale. Modern engines do not flip every box: Chromium keeps `content-box` for ordinary boxes, gives table cells a height-only border-box quirk, and still sizes `<input>` as `border-box` in quirks. The accurate rule is "selected sizing behaviors change," not "the box model changes." A headless Chromium probe confirms:

|Probe|Quirks (`BackCompat`)|No-quirks (`CSS1Compat`)|
|-|-|-|
|`div` with `width:100px; padding:10px; border:5px` → `offsetWidth`|`130`, `box-sizing: content-box`|`130`, `content-box`|
|`input` with `width:100px; padding:10px; border:5px` → `offsetWidth`|`100`, `border-box`|`130`, `content-box`|
|`td` with `height:50px; padding:10px; border:5px` → `offsetHeight`|`50`|`80`|
|`style="width:100"` → computed `width`|`100px`|invalid → `auto`|
|`style="color:FF0000"` → computed `color`|`rgb(255, 0, 0)`|inherited black|
|Child `height:100%` under a `height:auto` parent|resolves (`468px` in the test)|content height (`18px`)|
|`.Foo` against `class="foo"` / `#Bar` against `id="bar"`|matches / matches|no match / no match|
|10px image alone in a zero-padding table cell → cell height|`10px`|`18px` (baseline strut)|

**Limited-quirks in practice.** Limited-quirks keeps only the two line-height quirks and the legacy image-in-table-cell sizing they produce; it does not get percentage-height, viewport-fill, table width, selector-case, or CSS-parsing quirks. That is why 2000s table-layout and email templates used XHTML 1.0 Transitional or HTML 4.01 Transitional with a system ID: they wanted the image baseline behavior without full quirks. New documents should not use those doctypes.

**Per-document boundaries.** Mode is a property of each `Document`, so every document boundary needs its own correct shell:

|Boundary|Mode behavior|
|-|-|
|Top-level `text/html` page|chosen by its own doctype|
|`<iframe src>` / embedded widget|chosen by the framed response's doctype, not the parent's|
|`<iframe srcdoc>`|doctype optional; mode switching is skipped, so it parses as no-quirks|
|New browsing context's initial `about:blank`|quirks|
|`document.open()`|resets the document to no-quirks before parsing new input (it also destroys the existing document; never a repair tool)|
|`DOMParser.parseFromString(html, "text/html")`|its own document; without a doctype it returns a quirks document|
|`document.implementation.createHTMLDocument()`|inserts an `html` doctype → no-quirks|
|`innerHTML` / `insertAdjacentHTML` / fragment parsing|host document's mode unchanged; the temporary parser document copies the context document's mode|
|Email HTML, previews, PDF/print exports|each is its own document; email clients may strip the doctype, so test in the actual client|
|XHTML as `application/xhtml+xml`|XML parser, always no-quirks; doctype optional|

**Symptom → first check.**

|Symptom|First check|
|-|-|
|`height: 100%` collapses or overflows|`document.compatMode`; percentage-height ancestor chain|
|Icon or badge `<span>` adds height|empty-inline line-height quirk|
|Table rows/cells off by a few pixels|table-cell height/width quirk|
|`input` width includes or excludes padding differently|doctype/mode; form-control UA styles|
|`width: 100` or `color: FF0000` works in one file only|quirks CSS parsing|
|Selector matches differently by case|quirks class/ID matching|
|Image in a table cell has a baseline gap|doctype is not short `html`; check for limited-quirks and set `display:block`/`vertical-align`|
|`document.doctype` is null even though the source has one|content appeared before the doctype|
|Widget or preview renders differently inside an iframe|that document's own mode, not the parent's|

**Why it matters.** It is a one-line, zero-cost foundation for every layout and component decision. A missing doctype can make a pixel-tuned spacing/type system, a full-height shell, a table dashboard, or an icon component behave differently — and the resulting bugs look like CSS bugs. It is also per document: every iframe, preview, email, and generated document needs its own correct shell. A missing doctype is trivial to lint and test, and is a reliable signal of an unreviewed document shell.

**Apply.** Put it as the first line of every full `text/html` document — the `index.html`, server layout, framework root layout, or email template — not in fragments, component templates, or `<template>` content:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Page title — Product</title>
  </head>
  <body>…</body>
</html>
```

Do not add `X-UA-Compatible`; it is obsolete. For XHTML served as `application/xhtml+xml`, the document is always no-quirks and the doctype is optional; if XHTML-like markup is served as `text/html`, the doctype matters again.

Keep the first bytes clean: a PHP notice, debug banner, JSON-LD `<script>`, or any text/start tag emitted before the doctype is content before the doctype and sets quirks mode. In `text/html`, an XML declaration (`<?xml …?>`) before the doctype is parsed as a bogus comment; modern browsers tolerate it, but old IE6 went quirks — omit it. A UTF-8 BOM is fine. In SSR/SPA setups, emit the doctype from the server-rendered template; a doctype created by client JavaScript after boot is too late.

**Migrating from quirks to no-quirks.** Adding the doctype is one line; the fallout is the real work:

1. Add the doctype to every full-document shell, not just the happy path: server layout, `index.html`, error/auth/maintenance pages, previews, iframes, email templates, print/PDF exports.
2. Assert `document.compatMode === "CSS1Compat"` and the three `document.doctype` fields on every full-page route.
3. Replace `height: 100%` chains that relied on the ancestor walk with explicit heights, `min-height`, flex/grid stretch, or viewport units (`100dvh`).
4. Add units to unitless lengths (`width: 100` → `100px`), and `#` to hashless colors (`color: FF0000` → `#ff0000`).
5. Audit mixed-case class/ID selectors and `getElementsByClassName()` calls; normalise casing in markup or selectors.
6. For table layouts: give images in cells `display: block`, or adjust `vertical-align`/`line-height` to remove the baseline strut; use `box-sizing: border-box` on cells whose heights include padding/borders. Re-check form-control widths that assumed Chromium's quirks `<input>` border-box sizing.
7. Re-check empty inline elements, badges, icon spans, and line-height-dependent spacing; then re-test iframes, email, previews, and print.

**Verify.** In the console, `document.compatMode` must be `"CSS1Compat"` (it reports `"BackCompat"` only for full quirks; limited-quirks also reports `"CSS1Compat"`), and `document.doctype` must have `name === "html"`, `publicId === ""`, and `systemId === ""` — anything else is a legacy form worth replacing. Check the first bytes of the response (`curl -s … | head -c 100`). Add a per-route assertion for `document.compatMode` so error pages, previews, and embedded documents cannot silently regress. Firefox logs a console warning in quirks/limited-quirks; an HTML validator flags a missing doctype.

```js
// Example: assert on every full-page route in CI
expect(await page.evaluate(() => document.compatMode)).toBe("CSS1Compat");
expect(await page.evaluate(() => document.doctype?.name)).toBe("html");
expect(await page.evaluate(() => document.doctype?.publicId)).toBe("");
expect(await page.evaluate(() => document.doctype?.systemId)).toBe("");
```

**Fails.** Missing or misspelled doctype in a shell → current browsers use quirks mode. A server notice, debug banner, JSON-LD block, or any text/start tag before the doctype → quirks even though a doctype is present later in source. A legacy Transitional/Frameset doctype → limited-quirks (classic image baseline gap in table cells). Doctype added with JavaScript after load → no effect. Doctype inside a fragment or `<template>` → irrelevant. An iframe widget or preview without its own doctype → quirks inside the frame even when the parent is fine. When a `100%` height, table, input, or icon span behaves inconsistently, check `document.compatMode` first.

**Misconceptions.** It does not "enable HTML5," does not download a DTD, does not set encoding/lang, does not improve SEO directly, and is not only for old browsers — current browsers still run quirks mode on a missing doctype. An XHTML doctype served as `text/html` does not make parsing stricter; it only picks a mode. "First line" is the practical rule; modern parsers tolerate a BOM, leading whitespace, and comments, but legacy IE was stricter, so do not rely on it. A doctype injected after parsing starts is ignored for mode selection.

|Doctype does|Doctype does not|
|-|-|
|select no-quirks vs quirks|enable HTML5 elements|
|create a DocumentType node|fetch or parse a DTD|
|affect CSS parsing, layout, selectors|set charset, language, viewport, or title|
|satisfy the validator's preamble rule|validate markup or improve SEO|

**Sources.** [WHATWG HTML §13.1.1 The DOCTYPE](https://html.spec.whatwg.org/multipage/syntax.html#the-doctype); [WHATWG HTML §13.2.6.4.1 initial insertion mode](https://html.spec.whatwg.org/multipage/parsing.html#the-initial-insertion-mode); [WHATWG Quirks Mode](https://quirks.spec.whatwg.org/); [WHATWG DOM `compatMode`](https://dom.spec.whatwg.org/#dom-document-compatmode); [CSS Values 4 Appendix C Quirky Lengths](https://drafts.csswg.org/css-values-4/#deprecated-quirky-length); [CSS Color 4 Appendix B Quirky Hex Colors](https://drafts.csswg.org/css-color-4/#quirky-color); [Selectors 4 case sensitivity](https://drafts.csswg.org/selectors-4/#case-sensitive); [MDN quirks and standards modes](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode); [MDN Doctype glossary](https://developer.mozilla.org/en-US/docs/Glossary/Doctype); [MDN `Document.compatMode`](https://developer.mozilla.org/en-US/docs/Web/API/Document/compatMode); [hsivonen.fi: Activating Browser Modes with Doctype](https://hsivonen.fi/doctype/); [hsivonen.fi: The Last of the Parsing Quirks](https://hsivonen.fi/last-html-quirk/).

**Related.** `HTML.01.03` head order; `WEB.04.01` parse → DOM; `WEB.08` charset; `03` §3 box model; `04` §1 percentage heights; `13` §2 semantics.

### Deep note — `HTML.01.02` html lang

**What it is.** `lang` is a global HTML attribute carrying a single BCP 47 language tag. On `<html>` it declares the page's default language; on any descendant it overrides the language for that subtree. It is the programmatic signal screen readers, browsers, and translators use to process text correctly.

**Why it matters.** A page without `lang` is a WCAG 3.1.1 failure (Level A). Wrong or missing `lang` makes screen readers apply the wrong pronunciation rules, makes `hyphens: auto` use the wrong patterns, can select the wrong CJK glyph variants, and weakens browser translation detection. It also drives the `:lang()` selector and `q` element's quote marks.

**How it works.** Language inherits: an element without `lang` uses its parent's (or shadow host's) language. If nothing sets it, the browser can fall back to `<meta http-equiv="content-language">` or the HTTP `Content-Language` header; with no signal, the language is unknown. Use hyphenated BCP 47 subtags, not underscores or English names: `en`, `en-US`, `en-GB`, `pt-BR`, `zh-Hans`, `sr-Latn`. `lang=""` explicitly means unknown; an invalid tag is treated as invalid. In XML/XHTML, `xml:lang` is the equivalent and takes priority if both are present.

**What it affects.**

|Consumer|Effect|
|-|-|
|Screen readers / TTS|voice and pronunciation rules (WCAG 3.1.1 / 3.1.2)|
|Browser hyphenation|`hyphens: auto` chooses language patterns|
|Font selection|CJK Han-unification glyph variants (e.g. `ja` vs `zh-Hans`)|
|Translation|page-language detection and translate prompts|
|CSS|`:lang(en)` matches the element and descendants; `q` quote marks|
|Spellcheck|dictionary for editable fields|

**Apply.** Set it on the root element from the actual locale, not a hardcoded `"en"`:

```html
<html lang="en">
```

For localized SSR or SPA, update it on every locale change:

```js
document.documentElement.lang = locale; // e.g. "fr-CA"
```

Mark inline foreign-language passages with their own tag:

```html
<p>Our Paris team says <span lang="fr">« bonjour »</span>.</p>
```

Keep `lang` and `dir` independent: Arabic or Hebrew content needs both `lang="ar"` / `lang="he"` and `dir="rtl"`.

**Verify.** `document.documentElement.lang` must be a valid BCP 47 tag matching the primary content. Automated checks: axe `html-has-lang` and `html-lang-valid`; W3C/ACT rules for page language and language of parts. Spot-check with a screen reader and a hyphenated paragraph. For mixed-language pages, check that each foreign passage has its own `lang`.

**Fails.** Missing `lang` on `<html>` → screen reader reads English with the wrong phoneme set. `lang="en\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_US"` or `lang="English"` → invalid tag. SPA locale switch that updates copy but not `document.documentElement.lang` → stale pronunciation. Hardcoded `lang="en"` in a shared shell served to all locales. Arabic/Hebrew content with `lang` but no `dir` → layout not mirrored.

|`lang` does|`lang` does not|
|-|-|
|declare the text-processing language|set writing direction (`dir`)|
|inherit to descendants|declare the language of a linked page (`hreflang`)|
|feed screen readers, hyphenation, fonts, translation|set `Intl` formatting locale (pass it explicitly)|
|satisfy WCAG 3.1.1 and 3.1.2 with inline overrides|replace `<meta charset>` or `translate="no"`|

**Sources.** [MDN `lang`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang); [WHATWG HTML #attr-lang](https://html.spec.whatwg.org/multipage/dom.html#attr-lang); [WCAG 3.1.1 Language of Page](https://www.w3.org/WAI/WCAG22/Understanding/language-of-page.html); [W3C i18n: Declaring language in HTML](https://www.w3.org/International/questions/qa-html-language-declarations).

**Related.** `HTML.01.01` doctype; `WEB.08.04` text direction; `WEB.08.05` language tags and Intl; `IA` §5 localization; `13` §2 semantics.

### Deep note — `HTML.01.03` Head order

**What it is.** `<head>` is the metadata container the parser reads sequentially before `<body>`. Its order decides when the browser discovers critical resources, when CSSOM is ready, when parser-blocking scripts halt discovery, and therefore when first paint can happen. It is a loading-order decision, not cosmetic.

**Why it matters.** CSS is render-blocking; a synchronous script in `<head>` blocks HTML parsing and delays discovery of later CSS, images, and fonts. Fonts are discovered only after the CSS that declares `@font-face` is fetched and parsed. Putting metadata, preloads, styles, and deferred scripts in the right order shortens the critical path and reduces FOUC/FOUT and layout shift.

**Recommended order.**

|#|Element|Why here|
|-|-|-|
|1|`<meta charset="utf-8">`|Parser must know the encoding before decoding; must be within the first 1024 bytes|
|2|`<base href>` (if used)|Changes resolution of every relative URL after it|
|3|`<meta name="viewport" content="width=device-width, initial-scale=1">`|Mobile layout before content; never disable zoom|
|4|`<title>…</title>`|Tab label, bookmarks, SR announcement, SEO|
|5|description, canonical, robots, Open Graph/Twitter|Non-rendering metadata; order among them is not critical|
|6|`preconnect` / `dns-prefetch`|Start DNS/TLS early for critical origins|
|7|`preload` (critical font, LCP image)|Start the fetch before CSS or the body discovers it|
|8|critical `<style>` + `<link rel="stylesheet">`|Render-blocking; keep critical CSS small, defer the rest|
|9|`<script defer src>` / `<script type="module">`|Early discovery without parser blocking; executes after parse|
|10|favicon, manifest, theme-color, JSON-LD|Identity and polish; not render-critical|

**How it works.** The browser's preload scanner can find resources early, but only those present in the markup it has scanned. A parser-blocking `<script>` stops the main parser; a render-blocking stylesheet gates first paint; `@import` inside CSS creates a serial fetch chain; a font declared only in CSS is not requested until that CSS is parsed. The order above keeps the LCP image, critical font, and CSS on the shortest path, and pushes scripts to `defer` or `type="module"` so they never block discovery.

**Apply.**

```html
<!doctype html>
<html lang="en">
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
  <body>…</body>
</html>
```

Keep inline critical CSS small and before the external stylesheet. A tiny inline theme script is the one exception for `<head>`: it must run before paint to avoid a light/dark flash. Do not use `@import` for critical CSS. Preload only what the first viewport actually uses.

**Verify.** In DevTools → Network/Performance: the LCP image and critical font should start at or before the stylesheet request; no long parser-blocking script in `<head>`; no `@import` chain; no unused preload warnings. Check `document.characterSet === "UTF-8"`, `document.title`, and the viewport meta. Lighthouse "Render-blocking resources" and "Preload key requests" audits should be clean. Test with cache disabled and mobile throttling.

**Fails.** Font preload after the stylesheet that requests it → font discovered late, fallback paints, text shifts. Sync `<script>` in `<head>` before CSS → parser blocked, later resources discovered late, blank first paint. `@import` in CSS → serial fetch chain. Charset missing or after 1024 bytes → mojibake or re-parse. Viewport meta late or in `<body>` → mobile reflow. Preload without `as`, or font preload without `crossorigin` → wasted preload or double fetch. Over-preloading → bandwidth contention. `<base>` after URL-bearing elements → wrong URL resolution. CSP `<meta>` after scripts → policy does not apply retroactively.

**Misconceptions.** Head order does not fix slow TTFB; it only shortens the client-side discovery path. Preload is not "fetch everything early" — over-preloading competes with the LCP resource. `defer` scripts do not block parsing, but they still run on the main thread and can delay interactivity. Description and social metadata do not affect rendering; their relative order is not critical. Putting scripts at the end of `<body>` is also valid; `defer` in `<head>` is usually better for early discovery.

|Head order does|Head order does not|
|-|-|
|control discovery order of critical resources|fix server response time (TTFB)|
|delay or unblock first paint via CSS/JS placement|make a slow font fast|
|let the preload scanner start fonts/LCP earlier|replace image/font compression or caching|
|keep charset/viewport/title correct and early|replace `<meta charset>` with doctype|

**Sources.** [WHATWG HTML: the `head` element](https://html.spec.whatwg.org/multipage/semantics.html#the-head-element); [WHATWG HTML: `meta` charset (1024-byte rule)](https://html.spec.whatwg.org/multipage/semantics.html#charset); [MDN `rel=preload`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/preload); [web.dev: Preload critical assets](https://web.dev/articles/preload-critical-assets); [MDN `defer`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script#defer).

**Related.** `HTML.01.01` doctype; `HTML.01.04` viewport meta; `HTML.01.06` title element; `HTML.04.05` loading and fetchpriority; `HTML.06.01` title and description; `HTML.06.04` Open Graph; `WEB.04.03` render-blocking resources; `WEB.04.07` critical rendering path; `PERF` §2 loading strategy; `PERF` §4 fonts and images.

### Deep note — `HTML.01.04` Viewport meta

**What it is.** `<meta name="viewport">` is metadata that configures the **mobile layout viewport**. It is not a CSS rule and it has no effect on desktop browsers. Its `content` attribute is a comma-separated list of key-value pairs; the two that matter for correctness are `width=device-width` and `initial-scale=1`. Without the tag, mobile browsers use a default layout viewport (historically around 980 CSS px) and scale it down to fit the screen, so a desktop-width layout is shrunk instead of reflowed.

**Why it matters.** A missing viewport produces the classic "tiny desktop site" on a phone: unreadable text, tap targets too small, media queries firing at desktop widths, and horizontal scrolling. The tag is also an accessibility contract. Blocking zoom with `maximum-scale=1` or `user-scalable=no` conflicts with WCAG 1.4.4 Resize Text and 1.4.10 Reflow; people with low vision must be able to zoom. Modern mobile browsers increasingly ignore zoom-blocking for exactly that reason.

**How it works.** Mobile browsers have two viewports: the **layout viewport** that CSS lays out into, and the **visual viewport** the user actually sees, including pinch zoom. `width=device-width` sets the layout viewport to the device width in CSS pixels; `initial-scale=1` sets the initial zoom to 1:1. `viewport-fit=cover` extends the page into notched areas; combine it with `env(safe-area-inset-*)` so content is not clipped. `interactive-widget=resizes-content` is a newer hint for how the virtual keyboard affects the viewport; behavior varies, so test it rather than depend on it. Multiple viewport tags can conflict; keep one. The meta must be in `<head>`, before the content it affects.

**Apply.**

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

For edge-to-edge layouts:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
.page {
  padding-inline: env(safe-area-inset-left) env(safe-area-inset-right);
}
```

Never block zoom:

```html
<!-- Do not do this -->
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
```

Use responsive CSS rather than a fixed `width=` value, and test at 320 CSS px. For full-height mobile layouts, prefer `100dvh`/`100svh` over `100vh`, because browser chrome changes the visible height.

**Verify.** In DevTools device mode, the layout width should match the device width, not 980 px. `window.innerWidth` should be close to the device's CSS width. Pinch zoom must work. Test portrait and landscape at 320 px and on a real device; rotate the device; confirm media queries fire at the expected widths. Lighthouse has a viewport audit, but manual zoom testing is still required.

**Fails.** Missing viewport → 980 px zoomed-out layout. `maximum-scale=1` or `user-scalable=no` → zoom blocked. A fixed `width=1024` → horizontal scrolling on phones. Duplicate viewport tags → unpredictable behavior. Viewport meta in `<body>` or added late by JavaScript → mobile reflow. `viewport-fit=cover` without safe-area handling → content under notches. `100vh` full-height layouts → content hidden behind mobile browser chrome. Testing only on a desktop with a narrow window → mobile defaults are never exercised.

**Misconceptions.** The viewport meta does not make a site responsive; it sets the canvas, while CSS still has to adapt. `user-scalable=no` is not a harmless design choice; it is an accessibility failure. The tag does not affect desktop browsers. `width=device-width` uses CSS pixels, not physical pixels. A single viewport tag in `<head>` is the contract; adding another in the body does not help.

**Sources.** [MDN viewport meta](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport); [web.dev: Responsive web design basics](https://web.dev/articles/responsive-web-design-basics); [WCAG 1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html); [WCAG 1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html); [MDN `env()`](https://developer.mozilla.org/en-US/docs/Web/CSS/env).

**Related.** `HTML.01.03` head order; `HTML.04.02` width and height attributes; `WEB.04.07` critical rendering path; `13` §2 semantics.

### Deep note — `HTML.01.05` One h1

**What it is.** `<h1>` is the document's top-level heading: the visible one-line answer to "what is this page about?" It is not a font-size utility. `h1`–`h6` encode section depth, and that depth is what assistive technology exposes. The HTML outline algorithm — where `<section>` nesting would generate heading levels automatically — was never implemented by browsers or screen readers, so explicit levels are the only structure that exists in practice.

**Why it matters.** Headings are the primary navigation model for screen-reader users: NVDA and JAWS move with `H`/`Shift+H` and list headings, VoiceOver uses the Rotor, and reader modes and AI summarizers extract headings to understand the page. One `h1` gives the page a clear subject and a reliable starting point. Six `h1`s from reused cards, skipped levels, or headings chosen for their font size turn that navigation into noise. The `h1` also anchors the content hierarchy and gives tests and reader modes a stable heading, separate from the `<title>` metadata.

**How it works.** The accessible heading level comes from the element (`h1` = level 1, `h2` = level 2, and so on) or from `role="heading"` plus `aria-level` for custom widgets. Sectioning elements do not change levels: an `h2` inside a `<section>` is still an `h2`. CSS controls size and weight; the tag controls structure. The spec technically allows multiple `h1`s, but practical accessibility guidance and common audits favor one per page; the page owns the `h1`, and components should not emit one. A visually hidden heading (clip-based) still counts; `display: none` removes it from the accessibility tree.

**Apply.**

```html
<main id="main">
  <h1>Pricing</h1>

  <section aria-labelledby="plans-heading">
    <h2 id="plans-heading">Plans</h2>
    <h3>Starter</h3>
    <h3>Team</h3>
  </section>

  <section aria-labelledby="faq-heading">
    <h2 id="faq-heading">FAQ</h2>
  </section>
</main>
```

Rules:

- One `h1` per page, matching the page purpose.
- `h2` for major sections, `h3` for subsections; never skip a level.
- Style with CSS; do not pick `h4` because it "looks right."
- Keep page chrome and card components from emitting `h1`; pass a level or render a plain heading.
- In SPAs, update the `h1` with the route content and move focus to it or to `main`.
- Use `aria-labelledby` when a section has a visible heading.

**Verify.** `document.querySelectorAll("h1").length` should be 1. axe rules `page-has-heading-one` and `heading-order` should pass. Open the screen reader's heading list and confirm one `h1` and logical nesting. Validate the HTML. Add a per-route test if the app renders headings dynamically.

**Fails.** Six `h1`s from reused card components → no single page subject. `h4` chosen for its size → wrong structure and skipped levels. Skipped levels (`h1` → `h4`) → missing structure implied. No `h1` → heading navigation has no starting point. Headings used only for styling → semantic noise. Duplicate desktop and mobile copies → duplicate headings and landmarks. Relying on the outline algorithm → it does not exist in browsers. A modal or card with its own `h1` → multiple page subjects.

**Misconceptions.** "The spec requires exactly one `h1`." It allows multiple; one is the practical accessibility convention, not a parser rule. "The `h1` automatically names the `main` landmark." It does not; `main` is a separate landmark. "Nesting in `<section>` creates heading levels." The outline algorithm was never shipped. "Headings are only an SEO tactic." They are primarily structure for assistive technology and reader modes. "Use the heading level that looks right." Use the level that matches the structure, then style it.

**Sources.** [WHATWG HTML: headings](https://html.spec.whatwg.org/multipage/sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements); [WAI Tutorials: Headings](https://www.w3.org/WAI/tutorials/page-structure/headings/); [WCAG 1.3.1 Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html); [WCAG 2.4.6 Headings and Labels](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html); [axe `page-has-heading-one`](https://dequeuniversity.com/rules/axe/4.10/page-has-heading-one); [axe `heading-order`](https://dequeuniversity.com/rules/axe/4.10/heading-order).

**Related.** `HTML.01.06` title element; `HTML.02.05` heading hierarchy; `HTML.02.06` landmark completeness; `A11Y.02.04` landmarks and headings; `13` §2 semantics.

### Deep note — `HTML.01.06` title element

**What it is.** `<title>` is the document's name. It lives in `<head>`, is text-only, and appears in the browser tab, bookmarks, history, search results, link previews, and the screen reader's initial page announcement. It is exposed as `document.title`. There is exactly one per document.

**Why it matters.** The title is often the first and only thing a user sees before opening the page. In a crowded tab bar it is the only identifier; in bookmarks and history it is the label people search later; in a search result it is the click-through headline; for a screen reader it is the first announcement. A page titled "App" on every route is effectively nameless.

**How it works.** Browsers read the title from the document and update the tab when `document.title` changes. Search engines use it as a strong signal for the result title, though they may rewrite it. Long titles are truncated in tabs and results; front-load the unique part. The title is metadata, not page content: it is not rendered in the body and does not replace the `h1`. Markup inside `<title>` is text, not parsed elements. In a single-page app, setting the title once in `index.html` leaves every route with the same name; update it on every navigation.

**Apply.**

```html
<title>Pricing — Northwind</title>
```

Pattern:

```text
Primary thing — Product
```

| Page | Title |
|-|-|
|Home|`Northwind — Inventory for small teams`|
|Pricing|`Pricing — Northwind`|
|Docs article|`Container queries — Northwind Docs`|
|404|`Page not found — Northwind`|

In a SPA:

```js
document.title = `${pageTitle} — Northwind`;
```

Keep it unique, descriptive, and roughly 50–60 characters. Localize it with the page. Set it server-side for the initial response and update it on route changes; announce the route separately, because a title change alone is not reliably announced by every screen reader.

**Verify.** `document.title` must be unique, descriptive, and match the route. Add per-route tests. Check the tab, a bookmark, and the browser history. Lighthouse's SEO audit checks for a title. Use a search preview tool to see truncation. Run a screen reader page-load check.

**Fails.** Every tab reads "App" → indistinguishable tabs. Title not updated on SPA navigation → stale label. Empty or missing title → untitled page. Duplicate titles → confusing bookmarks and history. Keyword stuffing → poor search snippets. Title set only by client JavaScript after load → crawlers and first paint see nothing. Missing titles on error pages → "Page not found" looks broken. Titles longer than the visible limit → the unique part is truncated.

**Misconceptions.** "The title is the `h1`." They are separate: `h1` is page content, `title` is metadata. "Google always uses your title verbatim." It may rewrite it. "The title does not matter for accessibility." It is the first announcement and the tab label. "Set it once in `index.html`." SPAs need per-route updates. "Longer titles rank better." Relevance and clarity matter more than length.

**Sources.** [WHATWG HTML: the `title` element](https://html.spec.whatwg.org/multipage/semantics.html#the-title-element); [MDN `<title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/title); [WCAG 2.4.2 Page Titled](https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html); [Google: title links](https://developers.google.com/search/docs/appearance/title-link); [MDN `document.title`](https://developer.mozilla.org/en-US/docs/Web/API/Document/title).

**Related.** `HTML.01.05` one h1; `HTML.06.01` title and description; `HTML.06.04` Open Graph; `A11Y.03.08` focus on route change; `13` §2 semantics.

### Deep note — `HTML.01.07` Favicon and manifest

**What it is.** The favicon is the small icon shown in tabs, bookmarks, history, and home screens. The web app manifest is a JSON file that describes the app's name, icons, colors, start URL, and display mode for installation. `theme-color` colors the browser UI on mobile. None of these are render-critical; they are identity and polish.

**Why it matters.** A missing favicon shows a broken-image icon in every tab. A missing manifest means no install prompt and no proper home-screen icon. Together they make the product feel finished and recognizable across browser chrome, bookmarks, and the operating system. They are P2 because they do not affect layout or first paint, but they are visible everywhere the page is represented outside its own viewport.

**How it works.** `rel="icon"` points to the tab icon. SVG favicons scale cleanly; PNG fallbacks cover contexts that do not use SVG. `apple-touch-icon` (180×180) is used on iOS home screens. The manifest supplies `name`, `short_name`, `start_url`, `display`, `background_color`, `theme_color`, and `icons`; installability checks look for suitable 192 px and 512 px icons. A `maskable` icon keeps important content inside the safe zone so Android can crop it into different shapes. `theme-color` tints the browser UI. Favicons are aggressively cached; change the filename when the icon changes.

**Apply.**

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

Place these after critical resources in `<head>`; they are not on the critical path. Provide a dark-mode icon with `media="(prefers-color-scheme: dark)"` if the brand needs it. Keep icons square and verify the manifest path returns 200.

**Verify.** DevTools → Application → Manifest should show no errors and load every icon. Lighthouse installability/PWA checks should pass where relevant. The tab and bookmarks should show the icon. Test "Add to Home Screen" on iOS and Android. Check the network tab for 200 responses and cache-bust the favicon when it changes.

**Fails.** Missing favicon → broken-image icon in every tab. Missing manifest → no install prompt. Wrong icon sizes → blurry or missing icons. No maskable icon → cropped or ugly Android icon. `theme-color` mismatch → jarring browser UI. Favicon cached forever → updates never appear. Wrong manifest path or a 404 → installability fails. Non-square icons → distortion. Relying on SVG alone → older iOS contexts may not use it; provide a PNG fallback.

**Misconceptions.** "The favicon must be `favicon.ico`." Modern browsers accept SVG and PNG; `.ico` is a legacy fallback, not a requirement. "Every site needs a manifest." Only sites that want installability or a home-screen identity need one. "These files are performance-critical." They are polish; place them after the critical path. "One PNG is enough." Provide the sizes and formats the platforms actually use. "SVG works everywhere." Provide a PNG fallback.

**Sources.** [web.dev: Add a web app manifest](https://web.dev/articles/add-manifest); [MDN `rel` — icon](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel#icon); [W3C Web App Manifest](https://www.w3.org/TR/appmanifest/); [web.dev: Install criteria](https://web.dev/articles/install-criteria); [Apple: App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons).

**Related.** `HTML.01.03` head order; `HTML.01.06` title element; `HTML.06.04` Open Graph.

### Deep note — `HTML.01.08` Comments and hidden content

**What it is.** HTML comments (`<!-- … -->`) are nodes in the source and DOM. "Hidden content" is markup that exists but should not render or be interacted with. The mechanisms are not interchangeable: `hidden`, `hidden="until-found"`, `inert`, `<template>`, `display: none`, `aria-hidden="true"`, and off-screen/transparent positioning differ in rendering, focus, and the accessibility tree.

**Why it matters.** Commented markup still ships. It is visible in View Source, in the network response, and to scrapers and AI agents. It can expose secrets, internal notes, stale copy, personal data, and large dead blocks. Hidden content is also an accessibility and focus problem: a closed off-canvas menu hidden only with `opacity: 0` or `transform` remains focusable and can appear twice in the landmark list. Hiding content is not a security boundary, and it is not a reliable way to keep content out of search indexes.

**How it works.**

|Mechanism|Rendered?|In accessibility tree?|Focusable?|Use for|
|-|-|-|-|-|
|`<!-- comment -->`|No|No|No|Build-time notes only; strip in production|
|`<template>`|No|No|No|Runtime markup cloned by JavaScript|
|`hidden`|No|No|No|Content that should not render until revealed|
|`hidden="until-found"`|No, until found|No until revealed|No until revealed|Collapsible content that must remain findable|
|`inert`|Yes (visually)|No|No|Off-canvas/background content that must not be interacted with|
|`display: none`|No|No|No|Visual hiding; not a semantic contract|
|`aria-hidden="true"`|Yes|No|Yes, unless also removed|Hiding decorative content from AT; never on focusable content|
|`opacity: 0` / off-screen|Yes|Often yes|Often yes|Do not use for closed menus|

`hidden` is a semantic attribute, but CSS `display` can override it; do not fight it with `display: block` unless you intend to reveal the content. `hidden="until-found"` keeps content out of rendering but lets browser Find and fragment navigation reveal it. `inert` removes content from the tab order and the accessibility tree while keeping layout. `<template>` content is stored in a separate `DocumentFragment` and is inert until cloned into the document.

**Apply.**

- Strip HTML comments in the production build. Keep license/legal comments only when required, and document why.
- Never put secrets, tokens, or PII in comments.
- Use `<template>` for runtime markup.
- Use `hidden` or `inert` for UI state, not CSS-only tricks.
- Use `hidden="until-found"` for collapsible content that must remain findable.
- Audit commented-out blocks and delete them; version control is the archive.

```html
<template id="row-template">
  <tr><td></td><td></td></tr>
</template>

<div hidden>Not shown until revealed</div>

<div inert>Visible but not focusable or announced</div>
```

**Verify.** View the built page's source and search for `<!--`; run a secret scanner on deployed HTML and JS. Check the accessibility tree and tab order for closed menus. Test `hidden="until-found"` with Ctrl+F and fragment links. Run axe/Lighthouse for focusable hidden content.

**Fails.** Secrets or stale copy in comments → exposed in source. Huge commented-out blocks → bloated responses. `aria-hidden="true"` on content with focusable links → focus escapes and AT is confused. Off-canvas menus hidden only with `opacity: 0` or `transform` → duplicate landmarks and focusable hidden links. CSS overriding `hidden` → content appears unexpectedly. Expecting `<template>` content to render → it does not. Relying on hiding to keep content out of search indexes → hidden text can still be indexed and may be treated as spam.

**Misconceptions.** "Comments are private." They ship to the client. "`hidden` means inaccessible." It removes rendering and the accessibility tree, but CSS can override it. "`aria-hidden` hides visually." It only hides from assistive technology. "`<template>` renders its content." It does not; it is inert until cloned. "`display: none` is enough for closed menus." It removes content from both rendering and the accessibility tree, which is fine for a closed menu, but focus management and duplicate landmarks still need care. "Hidden content cannot be indexed." It can; hiding is not a guarantee.

**Sources.** [WHATWG HTML: `hidden`](https://html.spec.whatwg.org/multipage/interaction.html#the-hidden-attribute); [WHATWG HTML: `template`](https://html.spec.whatwg.org/multipage/scripting.html#the-template-element); [WHATWG HTML: `inert`](https://html.spec.whatwg.org/multipage/interaction.html#inert); [MDN `hidden`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/hidden); [MDN `<template>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/template); [MDN `inert`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inert); [Google: hidden text and links](https://developers.google.com/search/docs/essentials/spam-policies#hidden-text-and-links).

**Related.** `HTML.01.03` head order; `HTML.02.01` header/nav/main/footer; `A11Y.03.08` focus on route change; `13` §2 semantics.

## §2 Semantic elements \& landmark structure — 10

* `HTML.02.01` **header/nav/main/footer** \[P0] · Why: creates landmarks that screen-reader users jump between. Apply: one `main`, `nav` per navigation block, `header`/`footer` scoped to section or page. Fails: every screen is a soup of divs with no jump targets.
* `HTML.02.02` **section vs div** \[P1] · Why: `section` implies a named region in the outline. Apply: `section` with a heading, `div` for pure styling wrappers. Fails: anonymous sections announced with no name.
* `HTML.02.03` **article** \[P1] · Why: marks content that stands alone and is distributable. Apply: posts, comments, cards with their own heading. Fails: a whole page wrapped in `article` for SEO.
* `HTML.02.04` **aside** \[P2] · Why: separates complementary content. Apply: related links, ads, pull quotes; it is not a generic sidebar. Fails: critical navigation hidden in `aside`.
* `HTML.02.05` **Heading hierarchy** \[P0] · Why: the primary navigation model for assistive tech. Apply: levels reflect structure, not font size; never skip. Fails: h4 used because it "looks right".
* `HTML.02.06` **Landmark completeness** \[P1] · Why: lets users skip repeated chrome. Apply: header, nav, main, footer, plus `search` and `form` where relevant. Fails: no skip link and 40 tab stops before content.
* `HTML.02.07` **button vs link** \[P0] · Why: semantics define activation and expectation. Apply: `button` for actions, `a href` for navigation; never a clickable div. Fails: middle-click cannot open a "link".
* `HTML.02.08` **Lists for lists** \[P1] · Why: announces item count and grouping. Apply: `ul`/`ol` for nav, features, steps; reset styling rather than swapping tags. Fails: SR reads "features" with no item count.
* `HTML.02.09` **figure and figcaption** \[P2] · Why: binds media to its description. Apply: charts, diagrams, code samples, images with captions. Fails: caption text orphaned from the image it describes.
* `HTML.02.10` **details/summary** \[P1] · Why: native disclosure with keyboard and SR support. Apply: FAQ and progressive disclosure; style the marker, do not rebuild it with divs. Fails: custom accordion missing `aria-expanded` and arrow keys.



## §3 Forms \& input types — 10

* `HTML.03.01` **label association** \[P0] · Why: the accessible name and click target. Apply: `<label for>` or wrapping label; never placeholder-as-label. Fails: field announced as "edit text, blank".
* `HTML.03.02` **Input type selection** \[P0] · Why: changes mobile keyboards and validation. Apply: `email`, `tel`, `url`, `number`, `date`, `search`, `password`. Fails: numeric keyboard absent, user types letters into a quantity.
* `HTML.03.03` **autocomplete tokens** \[P1] · Why: enables browser and password-manager fill. Apply: `name`, `email`, `tel`, `street-address`, `cc-number`, `one-time-code`, `current-password`. Fails: users retype long addresses on mobile.
* `HTML.03.04` **inputmode** \[P1] · Why: keyboard layout without changing validation. Apply: `inputmode="numeric"` for OTP, `decimal` for money. Fails: full QWERTY for a 6-digit code.
* `HTML.03.05` **Native validation** \[P1] · Why: free, accessible, and instant. Apply: `required`, `minlength`, `pattern`, `min/max`, plus server validation; style `:invalid` carefully. Fails: validation only after submit with no field marking.
* `HTML.03.06` **Fieldset and legend** \[P1] · Why: groups related controls with a name. Apply: radio groups, address blocks, checkbox sets. Fails: SR announces ten radios with no group context.
* `HTML.03.07` **Error message wiring** \[P0] · Why: errors must be announced and associated. Apply: `aria-describedby` to the message, `aria-invalid="true"`, visible text next to the field. Fails: red border only, no explanation, no announcement.
* `HTML.03.08` **Required vs optional** \[P1] · Why: reduces abandonment. Apply: mark the minority state; `required` + `aria-required`; explain before the form. Fails: every field starred and no legend.
* `HTML.03.09` **Novalidate** \[P2] · Why: required when using custom validation UI. Apply: `novalidate` on the form, then implement messages yourself. Fails: native bubble plus custom error shown together.
* `HTML.03.10` **Form submission semantics** \[P1] · Why: Enter key and autofill depend on it. Apply: real `<form>` with a submit button, not a div with onClick; `method` and `action` set. Fails: Enter does nothing; password manager will not save.

**Detailed explanation:** `HTML.03.01` label association — see the deep note below.

### Deep note — `HTML.03.01` label association

**What it is.** `<label>` is the native HTML element that gives a labelable form control its accessible name and forwards pointer activation to it. It is a host-language naming mechanism, not a caption that happens to sit nearby. When a label is associated with a control, three things happen: the browser computes the control's accessible name from the label's text; clicking or tapping the label focuses or activates the control; and the browser exposes the label/control relationship to assistive technology.

A label hidden with a clip-based utility still names the control; one hidden with `display: none`, `visibility: hidden`, or `aria-hidden="true"` does not. `opacity: 0` keeps the text in the accessibility tree, but it still occupies layout. A placeholder can be visible and still not be a label. That contrast is the whole article in miniature.

**In the accessibility tree.** The label is not a separate tab stop or landmark. Its text is used to compute the control's accessible name, and the relationship is exposed through platform APIs. The control can expose a role (textbox, checkbox, combobox), a name (from the label), a description (from `aria-describedby`), and a state (required, checked, invalid, disabled). UIA exposes `LabeledBy`; IAccessible2 and ATK expose label and labelled-by relations. That is why a properly hidden label still works, and why a visible placeholder still leaves the name weak.

**Labelable elements.** Only these participate:

- `button`
- `input`, except `type="hidden"`
- `meter`
- `output`
- `progress`
- `select`
- `textarea`
- form-associated custom elements

A `div role="textbox"`, an `a`, or an autonomous custom element that is not form-associated is not labelable. `<label for="...">` has no effect on them. That is why a custom widget needs `aria-labelledby`, `aria-label`, or a form-associated custom element with `ElementInternals`.

**What it is not.** A label is not a visual hint, a placeholder, a tooltip, a submit key, a validation rule, or a group heading. Those are different mechanisms with different jobs:

| It is not… | Because |
|---|---|
| A placeholder | A placeholder is a hint that disappears; HTML says it should not be used as an alternative to a label. |
| A description | Hints and errors belong in `aria-describedby`, not in the name. |
| A group label | `fieldset` + `legend` names a set of controls. |
| The submitted key | The `name` attribute decides what the server receives. |
| A validation rule | `required`, `pattern`, `min`, `max`, and server validation do that. |
| A click handler | It forwards activation; it does not define custom behavior. |

**Why it matters.** A label is the difference between a form that can be operated and one that can only be guessed at.

| User group | Without a label | With a label |
|---|---|---|
| Screen reader | “Edit text, blank” — the user knows the control type but not what to type. | “Work email, edit text, required.” |
| Voice control | “Click Work email” can fail when the accessible name differs from the visible text. | The visible label is part of the name, so the command matches. |
| Touch and motor | The checkbox or radio is a tiny target. | The whole label is clickable, enlarging the target. |
| Cognitive and learning | The placeholder disappears as soon as typing starts. | A persistent label remains before, during, and after typing. |
| Low vision | Default placeholder styling often has low contrast. | Label text can meet normal contrast and survive zoom. |
| Autofill and password managers | The browser has less signal to identify the field. | A clear label plus `autocomplete` can improve recognition and saving. |
| Product | More errors, corrections, abandonment, and support requests. | Faster completion and fewer failed submissions. |
| Team | Tests depend on fragile CSS selectors. | The accessible name is a stable selector: `getByLabel("Work email")`. |

The relevant WCAG criteria are 1.3.1 Info and Relationships (A), 2.4.6 Headings and Labels (AA), 2.5.3 Label in Name (A), 3.3.2 Labels or Instructions (A), 4.1.2 Name, Role, Value (A), 2.5.8 Target Size (Minimum) (AA), and 1.4.3 Contrast (Minimum) (AA). Accessibility is also an enforcement surface: WCAG 2.2 AA is the common target, the European Accessibility Act applies from June 2025, and the ADA Title II rule references WCAG 2.1 AA.

The concrete difference is small in characters and enormous in use:

> Before: “Edit text, blank.”
>
> After: “Work email, edit text, required. We will only use this for receipts.”

The second announcement gives the name, the state, and the purpose. The first gives almost nothing.

**How it helps.** The benefit is easiest to see as a set of scenarios:

| Scenario | Without label association | With label association |
|---|---|---|
| A screen-reader user tabs into the field | “Edit text, blank.” | “Work email, edit text, required.” |
| A voice-control user says the visible label | The command may not match the accessible name. | The visible label is contained in the name; the command works. |
| A motor-impaired user taps a checkbox | The 13px box is the only target. | The whole label is the target. |
| A cognitive user starts typing | The placeholder disappears; the field has no visible name. | The label remains. |
| A low-vision user zooms | The placeholder may clip or lose contrast. | The label wraps and remains readable. |
| The browser autofills | Weaker recognition; more retyping. | Clearer field identity; better fill and save. |
| An engineer writes a test | A fragile CSS selector. | `getByLabel("Work email")` or `getByRole("textbox", { name: "Work email" })`. |
| An auditor runs axe or Lighthouse | “Form elements do not have associated labels.” | The rule passes; the name is present in the accessibility tree. |

The practical outcome is not cosmetic. A named control can reduce completion time, error rate, correction work, abandonment, and support load, while improving autofill, voice control, and test stability.

**The difference matrix.** These strings have different jobs. Collapsing them is the root cause of most form-labeling bugs.

| Concept | Question it answers | Mechanism | Announced as name? | Visible? | Persistent? | Submitted? | Use when |
|---|---|---|---|---|---|---|---|
| `<label>` | What is this field? | `<label for>` or wrapping label | Yes, native | Yes | Yes | No | There is visible label text |
| `placeholder` | What might I type? | `placeholder` | Last-resort fallback; inconsistent | Until typing | No | No | An example format, never the name |
| `aria-label` | What is this control? | Attribute string | Yes; overrides the native label | Usually no | Yes | No | An icon-only control with no visible text |
| `aria-labelledby` | What is this control? | ID references | Yes; overrides other names | Can reference visible text | Depends | No | The name must be composed from existing visible elements |
| `title` | What is this, on hover? | Attribute | Last-resort fallback | Tooltip only | No | No | Supplementary tooltip, never the only name |
| `aria-describedby` | What else should I know? | ID references | No; description | Usually visible | Yes | No | Hints, format, errors |
| `aria-description` | What else should I know? | Attribute string | No; description | No | Yes | No | An invisible description when no visible hint exists |
| `aria-placeholder` | What might I type? | Attribute | Last-resort fallback | Author-rendered | No | No | A hint for a custom widget; do not rely on it as the name |
| `<legend>` | What is this group? | `fieldset` + `legend` | Group name, not each control | Yes | Yes | No | Radio groups, checkbox sets, address blocks |
| `name` | What key is submitted? | Form control attribute | No | No | n/a | Yes | Every control whose value the server needs |

The practical precedence for a text-like input is:

```text
aria-labelledby > aria-label > <label> > title > placeholder > aria-placeholder > no name
```

Some cautions. First, this order is for text-like inputs; HTML-AAM varies by element type. Second, `placeholder` being a fallback does not make it a label. It is a hint that happens to be usable as a last resort, inconsistently, when nothing better exists. `aria-placeholder` is a hint by design, but HTML-AAM uses it as a last-resort name for text-like inputs after `placeholder`; it should still never replace a visible label. `aria-description` and `aria-errormessage` are newer than the native label and `aria-describedby`; support varies by browser and assistive technology, so prefer visible text plus `aria-describedby` when the description is important.

**Explicit vs implicit association.** There are two legal ways to connect a label to a control, and one combined form.

| | Explicit `<label for>` | Wrapping `<label>` |
|---|---|---|
| Association | `for` matches the control's `id` | First labelable descendant |
| ID required | Yes | No |
| Best for | Most forms, design systems, testing | Checkboxes, radios, simple markup |
| Compatibility | Strong and predictable | Widely supported; explicit is safer |
| Styling | Label and control can be separate | Label wraps both; layout can be harder |
| Failure mode | Wrong or duplicate `id` | Accidental first labelable descendant |
| Recommendation | The default | Use when it improves the hit area or avoids ID plumbing |

A label may also have `for` and contain the control, as long as `for` points to that same control:

```html
<label for="email">
  Work email
  <input id="email" name="email" type="email">
</label>
```

That combined form gives maximum compatibility.

**How association works.** The algorithm is small, but the edge cases are not.

*Explicit association.* If `for` is present, the browser finds the first element in tree order whose `id` equals the `for` value. If that element is labelable, it becomes the label's **labeled control**. If it is not labelable, the label has no control.

- `for` takes a single ID, not a space-separated list. `aria-labelledby` is the attribute that accepts multiple IDs.
- The value is an ID, not a URL fragment. Do not write `for="#email"`.
- IDs are case-sensitive, so `for="Email"` does not match `id="email"`.
- `for=""` finds no control and does not fall back to a nested control.
- Duplicate IDs make the association unreliable; the first matching element wins. This is the classic repeated-component bug.
- The control can be anywhere in the same tree; it does not need to be near the label.

*Implicit association.* If `for` is absent, the first labelable descendant becomes the control:

```html
<label>
  Work email
  <input name="email" type="email">
</label>
```

If the label contains a `<button>` before the input, the button becomes the control; the input is then a second labelable descendant, which violates the content model. That is one reason explicit association is the safer default in component libraries.

*Multiple labels.* Multiple labels can point to the same control. The accessible name is computed from their text alternatives in tree order, joined with spaces. It is legal but usually worse UX: one visible label is clearer, and a second label often belongs in a description or a separate link.

*Same tree only.* The label and control must be in the same tree. A light-DOM label cannot associate with an input inside a shadow root, and a label cannot cross an iframe boundary. This is the main reason design systems need a deliberate custom-element strategy instead of assuming `for` works everywhere.

*Content model.* A label's content is phrasing content. It must not contain another `label`, and it must not contain labelable elements other than its labeled control. A heading is flow content, not phrasing content, so it is invalid inside a label; it also adds its text to the control's name and remains a heading in the accessibility tree, polluting heading navigation. Links are phrasing content, but they are still a bad idea: the spec suppresses label activation when the click target is interactive, so the link works, but its text still joins the control's accessible name and the combined target is ambiguous. A button is labelable, so it is only valid inside a label when it is the labeled control—and labeling a button is discouraged.

*DOM API.* The association is inspectable:

```js
const input = document.querySelector("#email");
input.labels;                 // NodeList of associated label elements
input.labels[0].control;      // the input
input.labels[0].htmlFor;      // "email"
```

`label.control` returns the labeled control or `null`. `label.form` returns that control's form owner, or `null`. `input.labels` returns the labels associated with a labelable element. The `for` content attribute is reflected as `htmlFor`.

**How the name is computed.** For a text-like input (`text`, `password`, `number`, `search`, `tel`, `email`, `url`, `textarea`), the HTML-AAM order is:

| Priority | Source | Notes |
|---:|---|---|
| 1 | `aria-labelledby` | ID references; concatenated in order; wins when the references resolve |
| 2 | `aria-label` | Direct string; overrides the native label |
| 3 | associated `<label>` subtree | Multiple labels concatenate in tree order |
| 4 | `title` | Last-resort fallback; tooltip only; not persistent |
| 5 | `placeholder` | Last-resort fallback; inconsistent; disappears on input |
| 6 | `aria-placeholder` | Last-resort fallback after `placeholder` |
| 7 | no name | The field is announced by role and value only |

*What the label text contributes.* The label's text alternative is used, not just its first text node. Markup inside the label contributes its text, including image `alt` text, SVG `<title>` text, and CSS `::before` / `::after` generated text. A nested `aria-label` overrides that descendant's text in the name, so do not put `aria-label` on label children unless you intend to change the control's name. The labeled control's own value is excluded when the control is inside the label, so the user's typed value does not become part of the name. Other embedded controls are different: AccName includes their values, so a checkbox wrapping a textbox can be named “Flash 5 times.”

Helper text inside the label becomes part of the name:

```html
<label for="email">
  Work email
  <small>We will only use this for receipts.</small>
</label>
```

That produces “Work email We will only use this for receipts.” Keep the label to the field name and put hints in a separate element referenced by `aria-describedby`.

*ARIA overrides.* If the field visibly says “Work email” but has `aria-label="Email address"`, the accessible name is “Email address.” That can fail 2.5.3 because the visible label is no longer contained in the name. Use the native label when visible text exists; use `aria-labelledby` when the name must be composed from existing visible elements; use `aria-label` only when there is no visible text, such as an icon-only button.

*Placeholder.* HTML-AAM may use `placeholder` as a last-resort name, but HTML says it should not be used as an alternative to `<label>`. It disappears, has low contrast, cannot wrap in most inputs, and is easily mistaken for a pre-filled value. It is a hint, not a label. Support as a name is inconsistent across browser and assistive-technology combinations.

*Title.* `title` is also a last-resort fallback. It appears as a tooltip on hover, is not reliably shown on touch or keyboard focus, and is not persistent. It cannot carry the label's job.

*Name vs description.* The label is the name. Hints and errors are the description, wired with `aria-describedby`. Do not merge them. A description is announced after the name; it does not replace it.

*Hidden labels and fallbacks.* A label must remain in the accessibility tree to do its job. The hiding method matters:

| Method | In the accessibility tree? | Names the control? | Use |
|---|---|---|---|
| clip / `clip-path` | Yes | Yes | The standard visually hidden utility |
| `opacity: 0` | Yes | Yes | Avoid; it still occupies layout |
| `display: none` | No | No | Do not use on a label that must name a control |
| `visibility: hidden` | No | No | Same |
| `aria-hidden="true"` | No | No | Never put it on the only label |

An associated label that contributes no text—hidden or visible—can also suppress the `title` / `placeholder` fallback. In current Chromium, an empty `<label>` leaves the field with no accessible name even when a `title` is present, so do not rely on those fallbacks to rescue a broken label.

*Worked example.* One visible field, five mechanisms, five computed names:

| Markup | Computed name | Lesson |
|---|---|---|
| `<label for="email">Work email</label>` | “Work email” | The native label is the default. |
| `aria-label="Email address"` | “Email address” | ARIA overrides the visible label; 2.5.3 risk. |
| `aria-labelledby="email-label email-hint"` | “Work email We will only use this for receipts.” | Referenced text concatenates; a hint should be a description, not part of the name. |
| `title="Email"` | “Email” | Fallback only; not persistent. |
| `placeholder="you@company.com"` | “you@company.com” | Last-resort fallback; inconsistent; not a label. |

**Activation and click behavior.** The label itself is not a tab stop. For focusable controls, Tab goes to the control. Clicking or tapping the label forwards the interaction:

- text input → focus
- checkbox or radio → toggle or select
- select → focus or open, depending on platform
- file input → open the file picker
- button → may activate, but labeling a button is discouraged

The HTML specification says the label's activation behavior should match the platform's label behavior, and that activation for events targeted at interactive content descendants of a label must do nothing. That protects the link's click, but it does not protect the name: the link's text still joins the checkbox's accessible name, and the combined target is ambiguous. That is why this is a bad pattern:

```html
<!-- Bad: the link competes with the checkbox target -->
<label for="terms">
  <input id="terms" type="checkbox">
  I agree to the <a href="/terms">Terms</a>
</label>
```

Put the link before or after the control, outside the label.

*Double-fire.* Clicking a label may produce a click on the label and a click on the control. A click handler on both can toggle a checkbox twice. Listen to `change` on the input instead.

*Hidden controls.* `display: none` and `visibility: hidden` remove the control from the accessibility tree and tab order. `aria-hidden="true"` removes it from the accessibility tree but leaves it focusable, which is worse. A label cannot fix either case. If you visually hide a native checkbox to draw a custom one, keep the input focusable, keep it associated with the label, and move the focus ring to the visible box:

```css
.check input:focus-visible + .box {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}
```

*Buttons are a special case.* `button` and button-like inputs are labelable, but their accessible name normally comes from their content, `value`, or `alt`. MDN warns that associating a label with a button input can interfere with how assistive technology parses it. Write the button text; do not label the button.

**What it does not do.** A label is not a substitute for the control's other attributes.

| It does not… | Use instead |
|---|---|
| submit a value | `name` on the control |
| make a field required | `required` / `aria-required` |
| choose a mobile keyboard | `type` / `inputmode` |
| validate input | constraints plus server validation |
| provide format instructions | helper text + `aria-describedby` |
| show an error | visible error text + `aria-describedby` + `aria-invalid` |
| group radio buttons or checkboxes | `fieldset` + `legend` |
| make a `div` a form control | a native control, or ARIA role + keyboard behavior |
| make placeholder text acceptable | a real visible `<label>` |
| guarantee a good label | write a descriptive label (2.4.6) |
| improve SEO directly | nothing; labels are not a ranking factor |

**Edge cases.** These are the cases that break in production:

| Case | What happens | What to do |
|---|---|---|
| Multiple labels | Names concatenate in tree order. | Prefer one label; move the second string to a link or description. |
| `for` plus nested control | Legal if `for` points to the nested control. | Use both for maximum compatibility. |
| `for=""` | No control; no fallback to implicit. | Omit `for` if you want implicit association. |
| Duplicate IDs | First matching element wins; later labels may point to the first field. | Generate unique IDs with `useId` or the framework's ID helper. |
| Shadow DOM | `for` cannot cross the shadow boundary. | Use `aria-labelledby` within the same tree, or `ElementInternals`. |
| Form-associated custom element | Labelable if `formAssociated = true`; `ElementInternals.labels` returns associated labels. | Test with real assistive technology; as of December 2026, Safari/VoiceOver still does not expose the label as the name (WebKit bug 259124). |
| Hidden label | `display: none`, `visibility: hidden`, or `aria-hidden="true"` removes it from the accessibility tree; `opacity: 0` and clip-based utilities keep it. | Use a clip-based visually hidden class. |
| Empty label | The label exists but contributes no text; in Chromium, the `title` / `placeholder` fallback may not rescue the name. | Ensure the label has text; do not rely on a fallback. |
| Heading inside label | Not phrasing content, so invalid inside a label; its text joins the name and it remains in heading navigation. | Use a styled `<span>` or a class on the label. |
| Link or button inside label | The spec suppresses label activation when the click target is interactive, but the link/button text still joins the control's name. | Move it outside the label. |
| Helper text inside label | Becomes part of the accessible name. | Move it outside and use `aria-describedby`. |
| Label for `button` | Labelable, but the button text is the expected name. | Write the button text; do not label it. |
| Label for `output`, `meter`, `progress` | Labelable, but click behavior is limited. | Label for the name; do not expect focus or toggle. |
| `<output>`'s own `for` | The `for` attribute on `<output>` lists the controls that contributed to the result; it is not a label association. | Use `<label for="output-id">` to name the output; use the output's `for` for its contributing controls. |
| Label text from an image | `alt` text contributes to the name. | Prefer real text; translate it. |
| RTL layout | Label position mirrors; association does not. | Mirror the layout, keep the DOM relationship. |
| Floating label | The label may overlap the value or disappear. | Keep a real label associated and visible. |
| Required or optional | `required` exposes the state; a visible cue is still needed. | Mark the minority state; do not rely on color or `*` alone. |
| Error message | Errors are descriptions, not names. | `aria-describedby` + `aria-invalid` + visible text. |

`aria-errormessage` is an alternative for errors, but it is only exposed when `aria-invalid="true"`, and support varies. Prefer `aria-describedby` for broad compatibility today; use `aria-errormessage` only when you can test the actual browser and assistive-technology pair.

**Current and emerging technology.** The core HTML rule is stable. The implementation surface around it is not. As of December 2026, the current engines are Chrome 160, Firefox 162, and Safari 27.x. The core `<label>` behavior is stable across all three; the differences are in custom elements, reflected element references, and customizable `<select>`.

| Area | Current baseline | New or emerging | What it changes for labels |
|---|---|---|---|
| HTML | `<label for>`, wrapping, labelable elements | Customizable `<select>`: `appearance: base-select`, `<selectedcontent>`, select `<button>` | Label the `<select>` itself, not its select button. Test the picker. |
| ARIA reflection | `aria-labelledby` string IDs | `ariaLabelledByElements` and `ElementInternals.ariaLabelledByElements` — Baseline 2025 | Element references without string IDs; useful in component APIs; still not a visible label. Feature-detect for older browsers. |
| Web Components | Form-associated custom elements; `ElementInternals.labels` | `internals.ariaLabel` fallback (overrides the label; mirror its text) | Native label association works in spec, but as of December 2026, Safari/VoiceOver still does not expose the label as the name. Provide a fallback name and test. |
| Frameworks | React `useId`, Vue/Svelte/Angular ID helpers | React 19 forms and actions, server components | IDs must be stable across server and client; labels must render server-side. |
| Testing | axe, Lighthouse, Testing Library | Playwright `getByLabel`, `toHaveAccessibleName`, aria snapshots | The accessible name becomes the stable selector and assertion. |
| Validation styling | `:invalid` | `:user-invalid`, `:user-valid` | Style errors after interaction, not on first paint; keep the label visible. |
| Input modality | Screen readers, voice control | Browser agents, AI assistants, voice-first interfaces | Accessible names are becoming a machine-readable command surface; 2.5.3 matters more, not less. |
| Legal | WCAG 2.2 AA is the common target | European Accessibility Act (June 2025); ADA Title II (WCAG 2.1 AA) | Labels are a procurement and compliance issue, not only a craft issue. |

Three caveats belong in the article. First, `ariaLabelledByElements` is newly Baseline in 2025, not universal; older browsers still need the attribute form or a feature-detection path. Second, a form-associated custom element is labelable, but as of December 2026, Safari/VoiceOver still does not expose the label as the name (WebKit bug 259124); set `internals.ariaLabel` as a fallback and test the actual browser and screen reader. Because that property maps to `aria-label`, it wins over the associated label in the name computation, so mirror the visible label text exactly. Third, customizable `<select>` is progressive enhancement: label the select, not the select button, and verify the picker in each browser.

**Design-system contract.** A component library should make the correct thing the default:

```html
<TextField
  label="Work email"
  hint="We will only use this for receipts."
  error="Enter a valid email address."
  required
/>
```

- `label` is a required prop, not optional.
- `hint` maps to `aria-describedby`, never to the accessible name.
- `error` maps to visible text, `aria-describedby`, and `aria-invalid="true"`.
- `id` is generated once and shared by the label and the control.
- The label is always rendered; if hidden visually, use a clip-based utility, not `display: none`, `visibility: hidden`, or `aria-hidden="true"`.
- Icon-only buttons use `aria-label`, not `<label>`.
- Radio and checkbox groups use `fieldset` + `legend`, plus individual labels.
- Custom controls use `aria-labelledby` or `ElementInternals`, not `label for` on a `div`.
- Tests assert the accessible name, not the DOM text.

React example with a stable ID:

```jsx
const id = useId();

<label htmlFor={id}>Work email</label>
<input id={id} name="email" type="email" />
```

Repeated components need unique IDs. Duplicate IDs mean the second label points at the first field. Framework ID helpers exist to make the server and client render the same value.

**Apply.** Put the label above the control for most forms; it survives narrow screens and zoom better than a left label. Put checkbox and radio labels to the right in left-to-right layouts. Keep the label short, specific, sentence case, and persistent.

Text input with a hint:

```html
<div class="field">
  <label for="email">Work email</label>
  <input
    id="email"
    name="email"
    type="email"
    autocomplete="email"
    required
    aria-describedby="email-help"
  >
  <p id="email-help">We will only use this for receipts.</p>
</div>
```

Checkbox with a wrapping label:

```html
<label class="check">
  <input type="checkbox" name="newsletter">
  <span>Send me product news</span>
</label>
```

Radio group with a group label and individual labels:

```html
<fieldset class="field">
  <legend>Delivery speed</legend>

  <label>
    <input type="radio" name="speed" value="standard" checked>
    Standard — 3–5 days
  </label>

  <label>
    <input type="radio" name="speed" value="express">
    Express — next day
  </label>
</fieldset>
```

The legend names the group; it does not replace the individual labels. Each radio still needs its own label.

Select:

```html
<label for="country">Country</label>
<select id="country" name="country" autocomplete="country">
  <option value="">Choose a country</option>
  <option value="us">United States</option>
</select>
```

With a customizable `<select>`, the label still belongs on the `<select>` element, not on the select button or `<selectedcontent>`. The button is the select's rendering; the select is the control.

File input:

```html
<label class="file-label" for="avatar">Upload a profile photo</label>
<input id="avatar" name="avatar" type="file" accept="image/*">
```

Clicking the label opens the file picker. If you hide the native input to style a custom button, keep it focusable and in the accessibility tree with a clip-based utility; `display: none` removes both. Keep the label associated with the input.

Error wiring:

```html
<label for="card">Card number</label>
<input
  id="card"
  name="card"
  inputmode="numeric"
  autocomplete="cc-number"
  aria-invalid="true"
  aria-describedby="card-error"
>
<p id="card-error">Enter the 16 digits without spaces.</p>
```

The label is the name. The error is the description. Do not merge them.

Form-associated custom element with a fallback name:

```js
class FancyInput extends HTMLElement {
  static formAssociated = true;

  constructor() {
    super();
    this.internals = this.attachInternals();
    // Fallback only: aria-label wins over the associated <label>,
    // so mirror the visible label text exactly.
    this.internals.ariaLabel = "Work email";
  }
}
```

`internals.ariaLabel` maps to `aria-label`, so it takes precedence over the associated label in the name computation. Treat it as a targeted fallback for browsers that do not expose the label to assistive technology, keep it identical to the visible label, and do not treat it as a replacement for the visible `<label>`.

**Fails.** A field with only `placeholder="Email"` → the hint disappears on input and the label is not persistent. A visible `<label>` without `for` and without wrapping → no association; the text is just nearby. `for="email"` against `id="Email"` → case mismatch, no association. `for` pointing at a `div` or an autonomous custom element that is not form-associated → no effect. Duplicate IDs in a repeated component → later labels point at the first field. `aria-label="Email address"` on a field visibly labeled “Work email” → the accessible name no longer contains the visible label, breaking voice control. A label hidden with `display: none`, `visibility: hidden`, or `aria-hidden="true"` → removed from the accessibility tree; use a clip-based visually hidden class instead. A label with `opacity: 0` still names the control but keeps its layout box. A label containing a link or button → the interactive descendant suppresses label activation and its text joins the control's name; move it outside. A label containing helper text → the helper text becomes part of the name. A `<fieldset>` legend with no individual radio labels → the group is named but each radio is not. A custom checkbox that hides the input with `display: none` → no focus, no keyboard operation. A button labeled with `<label>` → unnecessary and potentially confusing; use the button text.

| Symptom | First check |
|---|---|
| “Edit text, blank” | Is there an associated label? Is the label text empty? |
| Visible label not announced | `for`/`id` match, duplicate IDs, non-labelable target |
| Placeholder disappears while typing | Placeholder used as the label |
| Voice command does not match | `aria-label` or `aria-labelledby` overrides the visible text |
| Clicking the label does nothing | `for` target is not labelable, or the control is hidden or not focusable |
| Checkbox toggles twice | Click handler on both label and input |
| Screen reader reads helper text as the name | Helper text is inside the label |
| Ten radios with no group context | Missing `fieldset`/`legend` |
| Second instance labels the first field | Duplicate IDs; generate unique IDs |
| Custom checkbox has no focus ring | Native input is `display: none` or focus styles are missing |

**Verify.** In Chrome or Edge DevTools, inspect the control and open the Accessibility pane. The **Name** must be the label text, not the placeholder; the **Role** must be the native role; the **Description** must contain the hint or error, not the name. Firefox has an equivalent Accessibility Inspector.

In the console:

```js
const input = document.querySelector("#email");
input.labels;                 // NodeList [label]
input.labels[0].control;      // input
input.labels[0].htmlFor;      // "email"
```

Automated checks: axe-core rules `label`, `label-title-only`, and `form-field-multiple-labels`; Lighthouse's “Form elements do not have associated labels” audit. Playwright:

```js
await expect(page.getByLabel("Work email")).toBeVisible();
await expect(page.getByRole("textbox", { name: "Work email" })).toBeVisible();
```

Testing Library:

```js
screen.getByRole("textbox", { name: /work email/i });
```

Manual checks: tab through the form and confirm every control has a visible focus ring and a visible label; click each label and confirm focus or toggle; run NVDA/JAWS field list or the VoiceOver rotor; say the visible label in voice control; zoom to 200% and 400%; test at 320px; test after autofill; test the second and third instances of a repeated component.

**Misconceptions.**

| Misconception | Reality |
|---|---|
| “Placeholder is a label.” | It is a hint. It disappears, has low contrast, and HTML says not to use it as an alternative to a label. |
| “`aria-label` is always better.” | It overrides the visible label and can fail Label in Name. Use the native label when visible text exists. |
| “Labels are only for text inputs.” | Checkboxes, radios, selects, textareas, buttons, output, meter, progress, and form-associated custom elements are labelable. |
| “A label must use `for`.” | Wrapping is valid; explicit is the safer default. |
| “A label needs a role to be announced.” | An associated `<label>` has no corresponding ARIA role. Its text names the control; it is not a landmark or widget. An unassociated label can take a role, but then it is not labeling anything. |
| “The label submits the value.” | The `name` attribute does; the label only names the control. |
| “`title` is a label.” | It is a last-resort fallback, not persistent, and not reliable on touch. |
| “Clicking a label always toggles.” | It depends on the control and platform; text inputs focus, checkboxes toggle, buttons differ. |
| “A fieldset legend labels each radio.” | It labels the group; each radio still needs its own label. |
| “If it looks labeled, it is accessible.” | Visual proximity means nothing without the programmatic association. |
| “A `div` can be labeled with `for`.” | Only labelable elements participate; custom widgets need ARIA naming. |

**Does / does not.**

| Label association does | Label association does not |
|---|---|
| give a control its accessible name | submit the control's value |
| enlarge the click/tap target | make the field required |
| expose the label/control relationship to AT | replace validation or error text |
| provide a stable selector for tests | provide format instructions |
| support voice control through the visible label | group related controls |
| make checkboxes and radios easier to hit | make a non-labelable element labelable |
| combine with `aria-describedby` for hints | make placeholder text a label |

**Sources.** [WHATWG HTML — the `label` element](https://html.spec.whatwg.org/multipage/forms.html#the-label-element); [WHATWG HTML — labelable elements](https://html.spec.whatwg.org/multipage/forms.html#category-label); [HTML-AAM — accessible name computation](https://w3c.github.io/html-aam/#accname-computation); [HTML-AAM — `label`](https://w3c.github.io/html-aam/#el-label); [HTML-AAM — placeholder](https://w3c.github.io/html-aam/#att-placeholder); [AccName 1.2](https://www.w3.org/TR/accname-1.2/); [WCAG 2.2 — 1.3.1 Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html); [WCAG 2.2 — 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html); [WCAG 2.2 — 2.4.6 Headings and Labels](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html); [WCAG 2.2 — 2.5.3 Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html); [WCAG 2.2 — 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html); [WCAG 2.2 — 3.3.2 Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html); [WCAG 2.2 — 4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html); [WAI Forms Tutorial — Labeling Controls](https://www.w3.org/WAI/tutorials/forms/labels/); [MDN `<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label); [MDN `<output>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/output); [MDN `placeholder`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/placeholder); [MDN `ariaLabelledByElements`](https://developer.mozilla.org/en-US/docs/Web/API/Element/ariaLabelledByElements); [MDN `ElementInternals.labels`](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals/labels); [MDN customizable select](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Customizable_select); [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/); [MDN aria-description](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-description); [MDN aria-errormessage](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-errormessage); [WebKit bug 259124](https://bugs.webkit.org/show_bug.cgi?id=259124).

**Related.** `HTML.02.01` header/nav/main/footer; `HTML.02.06` landmark completeness; `HTML.02.07` button vs link; `HTML.03.02` input type selection; `HTML.03.03` autocomplete tokens; `HTML.03.06` fieldset and legend; `HTML.03.07` error message wiring; `HTML.03.08` required vs optional; `A11Y.02.02` accessible name; `A11Y.05.01` labels; `A11Y.05.06` grouping; `13` §5 forms, errors, live regions.

## §4 Media: img, picture, video, audio — 8

* `HTML.04.01` **alt text purpose** \[P0] · Why: replaces the image for non-visual users. Apply: describe function or content; `alt=""` for decorative; never "image of". Fails: 30 images announced as "IMG\_2043.jpg".
* `HTML.04.02` **width and height attributes** \[P0] · Why: reserves space and prevents CLS. Apply: intrinsic dimensions on every img plus CSS `max-width: 100%`. Fails: content jumps 0.3 on load.
* `HTML.04.03` **srcset and sizes** \[P0] · Why: right bytes for the viewport. Apply: 1x/2x or width descriptors, accurate `sizes`, modern formats. Fails: a 2400px hero downloaded on a 360px phone.
* `HTML.04.04` **picture and art direction** \[P1] · Why: different crops per breakpoint or format. Apply: `picture` with `source media/type` and an `img` fallback. Fails: a wide banner cropped to a face on mobile.
* `HTML.04.05` **loading and fetchpriority** \[P0] · Why: controls the LCP race. Apply: `loading="eager"` + `fetchpriority="high"` on the hero; `lazy` below the fold. Fails: lazy hero delays LCP by a full viewport.
* `HTML.04.06` **Video attributes** \[P1] · Why: autoplay and accessibility rules differ by browser. Apply: `muted playsinline loop preload="metadata"`, captions track, poster image. Fails: autoplay blocked and a black box shown instead.
* `HTML.04.07` **Captions and transcripts** \[P1] · Why: required for deaf users and SEO. Apply: WebVTT track with `kind="captions"`, transcript link for audio. Fails: audio-only content with no text alternative.
* `HTML.04.08` **Decorative media** \[P2] · Why: should not cost attention or bytes. Apply: CSS background or `alt=""` + `aria-hidden`, compress hard. Fails: a 2MB texture announced by the screen reader.

## §5 Tables, lists, details/dialog — 9

* `HTML.05.01` **caption and scope** \[P0] · Why: the caption names the table; `scope` binds header cells to the cells they describe, so SR users hear the right header per cell. Apply: `<caption>` as the first child; `<th scope="col|row|colgroup|rowgroup">`; `thead`/`tbody` row groups; `headers`/`id` for irregular spans. Fails: a data grid read as an undifferentiated stream of values.
* `HTML.05.02` **Tables vs grids** \[P1] · Why: table semantics are for data, not layout; ARIA `grid` is an interactive widget, not a layout tool. Apply: native `<table>` for tabular data; CSS Grid/Flexbox for layout; `role="grid"` only for keyboard-navigable spreadsheet-like widgets. Fails: SR announces "table with 12 columns" for a page skeleton.
* `HTML.05.03` **Responsive table patterns** \[P0] · Why: wide tables break 360px; clipped data is inaccessible. Apply: a focusable, named scroll region (`tabindex="0"`, `role="region"`, `aria-label`) with sticky first column and focus-safe scroll padding; or labeled stacked cards; or priority columns with a reveal path. Fails: clipped cells, or horizontal scroll that keyboard users cannot reach.
* `HTML.05.04` **Alignment and units** \[P1] · Why: scanability and trust. Apply: quantities end-aligned with tabular figures and consistent decimals; identifiers and text start-aligned; shared units in the header; logical `start`/`end` for RTL. Fails: decimal points jitter and columns cannot be compared.
* `HTML.05.05` **Empty and partial tables** \[P0] · Why: the common real state; a blank rectangle gives no cause or next step. Apply: one empty-state row spanning all columns (`colspan="N"`, not 0) with cause + action; `aria-busy="true"` + `aria-hidden` skeleton rows + `role="status"` while loading; explicit “Not available” for missing cells. Fails: a blank rectangle with no explanation, or skeletons read as fake data.
* `HTML.05.06` **dialog element** \[P1] · Why: native modal semantics, focus containment, and Escape. Apply: `showModal()` (modal; `show()`/`open` is non-modal), `::backdrop`, `aria-labelledby` the heading (a heading alone does not name it), `aria-describedby`, return focus on close. Fails: custom modal where Tab escapes to the page behind, or an unnamed dialog.
* `HTML.05.07` **Row actions and bulk select** \[P1] · Why: tables are workspaces, not just displays. Apply: persistent, labeled action buttons/links (row context in `aria-label`); labeled per-row checkboxes + indeterminate select-all; live selection count + bulk bar; accessible destructive confirmation. Fails: hidden hover-only actions on touch devices or unlabeled icon buttons.
* `HTML.05.08` **Lists and description lists** \[P1] · Why: list semantics expose item counts and hierarchy to SR users; lists are not layout. Apply: `<ul>`/`<ol>`/`<li>` for sequences, `<dl>`/`<dt>`/`<dd>` for term–description pairs; add `role="list"` when `list-style: none` (Safari); nest inside `<li>`. Fails: a set of links read as an undifferentiated paragraph, or `list-style: none` losing semantics in Safari.
* `HTML.05.09` **details/summary disclosure** \[P2] · Why: native disclosure with keyboard support and expanded state. Apply: `<details>` with `<summary>` as the first child; `open` for default state; `toggle` event; `name` for exclusive accordions where supported; keep summary short. Fails: a custom div toggle with no keyboard or expanded-state semantics.

## §6 SEO, social metadata, structured data — 7

* `HTML.06.01` **Title and description** \[P1] · Why: the search result's click-through. Apply: unique title ≤60 chars, description 140–160 chars with the benefit. Fails: every page titled "Home".
* `HTML.06.02` **Canonical URL** \[P1] · Why: prevents duplicate-content dilution. Apply: absolute self-referencing canonical; one per page. Fails: paginated pages all canonical to page one.
* `HTML.06.03` **robots meta** \[P2] · Why: controls indexing and snippet length. Apply: `noindex` on private and thin pages, `max-snippet`, `max-image-preview`. Fails: staging accidentally indexed.
* `HTML.06.04` **Open Graph and Twitter cards** \[P1] · Why: link previews drive a large share of clicks. Apply: `og:title`, `og:description`, `og:image` 1200×630 absolute URL, `twitter:card`. Fails: a blank gray preview in chat apps.
* `HTML.06.05` **Structured data** \[P2] · Why: rich results and entity clarity. Apply: JSON-LD for Product, Article, FAQ, Organization, BreadcrumbList; validate. Fails: invalid nesting that Google ignores.
* `HTML.06.06` **Crawlability** \[P2] · Why: JS-rendered content may not be indexed. Apply: SSR/SSG for primary content, real links, sitemap.xml, robots.txt. Fails: a client-only page that search engines see as empty.
* `HTML.06.07` **Semantic URL structure** \[P2] · Why: readable, stable, shareable. Apply: lowercase, hyphenated, no IDs where a slug works, no trailing slash inconsistency. Fails: `/p?id=88213\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\&ref=x` shared publicly.

