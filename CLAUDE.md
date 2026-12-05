# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
pnpm install

# Development
pnpm storybook           # Start Storybook (apps/storybook), port 6006
pnpm dev:storybook       # Build packages, then watch them alongside Storybook
pnpm docs                # Docusaurus site (apps/docs)

# Build
pnpm build               # Same as build:packages (includes Storybook and docs)
pnpm build:packages      # All @nnkogift/dhis2-form-utils-* workspaces

# Testing
pnpm test                # All unit tests + Storybook browser tests
pnpm test:unit           # Unit tests only
pnpm test:watch          # Unit tests in watch mode
pnpm test:storybook      # Browser tests (first: pnpm exec playwright install chromium)
pnpm --filter ./utils/rules test                          # One package
pnpm exec vitest run utils/rules/src/evaluate.test.ts     # One file

# Linting / formatting
pnpm lint                # ESLint + Prettier check
pnpm lint:fix            # ESLint --fix + Prettier write
pnpm typecheck           # Type-check all packages
pnpm codeq               # fallow audit

# Per-package typecheck or build
pnpm --filter @nnkogift/dhis2-form-utils-hooks typecheck
pnpm --filter @nnkogift/dhis2-form-utils-hooks build

# Release
pnpm changeset           # Add a changeset for publishable changes
pnpm publint:packages    # Lint package exports
pnpm size                # gzip budgets (.size-limit.json)
```

## Architecture

Three-layer monorepo. Dependency direction is strictly downward — UI adapters → hooks → rules/metadata → external peers.

```
apps/storybook               # Storybook: component docs + browser tests (network mocked with MSW)
apps/docs                    # Docusaurus documentation site, deployed to GitHub Pages
utils/
  rules/                     # @nnkogift/dhis2-form-utils-rules
  hooks/                     # @nnkogift/dhis2-form-utils-hooks
  devtools/                  # @nnkogift/dhis2-form-utils-devtools (optional, dev-only)
packages/
  metadata/                  # @nnkogift/dhis2-form-utils-metadata
  config/                    # Private: shared tsconfig.base.json + tsup config helper
  map/                       # Private, source-only: map coordinate picker / GeoJSON editor
components/
  dhis2-ui/                  # UI adapter — @dhis2/ui
  mantine/                   # UI adapter — Mantine
  mui/                       # UI adapter — Material UI
skills/dhis2-form-utils/     # Consumer-facing skill; update it when the public API changes
```

The playground app lives in a separate repo (`nnkogift/program-rules-playground`) and consumes the published packages.

### `@nnkogift/dhis2-form-utils-rules`

Wraps `@dhis2/rule-engine` (DHIS2's official Kotlin/JS rule engine) — never reimplements rule logic. Key exports:

- `evaluateAndMap(engine, values, effectHandlers?)` — pure function; runs the engine against current form values, folds `RuleEffect[]` into a `FieldStateMap` keyed by data element or TEA uid
- `buildRuleEngineContext` / `buildRuleEngine` — event/stage evaluation via `evaluateEvent`
- `buildEnrollmentRuleEngineContext` / `buildEnrollmentRuleEngine` — tracker registration via `evaluateEnrollment`
- `filterPayload(values, fieldState)` — strips hidden fields and substitutes ASSIGN values before submission
- `FieldStateMap` / `FieldState` — the typed shape consumed by all hooks and UI components

`effectHandlers` is an extension point for apps that reuse standard action types (e.g. `DISPLAYTEXT`) for custom widget communication.

### `@nnkogift/dhis2-form-utils-metadata`

Converts DHIS2 metadata into Zod schemas:

- `buildSchema(metadata)` — program stage event forms (data elements keyed by DE uid)
- `buildTrackerSchema(metadata)` — tracker registration forms (TEA fields + `orgUnit`, `enrolledAt`, conditional `occurredAt`)

Both builders loop over a shared per-field builder, `buildFieldSchema`, driven by the field configuration: `valueType`, `compulsory`/`mandatory` (relaxed for `generated` TEAs), `allowFutureDate`, option-set codes and numeric `renderType` bounds (spinner/slider/linear scale). Form inputs are flat strings; the schema output is typed (number / boolean / string, `undefined` when empty). `toPayloadValues(values)` serializes parsed values back to the strings DHIS2 expects. The Zod schema is passed directly to `useForm` via `@hookform/resolvers/zod`.

`TrackerProgramMetadata` is the program-level metadata shape for registration (TEAs, enrollment date flags, expanded program rules).

### `@nnkogift/dhis2-form-utils-hooks`

Composes rules, metadata, and React Hook Form.

**Form hooks:**

- `useEventForm` — program stage event data entry (data elements, `evaluateEvent`)
- `useTrackerForm` — tracker registration only (TEAs + enrollment system fields, `evaluateEnrollment`)

```ts
const { form, formStore } = useEventForm({
    options: {
        programStageId,
        metadata,
        effectHandlers?,
        enrollment?,
        events?,
        supplementaryData?,
        optionGroups?,
    },
    formOptions?, // RHF options minus resolver
});

const { form, formStore } = useTrackerForm({
    options: {
        programId,
        metadata: trackerMetadata,
        effectHandlers?,
        events?,
        supplementaryData?,
        optionGroups?,
    },
    formOptions?,
});
```

Returns `{ form, formStore }`. Memoization is by reference only, so keep `metadata`, `enrollment`, `events` and `supplementaryData` stable across renders; otherwise the rule engine is rebuilt. The caller must:

1. Fetch metadata — the form hooks never fetch. Use `useEventProgramMetadataQuery(programId)` / `useTrackerMetadataQuery(programId)`, or `eventProgramConfigQuery` / `trackerConfigQuery` with `useDataQuery` and then `resolveEventProgramMetadata` / `resolveTrackerProgramMetadata`
2. Wrap children in `FormStateProvider` (it already renders RHF's `FormProvider`; don't add another)
3. Implement submit (e.g. `filterPayload` + `useDataMutation`)

**Tracker submission** (caller-owned): split flat values into `trackedEntities[].attributes` (TEA uids) and `enrollments[]` system fields (`orgUnit`, `enrolledAt`, optional `occurredAt`). Use `filterPayload(values, formStore.fieldStore.getSnapshot())` to strip rule-hidden TEAs. See `docs/use-tracker-form.md`.

**Companion hooks** (require `FormStateProvider`):

- `useFieldControl` — field components: metadata + RHF + rule state
- `useFieldState` — per-field rule state (lower-level)
- `useSectionState` — section visibility
- `useFormFeedback` — feedback / indicator widgets
- `useFormStore` — access `FormStore` from context (used by devtools)

**Rule trace (devtools):** `FormStore.subscribeTrace(listener)` emits `RuleTraceEntry` objects after each evaluation cycle when listeners are attached (no-op otherwise). Types: `RuleTraceEntry`, `buildTraceEntry`. See `docs/dev-tools.md`.

**Reactive loop:** `buildRuleEngineContext` or `buildEnrollmentRuleEngineContext` runs once per metadata; `FormStore` subscribes to
`form.subscribe` (debounced 40ms), calls `evaluateFormState` → `evaluateAndMap`, and pushes
results into `fieldStore` and `nonFieldStore`. No `useEffect` or `form.watch` in the hooks package.

See `docs/form-state-architecture.md` for store internals.

### `@nnkogift/dhis2-form-utils-devtools`

Optional developer-facing package for debugging program rules. Not for production form bundles.

- `RuleDevtoolsScope` — shared trace subscription for multiple devtools panels; wrap form + panels (`./scope` subpath preferred)
- `RulesPanel` — single panel with **Rules** (catalog of all program rules from metadata — name, actions, condition, scope-aware selected/firing/idle/out-of-scope state), **Trace** (reverse-chronological rule evaluation log), and **Graph** (`@xyflow/react` dependency graph built from observed firings) tabs; Graph tab/modal are lazy-loaded inside the panel
- `./effect-styles` — badge/feedback helpers without pulling the Graph stack
- Optional `metadata` prop (`RuleDevtoolsMetadata`) for human-readable rule, field, section, and stage labels
- Requires `FormStateProvider` in the tree; attaches to `FormStore` via `RuleDevtoolsScope` + `subscribeTrace`
- Import styles: `@nnkogift/dhis2-form-utils-devtools/style.css` (includes Tailwind utilities and bundled `@xyflow/react` graph styles)

See `docs/dev-tools.md` for architecture.

### UI adapter packages (`dhis2-ui`, `mantine`, `mui`)

Each exports `D2Field` (dispatcher calling `useFieldControl`), `FormSection`, and `FormFeedback`.
Widgets receive `WidgetProps = { control: FieldControlReturn }` and use `resolveFieldValidation`.
Plug-and-play `EventForm` / `TrackerForm` components are planned but not yet exported.

## Key constraints

- `@dhis2/app-runtime` and `@dhis2/rule-engine` are **peer dependencies** — never bundled, always provided by the host application. All API calls go through `useDataQuery` / `useDataMutation` from `@dhis2/app-runtime`.
- All hooks require a `@dhis2/app-runtime` `Provider` in the component tree.
- TypeScript strict mode is on across all packages. Types are derived from Zod schemas via `z.infer<>`. No `any`.
- Internal packages reference each other with `"workspace:*"`.
- Each publishable package builds with `tsup` to `dist/` as both ESM and CJS with declarations. `packages/map` is the exception: it's a source-only (JIT) internal package with no build step — `dhis2-ui`/`mantine`/`mui`/etc. compile its `.ts` source directly as part of their own `tsup` bundle via `package.json` `exports` pointing straight at `src/`. Other packages resolve the built ones through their `dist/` exports, so run `pnpm build:packages` before tests or type checks on a fresh clone.
- Unit tests are co-located with source. `evaluateAndMap` in the rules package is a pure function and can be tested with fixture rule sets — no DOM or network needed.
- CI uses Node 24. On Node 26, two `utils/devtools` test files fail to load (`localStorage` is undefined); run `NODE_OPTIONS=--no-experimental-webstorage pnpm test:unit`.
- CI pipeline (`.github/workflows/ci.yml`): `build` runs first and uploads `dist/` artifacts; `lint`, `type-check`, `unit-test`, and `storybook-test` all depend on `build` and run in parallel, downloading those artifacts. `package-check` (publint + size-limit) and `fallow-badge` also depend on `build`. A non-blocking `fallow` dead-code check (`continue-on-error`) runs after `lint`. There is no e2e job.
- Release channels: `alpha` → `beta` → `main`. New work is implemented on `alpha` (cut branches from it and target PRs at it, not at the default `main`); `beta` takes only fixes and minor changes after alpha testing; `main` is for stable releases. Merge `beta`/`main` fixes back into `alpha`.
- The publishable packages share one fixed version via Changesets. The Release workflow currently runs only on `alpha`. See `docs/releasing.md`.
- A Claude Code hook (`.claude/hooks/fallow-gate.sh`) runs `fallow audit` before `git commit` / `git push` and blocks on a `fail` verdict.
- Branch naming: `feature/`, `fix/`, `chore/`, `refactor/`. Commits: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
