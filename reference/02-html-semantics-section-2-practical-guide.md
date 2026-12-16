# The ten concepts of §2: a practical guide

This guide explains the ten rules in §2 of the HTML semantics reference. Each concept is covered in four parts:

- **How to use it** — the practical rule and a small example.
- **Why we use it** — what real people gain.
- **When it fails** — how the element breaks even when someone tries to use it.
- **What happens when we don't use it** — the cost of leaving it out.

The durable rules come from the HTML Standard, WAI-ARIA, and the HTML accessibility mappings. Browser and screen-reader behavior is current as of **December 2026**, so test the tools you support.

## Contents

1. `header`, `nav`, `main`, and `footer` — the page frame
2. `section` versus `div` — meaning versus a box
3. `article` — a self-contained piece of content
4. `aside` — supporting content
5. Heading hierarchy — the page's table of contents
6. Landmark completeness — the whole page, not just one element
7. `button` versus link — action versus navigation
8. Lists — grouping related things
9. `figure` and `figcaption` — binding a caption to its content
10. `details` and `summary` — native disclosure

---

## 1. `header`, `nav`, `main`, and `footer` — the page frame

These four elements mark the main rooms of a page.

### How to use it

- Put one **page-level `<header>`** at the top for the logo, site name, search box, or account menu.
- Put a **page-level `<footer>`** at the bottom for copyright, legal links, contact information, or secondary navigation.
- Put **`<nav>`** around major navigation blocks only: primary navigation, breadcrumbs, a table of contents, pagination. A small group of related links is not automatically a navigation landmark.
- Put **`<main>`** around the content that is unique to this page. Use one visible `<main>`.
- If there are several `<nav>` regions, give each a unique name with `aria-label` or `aria-labelledby`: “Primary,” “Footer,” “Breadcrumb,” “On this page.” A single `<nav>` can be unnamed.
- A `<header>` and `<footer>` inside an `<article>` are fine for the article’s title, byline, date, and tags. They are not page landmarks.

```html
<a class="skip-link" href="#main">Skip to main content</a>

<header>
  <a href="/">Site name</a>
</header>

<nav aria-label="Primary">
  <ul>...</ul>
</nav>

<main id="main" tabindex="-1">
  ...
</main>

<footer>...</footer>
```

A few practical rules:

- Page-level `<header>` maps to `banner`. Page-level `<footer>` maps to `contentinfo`.
- A `<header>` or `<footer>` inside `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>` is **not** a page banner or page footer. It gets the section-scoped role `sectionheader` or `sectionfooter`, which is not a landmark. Browsers may even leave it out of the accessibility tree when it has no name, is not focusable, and exposes nothing else.
- `<nav>` maps to `navigation` whenever it is exposed. `<main>` maps to `main`.
- HTML limits the ancestors of `<main>` to `<html>`, `<body>`, `<div>`, a `<form>` without an accessible name, and autonomous custom elements. Put `<main>` directly under `<body>` or inside plain wrapper divs.
- Give `<main>` an `id` so the skip link can target it. `tabindex="-1"` is not required by the HTML specification, but it makes the target reliably focusable in more browsers.
- If a sticky header covers the top of the content, add `scroll-margin-top` to the target.

### Why we use it

- Screen-reader users can open a landmark list and jump straight to “main” or “navigation” instead of tabbing through forty links.
- Voice-control users can target named regions.
- Keyboard users get a reliable target for a skip link.
- Landmarks give orientation: “I am in the banner.” “I am in main.” “There are two navigation regions: Primary and Footer.”
- Tests can query stable roles and names instead of fragile CSS classes.

### When it fails

- **The header is placed inside `<main>`** to satisfy a layout wrapper. It stops being the page banner. The `banner` landmark disappears.
- **Two visible `<main>` elements** are rendered because desktop and mobile versions are both in the DOM. Only one may be visible; the others must be genuinely hidden.
- **An off-canvas menu is hidden with `opacity: 0` or `transform: translateX(-100%)`.** It still exists in the accessibility tree, creating duplicate landmarks and focusable links that are invisible.
- **Every link group is wrapped in `<nav>`.** The landmark list becomes noise.
- **Several `<nav>` elements have no names.** They all announce as “navigation,” and users cannot tell them apart.
- **A nested `<header>` or `<footer>` is forced to `role="banner"` or `role="contentinfo"`.** The role lies about the page structure.
- **The skip link is hidden with `display: none` or `hidden`.** Keyboard users can never reach it.
- **A sticky header covers the skip-link target.** Focus moves, but the first heading is hidden underneath.

### What happens when we don't use it

- The page becomes a soup of `<div>` elements. Screen-reader users get no jump targets and must read through everything.
- There is no `main` landmark, so the skip link has no natural destination.
- There is no `banner` or `contentinfo`, so users lose the sense of where the page begins and ends.
- Keyboard users tab through the repeated header and navigation on every page before reaching content.
- Voice control and tests have no reliable names to target.

---

## 2. `section` versus `div` — meaning versus a box

A `<section>` is a themed part of a page. A `<div>` is a plain box for layout or styling.

### How to use it

- Use `<section>` for a titled block that belongs in the page structure: pricing plans, an FAQ category, a chapter, a dashboard area with its own heading.
- Give the section a heading. If it should be a landmark, connect the section to that heading with `aria-labelledby`:

```html
<section aria-labelledby="plans-heading">
  <h2 id="plans-heading">Plans</h2>
  <p>Choose the plan that fits your team.</p>
</section>
```

- If there is no visible heading but the section still needs a name, use `aria-label`.
- Use `<div>` for grid wrappers, flex containers, spacing wrappers, backgrounds, and purely visual grouping.
- Use `<article>` when the block is self-contained and could stand alone. Use `<section>` when it is a themed part of the current page.

A simple test:

- Would I put this block in the page’s table of contents? → `<section>`.
- Does it exist only to make the layout work? → `<div>`.
- Could it be published on its own? → `<article>`.

### Why we use it

- A **named section** maps to the `region` landmark. Users get another jump target.
- The heading inside gives them a target in the heading list. Together, landmarks and headings make a long page navigable at two levels.
- An unnamed section is still useful as a grouping hook for CSS and document structure. It just does not become a landmark.
- The element gives tests and tools a stable meaning for “this is a real part of the page.”

### When it fails

- **A section has a heading but no accessible name.** It is still generic, not a region. The author thinks it is a landmark; the browser disagrees.
- **Every section is named.** The landmark list becomes “region, region, region” and loses value.
- **`<section>` is used only to get a block-level box.** That is what `<div>` is for.
- **A `<div>` is used for a major titled block that should be a region.** Users lose a useful jump target.
- **Two sections share the same name**, such as “Details.” Users cannot tell them apart.
- **The `aria-label` does not match the visible heading.** Voice-control users cannot use the words they see.
- **Nested sections are expected to create heading levels.** Browsers never implemented that outline algorithm. You must write the heading levels yourself.
- **A section has neither a heading nor a name.** It is usually just a div with extra steps.

### What happens when we don't use it

- If everything is a `<div>`, there are no region landmarks and no thematic grouping. Users cannot jump to major parts of the page.
- If everything is a `<section>`, the page is full of unnamed or redundant sections. Either they add nothing to the accessibility tree, or they flood the landmark list.
- The heading list and the landmark list become disconnected.
- Voice-control users cannot say “click Plans” when the region has no name.
- Tests cannot find sections by role and name.

---

## 3. `article` — a self-contained piece of content

An `<article>` is a complete piece of content that could stand on its own.

### How to use it

- Use `<article>` for blog posts, news stories, comments, forum entries, reviews, feed items, and cards only when the card is the complete item, such as a full job listing.
- Give the article a heading. Choose the heading level from the page context: an `h1` on a post page, an `h2` or `h3` in a feed.
- Use `<header>` and `<footer>` inside the article for the title, byline, date, tags, or share controls. They are not page landmarks.
- A nested `<article>` is allowed for real containment, such as a comment inside a blog post.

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

### Why we use it

- It tells assistive technology and reader modes that this is a complete unit, not just another section.
- It scopes the article’s `<header>` and `<footer>` correctly.
- It supports nested structures, such as a post with comments.
- It gives authors a clear rule for separating primary content from supporting content.

### When it fails

- **Every card is marked as an article** just because it has a heading. A teaser card is not self-contained. This creates false structure.
- **The whole page is wrapped in `<article>` for SEO.** The element does not mean that, and it does not improve ranking by itself.
- **`<article>` is treated as a landmark.** It is not one. It does not appear in the landmark list.
- **Articles are nested without a real parent-child relationship.** The nesting should mean something.
- **An article has no heading.** Not strictly required, but a self-contained unit usually needs one.
- **Every article title is an `h1`.** A page with ten feed items ends up with ten top-level headings.
- **A card with a heading is treated as an article** even though it is only a teaser for content elsewhere.

### What happens when we don't use it

- Complete content units become generic divs or sections. Screen readers cannot perceive article boundaries, and article navigation — where a screen reader offers it — is unavailable.
- Reader modes have to rely on heuristics instead of clear structure.
- Nested `<article>` relationships, such as comments inside a post, are lost.
- The article’s own header and footer are not scoped to the article.

---

## 4. `aside` — supporting content

An `<aside>` is for content related to the main content but not essential to understanding it.

### How to use it

- Use `<aside>` for related links, a supporting sidebar, a pull quote, an ad, an author bio, a note, a caveat, or a glossary entry.
- At `<body>` or `<main>` scope, `<aside>` maps to `complementary`.
- Inside `<article>`, `<aside>`, `<nav>`, or `<section>`, `<aside>` maps to `complementary` only when it has an accessible name. Without a name, it maps to `generic`.
- Name major asides with their visible heading:

```html
<aside aria-labelledby="related-heading">
  <h2 id="related-heading">Related</h2>
  <ul>...</ul>
</aside>
```

- Leave minor asides, such as a pull quote inside an article, unnamed if they do not need to be landmarks.
- If there is more than one named aside, give each a unique name.

### Why we use it

- It separates supporting content from the main flow.
- When exposed as `complementary`, users can find it or skip it as a region.
- When an aside is unnamed inside an article, it stays out of the landmark list, avoiding noise.
- Names distinguish multiple complementary regions: “Related,” “About the author.”

### When it fails

- **Primary navigation is placed inside `<aside>`.** Navigation belongs in `<nav>`.
- **`<aside>` is used as a generic sidebar wrapper**, including for the main content. That mislabels the page structure.
- **Multiple asides have no names.** The landmark list says “complementary, complementary.”
- **`role="complementary"` is forced onto a nested aside** that would otherwise be generic.
- **The main content is placed inside an aside**, leaving `<main>` with almost nothing.
- **An ad is labeled as complementary when it is really just advertising.** A landmark for every ad can be noisy; use judgment and label honestly.
- **The author assumes every `<aside>` is a landmark.** It is not. The role depends on scope and name.

### What happens when we don't use it

- Supporting content becomes generic divs. Users cannot find or skip it as a region.
- Sidebars and related links lose their “by the way” meaning.
- The page cannot distinguish main content from supporting content structurally.
- There is no `complementary` landmark for users who want to review supporting material.

---

## 5. Heading hierarchy — the page’s table of contents

Headings are not font sizes. They are the structure of the document.

### How to use it

- Use one `<h1>` for the page subject. Use `<h2>` for major sections, `<h3>` for subsections inside an `<h2>`, and `<h4>`–`<h6>` for deeper nesting, used sparingly.
- Choose the level by the content’s place in the page, then style it with CSS. Never choose `h4` because it looks right.
- A reusable card should accept a heading level as a prop, so the same card can be `h3` on one page and `h4` inside another section.
- A dialog should have a heading, and the dialog should be named by it with `aria-labelledby`.
- Keep headings out of `<label>` and `<button>` elements.
- Use `<hgroup>` for a heading plus a subheading or tagline, not for multiple unrelated headings.
- Do not use `aria-level` on a `<div>` to fake a heading level unless there is a strong reason.

Two conventions are best practices, not parser rules:

- **One `<h1>` per page.** HTML allows multiple `h1` elements, but browsers do not compute a document outline. Multiple `h1` elements usually make the page harder to understand.
- **Do not skip levels.** HTML permits skipping, and WCAG does not ban it outright. But screen readers announce the level, so a skipped level suggests missing structure.

### Why we use it

- Headings are the primary navigation model for screen-reader users. They can list all headings, jump to the next heading, or jump by level.
- They support visual scanning for sighted users, reader modes, browser extensions, and search engines.
- They work with landmarks: landmarks tell you which room you are in; headings tell you what is inside the room.
- A clean heading list lets someone understand the page by reading only the headings.

### When it fails

- **An `h4` is used because it looks right.** The page jumps from `h2` to `h4`, and the heading list looks broken.
- **A reusable card hard-codes `h2` or `h1`.** A page with ten cards ends up with ten top-level headings.
- **The page has no `h1`**, or the `h1` is the site logo instead of the page subject.
- **Headings are used only to make text large or bold.** The heading list fills with noise.
- **Desktop and mobile versions both render headings.** The heading list contains duplicates.
- **An icon-only heading has no accessible text.**
- **A “Read more” link is marked as a heading.** A heading should describe content, not an action.
- **A `<div>` is styled to look like a heading** but has no heading role.
- **A component library hard-codes heading levels** and cannot adapt to context.
- **A heading is placed inside a `<label>` or `<button>`.** It pollutes the control’s accessible name and adds noise to the heading list.
- **The author relies on nested sections to create heading levels.** They do not.

### What happens when we don't use it

- Screen-reader users lose the fastest way to understand a page. They must move through content linearly.
- The page may look structured on screen, but the heading list is empty or chaotic.
- Reader modes and browser extensions cannot outline the content.
- Search engines and AI tools lose a clear signal of what the page is about and how it is organized.
- A long page becomes a wall of text rather than a navigable document.

---

## 6. Landmark completeness — the whole page, not just one element

A page can have a `<main>` and still be hard to navigate. Completeness means giving users a reliable set of regions and a way to skip repeated chrome.

### How to use it

A complete page shell usually has:

- a page-level `<header>` → `banner`;
- one or more `<nav>` → `navigation`;
- one `<main>` → `main`;
- a page-level `<footer>` → `contentinfo`;
- `<search>` → `search`, when the page has search or filtering controls;
- a named `<form>` → `form`, only when the form deserves its own landmark;
- `<aside>` → `complementary`, when it is genuinely complementary;
- a skip link as the first focusable element.

```html
<a class="skip-link" href="#main">Skip to main content</a>

<header>
  <a href="/">Site name</a>
  <search aria-label="Site search">
    <form action="/search">
      <label for="q">Search</label>
      <input id="q" name="q" type="search">
      <button type="submit">Go</button>
    </form>
  </search>
</header>

<nav aria-label="Primary">...</nav>

<main id="main" tabindex="-1">...</main>

<footer>...</footer>
```

Practical rules:

- The skip link must be visible when it receives focus. Do not use `display: none` or `hidden`.
- Target `<main>` with an `id`, and consider `tabindex="-1"` so focus moves reliably.
- If a sticky header covers the target, add `scroll-margin-top`.
- Give each navigation region a unique name when there is more than one.
- A `<form>` is a landmark only when it has an accessible name. If the form does not need to be a landmark, leave it unnamed.
- `<search>` is its own landmark. If it contains a form, leave the form unnamed to avoid two landmarks for one search box.
- Hide inactive page shells with `hidden`, `display: none`, or `inert`. `opacity: 0` and off-screen positioning leave content in the accessibility tree.
- Do not put a page-level header or footer inside `<main>`.

### Why we use it

- Landmarks let users bypass the repeated header and navigation.
- They provide orientation: “I am in main,” “I am in navigation.”
- They work with screen readers, voice control, switch access, and browser extensions.
- The skip link covers sighted keyboard users.
- Good landmark structure makes automated tests more stable.

### When it fails

- **There are no landmarks at all.** The page is a soup of divs.
- **There is no skip link.** Keyboard users tab through forty links before reaching content.
- **The page header is inside `<main>`.** The `banner` landmark disappears.
- **Multiple navs are unlabeled.** The landmark list is ambiguous.
- **An unnamed `<section>` or `<form>` is expected to be a landmark.** It is not.
- **Every section is named and every link group is a nav.** The landmark list is overfull.
- **Desktop and mobile shells both exist in the DOM**, hidden with opacity or transforms. They create duplicate landmarks and focusable hidden links.
- **The skip link is hidden with `display: none` or `hidden`.** It never appears on focus.
- **The skip-link target is covered by a sticky header.**
- **The skip link says only “Skip.”** It is vague. “Skip to main content” is clearer.
- **Every form is made a landmark**, including small search and login forms, adding noise.
- **The search field is buried in the page with no `search` landmark.**

### What happens when we don't use it

- Screen-reader users have no way to jump to the main content or bypass repeated navigation.
- Sighted keyboard users have to tab through the header on every page.
- Users cannot tell which region they are in, and voice-control users have nothing meaningful to target.
- Search and forms are harder to find.
- Automated tests have to rely on brittle CSS selectors instead of stable roles and names.

---

## 7. `button` versus link — action versus navigation

A button does something. A link goes somewhere.

### How to use it

- Use `<button>` for actions in the current context: submit, save, delete, open a menu, open a dialog, toggle a disclosure, play or pause, close, load more.
- Use `<a href>` for navigation: another page, a section on the same page, a file, an external site, an email address, a download.
- In a single-page app, use `<a href>` and let the router intercept the click. Do not replace routes with buttons.
- A button inside a form defaults to `type="submit"`. If it is not meant to submit, write `type="button"`.
- Give icon-only buttons an accessible name with visually hidden text or `aria-label`.
- Use `aria-expanded` and `aria-controls` for a disclosure button.
- Use `aria-pressed` for a toggle button that stays pressed, such as a bold button in an editor. Do not add `aria-pressed` to a button that simply performs an action once.
- Keep the focus indicator visible. Never remove it with `outline: none` without replacing it.
- A native `disabled` button is removed from the tab order. If you want it focusable but inactive, use `aria-disabled="true"` and guard the action in JavaScript.

A useful test:

- Would the user want to open it in a new tab, copy the address, or bookmark it? → link.
- Does it change something on the current page? → button.

### Why we use it

- Correct semantics give users the behavior they expect. Links can be opened in a new tab; buttons cannot. Buttons announce as buttons and support Space; links announce as links and support the context menu.
- Correct semantics reduce the amount of custom keyboard code you need.
- Tests and voice control can find controls by role and name.

### When it fails

- **A `<div onclick="...">`** is not focusable by default, has no button role, and has no keyboard support.
- **An `<a>` without `href`** is not a link. It is a placeholder, not focusable, and has no link role.
- **A `<button>` is used for navigation.** Users cannot open the destination in a new tab or copy the link.
- **An `<a href="#">` is used for an action.** It jumps to the top of the page and lies about the behavior.
- **A non-submit button inside a form is missing `type="button"`.** It submits the form.
- **`disabled` is used when the control should stay focusable.** The user cannot discover why it is unavailable.
- **The focus outline is removed with `outline: none`.** Keyboard users lose their place.
- **`role="button"` is added to a div without `tabindex="0"` and Enter/Space handlers.** The role alone does not create behavior.
- **A button is nested inside a link, or a link inside a button.** That is invalid and produces unpredictable activation.
- **An icon-only button has no accessible name.**
- **A link is styled to look like a button.** That is fine if it still navigates; semantics matter more than appearance.
- **A button is styled to look like a link.** It is still a button, and it still cannot be opened in a new tab.

### What happens when we don't use it

- Clickable divs are invisible to screen readers as controls, cannot be reached by keyboard, and have no Enter or Space behavior.
- Links used for actions break the expectations of new-tab, middle-click, and copy-link.
- Buttons used for navigation remove those link affordances.
- Missing accessible names leave users hearing only “button” with no clue what it does.
- Missing `type="button"` causes accidental form submissions and page reloads.

---

## 8. Lists — grouping related things

A list is a group of related items. It is not “anything that looks like a column.”

### How to use it

- Use `<ul>` for unordered lists, `<ol>` for ordered lists or steps, and `<dl>` for description lists of term/definition or name/value pairs.
- Use `<li>` for items inside `<ul>` and `<ol>`.
- Use lists for navigation menus, feature lists, steps, related links, search results, comments or feed items, and terms with definitions.
- You can reset the visual style with CSS `list-style: none`, but test in Safari: removing list markers can remove list semantics in Safari/VoiceOver. If that happens, add `role="list"` to the list.
- Some layout modes, such as flex or grid on the list, can also affect list semantics in some browsers. Check the accessibility tree, not just the visual result.
- Use `<dl>` for actual term/definition or name/value pairs, not as a generic two-column layout.
- Use nested lists for real hierarchy, not just visual indentation.
- A plain `<ul>` is not an interactive menu widget. If you need an ARIA menu pattern, use the appropriate ARIA roles and keyboard behavior.

### Why we use it

- Lists communicate that items belong together. Screen readers can jump between lists and list items.
- The screen reader may announce the number of items. NVDA often says “list with 3 items,” JAWS may say “list of 3 items,” and VoiceOver may just say “list.” Do not design around an exact announcement; the grouping itself is the value.
- Lists survive styling: you can remove bullets without changing the HTML structure, with the Safari caveat above.
- Lists give tests and tools a stable structure for grouped content.

### When it fails

- **A `<div>` and `<span>` structure looks like a list but is not a list.** Users hear a run of loose text.
- **List markup is used only to get bullets, then all the semantics are stripped away.**
- **Navigation has no list structure.** The links are just a run of links.
- **A table is used for a layout list.**
- **The author promises an exact item-count announcement.** Screen readers vary.
- **`list-style: none` removes list semantics in Safari/VoiceOver.** The list still looks like a list to sighted users, but VoiceOver may not announce it as one.
- **Flex or grid layout on the list affects list semantics in some browsers.**
- **`<dl>` is used as a generic two-column layout.** Use it only for real name/value pairs.
- **Nested lists are used only for visual indentation**, without a real hierarchy.
- **The list role is removed with `role="presentation"` or `role="none"`** without a good reason.

### What happens when we don't use it

- Screen-reader users hear items one after another with no sense of grouping or size.
- They cannot jump from list to list or use list-item navigation.
- Navigation menus become an undifferentiated run of links.
- Feature lists, steps, and related links lose their structure.
- Tests and tools cannot find or count the group.

---

## 9. `figure` and `figcaption` — binding a caption to its content

A `<figure>` is a self-contained unit of content. A `<figcaption>` is the caption bound to it.

### How to use it

- Use `<figure>` for a photo or illustration with a caption, a chart or diagram with a title, source, or note, a code sample with a filename or description, a pull quote with a `<blockquote>`, or a table with additional context.
- Put `<figcaption>` as the **first or last child** of the figure. Do not put it in the middle or inside a wrapper div.
- Use one `<figcaption>` per figure.
- Write real `alt` text for the image. The caption adds context: the source, the takeaway, the title, or the explanation.
- Do not duplicate the caption in `alt`, and do not put the only description in the caption.
- A `<figcaption>` does **not** automatically become the figure’s accessible name. HTML-AAM says the caption does not take part in the figure’s accessible name or description unless the author explicitly references it. If the figure needs a name, use `aria-labelledby` to point at the caption:

```html
<figure aria-labelledby="chart-caption">
  <img
    src="revenue.svg"
    alt="Bar chart: revenue rises from $2M in Q1 to $5M in Q4.">
  <figcaption id="chart-caption">
    Revenue by quarter. Source: finance team.
  </figcaption>
</figure>
```

- There is a narrow fallback: if an `<img>` inside a figure has no `alt` and no `title`, and the figure contains the image plus the caption and no other meaningful content, HTML-AAM specifies that the image’s name comes from the `figcaption`. This is a fallback, not a design pattern. Write a real `alt`.
- For a complex chart, add a text summary or a data table. A caption alone is not enough.
- Do not use `<figure>` as a generic layout wrapper.

### Why we use it

- The caption is bound to the content instead of floating near it.
- Assistive technology can expose the figure and its caption together.
- Sighted users get context, and the figure groups the content and caption for styling and layout.
- The `<figure>` role tells assistive technology that this is a self-contained unit.

### When it fails

- **`<figcaption>` is outside a `<figure>`.** It has no special meaning there.
- **A figure has more than one `<figcaption>`.** That is invalid.
- **`<figcaption>` is neither the first nor the last child.** That is invalid.
- **`<figure>` is used as a generic layout wrapper.** That creates false figure semantics.
- **The caption is duplicated in the `alt` text.** Screen-reader users hear the same thing twice.
- **An informative image has no `alt` at all.**
- **The only description is in the caption.** Someone scanning `alt` text misses it.
- **A complex chart has no text alternative and no data table.**
- **A figure has no caption when the content really needs one.**
- **The author assumes the caption automatically names the figure.** It does not.

### What happens when we don't use it

- The caption sits near the image as a separate paragraph. Assistive technology may read the caption separately from the content, losing the association.
- Screen readers cannot treat the image and its caption as one unit.
- When the layout changes on a small screen, the caption can drift away from the content it describes.
- The figure content is not exposed as a figure at all.
- People who read the `alt` text and people who read the caption get incomplete or inconsistent information.

---

## 10. `details` and `summary` — native disclosure

`<details>` is a native show/hide widget. `<summary>` is the always-visible control that expands and collapses it.

### How to use it

- Use `<details>` for FAQ entries, progressive disclosure (“Advanced settings,” “Shipping details,” “What’s included”), and optional information that most users do not need at first.
- Put `<summary>` as the first child of `<details>`. Use one `<summary>` per details element. Only the first summary controls the panel.
- Write summary text that describes what will be revealed. “Shipping” is better than “More.”
- Use the `open` attribute only when the panel should start open.
- Use the `name` attribute only when you want an exclusive accordion, where opening one closes the others. It is newer, so check support in your target browsers.
- Style the marker with `summary::marker` or `list-style`. If you remove the marker, add another visible affordance, such as a chevron.
- Keep interactive controls out of `<summary>`. Put them in the panel.
- Do not use `<details>` for a modal dialog. Use `<dialog>` for modal behavior.
- If you build a custom disclosure, use a `<button>` with `aria-expanded` and `aria-controls`, and hide the panel with the `hidden` attribute. The JavaScript must toggle both `aria-expanded` and `hidden`.

```html
<details>
  <summary>What is your refund policy?</summary>
  <p>You can request a refund within 30 days.</p>
</details>
```

A few facts:

- HTML-AAM maps `<details>` to the `group` role. The first `<summary>` maps to `html-summary`, which browsers expose as a disclosure control with an expanded or collapsed state.
- Keyboard behavior is **Enter** and **Space** on the summary. Arrow keys are not required.
- Closed details content is not rendered and is not in the accessibility tree. Browser find-in-page behavior for closed panels has changed over time; do not rely on a closed panel being found.
- Content inside a closed details element may still be indexed by search engines. Do not use details as a hiding strategy for content you do not want found.

### Why we use it

- It is native. It works without JavaScript.
- It has correct keyboard behavior and state out of the box.
- It is less code and fewer bugs than a custom accordion. The summary is exposed as the control, and assistive technology announces whether the panel is expanded or collapsed.
- Progressive disclosure keeps the page scannable and lets users reveal optional information when they need it.

### When it fails

- **A custom accordion is built from `<div>` elements with click handlers**, but no button, no `aria-expanded`, and no relationship between the control and the panel. Keyboard users cannot operate it, and screen readers do not know it is a disclosure.
- **`<summary>` is not the first child of `<details>`.** It does not control the panel.
- **Multiple summaries exist in one details element.** Only the first is the control; the rest are ordinary content.
- **The marker is removed with no other visible affordance.** Users cannot tell the section is collapsible.
- **Interactive controls are placed inside `<summary>`.** Clicking them can toggle the details unexpectedly.
- **The author expects arrow-key navigation.** Native details uses Enter and Space.
- **`<details>` is used for a modal dialog.** Use `<dialog>` for modal behavior; details is for inline disclosure.
- **The panel is animated without accounting for the closed state or reduced motion.**
- **The summary text is vague:** “More,” “Details,” “Click here.”
- **The author assumes closed details content is hidden from search engines.** It may still be indexed.

### What happens when we don't use it

- FAQ and optional content stay fully expanded, making the page long and hard to scan.
- Or the team builds a custom accordion and misses keyboard support, expanded state, or the relationship between control and panel.
- Screen-reader users do not know that a section can be expanded or whether it is currently open.
- Keyboard users cannot open or close the section at all.
- Users who need reduced motion may be hit by animations that ignore their setting.

---

## The one rule behind all ten

Use the element for its meaning, not for its look.

- CSS can change how something looks. It does not change the element’s role, name, or behavior for assistive technology.
- A `<div>` styled like a button is still a div.
- A `<section>` with a heading but no accessible name is still generic.
- An `<aside>` that looks like a sidebar is not automatically complementary.
- A `<figcaption>` that sits next to an image does not automatically name the figure.

When in doubt, ask: **What is this thing? Then choose the element that already means that.**

## Sources

- [WHATWG HTML Standard](https://html.spec.whatwg.org/multipage/)
- [HTML Accessibility API Mappings](https://w3c.github.io/aria/html-aam/)
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)
- [Accessible Name and Description Computation 1.2](https://www.w3.org/TR/accname-1.2/)
- [ARIA Authoring Practices: Landmark Regions](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
