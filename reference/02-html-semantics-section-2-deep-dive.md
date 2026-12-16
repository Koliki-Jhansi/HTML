# The 10 parts of page structure, explained simply

This guide explains the ten rules in §2 of the HTML semantics reference. They are about the elements that give a page its shape: the header, the navigation, the main content, the footer, and the smaller pieces inside them.

The main reference keeps a one-line version of each rule. This companion gives the full explanation. It is written for a person who is new to the topic, and it is also written to stay useful when browsers, screen readers, and frameworks change.

You do not need to be a developer to follow it. Each section explains:

- what the element is for;
- where it belongs;
- why it matters to real people;
- how to use it correctly;
- what goes wrong;
- how to check your work;
- which parts are permanent and which parts are current behavior.

## How to read this guide

There are two kinds of statements in this guide.

**Durable rules** come from the HTML Standard, ARIA, and the accessibility API mappings. They describe what an element means and how it should be exposed. They change slowly, and only when the specifications change.

**Current notes** describe how browsers and assistive technology behave today. They are dated **December 2026**. They are useful, but they are not promises about every browser, every screen reader, or every future version. Test the combinations you actually support.

This separation is the point. A future reader should be able to trust the durable rule and replace the current note without rewriting the concept.

## Words used in this guide

**Element.** A piece of HTML, such as `<header>` or `<button>`.

**Landmark.** A page region with a role that assistive technology can list and jump to. Landmarks are about navigation, not visual design. Common landmark roles are `banner`, `navigation`, `main`, `contentinfo`, `complementary`, `region`, `search`, and `form`.

**Accessible name.** The label the browser gives a control or region. It is what a screen reader says after the role, such as “Primary, navigation” or “Main, main region.” A name can come from visible text, `aria-label`, or `aria-labelledby`.

**Accessibility tree.** The browser’s simplified model of the page for assistive technology. It lists roles, names, states, and relationships. It is not the same as the DOM, and it is not the same as what you see on screen.

**Assistive technology.** Software that helps people use a computer: screen readers, screen magnifiers, voice control, switch access, and others.

**Screen reader.** Software that reads the page aloud or sends it to a braille display.

**Sectioning content.** The elements that define a section of a page: `<article>`, `<aside>`, `<nav>`, and `<section>`.

**Page scope.** A header or footer is at page scope when it is scoped to the page body: it is not inside `<article>`, `<aside>`, `<main>`, `<nav>`, `<section>`, or another sectioning root such as `<figure>` or `<blockquote>`.

**`sectionheader` / `sectionfooter`.** The roles HTML-AAM gives to a `<header>` or `<footer>` inside `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>`. They are structure roles, not landmarks, and browsers may leave them out of the accessibility tree when the element has no accessible name, is not focusable, and exposes nothing else.

**Distributable.** Content that could be lifted out of the page and still make sense, such as a blog post in a feed.

**Disclosure.** A control that shows or hides a panel, such as an FAQ answer.

**Modal.** A dialog that blocks the rest of the page until it is closed.

## The big picture: three ways through a page

A screen reader user can move through a page in three different ways, and they do not replace each other.

1. **Landmarks.** The big regions: header, navigation, main content, footer, search, complementary sidebar. Think of them as rooms in a building. The user can jump from room to room instead of walking through every door.
2. **Headings.** The table of contents inside the rooms. The user can jump from chapter to chapter, or skim the whole outline.
3. **Tab order.** Every interactive control in sequence: links, buttons, fields. This is the slowest way, and it is why skip links and landmarks exist.

The ten rules in this guide build those three paths:

- `header`, `nav`, `main`, and `footer` create the rooms.
- `section`, `article`, and `aside` decide what kind of content is in each room.
- headings create the table of contents.
- `button` and links decide how the doors open.
- lists group related things.
- `figure` and `figcaption` bind a picture to its caption.
- `details` and `summary` hide optional content behind a native control.

One rule ties them together: **use the element for its meaning, not for its look.** CSS can change appearance. It cannot change what the browser tells assistive technology.

---

## 1. `header`, `nav`, `main`, and `footer`: the page frame

These four elements are the frame of a page. They answer four questions:

- What introduces this page?
- Where can I go?
- What is this page actually about?
- What is the small print?

They are not “the top, the links, the middle, and the bottom” in a visual sense. They describe the job of a block.

### What they are

`<header>` introduces the nearest enclosing section — usually the page body, or an `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>`. At page level, it usually holds the logo, the site name, and maybe a search box. Inside an article, it holds the title, byline, and date.

`<footer>` closes the nearest enclosing section, using the same containers. At page level, it holds copyright, legal links, and contact information. Inside an article, it holds tags, share controls, or related metadata.

`<nav>` is a major block of navigation links. It is not every group of links. A list of related articles is usually not a navigation landmark.

`<main>` is the one unique main content area of the page. It is the reason the user came.

Their landmark roles are conditional, and this is where many guides go wrong:

- A **page-level** `<header>` maps to the `banner` landmark.
- A **page-level** `<footer>` maps to the `contentinfo` landmark.
- A `<header>` inside `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>` is **not** a page banner. HTML-AAM gives it a section-scoped role, `sectionheader`.
- A `<footer>` inside those elements is **not** page contentinfo. HTML-AAM gives it `sectionfooter`.
- `sectionheader` and `sectionfooter` are structure roles. They are **not** landmarks. Some assistive technology may announce them as a header or footer for that section, but they do not appear in the landmark list. Browsers may also leave them out of the accessibility tree entirely when they have no accessible name, are not focusable, and expose nothing else.
- `<nav>` maps to `navigation` whenever it is exposed. It does not need a name to be a landmark.
- `<main>` maps to `main`.

So a header inside `<main>` is valid HTML, but it is not the page banner. Do not force `role="banner"` on it.

One edge case is worth knowing. HTML-AAM has one rule for a `<header>` scoped to the page body (`banner`) and one for a `<header>` scoped to `<main>` or a sectioning content element (`sectionheader`). A `<header>` or `<footer>` inside another sectioning root, such as `<figure>` or `<blockquote>`, is scoped to that root, so it fits neither rule cleanly. Avoid using that pattern for page chrome, and test it if you do.

### Where they belong

- Page-level `<header>`: logo, site name, global search, account menu.
- `<nav>`: primary navigation, section navigation, breadcrumbs, table of contents, pagination. These are major navigation blocks.
- `<main>`: the content unique to this page.
- Page-level `<footer>`: copyright, legal links, contact, secondary navigation.
- `<header>` and `<footer>` inside an `<article>`: title, byline, date, tags, share controls. These are useful, but they are not landmarks.

A page can have more than one `<nav>`, but each should have a distinct purpose. A page should not have more than one visible `<main>`.

### Why it matters

A screen reader user can open a landmark list and jump straight to “main” or “navigation” instead of tabbing through forty links. Voice control users can target named regions. Switch access and browser extensions can expose the same regions. A skip link needs a target, and `<main>` is the natural target.

Landmarks also give orientation. “I am in the banner.” “I am in main.” “There are two navigation regions: Primary and Footer.” That mental map is often more useful than moving one link at a time.

Finally, landmarks give tests stable roles to query. A test can ask for `getByRole("main")` or `getByRole("navigation", { name: "Primary" })` instead of relying on a fragile CSS class.

### Getting it right

Start with one page-level header, one main, and one page-level footer. Add navigation only where it is truly navigation.

```html
<a class="skip-link" href="#main">Skip to main content</a>

<header>
  <a href="/">Site name</a>
  <search aria-label="Site search">
    <form>...</form>
  </search>
</header>

<nav aria-label="Primary">
  <ul>...</ul>
</nav>

<main id="main" tabindex="-1">
  ...
</main>

<footer>...</footer>
```

A few rules:

- Put `id="main"` on `<main>` so the skip link can target it.
- `tabindex="-1"` on `<main>` is not required by the HTML specification, but it makes the skip-link target reliably focusable in more browsers. Treat it as a practical enhancement, not a rule.
- If a sticky header covers the top of the content, add `scroll-margin-top` to the target:

```css
#main {
  scroll-margin-top: 5rem;
}
```

- Name repeated navigation regions. If there is one `<nav>`, a name is optional. If there are several, each needs a unique name: “Primary,” “Footer,” “Breadcrumb,” “On this page.”
- Prefer `aria-labelledby` when a visible heading already names the region. Use `aria-label` when there is no visible heading.
- Do not name a navigation region “Navigation.” The role already says that. “Primary” is more useful.
- Use one `<main>`. If a single-page app keeps several page shells in the DOM, hide the inactive ones with `hidden`, `display: none`, or `inert`, so only one is exposed.

### Common mistakes

- The page header is placed inside `<main>` to satisfy a layout wrapper. The `banner` landmark disappears.
- Two `<main>` elements are visible because desktop and mobile versions are both rendered. Only one may be visible; the others must be genuinely hidden.
- An off-canvas menu is hidden with `opacity: 0` or `transform: translateX(-100%)`. It still exists in the accessibility tree, so the page has duplicate landmarks and focusable links that are invisible.
- Every link group is wrapped in `<nav>`, so the landmark list becomes noise.
- Three `<nav>` elements have no names, so they all announce as “navigation.”
- A page-level `<header>` is forced to `role="banner"` after it has been placed inside `<main>`. The role lies about the page structure.
- A nested `<header>` or `<footer>` is forced to `banner` or `contentinfo`. It is not the page banner or the page footer.
- `<main>` is placed inside `<article>`, `<aside>`, `<header>`, `<footer>`, `<nav>`, `<section>`, or another content wrapper. HTML limits the ancestors of `<main>` to `<html>`, `<body>`, `<div>`, a `<form>` without an accessible name, and autonomous custom elements.
- The skip link is hidden with `display: none` or `hidden`, so keyboard users can never reach it.
- The skip link target is covered by a sticky header.

### How to check

Open the accessibility tree in your browser’s developer tools and look at the roles. The page-level header should be `banner`, the page-level footer should be `contentinfo`, and the main content should be `main`. The nested header inside an article should not be `banner`.

Then use the page with the keyboard:

- Press Tab once. The skip link should appear.
- Press Enter. Focus should move to the main content.
- Tab through the page. The focus indicator should always be visible.
- Open the landmark list in a screen reader, if you have one. The names should make sense without seeing the page.

Run axe or Lighthouse as a second check, not the only check. Automated tools catch missing landmarks, but they cannot tell you whether the landmark names are useful.

### The future

The element meanings and the page-level landmark mappings are durable. The exact behavior of screen-reader landmark commands varies by product and version. So does the reliability of `tabindex="-1"` as a skip-link target, and so does support for `inert`.

The durable rule is: **a page-level header is a banner, a page-level footer is contentinfo, and a nested header or footer is not.** Keep that rule. Replace the browser notes when the browsers change.

---

## 2. `section` versus `div`: meaning versus a box

These two elements often look identical on screen. One carries meaning; the other carries none.

### What they are

`<section>` is a thematic grouping of content. It usually has a heading. It is a part of a larger document, not a self-contained item.

`<div>` is a generic box. It has no special meaning. It is for layout, styling, and scripting.

The important part is what the browser does with a `<section>`:

- If the section has an **accessible name**, it maps to the `region` landmark.
- If it has no accessible name, it maps to `generic`.

A heading inside the section does **not** name the section. This is the key correction. This markup creates a section with a heading, but the section is still generic:

```html
<section>
  <h2>Plans</h2>
  ...
</section>
```

This creates a named region:

```html
<section aria-labelledby="plans-heading">
  <h2 id="plans-heading">Plans</h2>
  ...
</section>
```

The phrase “in the outline” is also misleading. HTML once had an outline algorithm that would derive document structure from section nesting, but browsers never implemented it. Browsers expose the literal heading levels you write (`h1` through `h6`), not a computed outline. There is no browser-generated outline to rely on.

### Where it belongs

- `<section>` for a titled block that belongs in the page structure: pricing plans, an FAQ category, a chapter, a dashboard area with its own heading.
- `<div>` for a grid wrapper, a flex container, a spacing wrapper, a background layer, a purely visual grouping.
- `<article>` when the block is a self-contained item that could stand alone. `<section>` when it is a thematic part of the current page.

A simple test: if you would put the block in a table of contents, `<section>` may be right. If it exists only to make the layout work, `<div>` is right.

### Why it matters

A named section gives users another jump target in the landmark list. The heading gives them a target in the heading list. Together they make a long page navigable at two levels.

Even an unnamed section is useful as a grouping hook for CSS and for the document structure, but it does not add a landmark. That is fine. Not every block needs to be a landmark. The problem is believing a section is a landmark when the browser does not expose it as one.

### Getting it right

Use a section when the block has a theme and a heading that belongs in the page structure. Name it with the heading it already has:

```html
<section aria-labelledby="plans-heading">
  <h2 id="plans-heading">Plans</h2>
  <p>Choose the plan that fits your team.</p>
</section>
```

If the block has no heading and no name, use a `<div>`:

```html
<div class="card-grid">
  ...
</div>
```

If the section is not visible as a heading but still needs a name, `aria-label` is allowed:

```html
<section aria-label="Filter results">
  ...
</section>
```

Prefer a visible heading when one exists. It helps everyone, not only screen reader users.

### Common mistakes

- A section has a heading but no accessible name, so it is announced as nothing special. The author thinks it is a region; the browser disagrees.
- Every section is named, so the landmark list becomes “region, region, region” and loses value.
- `<section>` is used only to get a block-level box. That is what `<div>` is for.
- `<div>` is used for a major titled block that should be a region, so users get no landmark.
- Nested sections are expected to create heading levels automatically. They do not.
- A section has neither a heading nor a name. It is usually just a div with extra semantics; use `<div>` unless there is a real thematic reason.
- Two sections share the same accessible name, such as “Details,” so the landmark list cannot tell them apart.
- The section’s `aria-label` does not match its visible heading, so voice control users cannot use the words they see.

### How to check

Open the accessibility tree. A named section should expose the `region` role and the name. An unnamed section should expose `generic`, not `region`.

Then open the landmark list. The named sections should appear there, and the names should be distinct. If the list is longer than the page’s real structure, you have over-named sections.

Finally, open the heading list. The section headings should appear in a sensible order. If a section has a heading but the section itself is not named, that is not a bug by itself; it is only a bug if you expected a region.

### The future

The durable rule is: **a section is a thematic grouping; it becomes a region landmark only when it has an accessible name.** A heading does not automatically name it.

The absence of a browser outline algorithm is current browser behavior, but it has been true for years and is the safe assumption. Keep the rule. If a future browser implements an outline, the explicit heading levels will still be the source of truth for users.

---

## 3. `article`: a self-contained piece of content

`<article>` is one of the most overused elements on the web. It does not mean “a box with a heading.” It means “a complete piece of content that could stand on its own.”

### What it is

An `<article>` is a self-contained composition that is independently distributable or reusable. The test is: if you lifted this block out of the page and put it in a feed, a search result, or another page, would it still make sense?

Blog posts, news stories, comments, forum entries, reviews, and feed items pass that test. A pricing card, a feature card, a dashboard tile, or a layout column usually does not.

`<article>` is **not** a landmark. It does not appear in the landmark list. It is exposed as an article, and some screen readers offer article navigation, but that support varies. Its main value is structural: it marks a complete content unit, and it can have its own `<header>` and `<footer>` for title, byline, date, and metadata.

A nested `<article>` is allowed. A comment inside a blog post is a common example. The nesting should express a real containment relationship, not just a visual box inside another box.

### Where it belongs

- A blog post or news story.
- A comment in a comment list.
- A forum post or thread entry.
- A product review.
- A feed item that is a complete item, not just a teaser card.
- A card **only** when the card is the complete item and could stand alone, such as a job listing card that contains the full listing.

### Why it matters

It tells assistive technology and reader modes that this is a complete unit, not just another section. It scopes the article’s header and footer correctly. It supports nested structures such as an article containing comments. It also gives authors a clear rule for separating primary content from supporting content.

### Getting it right

A blog post usually looks like this:

```html
<article>
  <header>
    <h2>How to choose a plan</h2>
    <p>By Alex Rivera · <time datetime="2026-12-15">15 December 2026</time></p>
  </header>

  <p>...</p>

  <footer>
    <p>Tags: pricing, teams</p>
  </footer>
</article>
```

A comment inside a post can be an article inside the post article:

```html
<article>
  <h1>Post title</h1>
  <p>...</p>

  <section aria-labelledby="comments-heading">
    <h2 id="comments-heading">Comments</h2>

    <article>
      <h3>Comment title</h3>
      <p>...</p>
    </article>
  </section>
</article>
```

A few rules:

- Give the article a heading. It is not strictly required, but a self-contained content unit usually needs one.
- Choose the heading level from the page context. A post title on a post page is often `h1`; a post title in a feed is often `h2` or `h3`.
- Do not give every article title an `h1`. That creates a page with many top-level headings.
- Use `<header>` and `<footer>` inside the article for metadata. They are not page landmarks.
- Do not wrap the whole page in `<article>` for SEO.

### Common mistakes

- Every card is marked as an article because it has a heading. That creates false structure without helping anyone.
- The whole page is wrapped in `<article>` for SEO. That is not what the element means, and it does not improve ranking.
- `<article>` is used as a substitute for a landmark. It is not one; it will not appear in the landmark list.
- Articles are nested without a clear parent-child relationship.
- An article has no heading at all. A heading is not strictly required, but a self-contained content unit usually needs one.
- Every article title is an `<h1>`, so a page with ten feed items has ten `<h1>` elements.
- The author assumes `<article>` directly improves SEO. It can support structured data, but it is not a ranking factor by itself.
- A card with a heading is treated as an article even though it is only a teaser for content elsewhere.

### How to check

Open the accessibility tree and confirm the element is exposed as `article`. Then check the heading list. The article titles should appear at a level that matches the page structure, not all at level 1.

If you use reader mode, see whether the article is treated as a complete unit. Reader mode uses its own heuristics, so this is a useful signal, not a formal test.

### The future

The definition of `<article>` is durable: self-contained, independently distributable content. The exact navigation support in screen readers varies, and reader-mode heuristics change. Keep the definition, and test the tools you support.

---

## 4. `aside`: supporting content, not a generic sidebar

`<aside>` is for content that is related to the main content but not essential to understanding it. It is the “by the way” material.

### What it is

`<aside>` is complementary content. A pull quote, a related-links box, an ad, an author bio, a side note, a glossary. It should remain meaningful when separated from the main content, but it is not the main point.

Its landmark role is conditional, which many guides miss:

- An `<aside>` scoped to `<body>` or `<main>` maps to `complementary`.
- An `<aside>` inside sectioning content — `<article>`, `<aside>`, `<nav>`, or `<section>` — maps to `complementary` only when it has an accessible name. Without a name, it maps to `generic`.

So a pull quote inside an article can stay unnamed. It is still semantically an aside, but it is not added to the landmark list. That is often exactly what you want: not every pull quote deserves a landmark.

A major sidebar should be named:

```html
<aside aria-labelledby="related-heading">
  <h2 id="related-heading">Related</h2>
  ...
</aside>
```

### Where it belongs

- Related links or related articles.
- A sidebar with supporting information.
- A pull quote or a long quotation.
- An ad slot, when the ad is genuinely complementary.
- An author bio or an “about the author” box.
- A note, caveat, or glossary entry that supports the main text.

It does not belong around primary navigation, and it does not belong around the main content. Those are different jobs.

### Why it matters

It separates supporting content from the main flow. When the aside is exposed as `complementary`, users can find it or skip it as a region. When it is unnamed inside an article, it stays out of the landmark list, which avoids noise.

Named asides also let users tell multiple complementary regions apart. “Related” and “About the author” are more useful than two regions both called “complementary.”

### Getting it right

For a major sidebar, name it with its visible heading:

```html
<aside aria-labelledby="related-heading">
  <h2 id="related-heading">Related</h2>
  <ul>...</ul>
</aside>
```

For a pull quote inside an article, you can leave it unnamed:

```html
<article>
  <p>...</p>

  <aside>
    <blockquote>
      <p>...</p>
    </blockquote>
  </aside>

  <p>...</p>
</article>
```

A few rules:

- Name major asides. Leave minor asides unnamed.
- If there is more than one named aside, give each a unique name.
- Do not force `role="complementary"` on every aside. Some asides are deliberately generic.
- The ARIA Authoring Practices Guide recommends that `complementary` landmarks be top-level, not inside another landmark. HTML still maps an `<aside>` inside `<main>` to `complementary`, so this is a recommendation, not a hard rule. If you want to follow the guide strictly, put major complementary regions outside `<main>`.

### Common mistakes

- Primary navigation is placed inside `<aside>`. Navigation belongs in `<nav>`.
- `<aside>` is used as a generic sidebar wrapper, including for the main content. That mislabels the page structure.
- Multiple asides have no names, so the landmark list says “complementary, complementary, complementary.”
- `role="complementary"` is forced onto a nested aside that would otherwise be generic.
- The main content is placed inside an aside, leaving `<main>` with almost nothing.
- An ad is labeled as complementary when it is really just advertising. A landmark for every ad can be noisy; use judgment and label it honestly.
- The author assumes every `<aside>` is a landmark. It is not.

### How to check

Open the accessibility tree. An aside at body or main scope should be `complementary`. An aside inside an article or section should be `complementary` only if it has a name; otherwise it should be `generic`.

Then open the landmark list. If there are several complementary regions, check that their names are distinct and useful.

### The future

The conditional role mapping is durable in HTML-AAM: scope and name decide whether an aside is a landmark. The ARIA APG recommendation about top-level complementary landmarks is guidance, not a requirement, and it can change. Keep the mapping; treat the recommendation as a design choice.

---

## 5. Heading hierarchy: the page’s table of contents

Headings are not font sizes. They are the structure of the document.

### What they are

`<h1>` through `<h6>` are headings. The number is the level. A screen reader can list all headings, jump to the next heading, or jump by level. That heading list is often the fastest way to understand a page.

Two conventions matter:

- **One `<h1>` per page** is a strong best practice. HTML does not require it, and multiple `<h1>` elements are allowed. But browsers do not compute a document outline, so multiple `<h1>` elements usually make the page harder to understand.
- **Do not skip levels** — `h2` to `h4` without an `h3` — is also best practice, not a parser rule. HTML permits it. WCAG does not ban it outright. But screen readers announce the level, so a skipped level suggests missing structure. It can make 1.3.1 Info and Relationships misleading.

Choose the level by the content’s place in the page, then style it with CSS. Never choose `h4` because it “looks right.”

### Where it belongs

- `<h1>`: the page subject. Usually once, usually near the top of `<main>`.
- `<h2>`: major sections of the page.
- `<h3>`: subsections inside an `h2`.
- `<h4>`–`<h6>`: further nesting, used sparingly.
- Reusable cards should accept a heading level as a prop, so the same card can be `h3` on one page and `h4` inside a section on another.
- A dialog should have a heading, and the dialog should be named by it with `aria-labelledby`.

### Why it matters

Headings are the primary navigation model for screen reader users. They support visual scanning for sighted users, reader modes, browser extensions, and search engines. They also work with landmarks: landmarks tell you which room you are in; headings tell you what is inside the room. Neither replaces the other.

### Getting it right

A clean hierarchy looks like this:

```html
<h1>Pricing</h1>

<section aria-labelledby="plans-heading">
  <h2 id="plans-heading">Plans</h2>

  <h3>Starter</h3>
  <p>...</p>

  <h3>Team</h3>
  <p>...</p>
</section>
```

A few rules:

- Use one `<h1>` for the page subject. If the design does not show a visible page title, a visually hidden heading is better than no heading.
- Do not skip levels without a reason. If the page goes from `h2` to `h4`, check whether an `h3` is missing or whether the `h4` is really a subsection.
- Style headings with CSS. Do not pick a level for its size.
- Make heading text describe the content. “Read more” is a link label, not a heading.
- Keep headings out of `<label>` and `<button>`. A heading inside a label pollutes the control’s accessible name and adds noise to the heading list.
- Do not use `aria-level` to fake a heading level on a `<div>` unless you have a strong reason. Native headings are more robust.
- If a card component hard-codes its heading level, make the level configurable.

`<hgroup>` is for a heading plus a subheading or tagline, not for multiple headings:

```html
<hgroup>
  <h1>Dr. Strangelove</h1>
  <p>Or: How I Learned to Stop Worrying and Love the Bomb</p>
</hgroup>
```

### Common mistakes

- `h4` is used because it looks right, producing a page that jumps from `h2` to `h4`.
- A reusable card hard-codes `<h2>` or `<h1>`, so a page with ten cards has ten top-level headings.
- The page has no `<h1>`, or the `<h1>` is the site logo instead of the page subject.
- Headings are used only to make text large or bold. Use CSS for that; keep the heading for structure.
- Desktop and mobile versions both render headings, so the heading list contains duplicates.
- An icon-only heading has no accessible text.
- A “Read more” link is marked as a heading. A heading should describe the content, not an action.
- A `<div>` is styled to look like a heading but has no heading role.
- A component library hard-codes heading levels and cannot be adapted to context.
- A heading is placed inside a `<label>` or a `<button>`, where it pollutes the accessible name and the heading list.
- The author relies on nested `<section>` elements to create heading levels. They do not.
- The author treats “never skip levels” as a strict HTML rule. It is a best practice, not a parser requirement.

### How to check

Open the heading list in a screen reader or the accessibility tree. Check:

- Is there one clear page title?
- Do the levels increase by one as the content nests?
- Are there empty headings?
- Are there headings that only say “Read more” or “Click here”?
- Are there duplicate headings from desktop and mobile versions?
- Does the heading order still make sense if you read only the headings?

That last test is the real one. If the heading list reads like a useful outline, the hierarchy is working.

### The future

The element meanings and the level system are durable. The “one `h1`” and “do not skip” rules are best practices, not parser rules, and they may be explained differently in future guidance. Keep them as strong defaults, but do not claim the HTML parser enforces them.

Screen-reader heading commands and SEO advice change. The user need — a scannable outline — does not.

---

## 6. Landmark completeness: the whole page, not just one element

A page can have a `<main>` and still be hard to navigate. Completeness is about giving users a reliable set of regions and a way to skip the repeated parts.

### What it is

A complete page shell usually has:

- a page-level `<header>` → `banner`
- one or more `<nav>` → `navigation`
- one `<main>` → `main`
- a page-level `<footer>` → `contentinfo`
- `<search>` → `search`
- a named `<form>` → `form`, only when the form deserves its own landmark
- `<aside>` → `complementary`, when it is genuinely complementary
- a skip link as the first focusable element

The skip link is not a landmark. It is a plain link that jumps to `<main>`, and it is mainly for sighted keyboard users who do not use a screen reader. Screen reader users have the landmark list; keyboard users have the skip link. Both are needed.

Landmark names are optional. A single `banner`, `main`, or `contentinfo` does not need a name. Names are mainly needed when the same role appears more than once: several navigation regions, several complementary regions, several forms.

### Where it belongs

- Every page that has repeated site chrome: header, navigation, footer.
- Search belongs in the header or near the top of the page, inside `<search>`.
- A named form belongs only when it is a significant region, such as a checkout form or a standalone newsletter form. Not every form needs to be a landmark.
- A skip link belongs on every page with repeated navigation.

### Why it matters

Landmarks let users bypass the repeated header and navigation. They provide orientation: “I am in main,” “I am in navigation.” They work with screen readers, voice control, switch access, and browser extensions. The skip link covers sighted keyboard users.

Good landmark structure also makes automated tests more stable, because roles and names are part of the page’s public interface.

### Getting it right

A complete shell:

```html
<a class="skip-link" href="#main">Skip to main content</a>

<header>
  <a href="/">Site name</a>
  <search aria-label="Site search">
    <form>...</form>
  </search>
</header>

<nav aria-label="Primary">...</nav>

<main id="main" tabindex="-1">...</main>

<footer>...</footer>
```

A few rules:

- Make the skip link the first focusable element on the page.
- Keep the skip link visible when it receives focus. Do not use `display: none` or the `hidden` attribute.
- Target `<main>` with an `id`, and consider `tabindex="-1"` so focus moves reliably.
- If a sticky header covers the target, add `scroll-margin-top`.
- Give each navigation region a unique name if there is more than one.
- A `<form>` is a landmark only when it has an accessible name. If you do not need a form landmark, leave it unnamed.
- `<search>` is its own landmark. If it contains a form, leave the form unnamed to avoid two landmarks for one search box.
- Use `hidden`, `display: none`, or `inert` for inactive page shells. `opacity: 0` and off-screen positioning leave the content in the accessibility tree.
- Do not put page-level header or footer inside `<main>`. The landmarks disappear.

### Common mistakes

- There are no landmarks at all; the page is a soup of divs.
- There is no skip link, so keyboard users tab through forty links before reaching content.
- The page header is inside `<main>`, so the `banner` landmark disappears.
- Multiple navs are unlabeled, so the landmark list is ambiguous.
- An unnamed `<section>` or `<form>` is expected to be a landmark. It is not.
- Every section is named and every link group is a nav, so the landmark list is overfull.
- Desktop and mobile shells both exist in the DOM. Hidden with `opacity` or `transform`, they create duplicate landmarks and focusable hidden links.
- The skip link is hidden with `display: none` or `hidden`, so it never appears on focus.
- The skip-link target is covered by a sticky header.
- The skip-link target is not focusable in some browsers.
- The skip link says only “Skip,” which is vague. “Skip to main content” is clearer.
- Every form is made a landmark, including small search forms and login forms, adding noise.
- The search field is buried in the page with no `search` landmark.

### How to check

Open the landmark list. You should see a small, sensible set of regions with useful names. If the list is longer than the page’s real structure, you have over-landmarked. If it is shorter, you may have missed a page-level header, footer, or search region.

Then use only the keyboard:

- Press Tab once. The skip link should appear.
- Press Enter. Focus should move to the main content.
- Tab through the page. The focus indicator should always be visible.
- If a sticky header covers the target, the first heading may be hidden underneath it.

Run axe or Lighthouse as a second check. They catch missing landmarks and skip-link problems, but they cannot tell you whether the names are useful.

### The future

The landmark roles and the skip-link principle are durable. The exact behavior of `tabindex="-1"`, `scroll-margin-top`, `inert`, and `<search>` support varies by browser and version. Treat those as current notes.

The durable rule is: **give users a complete, named set of regions, and give keyboard users a way to skip the repeated chrome.**

---

## 7. `button` versus link: action versus navigation

A button does something. A link goes somewhere. The difference is not cosmetic; it changes keyboard behavior, browser behavior, and what the user expects.

### What they are

A `<button>` performs an action in the current context: submit, save, delete, open a menu, open a dialog, toggle a disclosure, play or pause, close.

An `<a href>` navigates to a URL: another page, a section on the same page, a file, an external site, an email address, a download.

Native behavior differs:

- A native button activates with **Enter** and **Space**.
- A native link activates with **Enter** only.
- A link typically supports middle-click, “Open in new tab,” “Copy link address,” and the browser status bar.
- A button does not have a URL, so those link affordances do not apply.
- A button inside a form defaults to `type="submit"`. If it is not meant to submit, write `type="button"`.
- A disabled button is removed from the tab order. If you want it focusable but inactive, use `aria-disabled="true"` and guard the action in JavaScript.

### Where it belongs

- `<button>`: submit, save, delete, open a menu, open a dialog, toggle a disclosure, play or pause, close, load more.
- `<a href>`: another page, a section on the same page, a file, an external site, an email address, a download.
- In a single-page app, use `<a href>` and let the router intercept the click. Do not replace routes with buttons.

A useful test: if the user would want to open it in a new tab, copy the address, or bookmark it, it should be a link. If it changes something on the current page, it should be a button.

### Why it matters

Correct semantics give users the behavior they expect. Links can be opened in a new tab; buttons cannot. Buttons announce as buttons and support Space; links announce as links and support the context menu. Correct semantics also reduce the amount of custom keyboard code you need to write.

### Getting it right

```html
<!-- Action -->
<button type="button" aria-expanded="false" aria-controls="menu">
  Menu
</button>

<!-- Navigation -->
<a href="/pricing">Pricing</a>

<!-- Form submit -->
<button type="submit">Save changes</button>
```

A few rules:

- Use `type="button"` on non-submit buttons inside forms.
- Use `type="submit"` for the button that submits the form.
- Give icon-only buttons an accessible name with visually hidden text or `aria-label`.
- Use `aria-expanded` for a disclosure button, and `aria-controls` to point to the panel.
- Use `aria-pressed` for a toggle button that stays pressed, such as a bold button in an editor.
- Do not add `aria-pressed` to a button that simply performs an action once.
- Keep the focus indicator visible. Never remove it with `outline: none` without replacing it.
- If you use `aria-disabled="true"`, keep the button focusable and explain why the action is unavailable.

### Common mistakes

- `<div onclick="...">` is not focusable by default, has no button role, and has no keyboard support.
- `<a>` without `href` is not a link. It is a placeholder, not focusable, and has no link role.
- `<button>` is used for navigation, so users cannot open the destination in a new tab or copy the link.
- `<a href="#">` is used for an action. It jumps to the top of the page and lies about the behavior.
- A non-submit button inside a form is missing `type="button"`, so it submits the form.
- `disabled` is used when the control should remain focusable; the user cannot discover why it is unavailable.
- The focus outline is removed with `outline: none`, so keyboard users lose their place.
- `role="button"` is added to a div without `tabindex="0"` and Enter/Space handlers. The role alone does not create behavior.
- A button is nested inside a link, or a link inside a button. That is invalid and produces unpredictable activation.
- An icon-only button has no accessible name.
- A link is styled to look like a button. That is fine if it still navigates; the semantics matter more than the appearance.
- A button is styled to look like a link. It is still a button, and it still cannot be opened in a new tab.

### How to check

Use only the keyboard. Tab to the control, then press Enter and Space. A button should respond to both. A link should respond to Enter, and Space should scroll the page.

Right-click the control. A link should offer “Open in new tab” and “Copy link address.” A button should not.

Open the accessibility tree. The role should be `button` or `link`, and the name should match the visible label.

### The future

The action-versus-navigation distinction is durable. The exact context-menu behavior of a link depends on the browser and operating system, and the way focus is drawn changes with CSS. Keep the distinction; test the platforms you support.

---

## 8. Lists: grouping related things

Lists are one of the oldest structures on the web, and one of the most misunderstood. A list is not “anything that looks like a column.” A list is a group of related items.

### What they are

`<ul>` is an unordered list. `<ol>` is an ordered list. `<dl>` is a description list of term/definition or name/value pairs. Each item in a `ul` or `ol` is an `<li>`.

Assistive technology exposes the group as a list. Depending on the screen reader and verbosity settings, it may announce the number of items: NVDA often says “list with 3 items,” JAWS may say “list of 3 items,” VoiceOver may just say “list.” Do not design around an exact announcement; the value is the grouping and the list navigation, not a guaranteed count.

### Where it belongs

- Navigation menus: a list of links inside `<nav>`.
- Feature lists: “What’s included.”
- Steps or instructions: `<ol>`.
- Related links or search results.
- Terms and definitions: `<dl>`.
- Comments or feed items: a list of `<article>` elements.

### Why it matters

Lists communicate that items belong together. Screen readers can jump between lists and list items. The item count, when announced, gives users a sense of size. Lists also survive styling: you can remove the bullets with CSS without changing the HTML structure, with one Safari caveat below.

### Getting it right

A navigation list:

```html
<nav aria-label="Primary">
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/pricing">Pricing</a></li>
    <li><a href="/about">About</a></li>
  </ul>
</nav>
```

A step list:

```html
<ol>
  <li>Choose a plan.</li>
  <li>Enter your details.</li>
  <li>Confirm your order.</li>
</ol>
```

A description list:

```html
<dl>
  <dt>Shipping</dt>
  <dd>Delivered in 3–5 business days.</dd>

  <dt>Returns</dt>
  <dd>Return within 30 days.</dd>
</dl>
```

A few rules:

- Use list markup when the items are a group. Do not use it only to get bullets.
- You can reset the visual style with `list-style: none`, but test the semantics in Safari.
- If the list is no longer announced as a list, add `role="list"` to the `<ul>` or `<ol>`:

```html
<ul role="list">
  <li>...</li>
</ul>
```

- Use `<dl>` for actual term/definition or name/value pairs, not as a generic two-column layout.
- Nested lists are for real hierarchy, not just visual indentation.
- If the list is an interactive menu, use the appropriate ARIA menu pattern. A plain `<ul>` is not a menu widget.

### Common mistakes

- `<div>` and `<span>` structures look like lists but are not lists. Users hear a run of loose text.
- List markup is used only to get bullets, then all the semantics are stripped away.
- Navigation has no list structure, so the links are just a run of links.
- A table is used for a layout list.
- The author promises an exact item count announcement. Screen readers vary.
- `list-style: none` can remove list semantics in Safari/VoiceOver. The list still looks like a list to sighted users, but VoiceOver may not announce it as one.
- Some layout modes, such as flex or grid on the list, can also affect list semantics in some browsers. Check the accessibility tree, not just the visual result.
- `<dl>` is used as a generic two-column layout. Use it for actual term/definition or name/value pairs.
- Nested lists are used only for visual indentation, without a real hierarchy.
- The list role is removed with `role="presentation"` or `role="none"` without a good reason.

### How to check

Open the accessibility tree. A `ul` or `ol` should expose `list`, and each item should expose `listitem`. A `dl` is exposed as a list in the current HTML-AAM mapping, and some platforms describe it as a definition list. An editorial note says that mapping may change, so check that terms and definitions are grouped and announced rather than depending on one role name.

If you have Safari and VoiceOver, test a list with `list-style: none`. If it is no longer announced as a list, add `role="list"`.

Do not rely on the exact count phrase. Check that the group is announced as a list at all.

### The future

The grouping meaning of lists is durable. The exact screen-reader announcement and the Safari quirk are current behavior. Keep the list markup; add `role="list"` when a browser drops the semantics; test the versions you support.

---

## 9. `figure` and `figcaption`: binding a caption to its content

A figure is a self-contained unit that is referenced from the main flow but can be moved without changing the meaning of the document. A chart, a diagram, an image with a caption, a code sample with a filename.

### What they are

`<figure>` is a self-contained unit of content. It is not a landmark. It is exposed as a `figure`, and assistive technology may announce it as a figure.

`<figcaption>` is the caption. It must be the **first or last child** of the figure, and there can be only one. It is tied to the figure semantically, so assistive technology can treat the pair as one unit.

The caption does not replace the image’s `alt` text. They do different jobs:

- `alt` describes what the image shows, for someone who cannot see it.
- `<figcaption>` adds context: the source, the takeaway, the title, the explanation.

Do not duplicate the caption in `alt`, and do not put the only description in the caption.

One important detail: a `<figcaption>` does **not** automatically become the figure’s accessible name. HTML-AAM says the caption does not take part in the figure’s accessible name or description unless the author explicitly references it. If you want the figure to have a name, use `aria-labelledby` to point at the caption:

```html
<figure aria-labelledby="chart-caption">
  <img src="revenue.svg" alt="Bar chart: revenue rises from $2M in Q1 to $5M in Q4.">
  <figcaption id="chart-caption">Revenue by quarter. Source: finance team.</figcaption>
</figure>
```

There is a narrow fallback: if an `<img>` inside a figure has no `alt` and no `title`, and the figure contains the image plus the caption and no other meaningful content, HTML-AAM specifies that the image's name comes from the `figcaption`. This is a fallback, not a design pattern. Write a real `alt`.

### Where it belongs

- A photo or illustration with a caption.
- A chart or diagram with a title, source, or note.
- A code sample with a filename or description.
- A pull quote, often with `<blockquote>` inside the figure.
- A table with additional context. A table has its own `<caption>` element; do not duplicate the caption.

### Why it matters

The caption is bound to the content instead of floating near it. Assistive technology can expose the figure and its caption together. Sighted users get context. The figure groups the content and caption as one unit for styling and layout.

### Getting it right

```html
<figure>
  <img
    src="revenue.svg"
    alt="Bar chart: revenue rises from $2M in Q1 to $5M in Q4.">
  <figcaption>Revenue by quarter. Source: finance team.</figcaption>
</figure>
```

A code sample:

```html
<figure>
  <pre><code>const total = items.reduce((sum, item) => sum + item.price, 0);</code></pre>
  <figcaption>Calculate the order total.</figcaption>
</figure>
```

A few rules:

- Put `<figcaption>` first or last inside the figure. Not in the middle, and not inside a wrapper div.
- Use one `<figcaption>` per figure.
- Write `alt` for the image. Do not use the caption as a substitute for `alt`.
- Do not repeat the caption in `alt`.
- If the figure needs an accessible name, reference the caption with `aria-labelledby`.
- For a complex chart, add a text summary or a data table. A caption alone is not enough.
- Do not use `<figure>` as a generic layout wrapper.

### Common mistakes

- `<figcaption>` is outside a `<figure>`. It has no special meaning there.
- A figure has more than one `<figcaption>`.
- `<figcaption>` is neither the first nor the last child. That is invalid.
- `<figure>` is used as a generic layout wrapper.
- The caption is duplicated in the `alt` text, so screen reader users hear the same thing twice.
- An informative image has no `alt` at all.
- The only description is in the caption, so someone scanning `alt` text misses it.
- A complex chart has no text alternative and no data table.
- A figure has no caption when the content really needs one.
- The author assumes the caption automatically names the figure. It does not.

### How to check

Open the accessibility tree. The figure should be exposed as `figure`. If you used `aria-labelledby`, the figure should have the caption’s text as its name. The image should have its own `alt` text.

Then read the page with images disabled or with a screen reader. The `alt` text and the caption should complement each other, not repeat each other.

### The future

The figure/caption relationship is durable: one caption, first or last child, bound to the figure. The exact screen-reader announcement and the HTML-AAM naming rules are current specification behavior. Keep the structure; do not assume the caption is the figure’s name.

---

## 10. `details` and `summary`: native disclosure

`<details>` is a native disclosure widget. It shows a summary and hides the rest until the user asks for it.

### What they are

`<details>` is the container. `<summary>` is the always-visible control that expands and collapses it. The summary must be the first child of the details element; otherwise it is just a generic element and does not control anything.

The browser provides:

- keyboard support: **Enter** or **Space** on the summary toggles the panel;
- an expanded/collapsed state exposed to assistive technology;
- the `open` attribute to set the initial state;
- a `toggle` event when the state changes;
- the newer `name` attribute, which makes a group of details elements behave like an exclusive accordion — opening one closes the others.

HTML-AAM maps `<details>` to a `group` role. The first `<summary>` maps to `html-summary`, which browsers expose as a disclosure control with an expanded/collapsed state. The exact platform role is button-like, but the important part is the state and the keyboard behavior.

Closed details content is not rendered and is not in the accessibility tree. Browser find-in-page behavior for closed panels has changed over time; do not rely on a closed panel being found.

### Where it belongs

- FAQ entries.
- Progressive disclosure: “Advanced settings,” “Shipping details,” “What’s included.”
- Optional information that most users do not need at first.
- Inline collapsible sections that do not require a modal.

### Why it matters

It is native. It works without JavaScript. It has correct keyboard behavior and state out of the box. It is less code and fewer bugs than a custom accordion. The summary is exposed as the control, and assistive technology announces whether the panel is expanded or collapsed.

### Getting it right

```html
<details>
  <summary>What is your refund policy?</summary>
  <p>You can request a refund within 30 days.</p>
</details>
```

An exclusive accordion:

```html
<details name="faq">
  <summary>Shipping</summary>
  <p>...</p>
</details>

<details name="faq">
  <summary>Returns</summary>
  <p>...</p>
</details>
```

A few rules:

- Put `<summary>` first inside `<details>`.
- Use one `<summary>` per details element. Only the first one controls the panel.
- Use `open` only when the panel should start open.
- Use the `name` attribute only when you want an exclusive accordion. It is newer; check support in your target browsers.
- Style the marker with `summary::marker` or `list-style`. If you remove the marker, add another visible affordance, such as a chevron.
- Keep interactive controls out of `<summary>`. Put them in the panel.
- Do not use `<details>` for a modal dialog. Use `<dialog>` for modal behavior.
- If you build a custom disclosure, use a `<button>` with `aria-expanded` and `aria-controls`, and hide the panel with the `hidden` attribute:

```html
<button type="button" aria-expanded="false" aria-controls="panel">
  Advanced settings
</button>
<div id="panel" hidden>
  ...
</div>
```

The JavaScript must toggle both `aria-expanded` and the `hidden` attribute.

### Common mistakes

- A custom accordion is built from `<div>` elements with click handlers, but no button, no `aria-expanded`, and no relationship between the control and the panel. Keyboard users cannot operate it, and screen readers do not know it is a disclosure.
- `<summary>` is not the first child of `<details>`, so it does not control the panel.
- Multiple summaries exist in one details element. Only the first one is the control; the rest are ordinary content.
- The marker is removed with `list-style: none` or `::-webkit-details-marker` and no other visible affordance is added. Users cannot tell the section is collapsible.
- Interactive controls are placed inside `<summary>`. Clicking them can toggle the details unexpectedly; keep controls in the panel.
- The author expects arrow-key navigation. Native details uses Enter/Space. Arrow keys are not required.
- `<details>` is used for a modal dialog. Use `<dialog>` for modal behavior; details is for inline disclosure.
- The panel is animated without accounting for the closed state or reduced motion.
- The summary text is vague: “More,” “Details,” “Click here.” It should describe what will be revealed.
- The author assumes content inside a closed details element is hidden from search engines. It may still be indexed; do not use details as a hiding strategy for content you do not want found.

### How to check

Use only the keyboard. Tab to the summary, then press Enter and Space. The panel should open and close.

Open the accessibility tree. The summary should expose an expanded/collapsed state, and the state should change when you toggle it.

Read the summary text. It should tell you what will be revealed. “Shipping” is better than “More.”

If you use the `name` attribute, open one panel and confirm that opening another closes the first.

### The future

The native disclosure model is durable: summary first, Enter/Space, expanded/collapsed state. The `name` attribute, `::details-content`, find-in-page behavior, and exact screen-reader announcements are current implementation details. Keep the native element; add a custom button only when the native element cannot meet the design.

---

## The whole page together

Here is a complete starting point with the ten ideas in place:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Pricing — Northwind</title>
  </head>
  <body>
    <a class="skip-link" href="#main">Skip to main content</a>

    <header>
      <a href="/">Northwind</a>
      <search aria-label="Site search">
        <form action="/search">
          <label for="q">Search</label>
          <input id="q" name="q" type="search">
          <button type="submit">Go</button>
        </form>
      </search>
    </header>

    <nav aria-label="Primary">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/pricing" aria-current="page">Pricing</a></li>
        <li><a href="/about">About</a></li>
      </ul>
    </nav>

    <main id="main" tabindex="-1">
      <h1>Pricing</h1>

      <section aria-labelledby="plans-heading">
        <h2 id="plans-heading">Plans</h2>

        <article>
          <h3>Starter</h3>
          <p>For small teams.</p>
        </article>

        <article>
          <h3>Team</h3>
          <p>For growing teams.</p>
        </article>
      </section>

      <section aria-labelledby="faq-heading">
        <h2 id="faq-heading">Questions</h2>

        <details>
          <summary>Can I change plans later?</summary>
          <p>Yes. You can upgrade or downgrade at any time.</p>
        </details>
      </section>
    </main>

    <aside aria-labelledby="related-heading">
      <h2 id="related-heading">Related</h2>
      <ul>
        <li><a href="/guide">Choosing a plan</a></li>
      </ul>
    </aside>

    <footer>
      <p>© 2026 Northwind</p>
    </footer>
  </body>
</html>
```

A few notes about this example:

- The page header is page-level, so it is a `banner`.
- The primary navigation is named “Primary.”
- There is one `main`.
- The two pricing cards are articles because each is a complete plan item. If they were only teasers, they would be sections or list items instead.
- The FAQ uses native `details`.
- The related links are a named `aside`.
- The footer is page-level, so it is `contentinfo`.

---

## A simple checklist

- [ ] There is one visible `<main>`, and it sits only inside `<html>`, `<body>`, `<div>`, an unnamed `<form>`, or a custom element wrapper.
- [ ] The page-level `<header>` is a `banner` and the page-level `<footer>` is `contentinfo`.
- [ ] Nested headers and footers are not forced to `banner` or `contentinfo`.
- [ ] Every `<nav>` has a clear purpose, and repeated navs have unique names.
- [ ] A `<section>` is named with `aria-labelledby` or `aria-label` when it should be a region.
- [ ] A heading inside a section is not assumed to name the section.
- [ ] `<article>` is used only for self-contained, distributable content.
- [ ] `<aside>` is used for complementary content, not for primary navigation or the main content.
- [ ] A major `<aside>` has a name; a minor pull quote may stay unnamed.
- [ ] There is one clear `<h1>`, and heading levels do not skip.
- [ ] Heading levels are chosen by structure, not by font size.
- [ ] Reusable components accept a heading level.
- [ ] The page has a skip link as the first focusable element.
- [ ] The skip link is visible on focus and targets `<main>`.
- [ ] A `<form>` is treated as a landmark only when it has an accessible name.
- [ ] `<search>` is used for search or filtering controls.
- [ ] Buttons are used for actions, and links are used for navigation.
- [ ] Non-submit buttons inside forms have `type="button"`.
- [ ] Lists use `ul`, `ol`, or `dl`; `list-style: none` is tested in Safari.
- [ ] A figure has one `figcaption`, first or last, and the image has its own `alt`.
- [ ] `details` uses a first-child `summary`, and the summary has a clear label.
- [ ] Closed menus use `hidden`, `display: none`, or `inert`, not opacity or off-screen positioning.

---

## What the compact §2 list should say

The compact list in the main reference can stay short. These are the corrections that change meaning:

**`HTML.02.01` — header/nav/main/footer**

Current: “header/footer scoped to section or page.”

Better: “page-level `header`/`footer` are `banner`/`contentinfo`; nested `header`/`footer` are section-scoped roles, not landmarks. Use one `main`, and `nav` only for major navigation blocks.”

**`HTML.02.02` — section vs div**

Current: “`section` implies a named region in the outline.”

Better: “`section` becomes a `region` landmark only when it has an accessible name. A heading does not name it. Browsers do not compute an outline from section nesting.”

**`HTML.02.03` — article**

Current: “posts, comments, cards with their own heading.”

Better: “posts, comments, forum entries, reviews, and self-contained feed items. A card is an `article` only when it is a complete, independent item.”

**`HTML.02.04` — aside**

Current: “related links, ads, pull quotes; it is not a generic sidebar.”

Better: “related links, ads, pull quotes, author bios, and side notes. It is `complementary` at body/main scope; inside sectioning content it needs a name, otherwise it is generic.”

**`HTML.02.05` — heading hierarchy**

Current: “levels reflect structure, not font size; never skip.”

Better: “levels reflect structure, not font size. One `h1` and no skipped levels are strong best practices, not parser rules.”

**`HTML.02.06` — landmark completeness**

Current: “header, nav, main, footer, plus `search` and `form` where relevant.”

Better: “page-level `header`/`footer`, `nav` for major navigation, one `main`, `search`, and a named `form` only when it deserves its own landmark. Add a skip link.”

**`HTML.02.07` — button vs link**

Current: “`button` for actions, `a href` for navigation; never a clickable div.”

Better: “`button` for actions, `a href` for navigation; never a clickable div. Use `type="button"` for non-submit buttons inside forms.”

**`HTML.02.08` — lists**

Current: “announces item count and grouping.”

Better: “exposes the group as a list and may announce the item count; this varies. `list-style: none` can remove list semantics in Safari, so test it and add `role="list"` if needed.”

**`HTML.02.09` — figure and figcaption**

Current: “binds media to its description.”

Better: “binds a caption to a self-contained unit. `figcaption` does not automatically name the figure; use `aria-labelledby` if a name is needed. `alt` and the caption do different jobs.”

**`HTML.02.10` — details/summary**

Current: “FAQ and progressive disclosure; style the marker, do not rebuild it with divs.”

Better: “FAQ and progressive disclosure. Native `details` uses Enter/Space, not arrow keys. A custom disclosure needs a `button` with `aria-expanded` and `aria-controls`.”

---

## Where to learn more

- [WHATWG HTML Standard](https://html.spec.whatwg.org/multipage/)
- [WHATWG HTML: `header`](https://html.spec.whatwg.org/multipage/sections.html#the-header-element)
- [WHATWG HTML: `nav`](https://html.spec.whatwg.org/multipage/sections.html#the-nav-element)
- [WHATWG HTML: `main`](https://html.spec.whatwg.org/multipage/grouping-content.html#the-main-element)
- [WHATWG HTML: `footer`](https://html.spec.whatwg.org/multipage/sections.html#the-footer-element)
- [WHATWG HTML: `search`](https://html.spec.whatwg.org/multipage/grouping-content.html#the-search-element)
- [WHATWG HTML: `section`](https://html.spec.whatwg.org/multipage/sections.html#the-section-element)
- [WHATWG HTML: `article`](https://html.spec.whatwg.org/multipage/sections.html#the-article-element)
- [WHATWG HTML: `aside`](https://html.spec.whatwg.org/multipage/sections.html#the-aside-element)
- [WHATWG HTML: headings](https://html.spec.whatwg.org/multipage/sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)
- [WHATWG HTML: `figure`](https://html.spec.whatwg.org/multipage/grouping-content.html#the-figure-element)
- [WHATWG HTML: `figcaption`](https://html.spec.whatwg.org/multipage/grouping-content.html#the-figcaption-element)
- [WHATWG HTML: `details`](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-details-element)
- [WHATWG HTML: `summary`](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-summary-element)
- [HTML Accessibility API Mappings 1.0](https://w3c.github.io/aria/html-aam/)
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)
- [ARIA Authoring Practices: Landmark Regions](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/)
- [Accessible Name and Description Computation 1.2](https://www.w3.org/TR/accname-1.2/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
