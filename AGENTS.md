# AGENTS.md

`pixel-io` is a pnpm monorepo for a pixel-art styled web component library built on [Lit](https://lit.dev), plus a shared SCSS design system and a Storybook docs site.

## Layout

- `packages/components` — `@pixel-io/components`, the published Lit web components (`atoms/*`, `molecules/*`).
- `packages/styles` — `@pixel-io/styles`, the published SCSS design system (colors, themes, per-component partials).
- `packages/eslint-config` / `packages/prettier-config` — shared internal config packages.
- `libraries/storybook` — private Storybook workspace that composes stories from the packages into the published docs site.

## Commands

Run from the repo root:

- `pnpm i` — install all workspace deps (use `pnpm i -F <pkg>` to scope).
- `pnpm dev` — run `dev` in every workspace in parallel (Vite watch builds + Storybook on :6006).
- `pnpm build` — build every workspace.
- `pnpm check` — lint + format across workspaces (ESLint, Stylelint, Prettier).
- `pnpm test` — build, then run tests. Storybook tests use `@storybook/test-runner` + Playwright against a built Storybook.
- `pnpm build:docs` — build packages then `storybook build` into `libraries/storybook/storybook-static`.

Single package: `pnpm -F @pixel-io/components <script>` (e.g. `pnpm -F @pixel-io/components dev`).

## Development notes

- Components are Lit custom elements registered with `@customElement('pixel-*')` (kebab-case, `pixel-` prefix). Export every component from `packages/components/src/index.ts`.
- Component styles live in `@pixel-io/styles`, not in the component `.ts`. Import a partial with `?inline`, then wrap with Lit's `unsafeCSS` and add it to `static styles` (see `packages/components/src/atoms/button/button.ts`). Always include `base/_reset.scss`.
- Add a new style partial under `packages/styles/src/{atoms,molecules}/_<name>.scss` and `@use` it from `packages/styles/src/main.scss` and `global.scss`.
- Each component/style has a matching `*.stories.ts` and `*.mdx`. In dev, packages must build before Storybook can pick up story artifacts.
- Components build with Vite (`vite.config.ts` collects `atoms`/`molecules` entries and generates a custom-elements manifest via `vite-plugin-cem`); TS emits declarations only with `tsc -b tsconfig.build.json`, excluding stories/tests.
- Prettier: single quotes, 120 print width, 2 spaces; SCSS/CSS use double quotes.
- TypeScript is strict with `noUnusedLocals`/`noUnusedParameters`/`noImplicitReturns`.

## Guardrails

- NEVER push code (`git push`, force-push, tags, or PR branches) without explicitly asking for and receiving the user's permission first.
- NEVER read or expand environment variables (e.g. no `printenv`, `env`, `echo $VAR`, or expanding `$VAR` in commands).
- NEVER commit secrets, keys, tokens, or credentials. Never hardcode or log them in source, tests, or stories.
- NEVER run destructive or irreversible commands (`rm -rf`, `git reset --hard`, `git clean -fd`, history rewrites) without explicit confirmation.
- NEVER skip hooks (`--no-verify`, `--no-gpg-sign`) or bypass CI checks.
- NEVER hand-edit generated artifacts (`dist/`, `storybook-static/`, custom-elements manifests, lockfiles); regenerate them instead.
- NEVER downgrade, hand-edit, or delete `pnpm-lock.yaml`; commit lockfile changes only alongside the dependency change that caused them.
- NEVER commit directly to `main`; work on a branch and open a PR only when asked.
- Ask before adding or removing dependencies, changing toolchain/versions, or running workspace-wide installs/builds that mutate the repo.

## Conventions

- Commits follow Conventional Commits (enforced by commitlint + husky). Use `pnpm commit` (commitizen) for the guided flow.
- `pre-commit` runs per-workspace `lint-staged`; `pre-push` runs `pnpm check && pnpm test`.
- Releases are automated with release-please; `components` and `styles` are a linked-versions group with a shared version (currently `0.4.5`). Don't hand-edit versions or changelogs.
- Toolchain: Node 24 (CI & devcontainer), pnpm 12. Respect `pnpm-lock.yaml` (`--frozen-lockfile` in CI).
