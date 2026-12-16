# §2 · Semantic elements & landmark structure — Concept-by-concept detailed explanation

> Source: `02-html-semantics.md` — §2 (concepts `HTML.02.01`–`HTML.02.10`, bullets at lines 535–544). Each concept covers: detailed explanation, why we use it, where we use it, mistakes found in the shared file (corrected), the correct definition/sentence, and a current HTML example.

**Mistakes first — what was wrong in the shared file's §2**

| Line | Concept | Was (wrong) | Now (correct, already in file) |
|---|---|---|---|
| 536 | `HTML.02.02` section vs div | "`section` implies a named region **in the outline**" — the HTML outline algorithm was never implemented by browsers or screen readers | "a `section` with an accessible name becomes a named `region` landmark in the accessibility tree" |
| 540 | `HTML.02.06` Landmark completeness | "plus `search` and `form` where relevant" — a `<form>` is **not** a landmark by default | "plus `search` and **named** `form` landmarks where relevant" |

**No other factual errors remain in §2.** Optional clarity improvements are noted inside each concept below.

---

## 1. `HTML.02.01` — header / nav / main / footer `[P0]`

**Detailed explanation**
These four elements are the page's **landmarks** — the structural "rooms" assistive tech can jump between.

- `<main>` → `main` landmark: the unique primary content of the page. Only **one visible** `<main>` per page is allowed (extra `<main>` elements are permitted only if hidden). It is **not** automatically named by the `<h1>` inside it.
- `<nav>` → `navigation` landmark: a block of navigation links (primary menu, footer links, breadcrumbs, table of contents). Use one `<nav>` per navigation block; when there is more than one, give each an accessible name (`aria-label="Primary"`, `aria-label="Footer"`, or `aria-labelledby`).
- `<header>` → `banner` landmark **only at page level** — i.e. not nested inside `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>`. A `<header>` inside a section/article is only that section's header, not a landmark.
- `<footer>` → `contentinfo` landmark under the same rule: page-level only. A footer inside an `<article>` is just that article's footer.
- Do **not** add redundant `role="banner"` / `role="main"` / `role="navigation"` — the native elements already carry those roles.

**Why we use it**
Screen-reader users (NVDA/JAWS landmark lists, VoiceOver rotor, Narrator landmarks) and keyboard users jump directly to the content and skip repeated site chrome. Without landmarks, the page is a "soup of divs" — the user must read or Tab through everything linearly. Landmarks + a skip link are the core of **WCAG 2.4.1 Bypass Blocks (Level A)**.

**Where we use it**
The top-level page shell of every full page and framework layout (`index.html`, React/Next.js root layout, Vue/Nuxt layout, Angular shell): site `<header>` with primary `<nav>`, one `<main id="main">` containing the page `<h1>`, site `<footer>` with secondary `<nav>`. Also nested headers/footers inside `<article>`/`<section>` to structure their content (not as landmarks).

**Mistakes found in the shared file → corrected**
- None in this bullet — accurate. Two optional clarifications worth remembering: (1) `<header>`/`<footer>` are landmarks only at page level; (2) name each `<nav>` when there are several.

**Correct definition / sentence**
> `header`, `nav`, `main`, and `footer` create the page's landmarks — `banner`, `navigation`, `main`, `contentinfo` — so assistive-technology users can jump directly between page regions. Use exactly one visible `<main>`, one `<nav>` per navigation block (named when several), and page-level `<header>`/`<footer>` for site chrome; inside a section or article they are only that section's header/footer.

**Example (current HTML)**
```html
<body>
  <a class="skip-link" href="#main">Skip to main content</a>

  <header>
    <a href="/" aria-label="Northwind home">Northwind</a>
    <nav aria-label="Primary">
      <ul>
        <li><a href="/pricing">Pricing</a></li>
        <li><a href="/docs">Docs</a></li>
      </ul>
    </nav>
  </header>

  <main id="main" tabindex="-1">
    <h1>Pricing</h1>
    <p>…</p>
  </main>

  <footer>
    <nav aria-label="Footer">
      <a href="/privacy">Privacy</a>
      <a href="/terms">Terms</a>
    </nav>
  </footer>
</body>
```

---

## 2. `HTML.02.02` — section vs div `[P1]`

**Detailed explanation**
- `<section>` groups thematically related content and normally contains a heading. Its implicit role is `generic` — it does **not** become a landmark until it has an **accessible name**. When named — usually `aria-labelledby="plans-heading"` pointing at its visible heading, or `aria-label` — it maps to the **`region` landmark** in the accessibility tree. Important: the heading inside does **not** name the section automatically; you must reference it with `aria-labelledby`.
- `<div>` is a semantically neutral container. Use it only for layout, grid/flex cells, spacing, borders, and styling wrappers.
- The HTML "outline algorithm" (where nested `<section>` elements would auto-generate a document outline) was **never implemented by any browser or screen reader** — and `<section>` has no effect on heading levels. The old line 536's "in the outline" wording was wrong and has been fixed.

**Why we use it**
Named regions let screen-reader users jump straight to major page areas (e.g. "Plans region", "FAQ region") in their landmark list. Anonymous `<section>`s add no landmark value; `<div>` honestly signals "no semantics here."

**Where we use it**
`<section aria-labelledby="…">` for major page blocks: pricing plans, FAQ, testimonials, contact details, docs chapters. `<div>` for visual wrappers: grid cells, card shells, decorative containers, flex rows.

**Mistakes found in the shared file → corrected**
- Line 536 old: "`section` implies a named region **in the outline**" → **fixed** to "a `section` with an accessible name becomes a named `region` landmark in the accessibility tree."

**Correct definition / sentence**
> A `<section>` groups related content and, when given an accessible name (usually by referencing its heading with `aria-labelledby`), becomes a named `region` landmark in the accessibility tree; a `<div>` is a semantically neutral wrapper used only for layout and styling.

**Example (current HTML)**
```html
<section aria-labelledby="plans-heading">
  <h2 id="plans-heading">Plans</h2>
  <div class="plan-grid">
    <div class="plan-card">…</div>
    <div class="plan-card">…</div>
  </div>
</section>
```

---

## 3. `HTML.02.03` — article `[P1]`

**Detailed explanation**
`<article>` marks a **self-contained composition** that could stand alone or be distributed on its own — a blog post, news story, comment, forum reply, product card, testimonial, widget, social post. It maps to the `article` role, giving assistive tech and reader modes a way to treat it as an independent unit. An article typically begins with its **own heading** (`h2`–`h6`, because the page already owns the `h1`). Articles can be nested — for example, comments inside a post's article.

Nuance: **not every visual card is an article.** A purely presentational card (icon + two lines of text, no standalone meaning) should be a `<div>` or list item. Ask: *"Would this make sense on its own, shared in an RSS feed or as a link preview?"* If yes → `article`; if no → `div`/`li`.

**Why we use it**
Reader modes (Safari Reader, Firefox Reader View), search engines, and AI content extractors use `<article>` to isolate the main story from page chrome. Assistive tech lets users navigate between articles (screen-reader quick nav / rotor "articles").

**Where we use it**
Blog posts, news items, comments, forum replies, product cards with title/price/description, testimonial cards, documentation chapters, self-contained widgets in sidebars.

**Mistakes found in the shared file → corrected**
- None — the bullet is accurate.

**Correct definition / sentence**
> An `<article>` is a self-contained, distributable block of content — such as a post, comment, or product card — that makes sense on its own and usually starts with its own heading.

**Example (current HTML)**
```html
<article>
  <h2>Shipping update for December</h2>
  <p class="meta">Published <time datetime="2026-12-15">15 Dec 2026</time></p>
  <p>…</p>

  <section aria-labelledby="comments-heading">
    <h3 id="comments-heading">Comments</h3>
    <article>
      <h4>Great news!</h4>
      <p>Thanks for the update.</p>
    </article>
  </section>
</article>
```

---

## 4. `HTML.02.04` — aside `[P2]`

**Detailed explanation**
`<aside>` marks **complementary content** — material related to the surrounding content but not essential to the main flow. It maps to the `complementary` landmark role. Typical use: related-articles box, author bio, pull quote, ads, newsletter signup, "tip" call-out, table of contents. It is **not a generic sidebar container**: if the block is essential navigation, use `<nav>`, not `<aside>`. If the page has more than one `<aside>`, give each a distinct accessible name (`aria-label="Related articles"`) so the landmark list is meaningful.

**Why we use it**
It tells screen-reader users "this is supporting content — you can skip it," and provides a jump target in the landmark/rotor list. It keeps complementary material from being confused with the main content or hidden navigation.

**Where we use it**
Article pages with related posts, pull quotes inside an article, "About the author" boxes, advertising slots, tip call-outs, docs table of contents, glossary sidebars.

**Mistakes found in the shared file → corrected**
- None — the bullet ("separates complementary content… not a generic sidebar… critical navigation hidden in `aside` fails") is accurate.

**Correct definition / sentence**
> An `<aside>` marks complementary content that supports the surrounding material without being essential to it; it is exposed as the `complementary` landmark and should not be used for primary navigation or as a generic sidebar wrapper.

**Example (current HTML)**
```html
<main>
  <article>
    <h1>Understanding container queries</h1>
    <p>…</p>
    <aside aria-label="Related articles">
      <h2>Read next</h2>
      <ul>
        <li><a href="/css-grid">CSS Grid basics</a></li>
      </ul>
    </aside>
  </article>
</main>
```

---

## 5. `HTML.02.05` — Heading hierarchy `[P0]`

**Detailed explanation**
`<h1>`–`<h6>` encode **document structure**, not visual size. The practical hierarchy: one `<h1>` for the page subject, `<h2>` for major sections, `<h3>` for subsections, and so on — **never skipping levels** (don't jump from `h1` to `h4`). Style any level with CSS instead of choosing a tag for its default font size. The heading level comes from the element itself (or `role="heading"` + `aria-level` for custom widgets), and `<section>` nesting never changes levels — the outline algorithm never shipped.

Notes:
- "Never skip levels" is accessibility **best practice** checked by audits (axe `heading-order`), not a parser rule.
- `<hgroup>` is back in the standard for grouping a heading with a subtitle/paragraph (so the subtitle is not mistaken for a separate heading).
- A visually-hidden heading (`position: absolute; clip…`) still counts in the accessibility tree; `display: none` removes it entirely.
- Reusable cards/modals must not contain their own `h1` — pass a heading level prop (`as="h2"` etc.) so the page owns the single `h1`.

**Why we use it**
Headings are the primary navigation model for screen-reader users (`H` in NVDA/JAWS, heading lists, VoiceOver rotor), reader modes, and AI summarizers. Skipped or size-chosen levels break the user's mental model and audit rules (**WCAG 1.3.1 Info and Relationships A**, **2.4.6 Headings and Labels AA**).

**Where we use it**
Every page's content hierarchy: `<h1>` inside `<main>`, `<h2>` per `<section>`, `<h3>` per subsection, configurable headings inside cards/modals/dialogs, `<hgroup>` for title + tagline.

**Mistakes found in the shared file → corrected**
- None in this bullet. (The related outline error was under `HTML.02.02`, already fixed.)

**Correct definition / sentence**
> Heading hierarchy means using `<h1>`–`<h6>` so that levels reflect the structure of the content — one `h1` for the page, `h2` for sections, `h3` for subsections, never skipping levels — and using CSS, not tag choice, to control size.

**Example (current HTML)**
```html
<main>
  <h1>Pricing</h1>

  <section aria-labelledby="plans-heading">
    <h2 id="plans-heading">Plans</h2>
    <h3>Starter</h3>
    <h3>Team</h3>
  </section>

  <hgroup>
    <h2>Annual billing</h2>
    <p>Save two months when you pay yearly.</p>
  </hgroup>
</main>
```

---

## 6. `HTML.02.06` — Landmark completeness `[P1]`

**Detailed explanation**
A complete page exposes the relevant landmarks so users can bypass repeated chrome:

- `banner` — page `<header>`
- `navigation` — `<nav>` (each named if several)
- `main` — the single `<main>`
- `contentinfo` — page `<footer>`
- `complementary` — `<aside>`
- `region` — `<section>` with an accessible name
- `search` — the native `<search>` element (Baseline 2023), or `role="search"` on a form/container for older browsers
- `form` — **only** a `<form>` with an accessible name (`aria-label`/`aria-labelledby`); an unnamed `<form>` is not a landmark. This was the line-540 error, already fixed.

Multiple landmarks of the same type need distinct names. Pair landmarks with a **skip link** as the first focusable element: `<a class="skip-link" href="#main">Skip to main content</a>`, and give `<main id="main" tabindex="-1">` so focus moves reliably when activated. Don't over-landmark: too many named regions become noise in the landmark list.

**Why we use it**
Landmarks + skip link satisfy **WCAG 2.4.1 Bypass Blocks (Level A)**: screen-reader users jump via landmark lists, while keyboard and switch users skip the header/nav with one Tab + Enter instead of 40+ Tab presses.

**Where we use it**
Every page shell: skip link first in `<body>`, then `<header>`, `<nav>`, `<main>`, `<footer>`; a `<search>` block for site search; a named `<form>` for newsletter/login when it is a distinct region.

**Mistakes found in the shared file → corrected**
- Line 540 old: "plus `search` and `form` where relevant" → **fixed** to "plus `search` and **named** `form` landmarks where relevant."

**Correct definition / sentence**
> Landmark completeness means giving the page all the relevant native landmarks — header, nav, main, footer, plus search, aside, named sections, and named forms — and adding a skip link so keyboard and screen-reader users can bypass repeated navigation.

**Example (current HTML)**
```html
<a class="skip-link" href="#main">Skip to main content</a>

<header>
  <search aria-label="Site search">
    <form role="search" action="/search">
      <label for="q">Search</label>
      <input id="q" name="q" type="search">
    </form>
  </search>
</header>
<main id="main" tabindex="-1">…</main>
```
```css
.skip-link { position: absolute; left: -9999px; }
.skip-link:focus { position: static; }
```

---

## 7. `HTML.02.07` — button vs link `[P0]`

**Detailed explanation**
- `<button>` = **an action happens** (submit form, open dialog, toggle menu, add to cart, delete, play). Native `<button>` is keyboard-operable (Enter and Space), supports `disabled`, and has `type="submit | button | reset"` (the default inside a form is `submit`, so use `type="button"` for non-submit actions). It is announced as "button." Newer native powers (`popovertarget`, `commandfor`) still build on real `<button>`.
- `<a href="…">` = **navigation to a URL** (another page, a section `#id`, a file, an external site). Native links support Enter, Ctrl/Cmd-click, middle-click, right-click "Open in new tab" / "Copy link address," and are announced as "link."
- Never use a clickable `<div>`/`<span>`: it is not focusable, has no role, no keyboard activation, and no context-menu behaviour. If a custom widget is unavoidable, give it `role="button"`, `tabindex="0"`, and Enter/Space handlers (with `preventDefault()` on Space) — but native is always better.
- An `<a>` **without `href`** is a placeholder, not a link or focus target. Don't use `href="#"` + `preventDefault()` for actions — use `<button>`.

**Why we use it**
Semantics set user expectations and unlock native behaviour for free: links open in new tabs, buttons trigger actions. Breaking these conventions confuses keyboard, screen-reader, and power users (**WCAG 4.1.2 Name, Role, Value A; 2.1.1 Keyboard A**).

**Where we use it**
Everywhere in the UI: nav items, breadcrumbs, "View pricing," pagination → links; "Save," "Delete," "Add to cart," "Open menu," "Close," "Submit" → buttons. In SPAs, routers render real `<a href>` (React Router `<Link>`, Next.js `<Link>`, Vue Router `<RouterLink>`) and intercept clicks on top of them.

**Mistakes found in the shared file → corrected**
- None — accurate.

**Correct definition / sentence**
> Use `<button>` when clicking performs an action and `<a href>` when clicking navigates to a URL; never attach click handlers to plain `<div>` elements.

**Example (current HTML)**
```html
<!-- Good: navigation -->
<a href="/pricing">View pricing</a>

<!-- Good: action -->
<button type="button" id="open-cart">Open cart</button>

<!-- Bad -->
<div class="btn" onclick="addToCart()">Add to cart</div>
<a href="#" onclick="toggleMenu(); return false;">Menu</a>
```

---

## 8. `HTML.02.08` — Lists for lists `[P1]`

**Detailed explanation**
Use `<ul>` (unordered — features, related links, tags), `<ol>` (ordered — steps, rankings, search results; supports `start`, `reversed`, and per-item `value`), and `<dl>` (description lists — term/definition pairs, FAQs, metadata, key–value pairs). Every list item must be an `<li>` child of `<ul>`/`<ol>`. Screen readers announce "list, N items," each item's position, and support list navigation (e.g. `L` in NVDA).

When resetting list styles (`list-style: none`), keep the native tag — don't replace lists with `<div>`s — and note that **Safari/VoiceOver drops list semantics when `list-style: none` is used**; adding `role="list"` to the `<ul>`/`<ol>` restores them. Navigation menus, feature lists, and step lists are all lists even when wrapped in `<nav>`.

**Why we use it**
Screen-reader users hear how many items there are and get grouping/navigation cues; `<ol>` additionally conveys order/steps. Fake lists (divs, dashes, emoji bullets, tables) lose count and grouping (**WCAG 1.3.1**).

**Where we use it**
Nav menus, footer link columns, breadcrumb trails, feature lists, "How it works" steps, search results, tag lists, related-article lists, settings option groups, changelogs.

**Mistakes found in the shared file → corrected**
- None — accurate. Modern note: add `role="list"` when resetting `list-style` for Safari/VoiceOver.

**Correct definition / sentence**
> Use `<ul>` for unordered lists, `<ol>` for ordered lists, and `<dl>` for term–description pairs, then reset their styling with CSS instead of swapping them for `<div>`s, so assistive technology announces the list and its item count.

**Example (current HTML)**
```html
<nav aria-label="Primary">
  <ul class="nav-list">
    <li><a href="/">Home</a></li>
    <li><a href="/pricing">Pricing</a></li>
  </ul>
</nav>

<ol class="steps">
  <li>Choose a plan</li>
  <li>Create your account</li>
  <li>Invite your team</li>
</ol>

<dl>
  <dt>Delivery time</dt>
  <dd>3–5 business days</dd>
  <dt>Return window</dt>
  <dd>30 days</dd>
</dl>
```
```css
.nav-list { list-style: none; display: flex; gap: 1rem; }
```
```html
<!-- Safari/VoiceOver fix when list-style: none -->
<ul class="nav-list" role="list">…</ul>
```

---

## 9. `HTML.02.09` — figure and figcaption `[P2]`

**Detailed explanation**
`<figure>` wraps a **self-contained unit** — an image, chart, diagram, illustration, code sample, pull quote, audio/video, or small table — that is referenced from the surrounding text but could be moved without breaking the flow. `<figcaption>` (first or last child inside `<figure>`) gives the figure its visible caption and is exposed to assistive tech as the figure's accessible name/description, programmatically binding the caption to the media.

Images inside a figure still need `alt` text — the caption is not a replacement for `alt`; keep the `alt` brief and avoid repeating the caption word-for-word. A single `<figure>` can contain multiple images sharing one caption. Don't use `<figure>` as a generic styling wrapper — reserve it for one self-contained media/content unit.

**Why we use it**
It binds a caption to its media in the accessibility tree, so screen readers announce "figure" + caption together rather than reading it as an orphaned paragraph. Supports **WCAG 1.1.1 Non-text Content A** and **1.3.1**.

**Where we use it**
Article images with captions/credits, charts and diagrams, code samples with titles, illustrations, pull quotes, video posters, data snippets.

**Mistakes found in the shared file → corrected**
- None — accurate.

**Correct definition / sentence**
> `<figure>` marks a self-contained piece of content or media (image, chart, diagram, code sample), and `<figcaption>` is its visible caption programmatically tied to that figure.

**Example (current HTML)**
```html
<figure>
  <img src="/charts/revenue-2026.png" width="960" height="540"
       alt="Bar chart of monthly revenue for 2026, rising from January to December.">
  <figcaption>Monthly revenue in 2026 — source: Finance team.</figcaption>
</figure>

<figure>
  <pre><code>npm run build</code></pre>
  <figcaption>Build the production bundle.</figcaption>
</figure>
```

---

## 10. `HTML.02.10` — details/summary `[P1]`

**Detailed explanation**
`<details>` is the **native disclosure widget**: content inside it is hidden until the user opens it; `<summary>` is the visible trigger/label and **must be the first child** of `<details>`. Add the `open` attribute to start expanded. It is keyboard- and screen-reader-accessible for free (Enter/Space toggles; the summary is announced with its expanded/collapsed state), and the `toggle` event fires when the state changes (it doesn't bubble and fires asynchronously).

Modern additions:
- The `name` attribute on `<details>` creates **exclusive accordions** — opening one closes others with the same `name` (supported in recent Chrome, Safari, and Firefox; check your target browsers).
- `::details-content` pseudo-element lets you style/animate the content wrapper (newer browsers, support still rolling out).
- Many current browsers auto-expand closed `<details>` when find-in-page matches inside them.
- Per the current HTML spec, `<summary>` accepts phrasing content and heading content — do not put interactive controls inside `<summary>`.
- Style the marker with `summary::marker` / `list-style` rather than building a fake accordion from `<div>`s, which typically lacks `aria-expanded` state, keyboard handling, and focus management.

**Why we use it**
Native expand/collapse with zero JavaScript, full keyboard support, and correct accessible announcements — avoiding the classic broken custom accordion.

**Where we use it**
FAQs, progressive disclosure of advanced settings/filters, shipping/return policy details, spoilers, glossary entries, long sections that can collapse, nested explanatory notes.

**Mistakes found in the shared file → corrected**
- None — accurate. (The shared file's one-liner doesn't yet mention the modern `name` exclusive-accordion feature, the `toggle` event, or `::details-content` — optional additions, not errors.)

**Correct definition / sentence**
> `<details>` is the native expandable disclosure control and `<summary>` is the always-visible label that toggles it; use them together for FAQs and any content revealed on demand, styling the native marker instead of rebuilding it with `div`s.

**Example (current HTML)**
```html
<details>
  <summary>What is your return policy?</summary>
  <p>You can return any unused item within 30 days of delivery.</p>
</details>

<!-- Exclusive accordion in modern browsers -->
<details name="faq">
  <summary>Do you ship internationally?</summary>
  <p>Yes — to over 40 countries.</p>
</details>
<details name="faq">
  <summary>How long does delivery take?</summary>
  <p>Usually 3–5 business days.</p>
</details>
```
```js
document.querySelectorAll('details').forEach(d =>
  d.addEventListener('toggle', () => console.log(d.open))
);
```

---

## Summary table — mistake status for all 10 §2 concepts

| ID | Concept | Mistake now? | Notes |
|---|---|---|---|
| `HTML.02.01` | header/nav/main/footer | ✅ None | Optional clarity: page-level header/footer only are landmarks; name multiple navs |
| `HTML.02.02` | section vs div | ✅ Fixed (line 536) | Now says named `region` landmark in the accessibility tree, not "outline" |
| `HTML.02.03` | article | ✅ None | Not every visual card is an article |
| `HTML.02.04` | aside | ✅ None | Complementary content, not generic sidebar |
| `HTML.02.05` | Heading hierarchy | ✅ None | "Never skip levels" is best practice (axe `heading-order`), not a parser rule |
| `HTML.02.06` | Landmark completeness | ✅ Fixed (line 540) | Now says "named `form` landmarks" |
| `HTML.02.07` | button vs link | ✅ None | Real `a href` vs native `button` |
| `HTML.02.08` | Lists for lists | ✅ None | Modern note: `role="list"` when `list-style: none` |
| `HTML.02.09` | figure and figcaption | ✅ None | Caption bound to figure; `alt` still needed |
| `HTML.02.10` | details/summary | ✅ None | Modern: `name` exclusive accordion, `toggle` event, `::details-content` |

**Verification you can do (no edits needed):** open the page in Chrome → DevTools → *Elements → Accessibility* pane to inspect the **computed roles/names** (e.g. `<section aria-labelledby="…">` shows role `region` with the heading as name; unnamed `<section>` shows `generic`; unnamed `<form>` has no landmark role; `<header>` nested inside `<article>` has no `banner` role). Extensions/axe DevTools and Playwright's `getByRole` read the same accessibility tree.

**Bottom line:** §2 is factually correct after the two earlier fixes, is built entirely on native HTML semantics, and remains fully compatible with current browsers, screen readers, SPA frameworks, reader modes, and AI/browser agents.
