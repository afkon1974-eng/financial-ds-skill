---
name: financial-ds
description: FinancialDS design system - build or mock web UI screens with its React components (Button, Input, Tag, DataItem, Table, ...). Use when a task asks to build a screen, page or prototype with FinancialDS components, or when screen code must follow the FinancialDS --ds-* token system.
---

# FinancialDS — build screens with these components

B2B financial design system, desktop-first, APCA contrast. Components are plain React with props; all colors, spacing and typography are `--ds-*` tokens. Catalog: 76 components (60 stable, 14 in-progress, 2 planned; {'manifest': 'component-manifest.json', 'manifest_updated_at': '2026-12-11'}).

## Setup — how the components arrive (registry channel)

Components and tokens are distributed as a **shadcn registry** of plain ES modules; the host of the registry gives you its base URL.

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
3. At the app entry import the two layers in this order (both arrive with the tokens item):
   ```ts
   import '../site/tokens.css';
   import '../site/base.css';
   ```
   Tokens give the `--ds-*` values; the base layer sets the page font, background and text colour and declares the Inter faces (public skill mirror; offline the browser falls back to the system stack).
4. Import components by path — a component imports its own CSS, do not restate it:
   ```ts
   import { Button } from 'src/components/Button/Button';
   ```

## Hard rules (always, in any screen)

- **Colors** — never hardcode hex/rgb; every color is `var(--ds-*)`.
- **Spacing** — only `--ds-space-*` steps (1=4px, 2=8, 3=12, 4=16, 5=20, 6=24, 8=32, 10=40, 12=48, 16=64, 24=96). A step not on the scale silently renders 0.
- **Text** — font-size and line-height come as a pair from `--ds-type-*` (`--ds-type-h3-size` + `--ds-type-h3-lh`); never pair a bare `--ds-text-*` size with a hand-written px line-height.
- **Headings** — semantic elements `<h1>`–`<h6>` styled with `--ds-type-hN-*` tokens, never bare spans for heading levels (landmarks matter for accessibility).
- **Surfaces** — states a pointer acts on use `--ds-pos-*` / fills; static indicators (status tile, legend swatch, dot, progress fill) use `--ds-surface-pos-accent` / `--ds-surface-neg-accent` / `--ds-surface-warn-accent` / `--ds-surface-neutral-*`.
- **Amounts** — exact decimals with separators, never abbreviated (`1.2k` is a violation), never silently rounded; format through `Intl.NumberFormat` from raw numbers, not string literals.
- **Statuses** — a text status is a **Tag**, never a Badge (Badge carries a number or a dot only). Status words verbatim from the dictionary — conventions.md, section "Status".
- **Errors** — always three parts: cause · next action · error code; the code must be real (from the service contract), never invented.
- **Copy and formats** — follow **TEXTS.md**: quotes/ёлочки, non-breaking spaces, dashes vs minus, dates `ДД.ММ.ГГГГ ЧЧ:ММ`, masks, no «Что-то пошло не так».
- **Irreversible actions** — require a confirmation step; the confirm button is `variant="solid" intent="negative"` labeled `<Verb> <Object>`.
- **Buttons** — main action of a screen/dialog is `solid` + `neutral` (black); brand red is the CTA only (at most one per screen, never inside a modal/form/table row); there is **no `warning` intent** on Button.

## Choosing components

- Full catalog with when / not-for / pairs-with / exact props: **catalog-prompt.md**. Scenario matches `when:`; a `not-for:` veto overrides the match; `pairs-with:` names the neighbors. Only `stable` components go into output.
- Full component APIs, theming (data-theme, theme-invert), locale dictionary: **conventions.md**.
- Machine-readable manifest (status, source paths): **components.json**.
- Texts, signs and formats (copy rules for every visible string): **TEXTS.md**.

## Output contract

A single TSX file: default export `Screen`, imports like `import { Button } from 'src/components/Button/Button';`, layout styled only through `--ds-*` tokens. Follow **example-snapshot.tsx** in this skill folder exactly — it is the required dialect.

This is a **static prototype**: no `useState`/`useReducer`/effects, no event-handler logic, no computed or conditional props — inline literal values only. If an interaction matters, describe it in an assumptions note, not in code.

Do not reference other screens (no navigation/transition targets) — screen-to-screen links are out of scope of this deliverable; a flow that needs another screen is an assumption to list.
