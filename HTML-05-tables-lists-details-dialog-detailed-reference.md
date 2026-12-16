# §5 · Tables, lists, details/dialog — Concept-by-concept detailed explanation

> Source: `02-html-semantics.md` — §5 (concepts `HTML.05.01`–`HTML.05.09`, corrected bullets at lines 1083–1093). Covers: detailed explanation, why/where, syntax trade-offs, failure modes, correct definition, current HTML example, future-technology fit, and verification.

## Mistakes first — what was wrong and what changed

| Line | Concept | Mistake / gap | Correction now used |
|---|---|---|---|
| 1083 | Section title | Said “Tables, lists, details/dialog — 7” but had no list or `<details>` concepts | Added `HTML.05.08` (lists) and `HTML.05.09` (`details`/`summary`); count is now 9 |
| 1085 | `HTML.05.01` | “Binds headers to cells” conflated `<caption>` with `scope`; omitted `colgroup`/`rowgroup` and `headers`/`id` | Caption **names** the table; `scope`/`headers` bind headers; complex tables use `headers`/`id` |
| 1086 | `HTML.05.02` | “Grids” ambiguous: CSS Grid vs ARIA `grid` | Native table = data; CSS Grid/Flexbox = layout; ARIA `grid` = interactive widget |
| 1087 | `HTML.05.03` | Scroll container not specified as keyboard-focusable/named; sticky column can hide focus | Added `tabindex="0"`, `role="region"`, `aria-label`, scroll padding; hidden columns need a reveal path |
| 1088 | `HTML.05.04` | “Numbers right-aligned” too broad; LTR-centric; no decimal/font caveat | Quantities end-aligned; identifiers/text start-aligned; logical `start`/`end`; tabular figures need font support |
| 1089 | `HTML.05.05` | Skeleton rows can be read as fake data; `colspan` value unclear | `aria-busy` + `aria-hidden` skeletons + `role="status"`; `colspan="N"`, not 0 |
| 1090 | `HTML.05.06` | “Labelled by heading” — a heading alone does not name a dialog; `show()` is not modal | `aria-labelledby`/`aria-label`; `showModal()` for modal; focus return |
| 1091 | `HTML.05.07` | Omitted accessible names, per-row checkbox labels, indeterminate select-all, live count, accessible confirmation | All added |
| Pictures copy 1089 | `HTML.05.05` | `colSpan` — HTML attribute is lowercase `colspan`; `colSpan` is the DOM property | Fixed to `colspan` |

---

## 1. `HTML.05.01` — caption and scope `[P0]`

**Detailed explanation**
A data table is a two-dimensional relationship: every data cell belongs to one or more header cells. Native HTML encodes that relationship:

- `<caption>` — the table’s visible title and accessible name. It must be the **first child** of `<table>`; only one per table.
- `<th>` — a header cell. `scope` says which cells it applies to:
  - `col` — the column below it.
  - `row` — the row after it.
  - `colgroup` — a group of columns.
  - `rowgroup` — a group of rows.
  - Missing/invalid → `auto`; the browser infers from position.
- `<thead>` / `<tbody>` / `<tfoot>` — row groups; they organize rows and support `rowgroup`/`colgroup` scoping.
- `headers` + `id` — the explicit mechanism for complex tables with irregular `rowspan`/`colspan`: `<td headers="row-header col-header">`.
- `abbr` on `<th>` — an abbreviated header label for assistive tech; use sparingly.
- The obsolete `summary` attribute is not a substitute for `<caption>`.

**Why we use it**
Screen-reader users navigate tables cell by cell; without headers, “$12” has no meaning. `scope` makes the correct header announced automatically. The caption tells everyone what the table is before entering it. WCAG **1.3.1 Info and Relationships (A)** requires the visual structure to be programmatic.

**Where we use it**
Pricing/comparison, financial statements, dashboards, schedules, invoices, inventory, admin data, sports stats, timetables — any table with more than one data column.

**Why this syntax / if not used**
- A `<div>` grid loses row/column/header semantics; a native `<table>` is simpler and more robust than `role="table"` ARIA.
- A heading above the table is not automatically the table’s name unless you add `aria-labelledby`.
- `scope` belongs on `<th>`, not `<td>`; `headers` is for data cells in complex tables.
- Without caption: the table is announced without purpose.
- Without `<th>`/`scope`: cells are read without headers.
- Wrong scope direction: the wrong header is announced.
- Complex spans without `headers`/`id`: incorrect associations.
- `<th>` used only for bold styling in a layout table: false headers.
- `role="presentation"` on a data table: semantics stripped.

**Correct definition**
> `<caption>` names the table; `<th scope="col|row|colgroup|rowgroup">` binds header cells to the cells they describe; `<thead>`/`<tbody>` group rows; complex tables use `headers`/`id`.

**Example**
```html
<table>
  <caption>Monthly revenue by region (USD)</caption>
  <thead>
    <tr>
      <th scope="col">Region</th>
      <th scope="col">Q1</th>
      <th scope="col">Q2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Europe</th>
      <td>120,000</td>
      <td>135,000</td>
    </tr>
  </tbody>
</table>
```
```html
<!-- Complex table: explicit header references -->
<table>
  <caption>Sales by product and quarter</caption>
  <thead>
    <tr>
      <th id="product" scope="col">Product</th>
      <th id="q1" scope="col">Q1</th>
      <th id="q2" scope="col">Q2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th id="widget" scope="row">Widget</th>
      <td headers="widget q1">10</td>
      <td headers="widget q2">12</td>
    </tr>
  </tbody>
</table>
```

**Verify**
Screen reader table mode announces the caption and the correct header per cell; axe rules `th-has-data-cells`, `scope-attr-valid`, `td-headers-attr`; test a complex table, not only a simple one.

---

## 2. `HTML.05.02` — Tables vs grids `[P1]`

**Detailed explanation**
Three different things are called “grids”:

| Thing | Purpose | Semantics |
|---|---|---|
| Native `<table>` | Tabular data with headers | `table`, `row`, `columnheader`, `rowheader`, `cell` |
| CSS Grid / Flexbox | Page/card layout | No table semantics; purely visual |
| ARIA `role="grid"` | Interactive, spreadsheet-like widget | Requires rows, gridcells, headers, `aria-rowcount`/`aria-colcount`, arrow-key navigation |

Use native tables for data; CSS for layout; ARIA `grid` only for editable/selectable composite widgets. A page skeleton built with `<table>` makes screen readers announce “table with 12 columns” and forces table navigation for navigation links and cards. A data table built from `<div>`s loses header/cell relationships.

**Why we use it**
Correct semantics produce correct announcements and navigation; CSS layout is responsive and maintainable; WCAG **1.3.1** and **1.3.2**; data tables stay machine-readable for AI agents and export.

**Where we use it**
Tables: pricing, comparisons, financials, schedules, stats, invoices. CSS Grid: page skeletons, cards, forms, dashboards. ARIA `grid`: only spreadsheet-like widgets.

**Why this syntax / if not used**
- `role="presentation"` on a layout table can strip semantics, but it is a patch; it does not fix responsive layout.
- A `<div>` data table needs the full ARIA model plus keyboard support — more code and more failure points.
- `display: grid` on table elements can change accessibility exposure; `display: contents` on table elements has historically stripped semantics in some engines.
- Failure modes: layout table announced as data; div data table without headers; `role="grid"` without keyboard behavior; nested layout tables; table used for spacing.

**Correct definition**
> Native `<table>` is for data; CSS Grid/Flexbox is for layout; ARIA `grid` is only for interactive, keyboard-navigable, spreadsheet-like widgets.

**Example**
```html
<!-- Layout: CSS Grid -->
<main class="layout">
  <header>…</header>
  <nav aria-label="Main">…</nav>
  <section aria-labelledby="reports-title">
    <h1 id="reports-title">Reports</h1>
  </section>
</main>
```
```css
.layout { display: grid; grid-template-columns: 240px 1fr; }
```
```html
<!-- Data: native table -->
<table>
  <caption>Open invoices</caption>
  <thead>
    <tr><th scope="col">Invoice</th><th scope="col">Client</th><th scope="col">Amount (USD)</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">INV-123</th><td>Northwind</td><td>1,250.00</td></tr>
  </tbody>
</table>
```
```html
<!-- Bad: layout table -->
<table><tr><td>Navigation</td><td>Main content</td></tr></table>
```

**Verify**
Accessibility tree shows `table` only for real data; layout regions show `main`/`navigation`/`region`; data headers announce correctly.

---

## 3. `HTML.05.03` — Responsive table patterns `[P0]`

**Detailed explanation**
Three patterns for wide tables:

1. **Horizontal scroll container** — preserve table semantics:
   ```html
   <div class="table-scroll" role="region" aria-label="Invoices" tabindex="0">
     <table>…</table>
   </div>
   ```
   - `overflow-x: auto; overscroll-behavior-inline: contain;`
   - Sticky first column: `position: sticky; inset-inline-start: 0; background: Canvas; z-index: 1;`
   - Sticky header: `position: sticky; top: 0;`
   - `scroll-padding-inline-start` / `scroll-margin-inline-start` so focus is not hidden behind the sticky column.
   - Visible focus indicator on the container.

2. **Labeled stacked cards** — at narrow widths, each row becomes a card with an explicit label per value (“Amount: $1,250.00”). Keep the table semantics with CSS where possible, or provide a separate card list and hide the inactive view with `display: none` so AT sees only one version.

3. **Priority columns** — show essential columns; hide secondary ones at breakpoints. `display: none` removes cells from AT; provide a reveal path (row expander, details panel, “View all columns”).

**Why we use it**
360px phones and 320px reflow (WCAG **1.4.10 Reflow, AA**); keyboard users must be able to scroll; screen-reader users must retain table semantics; no clipped cells.

**Where we use it**
Admin dashboards, analytics, pricing/comparison, financial data, schedules, inventory, CRM/order lists.

**Why this syntax / if not used**
| Pattern | Strength | Requirement |
|---|---|---|
| Scroll container | Preserves semantics; simple | Focusable + named; sticky column must not cover focus |
| Stacked cards | Fits narrow screens | Explicit labels; avoid duplicate content |
| Priority columns | Key data visible | Reveal hidden data; do not hide essential cells |

**Failure modes:** `overflow-x: auto` without `tabindex`/label; sticky column covering focus; cards without labels; both views exposed to AT; hidden columns unreachable; table squeezed instead of scrolled; no caption.

**Correct definition**
> A responsive table keeps data usable at narrow widths by scrolling horizontally in a focusable, named container, or by labeled cards, or by hiding non-essential columns with a reveal path — never by clipping cells or making data unreachable.

**Example**
```html
<div class="table-scroll" role="region" aria-label="Invoices" tabindex="0">
  <table>
    <caption>Open invoices</caption>
    <thead>
      <tr>
        <th scope="col">Invoice</th>
        <th scope="col">Client</th>
        <th scope="col">Amount (USD)</th>
        <th scope="col">Due date</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">INV-123</th>
        <td>Northwind</td>
        <td class="numeric">1,250.00</td>
        <td>2026-01-15</td>
      </tr>
    </tbody>
  </table>
</div>
```
```css
.table-scroll {
  overflow-x: auto;
  overscroll-behavior-inline: contain;
  scroll-padding-inline-start: 12rem;
}
.table-scroll:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
.table-scroll table { min-width: 720px; }
.table-scroll th:first-child,
.table-scroll td:first-child {
  position: sticky;
  inset-inline-start: 0;
  background: Canvas;
  z-index: 1;
}
.table-scroll thead th {
  position: sticky;
  top: 0;
  background: Canvas;
  z-index: 2;
}
```

**Verify**
At 320/360px: no clipped cells; Tab reaches the container; arrow keys scroll; focus ring visible; sticky column does not cover focus; screen reader still announces headers; no duplicate content.

---

## 4. `HTML.05.04` — Alignment and units `[P1]`

**Detailed explanation**
Alignment follows meaning, not the presence of digits:

- **Quantities** (money, percentages, measurements, counts) → end-aligned (right in LTR), with tabular figures.
- **Identifiers** (ZIP, phone, invoice IDs, account numbers) → start-aligned (left in LTR); they are labels, not magnitudes.
- **Text** → start-aligned.
- **Headers** → aligned with their data: numeric headers end, text headers start.
- **Units** → in the column header (`Price (USD)`, `Weight (kg)`) unless units vary per cell.
- **Tabular figures** → `font-variant-numeric: tabular-nums;` plus `font-feature-settings: "tnum" 1;` for older support. Not all fonts have the feature; verify.
- **Decimal alignment** → tabular figures fix digit-width jitter, but decimal points only align if values are formatted to the same number of decimal places. Right alignment aligns the right edge, not the decimal point.
- **Logical alignment** → `text-align: start`/`end` rather than `left`/`right`, so RTL layouts mirror correctly. Test local conventions.

**Why we use it**
Faster scanning/comparison, trust, fewer errors, fewer “is this dollars or euros?” mistakes. WCAG **1.3.1** (structure); alignment itself is usability, not a WCAG criterion.

**Where we use it**
Financial tables, pricing, analytics, invoices, budgets, dashboards, sports stats, schedules, inventory.

**Why this syntax / if not used**
- Right-aligning identifiers looks like quantities and harms scanning.
- Units repeated in every cell add noise; units in the header are announced with the header.
- `white-space: nowrap` on numeric cells prevents mid-number wrapping; text cells may wrap.
- Do not use `&nbsp;` or spaces for alignment; CSS handles it.
- Failure modes: proportional figures jitter; decimal points misaligned; units repeated; RTL broken; numeric cells wrapping; inconsistent date formats.

**Correct definition**
> Align quantities to the end with tabular figures and consistent decimals, align text and identifiers to the start, put shared units in the column header, and use logical `start`/`end` so RTL works.

**Example**
```html
<table>
  <caption>Invoice totals</caption>
  <thead>
    <tr>
      <th scope="col">Invoice</th>
      <th scope="col">ZIP</th>
      <th scope="col" class="numeric">Amount (USD)</th>
      <th scope="col" class="numeric">Tax (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">INV-123</th>
      <td>94107</td>
      <td class="numeric">1,250.00</td>
      <td class="numeric">8.25</td>
    </tr>
  </tbody>
</table>
```
```css
.numeric {
  text-align: end;
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
  white-space: nowrap;
}
th, td { text-align: start; }
```

**Verify**
Zoom 200%; test RTL; confirm the font has tabular figures; confirm decimals align when decimals are consistent; screen reader announces the unit from the header.

---

## 5. `HTML.05.05` — Empty and partial tables `[P0]`

**Detailed explanation**
Tables spend much of their life empty, loading, or partially filled:

- **Empty state** — keep the caption and headers; add one row spanning all columns:
  ```html
  <tr>
    <td colspan="5">
      <p>No invoices match these filters.</p>
      <button type="button">Clear filters</button>
    </td>
  </tr>
  ```
  `colspan` must equal the number of columns (positive integer, not 0). Explain the cause and offer an action.
- **Loading state** — skeleton rows or spinner. Mark the table/container `aria-busy="true"`; hide skeleton rows from AT (`aria-hidden="true"`); announce “Loading invoices…” with `role="status"`; when loaded, set `aria-busy="false"` and announce the result.
- **Partial data** — missing cells: “Not available” text or visible “—” plus screen-reader text, not an empty `<td>`; distinguish “0” from “no data”.
- **Error state** — message + retry; `role="alert"` for urgent errors.
- **No results vs loading** — do not show “No results” before the request finishes.

**Why we use it**
Empty/loading states are common; a blank rectangle gives no cause or next step; skeletons otherwise read as fake data. WCAG **4.1.3 Status Messages (AA)**; **1.3.1** structure.

**Where we use it**
Search results, filtered admin tables, dashboards, order/invoice lists, audit logs, inventory, CRM pipelines.

**Why this syntax / if not used**
- Empty-state row preserves structure and gives a place for message/action.
- `colspan` must match the column count; `colspan="0"` is invalid in HTML5.
- Skeleton rows are visual placeholders, not data — hide from AT.
- `aria-busy` tells AT the table is updating; `role="status"` announces completion.
- Missing values need text; blank cells are ambiguous.
- Failure modes: blank rectangle; no action; wrong colspan; skeletons read; loading not announced; “No results” during loading; error without retry.

**Correct definition**
> An empty or partial table keeps its caption and headers, shows a clear state row/status with cause and action, uses the correct `colspan`, hides skeletons from AT, and announces loading/completion via a live status.

**Example**
```html
<table aria-busy="true">
  <caption>Invoices</caption>
  <thead>
    <tr>
      <th scope="col">Invoice</th>
      <th scope="col">Client</th>
      <th scope="col">Amount (USD)</th>
      <th scope="col">Due date</th>
      <th scope="col">Status</th>
    </tr>
  </thead>
  <tbody aria-hidden="true">
    <tr><td colspan="5"><span class="skeleton"></span></td></tr>
    <tr><td colspan="5"><span class="skeleton"></span></td></tr>
  </tbody>
</table>
<p role="status">Loading invoices…</p>
```
```html
<!-- Empty state after loading -->
<table>
  <caption>Invoices</caption>
  <thead>…</thead>
  <tbody>
    <tr>
      <td colspan="5">
        <p>No invoices match these filters.</p>
        <button type="button">Clear filters</button>
      </td>
    </tr>
  </tbody>
</table>
<p role="status">No invoices found.</p>
```
```html
<!-- Missing value -->
<td>
  <span aria-hidden="true">—</span>
  <span class="sr-only">Not available</span>
</td>
```

**Verify**
Screen reader on loading, empty, and loaded states; `colspan` matches columns; status announced; skeletons not read; reduced-motion stops shimmer; error offers retry.

---

## 6. `HTML.05.06` — dialog element `[P1]`

**Detailed explanation**
`<dialog>` is the native modal/non-modal surface:

- **`showModal()`** — modal: top layer, `::backdrop`, focus moves inside, rest of the document inert, Escape triggers `cancel` and closes (unless prevented), focus should return to the previously focused element.
- **`show()` / `open`** — non-modal: no backdrop, no inertness, no focus trap. It is not a modal.
- **Accessible name** — `aria-labelledby` pointing to the heading, or `aria-label`. A heading inside does **not** name the dialog automatically.
- **Description** — `aria-describedby`.
- **Close** — close button, `form method="dialog"` (sets `returnValue`), Escape, optional backdrop click.
- **`role="alertdialog"`** — for urgent confirmations; name + description; focus the least destructive action.
- **Focus** — `autofocus` on the intended control; Cancel for destructive confirmations; first field for forms.
- **Scroll lock** — native modal inertness does not necessarily stop body scroll; add `overflow: hidden` on `html`/`body` if needed.
- **Focus return** — store the opener and restore focus on close; test, do not assume.

**Why we use it**
Native modal semantics, focus containment, Escape, backdrop, top layer, background inertness; fewer bugs than a custom modal. WCAG **2.1.1**, **2.4.3**, **2.1.2** (Escape exits), **4.1.2**.

**Where we use it**
Confirmations, settings, forms, media/lightboxes, onboarding, command palettes, mobile navigation drawers where a modal is appropriate.

**Why this syntax / if not used**
- `showModal()` vs `show()`: only `showModal()` gives the modal contract.
- `aria-labelledby` vs heading alone: the heading is content; the dialog needs a programmatic name.
- Native dialog vs custom div: native gives focus trap, Escape, backdrop, top layer, inertness.
- `form method="dialog"` gives native close + `returnValue`.
- Backdrop click is not native; add deliberately; avoid for destructive confirmations.
- `popover` is not a dialog replacement — use for non-modal menus/tooltips.
- Failure modes: Tab escapes; `show()` used for modal; unnamed dialog; no Escape; focus not returned; body scroll; unlabeled close; autofocus on Delete; nested modals; backdrop click closes destructive dialog.

**Correct definition**
> `<dialog>` opened with `showModal()` is a native modal: named via `aria-labelledby`/`aria-label`, focus-contained, Escape-closable, backdrop-styled, and focus returned to the opener; `show()`/`open` is non-modal.

**Example**
```html
<dialog id="confirm-delete"
        aria-labelledby="confirm-title"
        aria-describedby="confirm-desc">
  <h2 id="confirm-title">Delete 3 invoices?</h2>
  <p id="confirm-desc">This cannot be undone.</p>
  <form method="dialog">
    <button value="cancel" autofocus>Cancel</button>
    <button value="delete">Delete 3 invoices</button>
  </form>
</dialog>
```
```js
const dialog = document.querySelector("#confirm-delete");
const opener = document.querySelector("#delete-selected");

opener.addEventListener("click", () => {
  dialog.returnValue = "";
  dialog.showModal();
});

dialog.addEventListener("close", () => {
  if (dialog.returnValue === "delete") {
    // perform deletion
  }
  opener.focus();
});
```
```html
<!-- Urgent confirmation -->
<dialog role="alertdialog" aria-labelledby="…" aria-describedby="…">…</dialog>
```

**Verify**
Tab/Shift+Tab stay inside; Escape closes; focus returns to opener; dialog name announced; background inert; body does not scroll; close button named; destructive action focuses Cancel.

---

## 7. `HTML.05.07` — Row actions and bulk select `[P1]`

**Detailed explanation**
Tables are workspaces:

- **Row actions** — edit, delete, duplicate, view, download, assign. Use real `<button>`s (actions) or `<a>`s (navigation), never clickable `<div>`/`<tr>` without keyboard support.
- **Persistent action column** — visible on hover, focus, and touch. Hover-only actions fail on touch/keyboard.
- **Accessible names** — icon-only buttons need `aria-label="Edit invoice INV-123"` (row context); the icon is `aria-hidden="true"`.
- **Touch targets** — WCAG **2.5.8 Target Size (Minimum), AA**: at least 24×24 CSS px; 44×44 is better.
- **Bulk select** — labeled checkbox per row; header “Select all” checkbox with indeterminate state when partial.
- **Selection count + bulk bar** — “3 of 20 selected” in `role="status"`; bulk actions appear when selection > 0; do not steal focus.
- **Select-all scope** — current page vs all filtered results; label explicitly.
- **Destructive confirmation** — `<dialog>`/`role="alertdialog"` with count/items, consequences, focus Cancel, return focus. WCAG **3.3.4 Error Prevention (Legal, Financial, Data), AA**.
- **Forms** — checkboxes have `name`/`value`; bulk actions submit a real form; CSRF; server validation.

**Why we use it**
Tables are workspaces; persistent labeled actions work for keyboard, touch, screen reader, voice; indeterminate select-all and live count prevent mistakes; confirmation prevents accidental deletion. WCAG **2.1.1**, **2.4.3**, **2.5.8**, **4.1.2**, **4.1.3**.

**Where we use it**
Admin dashboards, CMS, CRM, order/invoice lists, user management, inventory, email clients, moderation queues.

**Why this syntax / if not used**
- `<button>` vs `<div>`: native keyboard/focus/role; clickable div fails 2.1.1/4.1.2.
- Hover-only actions: inaccessible on touch/keyboard; use `:focus-within` and always visible on touch.
- Icon-only: `aria-label` with row context; `title` is not enough.
- Native checkbox: `indeterminate` is a property, not an attribute; AT exposes mixed.
- `aria-selected` on native `<tr>` is not the right tool; checkbox state is.
- Row click + nested actions conflict; use an explicit link/button.
- Disabled buttons removed from tab order; use `aria-disabled="true"` + explanation if needed.
- Failure modes: hidden hover-only actions; unlabeled icons; unlabeled checkboxes; select-all not indeterminate; count not announced; bulk bar steals focus; no confirmation; tiny targets; wrong select-all scope.

**Correct definition**
> Row actions are persistent, labeled buttons/links with row context and touch-sized targets; bulk selection uses labeled checkboxes, an indeterminate select-all, an announced count, and an accessible destructive confirmation.

**Example**
```html
<table>
  <caption>Invoices</caption>
  <thead>
    <tr>
      <th scope="col">
        <input type="checkbox" id="select-all"
               aria-label="Select all invoices on this page">
      </th>
      <th scope="col">Invoice</th>
      <th scope="col" class="numeric">Amount (USD)</th>
      <th scope="col"><span class="sr-only">Actions</span></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <input type="checkbox" name="ids" value="INV-123"
               aria-label="Select invoice INV-123">
      </td>
      <th scope="row">INV-123</th>
      <td class="numeric">1,250.00</td>
      <td>
        <button type="button" aria-label="Edit invoice INV-123">Edit</button>
        <button type="button" aria-label="Delete invoice INV-123">Delete</button>
      </td>
    </tr>
  </tbody>
</table>

<p id="selection-status" role="status"></p>

<div id="bulk-bar" role="region" aria-label="Bulk actions" hidden>
  <button type="button">Export selected</button>
  <button type="button" id="delete-selected">Delete selected</button>
  <button type="button" id="clear-selection">Clear selection</button>
</div>
```
```js
const selectAll = document.querySelector("#select-all");
const rowChecks = [...document.querySelectorAll('tbody input[name="ids"]')];
const status = document.querySelector("#selection-status");
const bulkBar = document.querySelector("#bulk-bar");

function syncSelection() {
  const checked = rowChecks.filter(c => c.checked).length;
  selectAll.checked = checked === rowChecks.length;
  selectAll.indeterminate = checked > 0 && checked < rowChecks.length;
  bulkBar.hidden = checked === 0;
  status.textContent = `${checked} of ${rowChecks.length} selected`;
}

rowChecks.forEach(c => c.addEventListener("change", syncSelection));
selectAll.addEventListener("change", () => {
  rowChecks.forEach(c => { c.checked = selectAll.checked; });
  syncSelection();
});
```

**Verify**
Keyboard-only selection and bulk actions; screen reader announces count and header/row checkbox states; select-all shows mixed; count correct after pagination/filtering; destructive action opens accessible dialog and returns focus; actions reachable on touch; targets ≥24×24 px.

---

## 8. `HTML.05.08` — Lists and description lists `[P1]`

**Detailed explanation**
Lists are **semantic sequences**, not visual bullet decorations:

- `<ul>` — unordered list; screen readers announce “list, N items”.
- `<ol>` — ordered list; supports `start`, `reversed`, and `type`; `<li value>` overrides an item’s number.
- `<li>` — list item; must be a child of `<ul>`/`<ol>`.
- `<dl>` — description list; `<dt>` term and `<dd>` description; one term can have multiple descriptions.
- Nested lists go inside an `<li>`, never as a sibling of `<li>`.
- `list-style: none` removes list semantics in Safari; add `role="list"` to restore them.
- Lists are not a layout tool; use CSS Grid/Flexbox for layout.

**Why we use it**
Screen readers announce the list and item count, giving users a mental model and a way to skip items. WCAG **1.3.1**; navigation menus, step sequences, feature lists, FAQs, metadata.

**Where we use it**
Navigation menus, breadcrumbs, steps, feature lists, search results, comments, definitions, metadata, changelogs, and any sequence where count/order matters.

**Why this syntax / if not used**
- `<div>` + `<br>` fake lists lose count/hierarchy.
- `role="list"` is needed when `list-style: none` in Safari; otherwise the list may be announced as generic text.
- `<dl>` is for term–description pairs, not two-column layout.
- Failure modes: fake lists; lists for layout; missing `role="list"`; `<dl>` misuse; invalid nesting.

**Correct definition**
> Lists encode sequences and hierarchies: `<ul>`/`<ol>` with `<li>` for items, `<dl>`/`<dt>`/`<dd>` for term–description pairs; keep list semantics even when bullets are removed.

**Example**
```html
<ul>
  <li>Invoices</li>
  <li>Customers</li>
  <li>Reports</li>
</ul>

<ol start="3" reversed>
  <li>Verify payment</li>
  <li>Pack order</li>
  <li>Ship order</li>
</ol>

<dl>
  <dt>Invoice total</dt>
  <dd>$1,250.00</dd>
  <dt>Due date</dt>
  <dd>15 January 2026</dd>
</dl>
```
```css
.nav-list {
  list-style: none;
}
```
```html
<ul class="nav-list" role="list">…</ul>
```

**Verify**
Screen reader announces list and item count; `list-style: none` still exposes list semantics with `role="list"`; nesting is valid; no layout lists.

---

## 9. `HTML.05.09` — details/summary disclosure `[P2]`

**Detailed explanation**
`<details>` is the native disclosure widget:

- The first `<summary>` is the toggle; its text is the visible label.
- Content after `<summary>` is hidden when closed and shown when open.
- `open` attribute sets the initial state.
- Keyboard: Enter/Space toggles; `<summary>` is focusable; the browser exposes expanded/collapsed state.
- `toggle` event fires when the state changes.
- `name` attribute creates exclusive accordions (only one open at a time) in newer browsers; feature-detect.
- Keep the summary short; do not put interactive controls inside `<summary>`.
- Use for FAQs, advanced settings, disclosures — not primary navigation menus.
- Hidden content is not focusable or exposed until opened; correct for disclosure, wrong for content that must always be reachable.

**Why we use it**
Native keyboard support, expanded state, and no JavaScript; reduces custom accordion bugs; WCAG **4.1.2** and **2.1.1**.

**Where we use it**
FAQs, help sections, advanced filters, privacy explanations, progressive disclosure, settings, and long forms.

**Why this syntax / if not used**
- A custom `<div>` toggle needs `role="button"`, `aria-expanded`, keyboard handling, and focus management.
- `<details>` gives all of that natively.
- Failure modes: div toggle with no keyboard/expanded state; interactive content inside summary; summary missing; exclusive accordion assumptions without support; hidden content expected to be always reachable.

**Correct definition**
> `<details>` with `<summary>` is a native disclosure: the summary toggles content, the browser exposes expanded/collapsed state, and keyboard activation works without JavaScript.

**Example**
```html
<details>
  <summary>Shipping and returns</summary>
  <p>Orders ship within 2 business days. Returns are accepted for 30 days.</p>
</details>

<details open>
  <summary>Billing address</summary>
  <p>…</p>
</details>

<!-- Exclusive accordions where supported -->
<details name="faq">
  <summary>Can I change my order?</summary>
  <p>Yes, within one hour of placing it.</p>
</details>
<details name="faq">
  <summary>Do you ship internationally?</summary>
  <p>Yes, to selected countries.</p>
</details>
```

**Verify**
Keyboard Enter/Space toggles; screen reader announces expanded/collapsed; `open` state is correct; summary is focusable; hidden content is not in tab order; exclusive `name` behavior only where supported.

---

## Current & future technology fit

| Technology / trend | §5 concepts it relies on |
|---|---|
| Screen readers (NVDA, JAWS, VoiceOver, TalkBack, Narrator) | captions, `scope`/`headers`, table navigation, list counts, dialog names, `aria-busy`, live status |
| Voice control / switch access | labeled buttons, row-context names, visible captions, native controls |
| AI agents and automation | native table structure, headers, captions, list semantics, dialog roles, explicit empty states |
| Responsive design | focusable scroll regions, container queries, sticky headers/columns, labeled cards |
| Modern CSS | `:focus-visible`, `:focus-within`, logical properties, `font-variant-numeric`, `position: sticky`, `overscroll-behavior` |
| Native modal platform | `<dialog>` + `showModal()`, `::backdrop`, top layer, `role="alertdialog"`, `closedby` (emerging) |
| Disclosure platform | `<details>`/`<summary>`, `name` exclusive accordions (emerging), `toggle` |
| Design systems / frameworks | headless table libraries, dialog primitives, checkbox indeterminate state, accessible bulk actions |
| Accessibility law | WCAG 1.3.1, 1.4.10, 2.1.1, 2.4.3, 2.5.8, 3.3.4, 4.1.2, 4.1.3; EAA (June 2025), ADA Title II (WCAG 2.1 AA) |
| Data interoperability | tables remain the most machine-readable tabular format; captions/headers improve extraction |

---

## Summary — §5 mistake status

| ID | Concept | Verdict | Key correction |
|---|---|---|---|
| `HTML.05.01` | caption and scope | ⚠️ Fixed | Caption names; `scope`/`headers` bind; complex tables need `headers`/`id` |
| `HTML.05.02` | Tables vs grids | ⚠️ Fixed | CSS Grid = layout; ARIA `grid` = interactive widget |
| `HTML.05.03` | Responsive tables | ⚠️ Fixed | Focusable named scroll region; sticky focus safety; reveal hidden columns |
| `HTML.05.04` | Alignment and units | ⚠️ Fixed | Quantities end, identifiers/text start; logical alignment; tabular font support |
| `HTML.05.05` | Empty and partial tables | ⚠️ Fixed | `aria-busy` + hidden skeletons + status; `colspan="N"` |
| `HTML.05.06` | dialog element | ⚠️ Fixed | `aria-labelledby`/`aria-label`; `showModal()` only for modal; focus return |
| `HTML.05.07` | Row actions and bulk select | ⚠️ Fixed | Row-context labels; indeterminate select-all; live count; accessible confirm |
| `HTML.05.08` | Lists and description lists | ✅ Added | `ul`/`ol`/`dl`; `role="list"` when bullets removed |
| `HTML.05.09` | details/summary | ✅ Added | Native disclosure; keyboard/expanded state; `name` where supported |

**Bottom line:** §5 is now structurally complete (9 concepts), corrected for the dialog-naming error and the table/list accessibility gaps, and aligned with current and future native HTML, assistive technology, responsive design, and AI/automation use.
