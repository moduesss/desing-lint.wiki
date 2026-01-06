# Architecture

Design Lint is a Figma plugin with two runtimes:
- Plugin runtime (Figma worker): `src/code.ts`, `src/lint/*`, `src/rules/*`, `src/figma/*`
- UI (React): `ui/*`

The runtime executes scans and builds findings. The UI is a pure renderer and message sender.

## Entrypoints
- Plugin runtime: `src/code.ts`
  - Loads the UI HTML (`dist/ui.html`) and wires message handlers.
  - Starts scans via `runLint` and posts `RESULTS`, `STATUS`, `RULES`.
- UI: `ui/main.tsx` and `ui/App.tsx`
  - Renders the interface and sends `RUN_SCAN`, `HIGHLIGHT`, `EXPORT_JSON` messages.

## Source layout (runtime)
```
src/
  code.ts                // Figma plugin entrypoint
  lint/
    engine.ts            // runLint, fail-soft behavior, config resolution
    config.ts            // DEFAULT_LINT_CONFIG
    index.ts             // exports runLint + rules
  rules/
    meta.ts              // RULE_META + RuleId
    implementations/     // rule evaluators
    copy/                // rule copy for UI (en/ru)
    index.ts             // RULE_IMPLEMENTATIONS + RULE_META
  figma/
    safeAccess.ts        // safeAccess, FindingDraft, unsafe-node tracking
    variables.ts         // variable binding extraction + cache
    signature.ts         // component signature builder
    figmaUtils.ts        // helpers (page name, resolveMainComponent, etc)
    traversal/
      node-path.ts       // getNodePath
      traversal.ts
  utils/
    types.ts             // shared types (Finding, RuleMeta, messages)
```

## Source layout (UI)
```
ui/
  main.tsx               // UI entrypoint
  App.tsx                // top-level UI composition
  components/            // Header, Results, StatusBar, etc
  hooks/                 // message handling, filtering, grouping
  lib/
    i18n/                // translations.ts (UI strings)
    findings/            // grouping logic
    format/              // Slack/Jira formatting helpers
    plugin/              // message types + initial totals
    types/               // re-export of src/utils/types
    utils/               // copy to clipboard
  styles.scss
  styles/
    tokens.scss
```

## Data flow (scan -> findings -> UI)
```
UI (RUN_SCAN)
  -> src/code.ts::runScan
    -> src/lint/engine.ts::runLint
      -> RULE_IMPLEMENTATIONS[ruleId]
        -> FindingDraft[]
      -> Finding[] + LintReport
    -> postMessage RESULTS + STATUS
  -> UI renders and groups findings
```

## Rule model
- `RULE_META` in `src/rules/meta.ts` is the source of truth for rule ids, levels, default severity, and metadata. `RuleId` is a literal union of the ids in `RULE_META`.
- `RULE_IMPLEMENTATIONS` in `src/rules/index.ts` maps `RuleId` to evaluator functions from `src/rules/implementations/*`.
- Rule copy for UI lives in `src/rules/copy/en.ts` and `src/rules/copy/ru.ts`, exposed via `src/rules/copy/index.ts`.
- The UI imports `ruleCopyByLang` (see `ui/App.tsx`) and uses it to render descriptions, rationale, and message templates.

## Fail-soft behavior and Figma API safety
- Unsafe nodes are tracked in `src/figma/safeAccess.ts`:
  - `safeAccess` wraps API calls and marks nodes unsafe on failures.
  - `markNodeUnsafe` and `isNodeUnsafe` drive rule skip logic.
  - `resetUnsafeNodes` is called at the start of every scan.
- `broken-variable-binding` (in `src/rules/implementations/brokenVariableBinding.ts`) converts unsafe nodes into findings so failures are visible.
- Per-rule fail-soft: `runLint` catches evaluator exceptions and adds a synthetic `engine-rule-failure` finding (see `src/lint/engine.ts`). The scan continues with other rules.
- Dynamic-page rule: `runLint` calls `figma.loadAllPagesAsync()` on every scan (see `ensurePagesLoaded` in `src/lint/engine.ts`) before any traversal. Rule implementations must not call it.

## Quality checks (scripts)
- `scripts/check-rules.mjs` ensures `RULE_META` ids and `RULE_IMPLEMENTATIONS` keys are aligned.
- `scripts/check-rule-copy.mjs` ensures every rule has `en` and `ru` copy with all required fields.
- `scripts/sanity-engine.mjs` bundles `runLint` and runs it against a stub `figma` environment.
