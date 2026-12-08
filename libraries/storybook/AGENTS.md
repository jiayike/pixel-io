# AGENTS.md — storybook

Private Storybook workspace that composes the published packages into the docs site. Not published. Read the root `/AGENTS.md` first; this file only covers workspace-specific details.

## How stories are loaded

`.storybook/main.ts` globs stories directly from the packages — do not add stories here:

- `packages/styles/src` → titled under `HTML|CSS`
- `packages/components/src` → titled under `Components`

It picks up `**/*.mdx` and `**/*.stories.@(js|jsx|ts|tsx)`. The root `stories/` folder is leftover Storybook template and is **not loaded**; author stories in the packages instead.

`.storybook/preview.ts` imports `@pixel-io/components/customElements` and `@pixel-io/styles`, so the packages must be built (or running in watch mode) before Storybook can pick up changes.

## Commands

Run from the repo root:

- `pnpm -F storybook dev` — Storybook on port 6006.
- `pnpm -F storybook build-storybook` — static build into `storybook-static/`.
- `pnpm -F storybook test` — build Storybook, serve it, and run the test runner.
- `pnpm -F storybook test:watch` — watch mode test runner.
- `pnpm build:docs` — build all packages, then the static docs site.
- `pnpm test` — build everything, then run Storybook tests.

## Tests and snapshots

- Driven by `@storybook/test-runner` + Playwright (Chromium) via `.storybook/test-runner.ts`.
- Takes a screenshot per story and compares against `__snapshots__/*.png`.
- Comparison uses `jest-image-snapshot` with a 3% `failureThreshold` (`percent`), animations disabled.

When a visual change is intentional, review and regenerate the affected snapshots rather than leaving stale images. Component/style API changes may require snapshot updates.

## Guardrails

- Never hand-edit `storybook-static/` or `__snapshots__/`; regenerate them.
- Do not commit template/demo stories under `stories/` as real docs; add stories next to their package source.
- Ensure `@pixel-io/components` and `@pixel-io/styles` are built before running Storybook or its tests.
