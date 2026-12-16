# The 8 parts of an HTML page, explained simply

This guide explains the first eight rules in the HTML section of this reference. They are the instructions at the top of a web page that you never see on screen, but that decide how the page behaves in browsers, phones, screen readers, search engines, and AI tools.

You do not need to be a developer to follow it. Each section explains one idea in plain language, shows a small example, and lists the mistakes that cause real problems.

A simple way to think about it: a web page is like a document you hand to someone else. Before they read the content, they need to know which rulebook it follows, what language it is in, what it is called, and how it should fit on the page. These eight rules answer those questions.

## 1. The doctype: the browser's rulebook

The very first line of an HTML file is a small instruction:

```html
<!doctype html>
```

It is not a tag, it does not show anything, and it does not load anything. Its only job is to tell the browser: "use modern rules for this page."

### Why it matters

Without that line, browsers fall back to **quirks mode**. That is an old compatibility mode from the early days of the web. In quirks mode, some heights behave differently, tables and form fields can size differently, and old CSS tricks work when they should not.

The result looks like a CSS bug, but it is not. The browser is simply following an older rulebook. One missing line can make a layout collapse on one page and work on every other page.

### Getting it right

Put the doctype on the very first line, before the `<html>` tag:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>My page</title>
  </head>
  <body>
    <h1>Hello</h1>
  </body>
</html>
```

A few rules:

- Write it once per document.
- Every full page needs one, including error pages, login pages, email templates, and pages loaded inside iframes.
- Do not put it in fragments, components, or `<template>` content. It belongs to the document, not to a piece of a page.
- Do not add it with JavaScript after the page has loaded. The browser chooses the mode while reading the page and cannot change its mind later.

Blank lines and comments before the doctype are tolerated. A stray character, a PHP warning, or a script before it is not. That is why a debug message at the top of the page can silently break the layout.

### Common mistakes

- Forgetting it on an error page or a preview page.
- Using an old, long doctype from HTML 4 or XHTML.
- Letting a plugin, a server error, or a cookie banner print something before it.
- Putting it inside a `<template>` or an HTML fragment.
- Assuming an iframe inherits the parent page's doctype. Each document has its own.

### How to check

Open the browser console and run:

```js
document.compatMode
```

`"CSS1Compat"` means the page is using modern rules. `"BackCompat"` means it is in quirks mode.

You can also open the page source. The first line should be `<!doctype html>`.

### The future

The doctype is permanent. HTML is a living standard, and the short doctype is the required start of every modern HTML document. There is no replacement coming.

## 2. The `lang` attribute: what language is this?

The `<html>` tag can carry a language label:

```html
<html lang="en">
```

This tells browsers and assistive technology that the page is written in English. For a French page, use `lang="fr"`. For Brazilian Portuguese, use `lang="pt-BR"`.

### Why it matters

A screen reader is software that reads the page aloud. When it knows the language, it chooses the right voice and pronunciation rules. English read with a French voice is hard to understand, and the same is true in reverse.

The language label also helps:

- browsers choose the right hyphenation rules;
- spellcheckers pick the right dictionary;
- translation tools detect the page language;
- browsers pick the correct shapes for Chinese and Japanese characters;
- search engines understand who the page is for.

A missing language is an accessibility failure under WCAG 3.1.1, the international guideline for web accessibility. A wrong language can be worse than no language, because the screen reader confidently uses the wrong pronunciation.

### Getting it right

Use a standard language code, not the English name of the language:

- `en` or `en-US` for English;
- `en-GB` for British English;
- `fr` for French;
- `pt-BR` for Brazilian Portuguese;
- `ar` for Arabic;
- `zh-Hans` for simplified Chinese.

Use a hyphen, not an underscore. `en_US` is not valid. `English` is not valid.

When a page contains a phrase in another language, mark just that phrase:

```html
<p>Our Paris team says <span lang="fr">bonjour</span> every morning.</p>
```

If the whole page changes language, update the root element:

```js
document.documentElement.lang = "fr";
```

For Arabic or Hebrew, also set the reading direction:

```html
<html lang="ar" dir="rtl">
```

### Common mistakes

- Leaving `lang` off the page entirely.
- Writing `lang="en_US"` or `lang="English"`.
- Hardcoding `lang="en"` in a shared layout that serves every language.
- Changing the text in a single-page app without changing the `lang` value.
- Forgetting to mark foreign quotes, names, and phrases.
- Setting `lang` but forgetting `dir` for right-to-left languages.

### How to check

In the console:

```js
document.documentElement.lang
```

It should match the page you are looking at. Run an accessibility checker such as axe; it flags a missing or invalid language. If you use a screen reader, listen to a sentence with a foreign phrase and confirm that the voice changes.

### The future

Language labels matter more every year. Translation tools, AI reading assistants, voice interfaces, and reader modes all use them to decide how to speak and translate a page. Auto-detection helps, but it is not a replacement for a correct label.

One thing `lang` does not do: it does not translate the page. It only labels it.

## 3. Head order: what loads first

The `<head>` section is a list of instructions for the browser: the character set, the page title, styles, scripts, fonts, icons. The browser reads it from top to bottom, and the order changes what the user sees first.

Think of packing a bag in the order you will need things. The passport goes on top if you need it first. A page works the same way: the files needed for the first screen should be discovered first.

Browsers also have a helper that scans ahead for files, but it can only find what it has already read. That is why the order still matters.

### Why it matters

Two kinds of files can slow down the first paint:

- **Stylesheets block rendering.** The browser waits for the CSS before showing the page, so the page does not flash unstyled content.
- **Scripts without `defer` block parsing.** The browser stops reading the HTML, downloads the script, runs it, and only then continues.

A font declared in CSS is not discovered until the CSS is read. If the font is important, a late discovery means the page paints with a fallback font and then shifts when the real font arrives.

Good order does not make the page smaller. It makes the important things arrive earlier.

### A good order

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Pricing — Northwind</title>
  <meta name="description" content="Simple plans for teams of every size.">

  <link rel="preconnect" href="https://cdn.example.com" crossorigin>
  <link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
  <link rel="stylesheet" href="/styles.css">

  <script src="/app.js" defer></script>

  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="manifest" href="/site.webmanifest">
</head>
```

In plain words:

1. **Character set first.** The browser needs to know how to read the text before it reads the text. Put it within the first 1,024 bytes of the file.
2. **Viewport next.** Phones need to know the page width before they lay it out.
3. **Title and description.** They do not render, but the tab and search results need them.
4. **Connections and preloads.** Start the most important downloads early: the font or hero image used in the first screen.
5. **Stylesheet.** This is what the first paint waits for, so keep the critical CSS small.
6. **Scripts with `defer`.** The browser can keep reading while they download, then run them after the HTML is parsed.
7. **Icons, manifest, and structured data.** These are polish. They do not need to delay the first screen.

### Common mistakes

- A script without `defer` in the head. It stops the page from being read.
- Preloading a font after the stylesheet that declares it. The font is discovered late anyway.
- Using `@import` inside CSS. It creates a chain where each file waits for the previous one.
- Putting the character set too late or leaving it out.
- Preloading ten files "just in case." They compete with the one file that matters.
- Forgetting `crossorigin` on a font preload. The browser may download the font twice.
- Moving the viewport tag into the body, or adding it with JavaScript.

### How to check

Open DevTools, go to the Network panel, and reload with the cache disabled. The font or hero image for the first screen should start loading at the same time as, or before, the stylesheet. There should be no long parser-blocking script in the head.

Lighthouse also reports render-blocking resources. Test on a throttled connection, not just fast Wi-Fi.

### The future

The details keep improving: `fetchpriority` lets you mark the most important image, early hints let the server start downloads sooner, and speculation rules can preload the next page. But the basic idea does not change: the order of discovery decides what arrives first.

## 4. The viewport tag: making the page fit a phone

This line goes in the head:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

It tells mobile browsers: "use the phone's real width for this page, and start at normal size."

The viewport is the area the page is drawn into. On a phone, that is the screen width as the page sees it.

### Why it matters

Without this line, most phones pretend the page is about 980 pixels wide and then shrink it to fit the screen. The result is the classic "tiny desktop site" on a phone: text you have to zoom in to read, buttons too small to tap, and desktop layouts on a mobile screen.

With the line, the page lays out at the phone's width. Media queries fire at the sizes you expect, text is readable, and tapping works.

### Getting it right

The standard line is enough for most sites:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Do not block zoom. These are common but harmful:

```html
<!-- Do not use -->
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
```

People with low vision need to pinch and zoom. Blocking zoom conflicts with WCAG 1.4.4 (Resize Text) and 1.4.10 (Reflow). Some mobile browsers ignore the block for that reason, so it is not even reliable.

If the design goes edge to edge on phones with a notch or rounded corners, add `viewport-fit=cover` and keep content away from the edges:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
.page {
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}
```

For sections that should fill the screen height, use `100dvh` instead of `100vh` on mobile. `100vh` can be taller than the visible area because of the browser's address bar; `100dvh` follows the part you can actually see.

### Common mistakes

- No viewport tag at all.
- `maximum-scale=1` or `user-scalable=no`.
- A fixed width such as `width=1024`.
- Two viewport tags with different values.
- Putting the tag in the body, or adding it late with JavaScript.
- Using `viewport-fit=cover` without safe-area padding.
- Testing only in a narrow desktop window, where mobile defaults never apply.

### How to check

In DevTools, turn on device mode. The layout width should match the device, not 980 pixels. Try pinch zoom; it should work. Test at 320 CSS pixels wide, in portrait and landscape, and on a real phone if you can.

### The future

Phones keep changing shape: foldables, taller screens, camera notches, and browser bars that hide and show. New CSS units such as `dvh`, `svh`, and `lvh` handle the height changes. The viewport line itself remains the starting point for every mobile page.

## 5. One `h1`: the page's main headline

The `<h1>` is the main visible headline of the page. It answers the question "what is this page about?" in one line.

```html
<h1>Pricing</h1>
```

It is not a font size. It is a level in a hierarchy. `h1` is the top, `h2` is a section, `h3` is a subsection, and so on.

### Why it matters

For people who use screen readers, headings are the main way to move around a page. They open a list of headings and jump to the part they want, like using a table of contents. One clear `h1` gives that list a starting point. Six `h1`s from reused cards turn the list into noise.

Headings also help reader modes and AI tools summarize the page, help search engines understand the structure, and help everyone who is scanning the page visually.

### Getting it right

Use one `h1` per page, matching the page's purpose. Then use `h2` for major sections and `h3` for subsections. Do not skip levels.

```html
<main>
  <h1>Pricing</h1>

  <section>
    <h2>Plans</h2>
    <h3>Starter</h3>
    <h3>Team</h3>
  </section>

  <section>
    <h2>FAQ</h2>
  </section>
</main>
```

A few rules:

- Choose the level by structure, then style it with CSS. Do not pick `h4` because it "looks right."
- Do not let a card, modal, or widget emit an `h1`. The page owns the `h1`; components should accept a heading level or use a plain heading.
- In a single-page app, update the `h1` when the route changes.
- A visually hidden `h1` still counts if it is hidden with a clip technique. `display: none` removes it from screen readers entirely.
- If you build a custom heading from a `div`, add `role="heading"` and `aria-level` so it is still announced as a heading.

### Common mistakes

- Several `h1`s, one per reused card.
- No `h1` at all.
- Jumping from `h1` to `h4` because the design has smaller subheads.
- Using headings only to make text big or bold.
- Duplicate headings because both a desktop and a mobile version are in the page.
- Relying on nested `<section>` elements to create heading levels. Browsers never implemented that outline algorithm.

The HTML specification does allow more than one `h1`. One per page is a practical accessibility convention, not a parser rule.

### How to check

In the console:

```js
document.querySelectorAll("h1").length
```

It should return `1`. Run axe; it checks that the page has an `h1` and that heading levels do not skip. Open the screen reader's heading list and read through it. It should sound like a clean table of contents.

### The future

Screen readers, reader modes, and AI summaries all depend on headings. The old idea of automatic heading levels from section nesting was never shipped and is not coming back. Explicit `h1`–`h6` levels are the contract.

## 6. The `<title>`: the page's name

The `<title>` element gives the page its name:

```html
<title>Pricing — Northwind</title>
```

It appears in the browser tab, in bookmarks, in history, in search results, and in the screen reader's first announcement. It is not shown inside the page.

### Why it matters

The title is often the first thing someone sees before they open the page, and the only thing they see when they have ten tabs open. "App" on every tab tells them nothing. A clear title tells them which page is which.

For screen reader users, the title is announced when the page loads. For search engines, it is a strong hint for the result headline, although they may rewrite it. For bookmarks and history, it is the label people search for later.

### Getting it right

Use one title per document, written as text only. A simple pattern works well:

```text
Primary thing — Product
```

Examples:

- `Northwind — Inventory for small teams`
- `Pricing — Northwind`
- `Container queries — Northwind Docs`
- `Page not found — Northwind`

Aim for about 50–60 characters and put the unique part first. Long titles get cut off in tabs and search results.

In a single-page app, set the title on every route:

```js
document.title = `${pageTitle} — Northwind`;
```

Set it on the server for the first page load, then update it in the browser when the route changes. A title change alone is not always announced by screen readers, so also move focus to the new heading or main content and announce the route.

### Common mistakes

- Every tab says "App."
- The title never changes when the route changes.
- The title is empty or missing.
- The same title on every page.
- Keyword stuffing that reads badly to a person.
- Setting the title only after JavaScript loads, so the first response has no title.
- Forgetting the title on error pages.

### How to check

In the console:

```js
document.title
```

It should be unique, descriptive, and match the page you are on. Add a test that checks the title on each route. Look at the tab. Save the page as a bookmark and see what name it gets. Lighthouse's SEO checks include a title.

### The future

Tabs, bookmarks, history, search results, and AI tab grouping all use the title. Single-page apps need route-level titles more than ever, because the initial HTML title is often the only one the server sends.

## 7. Favicon and manifest: the page's identity

The favicon is the small icon in the browser tab. The web app manifest is a JSON file that describes the app when someone installs it on their phone or desktop.

Neither one changes the layout, but they change how finished the product feels.

### Why it matters

Without a favicon, the tab shows a default globe, a blank page icon, or a broken-image icon. Without a manifest, the browser cannot offer a proper install experience, and the home-screen icon may be missing or low quality.

These are small details, but they are visible everywhere the page appears outside its own window: tabs, bookmarks, history, phone home screens, and app launchers.

### Getting it right

Start with the icon links:

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon-32.png" sizes="32x32" type="image/png">
<link rel="apple-touch-icon" href="/apple-touch-icon.png" sizes="180x180">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0f172a">
```

In plain words:

- The SVG icon stays sharp at any size on modern browsers.
- The PNG is a fallback for places that do not use SVG.
- The Apple touch icon is used when someone adds the site to an iPhone home screen. Use a 180×180 PNG.
- The manifest link points to the app description file.
- `theme-color` can tint the browser toolbar on mobile.

A small manifest looks like this:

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

Browsers look for a name, a start URL, a display mode, and 192 px and 512 px icons before they offer installation. The `maskable` icon keeps the important part of the logo in the middle so Android can crop it into a circle or another shape without cutting it off.

Favicons are cached aggressively. If you change the icon, change the file name or add a version, or users may keep seeing the old one for months.

### Common mistakes

- No icon at all. Browsers still request `/favicon.ico`, which often returns a 404.
- One tiny PNG used everywhere.
- A non-square icon that gets stretched.
- No `apple-touch-icon`.
- A manifest path that returns a 404.
- Missing 192 px or 512 px icons.
- No maskable icon, so Android crops the logo badly.
- Changing the icon but keeping the same file name.
- Treating these as performance-critical. They are polish; load them after the critical files.

### How to check

Open DevTools, go to Application, and look at Manifest. It should list the name, start URL, icons, and colors without errors. Load every icon in the browser and confirm it returns 200.

Look at the tab and the bookmarks. On a phone, use "Add to Home Screen" and check the icon. Lighthouse reports manifest and icon problems where they apply.

### The future

Install rules and icon requirements change, but the basics are stable: a sharp SVG, a PNG fallback, a valid manifest, and the right sizes. Treat this as P2 polish: do it after the page works, not before.

## 8. Comments and hidden content: what still ships

An HTML comment looks like this:

```html
<!-- This is a note for the next developer -->
```

It does not show on the page, but it is still part of the file. Anyone can read it with "View Source," and so can scrapers, search engines, and AI tools.

"Hidden content" is a broader idea: markup that exists in the page but should not be seen or interacted with. There are several ways to hide things, and they behave differently.

### Why it matters

A comment is not private. Teams have shipped secrets, internal URLs, personal data, and stale copy inside comments. Commented-out sections also make every response bigger for no benefit.

Hiding is not just a visual problem. A closed menu hidden only with `opacity: 0` or by moving it off-screen can still be reached with the Tab key and still appears in the screen reader's list of links. That is confusing for keyboard and screen reader users.

### Getting it right

For comments:

- Strip HTML comments in the production build.
- Never put passwords, tokens, personal data, or internal notes in a comment.
- Delete commented-out code. Version control is the archive.
- Keep a license comment only if the license requires it, and say why.

For hidden content, choose the tool that matches the job:

- **`<template>`** holds markup for JavaScript to clone later. It is not rendered and not part of the page until cloned.
- **`hidden`** hides content and removes it from screen readers. Use it for content that should not appear yet.
- **`hidden="until-found"`** hides content but lets the browser's Find feature and fragment links reveal it. Use it for collapsible sections that must remain searchable.
- **`inert`** keeps content visible but removes it from the tab order and the screen reader. Use it for off-canvas menus and background content behind a dialog.
- **`aria-hidden="true"`** hides content from screen readers only. It does not hide it visually and does not remove links from the tab order. Never put it on something a keyboard user can focus.
- **`display: none`** removes content from both the screen and the screen reader. It is a visual tool, not a security tool.
- **`opacity: 0` or off-screen positioning** leaves content focusable and often readable by screen readers. Do not use these for closed menus.

```html
<template id="row-template">
  <tr><td></td><td></td></tr>
</template>

<div hidden>Not shown until revealed</div>

<div inert>Visible, but not focusable or announced</div>
```

### Common mistakes

- Secrets or personal data in comments.
- Huge commented-out blocks left in production.
- `aria-hidden="true"` on a container with focusable links.
- A closed off-canvas menu hidden only with `opacity: 0` or `transform`.
- CSS that overrides `hidden` with `display: block`, so content appears when it should not.
- Expecting `<template>` content to render on its own.
- Using hidden text to trick search engines. It can still be indexed, and it can be treated as spam.

### How to check

View the source of the built page and search for `<!--`. Run a secret scanner over the deployed HTML and JavaScript. Tab through a closed menu and confirm focus does not disappear into it. Open the accessibility tree in DevTools and check that hidden content is not listed. Test `hidden="until-found"` with Ctrl+F and with a link to the section.

### The future

More machines read source code every year: search crawlers, AI agents, build analyzers, and security scanners. "It is only a comment" is not a privacy or security control. Strip comments at build time and use semantic hiding (`template`, `hidden`, `inert`) instead of CSS tricks.

## The whole page together

Here is a complete, modern starting point with each idea in place:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Pricing — Northwind</title>
    <meta name="description" content="Simple plans for teams of every size.">

    <link rel="preconnect" href="https://cdn.example.com" crossorigin>
    <link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
    <link rel="stylesheet" href="/styles.css">
    <script src="/app.js" defer></script>

    <link rel="icon" href="/favicon.svg" type="image/svg+xml">
    <link rel="apple-touch-icon" href="/apple-touch-icon.png" sizes="180x180">
    <link rel="manifest" href="/site.webmanifest">
    <meta name="theme-color" content="#0f172a">
  </head>
  <body>
    <main>
      <h1>Pricing</h1>
      <p>Choose the plan that fits your team.</p>
    </main>
  </body>
</html>
```

## A simple checklist

- [ ] The first line is `<!doctype html>`.
- [ ] `<html>` has the correct `lang`, and `dir="rtl"` where needed.
- [ ] The head loads the charset, viewport, title, and description first.
- [ ] Stylesheets are before scripts, and scripts use `defer`.
- [ ] The viewport tag uses `width=device-width, initial-scale=1`, and zoom is not blocked.
- [ ] There is exactly one `h1`, and heading levels do not skip.
- [ ] Every route has a unique, descriptive `<title>`.
- [ ] A favicon, an Apple touch icon, and a manifest are present.
- [ ] Production HTML has no comments with secrets or dead code.
- [ ] Hidden menus use `hidden`, `inert`, or `display: none`, not opacity or off-screen tricks.

## Where to learn more

- [WHATWG HTML Standard](https://html.spec.whatwg.org/multipage/)
- [WHATWG Quirks Mode Standard](https://quirks.spec.whatwg.org/)
- [MDN: Quirks mode and standards mode](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode)
- [MDN: viewport meta tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport)
- [MDN: `<title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/title)
- [MDN: `lang`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang)
- [WCAG 2.2: Language of Page](https://www.w3.org/WAI/WCAG22/Understanding/language-of-page.html)
- [WCAG 2.2: Page Titled](https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html)
- [WCAG 2.2: Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)
- [WCAG 2.2: Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)
