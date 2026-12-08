# AGENTS.md — @pixel-io/components

Published Lit web-component package. Read the root `/AGENTS.md` first; this file only covers package-specific details.

## Layout

- `src/atoms/<name>/` — atomic components (button, tooltip, navigation, animation).
- `src/molecules/<name>/` — composed components (model).
- `src/index.ts` — public entry; export every component here.
- Each component ships as `<name>.ts`, `<name>.stories.ts`, and `<name>.mdx`.
- Generated output: `dist/` (Vite bundles + `custom-elements.json`) and `types/` (declarations).

## Adding a component

1. Create `src/{atoms,molecules}/<name>/<name>.ts`.
2. Register with `@customElement('pixel-<name>')` (kebab-case, `pixel-` prefix).
3. Add the tag to `declare global { interface HTMLElementTagNameMap { ... } }`.
4. Export the class from `src/index.ts`.
5. Add `<name>.stories.ts` and `<name>.mdx` beside it.

Follow the existing component patterns:

- Extend `LitElement`, use `@property`/`@customElement` decorators from `lit/decorators.js`.
- Type variants with local unions (e.g. `type PositionTypes = 'top' | 'bottom'`).
- Dispatch interactions as `CustomEvent` with `bubbles: true` and `composed: true` (e.g. `onClick`, `onClose`).
- Document slots/events with JSDoc so the custom-elements manifest stays useful.

## Styling

- Component styles live in `@pixel-io/styles`, not here.
- Import a partial with `?inline`, wrap with `unsafeCSS`, and add it to `static styles`:

  ```ts
  import buttonStyle from '@pixel-io/styles/src/atoms/_button.scss?inline';
  import reset from '@pixel-io/styles/src/base/_reset.scss?inline';
  ```

- Always include `base/_reset.scss` first in `static styles`.
- Only host/layout CSS specific to the element belongs inline via Lit's `css` tag.
- A new style partial must be added and registered in `@pixel-io/styles` first.

## Commands

Run from the repo root:

- `pnpm -F @pixel-io/components dev` — Vite watch build.
- `pnpm -F @pixel-io/components build` — `clean` → `tsc -b tsconfig.build.json` → `vite build`.
- `pnpm -F @pixel-io/components check` — ESLint + Prettier.
- `pnpm -F @pixel-io/components clean` — remove `dist/` and `types/`.

`tsconfig.build.json` excludes stories, tests, and `vitest-setup.ts`; declarations only come from `tsc -b`.

## Guardrails

- Never hand-edit `dist/`, `types/`, or `dist/custom-elements.json`; regenerate with the build.
- Do not put component styles in `.ts`; add them to `@pixel-io/styles`.
- Every component must be exported from `src/index.ts`.
