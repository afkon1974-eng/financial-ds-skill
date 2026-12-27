# FinancialDS — building with these components

> **Channel: shadcn registry (React, ES modules).** This document is the consumer contract for components installed from the `@financialds` registry; SKILL.md carries the install steps, the hard rules and the output contract.

FinancialDS is a B2B financial design system (desktop-first, APCA-contrast). Components are plain React: **no context provider or root wrapper is required** — they style themselves from imported CSS and global `--ds-*` custom properties.

> **Before you build, read §Assembling a page — it is not optional.** The four things that most
> often go wrong, and the section that prevents each: rhythm → *Vertical rhythm*; the page
> container → *Breakpoints*; numbers → *Data integrity*; the table → *Three things are not
> missing components*.

## Setup
- **Interface language.** Components speak Russian by default; all built-in texts (close buttons, «Загрузка», clear buttons, calendar weekdays and presets, pagination, upload statuses) come from one dictionary. For an English interface wrap the screen in `<DsLocaleProvider locale="en">…</DsLocaleProvider>`; nothing else changes. A text passed as a prop wins over the dictionary; status words per language are in `STRINGS.<locale>.status` — the same words as the table below.
- **Components are ES modules installed from the registry.** Install what the screen needs with the shadcn CLI (SKILL.md, Setup); it writes `src/components/<Name>/<Name>.tsx` and the CSS those files import. Import by path: `import { Button } from 'src/components/Button/Button';`. No provider or root wrapper is required.
- **Theme** is set by attribute on any ancestor (default = light): `data-theme="light"` / `"dark"`, plus class `theme-invert` (composes with it) for inverted surfaces — on `<html>` or a section to theme its subtree.
- **Never hardcode hex** — every color is a `--ds-*` token, defined once in `site/tokens.css` and read through `var(--ds-*)`. At the app entry import `site/tokens.css` first, then `site/base.css` — the page base layer (body font, background, text colour and the Inter faces).

## Styling idiom — token system, not utility classes
Style via component **props** (below); use `var(--ds-*)` for your own layout glue. There are **no** Tailwind/utility classes. Real token families in `site/tokens.css`:
- geometry/size: `--ds-btn-*`, `--ds-bdg-*`
- spacing `--ds-space-*`: **the number counts 4 px steps, not pixels.** The whole scale: `--ds-space-1` 4 · `--ds-space-2` 8 · `-3` 12 · `-4` 16 · `-5` 20 · `-6` 24 · `-8` 32 · `-10` 40 · `-12` 48 · `-16` 64 · `-24` 96 — no other step exists. An off-scale step has no fallback: the browser drops the whole declaration, so a `padding` naming one renders as 0 on every side. For space between text and blocks use the rhythm ladder below.
- palette: `--ds-brand-*`, `--ds-pos-*`, `--ds-neg-*`, `--ds-warn-*`, `--ds-info-*`; neutral `--ds-nb-*` (opaque) / `--ds-nba-*` (alpha)
- type: named styles `--ds-type-*`, split into `-size`, `-lh`, `-weight` (some also `-tracking`) — e.g. `--ds-type-h3-size`, `--ds-type-h3-lh`, `--ds-type-h3-weight`
- text colour `--ds-text-*` · surface `--ds-surface-*` · motion `--ds-dur-*` / `--ds-ease` · focus `--ds-focus-ring`

**Font-size and line-height come as a pair, and the pair lives in `--ds-type-*`.** `site/tokens.css` defines **25 named text styles**: `h1`…`h6`, `display-0`, `display-1`, `body-1`, `body-2` (+ compact twins `body-1c`, `body-2c`), `label-l0`…`label-l3` (+ `label-l1c`, `label-l2c`, `label-l3c`), `caption`, `meta`, `sub2`, and three `specimen-*` (only our specimen page). Each style is a set: `--ds-type-h3-size`, `--ds-type-h3-lh`, `--ds-type-h3-weight`. 22 of the 25 carry the full set; 12 add `-tracking` (`h1`…`h6`, both `display-*`, `label-l3`, `meta`, two `specimen-*`); the three `label-l*c` twins are compact line-height overrides and carry `-lh` only.

The trap is `--ds-text-*`: one prefix holds two unrelated things — **9 colour roles** (`--ds-text-primary`, `-secondary`, `-tertiary`, `-invert`, `-on-solid`, …) and **13 bare font-size steps** (`--ds-text-3xs` 10px … `--ds-text-base` 14px … `--ds-text-6xl` 80px). The size steps have **no line-height partner** (`--ds-text-*-lh` does not exist — 0 occurrences in `site/tokens.css`), so text sized from them forces a raw-px `line-height` — the one value that stops tracking the responsive overrides the package ships: `--ds-type-*` sizes and line heights ramp 360→768 px (→1024 for `display-*`), and from 1024 px `[data-density="compact"]` re-declares 14 more (8 `-lh`; narrower, the attribute does nothing). Line-height changes with viewport and density, not with light/dark. Set text from `--ds-type-*`; a bare step only where there is no line box to govern (an icon box, a `1em` square), never with a hand-written line-height.

**There is no `body-3`, and no `--ds-type-body-3-*` exists.** The 25 named styles are exactly the list above; a name outside it resolves to nothing — the property silently inherits, the page renders, only the type is wrong.

**Each colour family holds two roles, and choosing by lightness picks the wrong one.** `--ds-pos-default` / `-hover` / `-pressed` are the rest, hover and pressed states of something a pointer acts on. Anything a pointer does *not* change — a status tile, a legend swatch, an indicator, a dot, a progress fill — takes a **static surface**: `--ds-surface-pos-accent`, `--ds-surface-neg-accent`, `--ds-surface-warn-accent`, or the neutral ladder `--ds-surface-neutral-*`. One question: *does a pointer change this element?* No → static surface. The ladders sit close in lightness, far apart in contrast: white on interactive `--ds-warn-fill` (#F4A800) measures **APCA Lc 43** (under the Lc 45 a UI label needs); static `--ds-surface-warn-accent` (#DD8420) gives **Lc 59**. (`--ds-warn-default` is a third thing: the validation *border* — same light hex, diverges in dark.)

**Three names are guessed wrong often enough to write down.** No `--ds-text-positive` / `--ds-text-negative`: a delta is text — it takes `--ds-pos-soft-text` / `--ds-neg-soft-text` (soft + outline text roles, APCA-checked as UI labels ≥45; Tag soft 72/56/49/59, min 49). No `--ds-radius-full`: the round radius is `--ds-radius-pill`. No `--ds-info-default`: a non-interactive info accent (unread dot, indicator) takes `--ds-surface-info-accent`; `--ds-info-*` is for things a pointer acts on. Wrong names fail silently — the declaration is dropped.

**A delta is a UI-label role; in dark it also clears the 14px body bar — since 2026-12-17.** `--ds-neg-soft-text` on `--ds-surface` measured APCA Lc 59 until 2026-12-17; the owner's decision B (Figma → Cranberry `#FEAB9D`) makes it **68** on `--ds-surface` and **67** on `--ds-page-bg` (was 59/58). On the Tag soft alpha background (`--ds-neg-50`) it is 72/56/49/59 (D 47→56) — a UI-label ≥45. Do not substitute a pressed or error role for it: the 14px body case is a token decision, not a name swap.

## Components (exact APIs)

**Button** — `<Button variant intent size width>Label</Button>`
- `variant`: `solid` | `outline` | `ghost` | `soft` (default `solid`)
- `intent`: `brand` | `neutral` | `info` | `positive` | `negative` (default `neutral` — **there is no `warning` intent for Button**)
- `size`: `sm` | `md` | `lg` | `xl` (default `md`)
- `width`: `hug` | `fill` (default `hug`)
- Destructive actions: label as `<Verb> <Object>` ("Delete transfer"), never "OK"/"Confirm".
- **Which intent — always pass it, never rely on the default.** Default `neutral` (black) is the main button; red `brand` is **not** our main button:
  - **The main action of a screen or dialog is black:** `variant="solid" intent="neutral"`, or `"soft" intent="neutral"` where a strong accent is not wanted — Save, Apply, Continue, Submit, Create.
  - **Brand red is the CTA only** — a promotional block or a top-level key operation. At most one per screen, **never inside a Modal, a form, a table row or a card action**. If unsure whether something is a CTA, it is not: use neutral.
  - **Confirming an irreversible action** (delete, close without saving, cancel a transfer): `variant="solid" intent="negative"`, labelled `<Verb> <Object>`.
  - Secondary: `outline` `neutral`; tertiary and repeated: `ghost` `neutral`.

**Badge** — a **number or a dot, nothing else**: an unread count, a quantity, a "new" marker. Status only as the **semantic color of a count** (notifications count turns `negative` when one is critical, `positive` for accepted requests) or a **presence dot** (active / inactive / available / unavailable). **Never put words in a Badge** — a text status such as "Processing" is a **Tag**. Non-interactive; for a clickable pill use Tag/Chip.
- `variant`: `dot` | `solid` | `soft`
- `semantic`: `neutral` | `brand` | `info` | `positive` | `warning` | `negative`
- `size`: `sm` | `md`

**Tag** — a text label, including a status label: `<Tag variant semantic size interactive={false}>Processing</Tag>` (en; ru: `В обработке`) — the word from the status dictionary below, in the interface's language.
- `variant`: `fill` | `soft` | `outline`
- `semantic`: `neutral` | `brand` | `info` | `positive` | `warning` | `negative`
- `size`: `sm` | `md`
- `interactive={false}` for a label that does nothing when clicked — no button inside, no tab stop.

```tsx
<Badge variant="solid" semantic="neutral" size="sm">3</Badge>
```

**Skeleton** — a loading placeholder: `<Skeleton variant width lines />`, `variant`: `text` | `rect` | `circle`.
- **Inside a `TableCell` — and any container that shrinks to its content — `width` must be an absolute grid length, `calc(var(--ds-comp-unit) * N)`.** A percentage there resolves to 0 and the placeholder disappears. Percentages only where the container has a defined width.
- Table recipe: one `<Skeleton width=… />` per cell, widths cycling `N = 20 15 18 14 17` units.

- **Alert actions.** For a standard secondary action use secondaryLabel and onSecondaryClick. The slot owns outline. Omit variant (null in a binding plan). Only use Alert.Actions with a Button for an explicitly custom action. No action requested: omit both.

**Table** — a ready register table: `<Table size="sm|md|lg" columns={columns} rows={rows} total={{...}} selectable state={{ status: 'ready' }} />`.

- Column: `{ id, header, kind: 'text' | 'amount' | 'date' | 'status', accessor?, cell?, caption?, sortable? }`. `kind` sets alignment (`amount` → end), the sorting comparison and the cell treatment: `status` cells render a `Tag` with the dictionary word and its colour — `pending` neutral, `processing` info, `completed` positive, `failed` negative, `rejected` warning, `cancelled` neutral (owner decision 2026-12-13). The colour comes with the component: do not pass `semantic` yourself and do not invent a colour for a word outside the dictionary — an unknown word stays neutral.
- `state` is one of `{ status: 'ready' }`, `{ status: 'loading', rows? }`, `{ status: 'empty', title, description? }`, `{ status: 'error', title, description }` — error text is cause · next action · code.
- Total row values are keyed by column id: `total={{ date: 'Итого', amount: '2 897 088,74' }}`.
- **Amount cells.** Use Table total only when requested. Per-value units need Table.Cell variant="amount" with suffix and, for totals, Table.Footer across all columns. Never fake totals with a body row.
- Sorting: `sort` + `onSortChange`, or `defaultSort`; selection: `selectable` + `selectedIds`/`onSelectionChange`, or `defaultSelectedIds`; rows without `id` need `getRowId`.

## Where the truth lives
Read `site/tokens.css` and the CSS a component imports before styling. Each component is one TSX file — its props are TypeScript declarations in `src/components/<Name>/<Name>.tsx`; its registry item `docs` carries use / do-not-use / pairs-with, and `components.json` is the machine manifest. Three things types alone do not tell you — **forwarded HTML attributes** (valid on the element ⇒ valid here; two overrides: never `error` with `disabled`/`readOnly`, never a click handler on a static Tag or read-only link); **where `id` lands** — on the focusable control, on the root for groups, exceptions `TableCell` and `Collapse`, and `SelectField`'s combobox is a `div` — label it via `aria-labelledby`; and **which container to reach for** — the composition rules below are contract, not taste.

## Assembling a page

**Decision hierarchy.** Identify the user's next decision and the facts needed to make it. Keep the requested page title. Use type weight, alignment and proximity to make those facts easy to find, even when a secondary figure is larger. Check the same reading order on a narrow screen.

- **Find or act on a row.** Keep its identifier, status and available action together. Use the row or step label to disambiguate repeated statuses. Never imply selection or permission merely to attract attention.
- **Compare options.** Align like measures and give competing totals equal emphasis. In a summary, distinguish the decision value (such as the available balance) from its inputs.
- **Confirm an irreversible action.** Group the affected object or recipient with the exact consequence. For money, show the supplied breakdown and emphasize the full debit including fees or the net payout after deductions. Place the warning immediately before the controls, with no unrelated fields or large gap. Keep reversible actions direct.

**The components available to you are exactly the ones you installed** — `catalog-prompt.md`, flat next to this file, is the only list of them; this document does not repeat it — a prose copy goes stale and argues with the real list.

**Where boundaries are written down.** `catalog-prompt.md` carries, per component, what it is *for*, what it must *not* be used for, and what it is composed with — machine-written from the manifest; each registry item repeats the same in its `docs`. Check it before you place a component.

*Available here is not the same as exists in the design system.* `MISSING:` from you means "not in what I was given"; whether the piece exists and needs shipping, or must be built first, is ours to decide. Mark it and move on — do not guess, and do not substitute a stand-in either way.

- **If a screen needs a control that is not on the list — do not draw it.** Write `MISSING: <what you needed>` where it would go and say so in your reply. An improvised control looks right and is wrong: its states, themes and tokens are not governed by this system.
- **Three things are *not* missing components, and you are expected to build them yourself:**
  - **A custom cell container, when `Table` is not the right tool.** **Every cell is `TableCell`**, header cells included (`header`). Nothing else stands in for a cell: not `DataItem`, not a cell of your own with our components inside. Other components go *into* a `TableCell` through its slots (`icon`, `actions`, `caption`, `suffix`; anything else through `variant="swap"`). `TableCell` renders the native `<td>`/`<th>`, so it works inside a native `<table>`; a CSS grid with `role="table"` / `role="row"` works too. Pick one container and keep column widths in the container, not on cells:
    ```tsx
    <table>
      <thead>
        <tr>
          <TableCell header>Market</TableCell>
          <TableCell header align="end">Volume, ₽ m</TableCell>
        </tr>
      </thead>
      ...
    </table>
    ```
    Do not mark a table `MISSING:` — the container is yours; `Table` below is the ready-made one.
    **A wide table gets column air.** The container sets its own `column-gap` — at least `--ds-grid-gap-md` — and the tracks spread over the available width instead of bunching left; text columns must not touch. The air between columns is the container's job; the cell's inner padding belongs to `TableCell` and is not yours to restyle. On a register that fills the page, a column hugging its neighbour is a bug.
  - **Section and page headings** — typography, not components: text tokens (`--ds-text-*` sizes and colours) next to a Button in a flex row. Build it.
  - **Area states are components, not hand-built cards.** Empty, no-access, success and error states of a region are `StatusMessage` (neutral for empty — no code, cause + way out; negative for an error — cause + next action + code); loading is `Skeleton` (4–5 rows of the shape, never a full-area spinner); a business error inside a form or flow is `Alert` next to the form, not a status screen. An empty filter/search result is not an error: the data exists, the selection is empty — show a neutral `StatusMessage` with a reset ("Clear all"); where a full block is too heavy, a short line plus a Button is acceptable. A spinner belongs to buttons and pinpoint actions; for a region that holds layout, keep the container's height rather than collapsing it.
- **A register is `Table`, not a hand-built container.** `Table` (item `@financialds/table`) brings row selection, sorting, a `total` row, row sizes `lg`/`md`/`sm` and typed columns (`text` / `amount` / `status` / `date`). Keep its anatomy — a card, a title, one action in the header, typed columns, a total row for a register. Do not rebuild that container by hand; it exists.
- Anatomy makes a table read as a component: a bare grid is a spreadsheet; a card with a title, typed columns and a total is a table from this system.
- **Vertical rhythm is not optional, and it comes from a fixed ladder of steps — not from a component's own height.** Components carry their *inner* spacing only; the space *between* them is yours, and a screen that leaves it unset reads as a wall. Never rely on a control's `min-height` for separation — when a value wraps to two lines the gap collapses. The steps never shrink from tight to wide. One limit: a group heading inside a card has 16 above it and 16 from it (with its description — itself 8 below) to the group's first block. One component carries outer space itself: `Divider` (`<Divider padding={0 | 2 | 4} />`; 0 is default). An avatar group also uses `margin` — the overlap inside the group, not space around it.

  Each step is **one token that already changes with the viewport**: mobile value at 360 px, desktop from 768 px (tablet = desktop), smooth 2 px-step ramp between. Do not write your own media query.

  | What you are separating | Token | from 768 px | at 360 px |
  |---|---|---|---|
  | a heading and its own description | `--ds-layout-gap-heading` | 8 | 6 |
  | rows of data inside one block (stacked `DataItem`, list rows) | `--ds-layout-gap-rows` | 8 | 8 |
  | groups inside a card; section heading → first block | `--ds-layout-gap-group` | 16 | 16 |
  | cards and sections from each other | `--ds-layout-gap-section` | 24 | 20 |
  | major zones of the page | `--ds-layout-gap-zone` | 32 | 24 |
  | a card's padding, top and bottom | `--ds-layout-pad-card-y` | 24 | 20 |
  | a card's padding, left and right | `--ds-layout-pad-card-x` | 24 | 16 |
  | the page's side padding | `--ds-layout-pad-page-x` | 24 | 16 |

  Set it as `gap` / `row-gap` on the container, not as `margin` on children. **A grid gets both axes**: `column-gap` alone leaves rows touching — the most common way this goes wrong.

  - **The first two rows are both 8 but mean different things:** `--ds-layout-gap-heading` is spacing inside a text group, `--ds-layout-gap-rows` a layout step between blocks. `--ds-grid-gap-*` are the grid's own steps and do not change with the viewport.
  - **`--ds-grid-gap-*` is not a rhythm step, and `--ds-grid-gap-sm` (12 px) is not one either.** There is no 12 px step between blocks: use the nearest role, `--ds-layout-gap-group` (16 px), and do not invent a step.
  - **The step does not depend on the heading's size.** A 20 px and a 24 px heading both get 8 to their description. Application screens only; long-form text has its own ladder — out of scope here.
  - **Paragraphs of one text are separated by one line height of their style — use the line-height token as the gap:** Body 1 — `var(--ds-type-body-1-lh)` (24 from 768, 20 at 360), Body 2 — `var(--ds-type-body-2-lh)` (20 and 16); compact twins `var(--ds-type-body-1c-lh)` / `var(--ds-type-body-2c-lh)`. It follows the viewport and `[data-density="compact"]` on its own. Spacing inside one text, not between blocks.
  - **Several paragraph groups inside a card: separate them with a `<Divider />`.** The paragraph gap is not narrower than the group gap (16): without a separator, paragraphs of different groups sit no farther apart than paragraphs of one. Put a `Divider` between groups only when both hold: at least one group has more than one paragraph **and** every group has its own heading. No headings — give headings or merge into one text; a line must not be the only thing that marks a group. Use the component, not a `border`; its `padding` is a `margin-block`, adding to the container's `gap`. Measured (`gap` 16): paragraphs 24 / 20 / 20 / 16, groups 16 without a separator, 33 / 37 / 41 with `Divider` at `padding` 0 / 2 / 4 (Chromium). Raising the gap to 24 is not a fix: for Body 1 that is 24 against 24, and 24 is already the step between cards. The heading carries the meaning; the line restores the separation.
  - **A grid of cards:** `--ds-layout-gap-section` between rows (24, 20 at 360); gutter between columns 16 — layout notes name 24 from 1440, but the code has no responsive gutter: keep 16 at every width. Set `row-gap: var(--ds-layout-gap-section); column-gap: var(--ds-grid-gap-md);`
  - **Components that own their rhythm keep it** — Modal, Alert, form fields. Do not override their inner gaps; the ladder is for what you assemble out of components.
  - **Between 360 and 768 the tokens ramp on their own** — type, line heights and gaps together; a paragraph gap tied to the line height never drifts. Nothing to switch. The `Divider` rule still applies, except compact Body 2c near 360: its paragraph gap of 14 is narrower than the group gap of 16, so groups read without a line. A card grid becomes one column below 640 (the `.ds-grid--cols-*` classes do it). This changes the rhythm only — component sizes stay desktop, so it does not make a screen mobile-ready.
  - **Long-form text (article, help page, news) and promo surfaces have their own spacing ladders** — out of scope here: not the application ladder for long-form text, and not those ladders on a working screen.
- **Breakpoints are ours, and there are four of them** — `--ds-bp-sm` 640, `--ds-bp-md` 1024, `--ds-bp-lg` 1280 (page container max width; B2B starts at 1024), `--ds-bp-xl` 1920. Reflow only at those. Do not invent thresholds (`minmax(248px, 1fr)`, `max-width: 1320px`) — an invented threshold puts your screen out of step with the product. For a centred page container use `--ds-bp-lg`; if you need a value with no token, stop and say so rather than picking a number.
- **Dialog footer: pass a `ButtonsGroup align="right" size="sm"` as the Modal `footer`** (each `Button` its own `size="sm"`) — it wraps to a second line when labels are long; a flex row of your own does not, and the last button ends up outside the dialog.
### Card collections

Desktop and Mobile share four sections (Top Decorate, Header, Body, Footer). Use a direct DS Avatar with no size for automatic sizing. For h5/h6/sub1 the header avatar is 56 px on Desktop and 48 px on Mobile. For sub2/label1 it is 48/40. A top avatar stays 48. A supplied avatar size wins. Keep a supplied section gap, including false, when changing devices. Do not bind the manual gap to device mode. The former mobile-only child sets are archived.

For a standalone card use `Card.Desktop` (zero, sm, md, lg) or `Card.Mobile` (zero, sm). Zero removes padding, radius, border and fill. Its bottom divider can be hidden with `bottomDivider={false}`. A plain tone preserves padding. Compose only the supplied sections:

```tsx
<Card.Desktop
  topDecorate={{ type: 'tag', tag: <Tag>Обзор</Tag> }}
  header={{ title: 'Портфель', type: 'sub2', headingLevel: 2, avatar: <Avatar initials="АБ" />, gap: 12 }}
  body={{ text: 'Распределение средств по категориям.', type: 'body2' }}
  footer={{ type: 'links', links: [<LinkText key="details" href="#details">Подробнее</LinkText>] }}
/>
```

Header styles are h5, h6, sub1, sub2 and label1. Body supports body1, body2 and an optional slot. Top decoration accepts a tag with an optional date, or infographics/avatar with content. Footer accepts links, cta with a button and optional caption, or decorate with optional left, caption and right. Section gap may be 8, 12, 16, 20, 24 or false. Respect the source content.

Use `<Card.Grid>` for peer cards, including a single responsive summary. Put `Card.Desktop`, `Card.Mobile`, `Card` or `Card.Root` directly inside. Omit size for automatic placement. Mobile stays at SM. A plain wrapper does not change placement. In a grouped surface distinguish inner cards by tone or contour and check for a single orphan at intermediate widths.

| Placement | JSX | Grid gap below 768 / 768–1599 / 1600+ px |
|---|---|---|
| Page | `<Card.Grid>` | 16 / 24 / 32 |
| Grouped surface | `<Card.Grid placement="nested">` | 16 / 16 / 24 |
| Side panel | `<Card.Grid placement="panel">` | 16 / 16 / 24, one column |

Add `dense` for compact catalogs or rows of four or more columns. The track minimum drops from 280 to 220 px, bounded by available space. Padding follows the local gap with a 24 px cap for dense cards. Cells below 280 px always use 16. Only standard page cells at least 360 px wide on XL use 32. Keep exact amounts readable and reduce the column count if needed. Avoid extra padding around the cards.

### Settings and profile screens
- **One `h1` per screen; sections are `h2`.** An editable settings/profile screen leads with the person or object, then flat sections — do not repeat a large heading inside a card, and do not style a section title as the page title. `Card` renders its title as `h3` and `StatusMessage` as `h4` by default: directly under the page `h1` pass `headingLevel={2}` to `Card` and `titleAs={2}` to `StatusMessage` (a skipped level, `h1 → h3/h4`, is a `heading-order` violation). An area state keeps the page `h1` — the header stays, and `StatusMessage` in it takes `titleAs={2}`; only a full-page state without a header carries `h1` itself (`titleAs={1}`), otherwise the screen has no `h1` (`page-has-heading-one`).
- **Editable settings end with their own action pair** — "Отменить изменения" (`ghost` or `outline`, `size="sm"`) and one primary "Сохранить настройки" (`sm`). Saving is never implicit, and a retry button is not a substitute for it.
- **A save error is a strip inside the section, next to the actions** — cause + next action + code in one line (see *Errors*), plus a retry `Button`. Never a full-width hero block above the content: an error must not displace what the user came to edit.
- **A list row that carries an irreversible action gets it per row** (for example "Завершить сеанс" as a ghost/danger `Button`); the current row is read-only and says why in words. A bulk action ("Завершить другие сеансы") sits in the section header, not in the footer.
- **Long values wrap, never truncate** (name, email, device); dates and amounts use `font-variant-numeric: tabular-nums`.
- **A page-level section is a surface, not a frame.** Grouping blocks sit on `var(--ds-surface)` against the page background and are separated by `--ds-layout-gap-section` (24/20) — no 1 px stroke around each block. A drawn frame around every section reads as a wireframe and competes with the content; draw a line only where it separates rows of one list or table (`--ds-stroke-low`) or marks an interactive boundary (field, dialog). If the page background and the surface read as one tone, fix the page tone (`--ds-surface-muted`), never add strokes.
- **Large surfaces** use `--ds-radius-xl` for Sheet and Drawer. Card owns its radius. Fields, tags and the save-error strip keep their own radius or `--ds-radius-md`.
- **The profile header is one horizontal band: identity and role on the left, contacts on the right.** Do not stack "Роль в компании" and "Контакты" as two full-width blocks — the role and company go under the name in the identity block, and the contact channels (phone, email, each with its purpose) sit at the right edge of the same row, inside the same section. One title for the band, not two. Collapses to one column below `--ds-bp-md` (1024).
- **The notification matrix is a table with real column rhythm.** Give each channel column a fixed track — `calc(var(--ds-comp-unit) * 24)` or wider — spread across the right side with `--ds-grid-gap-lg` between columns; the header label centres over its track and the switch centres under its label. Do not huddle Push/SMS/Письмо together at the edge: a user scans one channel down the rows, so the columns must read as columns, and the row stays quiet because the space is structural, not decorative.
- **A contact channel is a block, not a line: its glyph sits in a round Avatar.** Phone and email in a profile lead with `Avatar` `type="icon"` `size="md"` `shape="circle"` `fill` and the value plus its purpose in a text column to the right. The circle is the channel marker and gives the value air; two channels then read as two blocks instead of one paragraph. This is the pattern taken from mkit-2 (owner, 2026-12-12): do not leave the icon bare and do not drop the circle below `sm` on an operational screen.
- **Static surfaces separate by tone; when the surfaces coincide, by one 1 px contour — never by a shadow.** A card or section sits on its surface step (`--ds-surface`, `--ds-surface-neutral-low`, `--ds-surface-info-low`). If the panel surface equals the page/section behind it, the panel gets `1px solid var(--ds-stroke-low)` — Static/Border/Neutral-Blue/Low. On a neutral underlay the surface switches to High Contrast — `var(--ds-surface-nb-hc)` — and the contour comes off; the fill is the separation. Elevation shadows belong to overlays only (dropdown, tooltip, popover, modal), never to cards, sections or panels. Owner correction, 2026-12-13: «В ДС нет карточек с тенями».
- **Field and channel labels are small uppercase captions, values are body text.** Label: `--ds-type-label-l3-*` (it carries tracking), `text-transform: uppercase`, `color: var(--ds-text-secondary)`; value: body-1/body-2 medium in `--ds-text-primary`; purpose or note: caption in `--ds-text-secondary`. A label set in the same size and colour as its value, or only as a placeholder, is a scan failure — the eye cannot separate what from which.
- **Page header: title and subtitle left, count or meta right.** The title block carries `h1` plus one line of what the screen is; a count («6 операций»), period or owner sits on the same line at the right edge. The toolbar (search, filters, bulk action) is one grouped row under it — search left, count next to it, action right. Never scatter the count to the far corner of a card away from the search it describes.
- **Status words are never a grey column.** The word stays verbatim (see *Data integrity*), but its `Tag` carries a semantic colour — all six words, owner decision 2026-12-13: Completed / «Завершено» positive, Failed / «Сбой» negative, Rejected / «Отклонено» warning, Cancelled / «Отменено» neutral, Pending / «Ожидает» neutral, Processing / «В обработке» info. A column of identically grey statuses loses the one thing a finance user scans for; the semantic colour is information, not decoration. Ready-made `Table` cells of kind `status` already carry this colour — do not pass `semantic` again.
- **A row-level error is a full-row strip under the affected row**, spanning the table width: `--ds-surface-neg-low` surface, a `calc(var(--ds-comp-unit) * 1)` accent bar on the left in `--ds-stroke-neg-high`, then cause + next action + code on one line, code in `--ds-font-mono`. Build it as a composition — a strip row after the affected row (a `Table.Row` with one full-width `Table.Cell` spanning all columns, or the equivalent full-width row in your own grid) — never as a column of its own (it breaks the grid) and never by restyling `TableCell`. The ready-made `<Table columns rows>` carries area-level `state: error` only; there is no `rowError` prop yet. It never reuses dialog or Modal classes outside a dialog — that is how an unknown class leaks into the screen.
- **Notifications: labelled switches beat a bare matrix.** Up to four events, each row lists its channels explicitly — channel name next to its switch («Push», «SMS», «Письмо»), the group spread to the right; the event title and description stay on the left with air between rows. Use the header-matrix only when events are many and the columns are truly wide (tracks from the scale above). A header over three toggles costs a scan on every row.
- **Settings and profile surfaces** use `--ds-layout-gap-zone` between major zones. Card.Grid owns card geometry. A channel or field block gets `--ds-layout-gap-group` between label, value and note.

- **Component size on operational screens: `size="sm"` by default, `md` only for the main form of a page.** `sm` (controls 32 px high) for buttons, fields, selects, tabs, tags and chips in tables, filters, toolbars, side panels, card actions and **every dialog** — its fields and footer buttons included. `md` (40 px) only where one form *is* the page: creating a transfer, filling in an application. One size inside one block; never mix `sm` and `md` in a dialog or toolbar. `lg` and `xl` are not for operational screens.
  - **Pass `size` explicitly** — components default to `md`, so leaving it out gives you the large size.
  - `ButtonsGroup` `size` sets only the gap between buttons; give each `Button` its own `size="sm"` as well.
  - `Modal` `size` is the dialog *width*, not density — nothing to do with this rule.
  - On a dense screen use fields with the label **outside** (`Input`, `SelectField`, … with `label`). Label-inside fields (`InputLabelIn`) are 48 px high in both `sm` and `md` — they do not get smaller.
  - Acquisition surfaces are exempt: `md` and larger are fine there.
  - **Table rows are the exception — size by what the user does on the screen** (`Table` / `TableCell` `size`): `lg` for **overview and decision** (a summary, an object card, a statement, an analytical register you read and compare); `md` for **operational work** — a registry you search, act on per row, revoke from, or read row-level errors in — and for mass processing (line-by-line reconciliation, hundreds of rows). A short operational registry of six rows is `md` too: **the number of rows is not the criterion**. `sm` only when explicitly asked. Controls inside the table stay `sm`.
- **Never `!important`, and never restyle a component's internals** (no `.ds-btn__label { … }`). Compose from the outside; if the component cannot do what you need, that is a `MISSING:`, not a workaround.
- **Never hand-build something that already exists as a component** — a status pill, a separator, an avatar stack. Inline copies re-invent the states and themes the real component solves, and they drift the moment a token changes.

### States you must not combine or fake
- **A field is never both `error` and `disabled`/`readOnly`.** An error says "fix this"; disabled and read-only say "there is nothing to fix here". Pick one.
- **Error is never signalled by colour alone** — always colour *plus* text or icon.
- **Disabled is never `opacity: .5`** — components carry their own disabled tokens; dimming breaks contrast and hides which element is actually inert.

### Focus, targets, theme
- **Never remove the focus outline.** Draw the ring from the focus tokens only: by default `box-shadow: var(--ds-focus-ring)`; where another shape is needed, from its parts — `outline: var(--ds-focus-width) solid var(--ds-focus-ring-color)` (as on Radio and Checkbox) or `box-shadow: inset 0 0 0 var(--ds-focus-width) var(--ds-focus-ring-color)` (as inside a TableCell). `--ds-focus-ring` is a complete two-ring shadow — a gap in the surface colour, then the ring colour — **not a colour**: in the `outline` shorthand it removes the outline altogether; as `outline-color` or `border-color` it falls back to the text colour.
- **Interactive targets are at least 24×24 px** (desktop web minimum).
- **Do not write your own dark styles.** Every `--ds-*` colour already flips with the theme. If you truly must scope something, write both `[data-theme="dark"] .sel { … }` and `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) .sel { … } }` — a bare media query overrides an explicit light choice and breaks the toggle.

### Layout
- **Numeric columns use `font-variant-numeric: tabular-nums`** — amounts must align digit-to-digit down a column.
- **No cards inside cards**, and **one primary action per screen** — black (`solid` `neutral`); everything else is outline, ghost or soft. Brand red is the CTA — see Button above.
- **Radius and shadow come from the token scales only.** If the value you need is not in them, stop and say so; do not invent one.
- **Borrowing from a product you admire: name the technique you are translating** ("the spacing between field groups, and one accent per screen"). Never carry over its palette, radii, shadows, type or micro-copy — those are its identity, not a pattern.

## Non-negotiables — every design, every mode

This DS serves two audiences. **Operational is the default**: B2B financial power users, desktop 1280–1920, compact controls, 200+ row tables (row size by the screen's task — see «Component size»), no hero. Acquisition (retail onboarding — whitespace, hero, illustrations) applies **only** to surfaces on an explicit allowlist. If nobody told you the surface is acquisition, it is operational.

Everything below holds in **both** modes. Simplifying a screen never relaxes it.

### Data integrity
- **Check facts against the brief and service contract.** Keep each value with its own label, entity and unit. Preserve required text, missing values and permissions. Never turn a missing amount into zero. Keep implementation notes and examples out of the UI. Report missing required facts to the requester instead of inventing a value, action or code.
- **Amounts: exact decimal, never silent rounding.** Render `1234.50` — never `1.2k`, never `1235`. Truncating a monetary value is a correctness bug, not a style choice.
- **Group the digits of every amount; the separator comes from the platform — never build it yourself.** Format with `Intl.NumberFormat(<UI locale>)` — the interface's locale, not one global. Russian renders `1 234 567,50`; English `1,234,567.50`. In Russian the group separator is a **non-breaking space (U+00A0)** — an ordinary space lets the number wrap and an amount splits in half at a column edge. The decimal mark is a **comma** in Russian, a **period** in English — never swap: `1,234` reads as one-point-two-three-four to a Russian user and as a thousand to an English one. Hand-rolled separators are forbidden — they drift from the platform on the first new locale. **Inline literals govern JSX values, not formatting:** data and formatting are computed once at module level (`const`) and referenced in JSX, not rebuilt inline. Create `Intl.NumberFormat(<UI locale>)` once per module and format the raw data; a ready formatted literal (as in `example-snapshot.tsx`) is equally fine. `toFixed` and `toLocaleString()` stay forbidden.
- **Status words are verbatim legal terms.** The six states of **processing** (an operation, an application, a document) take their word from this dictionary, **in the language of the interface**:

  | English UI | Russian UI | Means | Not to be confused with |
  |---|---|---|---|
  | `Processing` | `В обработке` | confirmed as executing or under review. A timeout alone does not establish this status. | ≠ `Pending` |
  | `Pending` | `Ожидает` | queued, awaiting start | ≠ `Processing` |
  | `Completed` | `Завершено` | finished successfully | — |
  | `Failed` | `Сбой` | system error with a **known** outcome — the operation did not reach the bank, or the bank returned an execution error; a timeout is **not** `Failed` | ≠ `Rejected` |
  | `Rejected` | `Отклонено` | declined by the bank or compliance | ≠ `Failed` |
  | `Cancelled` | `Отменено` | aborted — **only where cancellation is actually possible**; never offer it for a flow that has no cancel window | — |

  Never paraphrase, shorten, invent a synonym, or translate a term yourself ("In progress", "Done", "Error", «В процессе», «Обработано», «Ошибка» are all wrong). A Russian word keeps the form written here: «Отклонено», never «Отклонена». Do not put an English term into a Russian interface — these carry compliance meaning.

  **Colour of the status Tag — all six words** (owner decision 2026-12-13, completing 2026-09-25): `Pending` / `Ожидает` → `neutral`, `Processing` / `В обработке` → `info`, `Completed` / `Завершено` → `positive`, `Failed` / `Сбой` → `negative`, `Rejected` / `Отклонено` → `warning`, `Cancelled` / `Отменено` → `neutral`.

  The reasoning of 2026-09-25 stands for the two in-flight states: they are legally different and must not share a colour, and neither is a warning — a queue or work in progress is the normal course, and amber on half of 200 rows stops being noticed exactly when a real warning appears. If in your product `Pending` means *waiting for the user's action* (a signature, a confirmation), that is a call to act and `warning` is justified — say so in your reply.

  The other four were left colourless by that decision, and that gap was the bug: the table contract and the `Table` component rendered them neutral while the settings section below required colours, so the same word could be grey in one screen and coloured in another. They are fixed now, and the mapping is the one the settings section already carried. `Rejected` is `warning`, not `negative`: the dictionary separates a system failure (`Failed`) from a decision by the bank or compliance (`Rejected`), and merging their colours would merge what the words keep apart. A word outside the dictionary has no colour in the design system — it stays `neutral`; do not invent one, and say in your reply that the state came from the data without a colour decision.

  **Where the dictionary ends.** It covers the progress of processing only. The lifecycle of anything else — a certificate's validity («Действует», «Отозван»), an account open or closed, the steps a bank assigns to a payment order — is written in that domain's own words, **verbatim from the data**. Never force such a state onto the six words, and never invent one: if the data does not give you the word, say so in your reply.
- **Errors have three parts:** plain cause + next action + code — `Transfer declined by bank. Check account balance and retry. (code: TRF-403)`. None is optional: the code is what support correlates on, the action is what makes the message useful. **In a Russian interface the word before the code is «код»** (owner decision 2026-10-16) — `Перевод отклонён банком. Проверьте остаток и повторите. (код: TRF-403)`; the code stays as is, support searches by it.
- **Irreversible actions need a confirmation step** — submit, wire transfer, delete document, close account, bulk delete. They get **at most 100–200 ms** of visual feedback — a ceiling, not a target. Reversible ones (filter, sort, collapse, preview) are **instant — 0 ms**: no dialog, no transition.

### State copy — formulas

For an unknown write outcome, keep the cause, uncertainty, next safe step and supplied code together. A missing response cannot justify adding a status tag. Show a status check when available and never offer to submit the operation again.

A state message says **what happened → what to do next → code** (the error formula above). These six cases are the ones most often written vaguely — use these shapes, not a generic «Что-то пошло не так»:

- **Unknown outcome after a write (timeout).** The change may or may not have happened: do not offer a repeat, only a status check. RU: «Изменение могло сохраниться. Проверьте статус, прежде чем что-либо повторять. (код: CNT-504)»; the only action is «Проверить статус». This is not a known failure: there the data has not changed, the edits stay in the form, and «Сохранить» can be pressed again. (A timeout while reading is different again: that one offers a retry.)
- **Edit conflict.** Name who, when and what changed; say the user's edits were not saved; offer a reload: «Контакт изменён другим сотрудником: <кто> изменил <что> <когда>. Ваши правки не сохранены: загрузите актуальные данные. (код: CNT-409)»; action — «Загрузить актуальные данные». Never overwrite silently.
- **Read-only (no permission).** Do not disable the actions: remove them and say who can change the data and how to get access — «Изменять контакты могут сотрудники с ролью „Операционист“. Доступ выдаёт руководитель отдела по заявке в Service Desk».
- **Delete is blocked.** Give the reason and the next step: «Контакт нельзя удалить. Морозова А. С. — основной контакт клиента. Назначьте основным другой контакт, затем удалите этот»; the action is «Понятно».
- **Closing with unsaved changes.** «Закрыть без сохранения?» + the list of changed fields («телефон, email») + «Продолжить редактирование» / «Закрыть без сохранения». Never discard silently.
- **Validation summary.** «Контакт не сохранён. Исправьте 2 поля, отмеченных ниже: должность, телефон» — the count and the field list; each field carries its own error; re-check live after the first attempt. A warning (for example, a duplicate email) does not block saving.

The wording is Russian because the screens are Russian; keep the same structure when translating. The exact object words follow the domain and the screen's data — the structure and the named actions are what carry over.

### Rendering
- **Contrast is APCA, not WCAG.** Lc ≥ 60 body text · Lc ≥ 45 UI labels · Lc ≥ 30 decorative. Do not apply 4.5:1 ratios — this palette was built against APCA and the two disagree.
- **Tokens only.** No hardcoded hex, no `rgba()`, no raw numbers for color, spacing, size or duration — every one from `var(--ds-…)`. If the value has no token, stop and say so; do not invent one. **One named exception:** the column widths and the `min-width` of a table container are the application's layout (see *The table container* above) — plain numbers are expected there, in `grid-template-columns` and nowhere else.
  **A 1 px line has no general-purpose token** (a few components carry their own): write its width as `calc(var(--ds-comp-unit) * 0.25)` rather than a bare `1px`. `--ds-comp-unit` is the 4 px grid unit; a quarter of it is 1 px on the grid. Example, a separator in your own layout: `border-top: calc(var(--ds-comp-unit) * 0.25) solid var(--ds-stroke-low)` — `--ds-stroke-low` is the design's static border colour (Static/Border/Neutral-Blue/Low), for separators and the outer frame of your own containers, such as a table frame; a component's own border is never yours to restyle. Do not use `--ds-border`: an older showcase token matching the design in only one theme of the four (checked 2026-10-16). The shipped stylesheet still writes a bare `1px` in 9 border declarations against 14 in the unit form — drift we convert when we touch those rules, not a pattern to copy. One exemption: the spread of a `box-shadow` (inset `0 0 0 1px` ring) may stay literal.
- **Never animate layout properties** — `width`, `height` and their `min-`/`max-`, `top`/`left`/`right`/`bottom`/`inset`, `margin`, `padding`, `gap`, `font-size`, `line-height`, `flex-basis`, `border-width`: every frame recomputes layout, and these tables run 200+ rows. Move, scale and reveal with `transform` and `opacity`; `color`, `background`, `border-color`, `box-shadow` may transition — they only repaint. An element out of flow (`position: absolute` in a constant-height container) moves no neighbours. Never `transition: all` — list properties. Durations: `--ds-dur-1` (120 ms), `--ds-dur-2` (150 ms) for component transitions; `--ds-dur-3` (240 ms) moves the Tabs indicator (overlays use `--ds-dur-2`); `--ds-dur-4` (320 ms) for page-level sequences. Easing: `--ds-ease`. Always pair motion with `@media (prefers-reduced-motion: reduce)` that disables it.
- **Hidden means not rendered — `[hidden]` alone can lose to your own CSS.** The browser's `[hidden]{display:none}` sits in the user-agent sheet; any author `display` on the same element (`.ds-modal-backdrop{display:flex}`, `.empty{display:block}`) overrides it, and the block shows at load: the confirmation dialog opens over an untouched screen, the empty state sits under a filled table. Either add `[hidden]{display:none}` after your own rules, or drive visibility with your own state attribute — the DS Modal keeps a closed dialog invisible through `data-open` plus `opacity`/`pointer-events`, not through `display`. Check the loaded screen: the table is visible; the confirmation dialog and the empty state are not, until the action that opens them.

### Taste
- **No converged generic identity** — banned in *both* modes: rounded cards everywhere + soft shadows everywhere + symmetric uniform grids + decorative gradients or glass. Restraint and semantic weight; brand red is reserved for the CTA (see Button) — never decoration, not the ordinary main action. "Friendly" never means "generic".
- **On operational surfaces, no marketing skeleton** — navbar → centered hero + CTA → KPI widget row → 3-up feature grid → pricing tiers. Lead with information, scan top-left, keep density compact. Whitespace-by-default is an acquisition device, not an operational one.
