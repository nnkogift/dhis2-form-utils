# AGENTS.md

This is a pnpm-workspace monorepo for `dhis2-form-utils` — a composable, design-system-agnostic
React form library for DHIS2 data entry. See `README.md` for the product overview and
`CLAUDE.md` for architecture and the full list of build/test/lint/dev commands (do not duplicate
those here).

Publishable packages live under `@nnkogift/dhis2-form-utils-*`. Release channels, Changesets, and
npm secrets are documented in `docs/releasing.md`.

## Branches and release channels

Code moves in one direction: `alpha` → `beta` → `main`.

- `alpha`: all new work is implemented here first. Cut feature branches from `alpha` and open PRs
  against it. GitHub's default branch is `main`, so set the PR base explicitly.
- `beta`: tested work promoted from `alpha`. Only fixes and minor changes happen here.
- `main`: actual (stable) releases, promoted from `beta`. Do not develop on it.

Merge fixes made on `beta` or `main` back into `alpha`. The promotion steps are in
`docs/releasing.md`.

## Cursor Cloud specific instructions

### Services

- **Storybook** (`apps/storybook`, port `6006`): component docs + the primary integration/interaction
  test surface. Run with `pnpm storybook`; run its browser tests with `pnpm test:storybook`. Network
  is mocked with MSW (`apps/storybook/.storybook/msw-handlers.ts` + `fixtures/*.json`) — no live DHIS2
  server is needed for stories or tests.

The playground app lives in a separate repo
(<https://github.com/nnkogift/program-rules-playground>) and consumes the published packages.

### Node / package manager

- The cloud VM injects `/exec-daemon/node` (currently Node 22.x) early in `PATH`, so it wins over
  `nvm`. CI uses Node 24; Node 24 is installed via nvm but is not the effective default. The repo
  pins no Node version (no `engines`/`.nvmrc`), and everything (install, build, lint, typecheck,
  unit + Storybook tests) works on the injected Node 22.x. Don't fight the PATH unless you hit a
  version-specific failure.
- Use `pnpm` (version from the root `packageManager` field).

### Non-obvious gotchas

- **Storybook first-load reload**: on the very first load of the Storybook dev server, Vite runs a
  one-time dependency optimization that forces a mid-load page reload. During that window the story
  canvas may show a spinner, `ERR_INSUFFICIENT_RESOURCES`, or MSW `Failed to fetch` errors. Wait for
  the "Storybook ready" banner and for the optimizer to finish, then refresh once. Loading a story
  directly via the iframe URL
  (`http://localhost:6006/iframe.html?id=<story-id>&viewMode=story`) is lighter than the full
  manager UI and avoids most of this.
- **Storybook browser tests need Playwright chromium** (`vitest` browser mode via
  `@vitest/browser-playwright`, `browser: 'chromium'`). The update script installs it
  (`pnpm exec playwright install chromium`); the headless-shell build runs without extra system deps.
- **Expected test-console noise**: Storybook/unit runs print rule-engine messages such as
  `Unknown variable: 'apgarscore'` and MUI "out-of-range value" / uncontrolled-to-controlled
  warnings. These come from the fixtures and are expected — the suites still pass
  (unit + Storybook).

---

<!-- fallow:setup-hooks:start -->

## Fallow local gate

Before any `git commit` or `git push`, run `fallow audit --format json --quiet --explain`. If the verdict is `fail`, fix the reported findings before retrying. Treat JSON runtime errors like `{ "error": true, ... }` as non-blocking.

Audit defaults to `gate=new-only`: only findings introduced by the current changeset affect the verdict. Inherited findings on touched files are reported under `attribution` and annotated with `introduced: false`, but do not block the commit. Set `[audit] gate = "all"` in `fallow.toml` to gate every finding in changed files.

<!-- fallow:setup-hooks:end -->
