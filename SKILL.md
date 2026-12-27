---
name: financial-ds
description: FinancialDS design system - build or mock web UI screens with its React components (Button, Input, Tag, DataItem, Table, ...). Use when a task asks to build a screen, page or prototype with FinancialDS components, or when screen code must follow the FinancialDS --ds-* token system.
version: 1.0.1
requires:
  sandbox:
    toolSchemaVersion: 1
---

# FinancialDS — build screens with these components

B2B financial design system, desktop-first, APCA contrast. Components are plain React with props; all colors, spacing and typography are `--ds-*` tokens. Catalog: 77 components (75 stable, 0 in-progress, 2 planned; {'manifest': 'component-manifest.json', 'manifest_updated_at': '2026-12-25'}).

## Setup — how the components arrive (registry channel)

FinancialDS is distributed as a **shadcn registry** of plain ES modules. Two ways to receive it install the same items; pick one.

### A. Private GitHub registry — no server, no registry config

The repository `afkon1974-eng/Design-System` is itself the registry: `registry.json` lives at its root. It is **private**, so the consumer needs read access — the GitHub CLI is enough, or a fine-grained token with **Contents: Read-only**:
```
gh auth login                                   # once, locally
# CI instead: export GH_TOKEN=<fine-grained PAT>
npx shadcn@latest add afkon1974-eng/Design-System/table afkon1974-eng/Design-System/button
```
No `registries` section is needed for this route. Verified 11.12.2026 on CLI 4.24.1: `✔ Using gh credentials.` then 17 files for one component (TSX, component CSS, shared files, `site/tokens.css`, `site/base.css`); four components plus the token layer landed in the documented paths.

### B. HTTP registry — any host that serves the items

The host gives you the base URL of a registry endpoint (`.../{name}.json`). Then:

1. Register the channel in the project's `components.json`. The CLI validates this file strictly (4.24.1: `rawConfigSchema.strict()`), so keep every field — a `registries`-only file is rejected with `Invalid configuration found in components.json`:
   ```json
   {
     "$schema": "https://ui.shadcn.com/schema.json",
     "style": "new-york",
     "rsc": false,
     "tsx": true,
     "tailwind": { "config": "", "css": "src/index.css", "baseColor": "neutral", "cssVariables": true },
     "aliases": { "components": "~/src/components", "utils": "~/src/utils", "ui": "~/src/components", "lib": "~/src/components/shared", "hooks": "~/src/hooks" },
     "registries": { "@financialds": "<registry-url>/{name}.json" }
   }
   ```
   The CLI also reads the path alias from `tsconfig.json` and fails without it (`Failed to load tsconfig.json`), so a fresh project needs one too:
   ```json
   { "compilerOptions": { "baseUrl": ".", "paths": { "src/*": ["./src/*"] }, "jsx": "react-jsx", "module": "esnext", "moduleResolution": "bundler", "target": "es2022", "skipLibCheck": true } }
   ```
2. Install the components the screen needs — dependencies (shared CSS, tokens, base layer) arrive automatically:
   ```
   npx shadcn@4.24.1 add @financialds/table @financialds/button
   ```

### Import the two layers at the entry (both arrive with the tokens item)

3. Import tokens and base, in this order:
   ```ts
   import '../site/tokens.css';
   import '../site/base.css';
   ```
   Tokens give the `--ds-*` values; the base layer sets the page font, background and text colour and declares the Inter faces (public skill mirror; offline the browser falls back to the system stack).
4. Import components by path — a component imports its own CSS, do not restate it:
   ```ts
   import { Button } from 'src/components/Button/Button';
   ```

### MCP — the same registry through the official shadcn server

The official `shadcn` MCP server reads the registry through `components.json`; for the private repository the token travels in the header. Verified 11.12.2026 with `afkon1974-eng/Design-System`:
```json
{
  "registries": {
    "@financialds": {
      "url": "https://raw.githubusercontent.com/afkon1974-eng/Design-System/main/_registry/{name}.json",
      "headers": { "Authorization": "Bearer ${GH_TOKEN}" }
    }
  }
}
```
```
export GH_TOKEN=$(gh auth token)   # or a fine-grained PAT with Contents: Read-only
npx shadcn@latest mcp init --client claude
```
Measured that day: 7 tools; `list_items_in_registries` — **88 of 88** items; `search_items_in_registries` "button" — 8 hits; `get_item_examples_from_registries` returns the TSX source. Without the token the private raw URL answers 404.

The public mirror (registry without a token) is **not published** — a separate owner decision, not a promise of this skill.

## Hard rules (always, in any screen)

- **MOEX** — for the named “Обзор рынка” use the public MoexOverview template from design-system when exported. Pass data (one MoexWidgetProps per kind), a scoped storageKey for persistence, and subtitle for the source/date. For a demo only, import moexDemoData and label it as demo. Place it on --ds-surface-muted with responsive page gutters, or pass contour for matching surfaces. The template owns the heading, all 17 widgets, canonical order, sizes and settings. Do not copy the registry order or add competing grids. On older builds without this export, use MoexGrid and MoexWidget (0.2.32+) and disclose the missing template. For custom dashboards choose formats from moexWidgets[kind].formats, start with .initial and expand only for extra data. Keep selection across resize. Never duplicate a price series for another instrument.
- **Free financial dashboards** — when no preset is requested compose MoexGrid and MoexWidget directly. Pick one primary user question, group related comparisons and justify spans by data coverage. Give the main comparison more room only if it reveals additional usable detail. For a demo use the public moexDemoData export when available. Derive controls from supported market × period × instrument combinations. Missing history calls for the latest value, change and as-of time. Never invent points. Exercise empty states and the way back on a phone. Match identity, venue, contract, units, currency and timestamp across widgets. Check the last plotted point against the as-of time and delay. For system theme leave data-theme unset so the DS follows OS changes.
- **Shared Card sections** — use the same Top Decorate, Header, Body and Footer across devices. A direct DS Avatar without size follows heading style and device. Keep explicit gaps (8/12/16/20/24 or false) independent of device.
- **Cards** — standalone `Card.Desktop` (zero/sm/md/lg) and `Card.Mobile` (zero/sm) expose topDecorate, header, body and footer independently. Zero removes outer fields and rounding. For peer cards use `Card.Grid` with these or regular `Card` / `Card.Root` children. Omit size for responsive geometry. Set `placement="nested"` inside a grouped surface, `placement="panel"` in a side panel, otherwise use the page default. Add `dense` for compact catalogs and rows of four or more columns. See conventions.md for section types and width limits.
- **Brief fidelity** — preserve requested titles, facts, exact values, statuses and permitted actions. Keep implementation notes out of the UI. Report missing required facts to the requester. Never invent data, permissions, error codes or statuses. After an unanswered write, preserve uncertainty and offer only an available status check.
- **Colors** — never hardcode hex/rgb; every color is `var(--ds-*)`.
- **Spacing** — only `--ds-space-*` steps (1=4px, 2=8, 3=12, 4=16, 5=20, 6=24, 8=32, 10=40, 12=48, 16=64, 24=96). A step not on the scale silently renders 0.
- **Text** — font-size and line-height come as a pair from `--ds-type-*` (`--ds-type-h3-size` + `--ds-type-h3-lh`); never pair a bare `--ds-text-*` size with a hand-written px line-height.
- **Page type** — set data-page="cabinet" on the personal account root or data-page="internal" on an internal system. Both use B2E H1–H6 at 1024px and up (32/40, 28/32, 24/32, 20/28, 18/24, 16/20, zero tracking). Use data-page="auth" for sign-in, authorization and registration even inside a work product. Public and untyped pages stay standard. Keep data-density="compact" for cabinet body text. Never infer the page type from a sidebar.
- **Headings** — semantic elements `<h1>`–`<h6>` styled with `--ds-type-hN-*` tokens, never bare spans for heading levels (landmarks matter for accessibility). `Card` defaults to `h3` and `StatusMessage` to `h4`: directly under the page `h1` pass `headingLevel={2}` to `Card` / `titleAs={2}` to `StatusMessage`; an area state keeps the page `h1` (the header stays, `StatusMessage` takes `titleAs={2}`), and only a full-page state without a header carries `h1` itself (`titleAs={1}`) — a skipped level is a `heading-order` violation, a screen without `h1` is `page-has-heading-one`.
- **Surfaces** — states a pointer acts on use `--ds-pos-*` / fills; static indicators (status tile, legend swatch, dot, progress fill) use `--ds-surface-pos-accent` / `--ds-surface-neg-accent` / `--ds-surface-warn-accent` / `--ds-surface-neutral-*`.
- **Amounts** — exact decimals with separators, never abbreviated (`1.2k` is a violation), never silently rounded. Format once at module level with `Intl.NumberFormat(<UI locale>)` from raw numbers (`const fmt = new Intl.NumberFormat('ru-RU');`), then reference the constants in JSX; a ready formatted literal (as in `example-snapshot.tsx`) is fine too. Never hand-build separators, never `toFixed`/`toLocaleString()`.
- **Statuses** — a text status is a **Tag**, never a Badge (Badge carries a number or a dot only). Use the processing dictionary or the supplied domain status verbatim (conventions.md, “Data integrity”).
- **Errors** — always three parts: cause · next action · error code; the code must be real (from the service contract), never invented.
- **Copy and formats** — follow **TEXTS.md**: quotes/ёлочки, non-breaking spaces, dashes vs minus, dates `ДД.ММ.ГГГГ ЧЧ:ММ`, masks, no «Что-то пошло не так».
- **Irreversible actions** — require a separate confirmation step. Group the recipient or object with the consequences and emphasize the full debit including fees or the net payout. Place the warning immediately before the buttons. Use `variant="solid" intent="negative"` labeled `<Verb> <Object>` for confirmation. Reversible actions need no confirmation.
- **Hidden at load** — the table is visible on load; the confirmation dialog and the empty state stay invisible until the action that opens them. `[hidden]` loses to your own `display`: add `[hidden]{display:none}` or drive visibility with your own state attribute (the DS Modal uses `data-open`), and check the loaded screen, not only the code.
- **Buttons** — use `solid` + `neutral` (black) for the main action, except for the irreversible confirmation above. Reserve brand red for an acquisition CTA (at most one per screen, never inside a modal/form/table row). Button has no `warning` intent.

## Process (in this order)

1. **Identify the user's decision.** Determine which facts or action the user needs first. Keep planning out of the UI. Choose the screen type (operational by default, settings/profile, or acquisition). Read “Assembling a page”, “Non-negotiables” and the matching profile in `conventions.md`. Apply its decision hierarchy.
2. **Pick the canvas before the sections.** The page tone and the section surface are two different tokens — a section sits on `var(--ds-surface)` over the page tone (`--ds-surface-muted` where the page reads white); settings keep `--ds-layout-gap-zone` between zones. Done when the page background and the section surface visibly differ.
3. **Read selectively.** Keep all required rules and checks. Look up the applicable template in `templates.md`, the relevant entries in `catalog-prompt.md`, and the APIs and text formats you use. Build with stable components and documented props. Never recreate a component by hand. Skip unrelated examples and full catalog dumps.
4. **Run the self-review.** Run every sweep in `CHECKLIST.md`, reconcile the visible data with the brief, then check visual hierarchy in both themes and on a narrow screen. Fix failures and recheck. Report any unverified checks or unresolved issues outside the UI.
5. **Check the output contract** (single TSX, default export `Screen`, `--ds-*` only, static prototype). Done when the file follows `example-snapshot.tsx` exactly.

## Choosing components

- Full catalog with when / not-for / pairs-with / exact props: **catalog-prompt.md**. Scenario matches `when:`; a `not-for:` veto overrides the match; `pairs-with:` names the neighbors. Only `stable` components go into output.
- Full component APIs, theming (data-theme, theme-invert), locale dictionary: **conventions.md**.
- Machine-readable manifest (status, source paths): **components.json**.
- Texts, signs and formats (copy rules for every visible string): **TEXTS.md**.
- Screen composition (order of blocks, data and density rules): **templates.md** — T1 registry, T2 summary table, form, area states.

## Output contract

A single TSX file: default export `Screen`, imports like `import { Button } from 'src/components/Button/Button';`, layout styled only through `--ds-*` tokens. Follow **example-snapshot.tsx** in this skill folder exactly — it is the required dialect.

This is a **static prototype**: no `useState`/`useReducer`/effects, no event-handler logic, no computed or conditional props in JSX — inline literal values only. "Inline literals" is about JSX values: put data and formatting in module-level `const`s (for example `const fmt = new Intl.NumberFormat('ru-RU'); const rows = [...]`) and reference those names in JSX — never call formatters or build amounts inside the JSX tree. If an interaction matters, describe it in an assumptions note, not in code.

Do not reference other screens (no navigation/transition targets) — screen-to-screen links are out of scope of this deliverable; a flow that needs another screen is an assumption to list.
