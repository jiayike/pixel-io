# AGENTS.md — @pixel-io/styles

Published SCSS design system. Read the root `/AGENTS.md` first; this file only covers package-specific details.

## Layout

Follows a 7-1-style structure under `src/`:

- `abstracts/` — colors, variables, mixins, z-index.
- `base/` — reset and typography.
- `themes/` — theme definitions.
- `atoms/` — atomic partials (animations, button, tooltip, navigation).
- `molecules/` — composed partials (model).
- `main.scss` — entry used by the Vite library build; pulls in reset, global, and component partials.
- `global.scss` — colors, themes, and base typography.

Every partial has a matching `<name>.stories.ts` and `<name>.mdx` used by Storybook.

## Adding or changing a style

1. Create `src/{atoms,molecules}/_<name>.scss`.
2. Register it:
   - component styles → `@use "./{atoms,molecules}/<name>";` in `src/main.scss`
   - colors/theme/base styles → `@use ...` in `src/global.scss`
3. Add `<name>.stories.ts` and `<name>.mdx` beside the partial.
4. Build so `dist/` and the Storybook artifacts update.

Conventions:

- Reuse variables/mixins/theme tokens instead of hardcoding values.
- Use `pixel-*` component class names with BEM-style `__element` / `--modifier` suffixes.
- SCSS/CSS use double quotes; Prettier overrides single quotes for `*.scss`/`*.css`.
- Stylelint enforces property ordering and alphabetical properties (`stylelint-order`).

## Commands

Run from the repo root:

- `pnpm -F @pixel-io/styles dev` — Vite watch build.
- `pnpm -F @pixel-io/styles build` — `tsc` + `vite build` to `dist/style.css`.
- `pnpm -F @pixel-io/styles check` — ESLint + Stylelint + Prettier.
- `pnpm -F @pixel-io/styles check:stylelint` — Stylelint only.
- `pnpm -F @pixel-io/styles preview` — preview the built output.

The Vite config runs `vite-plugin-stylelint` with `fix: true`, so stylelint issues may be auto-fixed during build.

## Guardrails

- Never hand-edit `dist/`; regenerate with the build.
- New partials must be `@use`d from `main.scss` or `global.scss` or they will not ship.
- Keep component styles here, not in `@pixel-io/components`.
