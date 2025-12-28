# Architecture

Design Lint is split between the Figma runtime (`src/code.ts`) and a React UI (`ui/*`). The runtime owns scanning and messaging; the UI renders results and accepts user commands. All behavior is driven by the current TypeScript code; the wiki mirrors that implementation.

## Components and boundaries
- **Scan engine (`src/lint/engine.ts`)**: normalizes `LintConfig`, resolves which rules are enabled/severity, resets fail-soft state, executes every rule implementation in order, and builds a `LintReport` with timestamps, totals, and findings.
- **Rule definitions vs. implementations**: declarative metadata lives in `src/lint/rules.ts` (id, level, default severity, rationale, UI metadata). Executable logic lives in `src/scan/implementations/*` and is registered in `src/scan/index.ts`. Separating the two keeps rule descriptions safe to send to the UI and lets the engine resolve config without loading rule code.
- **UI (`ui/*`)**: receives `RULES` and `RESULTS` messages, filters and groups findings, renders them, and issues `RUN_SCAN`, `HIGHLIGHT`, and `EXPORT_JSON` commands. The UI never executes lint logic and treats findings as the single source of truth.
- **Messaging**: strongly typed channels (`PluginToUi`, `UiToPlugin`) carry data. The runtime posts `RULES` on startup, `STATUS` updates during a scan, and `RESULTS` after linting or export. The UI replies with user actions only.

## Rule-level aggregation
Rules run sequentially inside `runLint`. Each rule decides how to aggregate its own evidence (for example, `component-structural-duplicate` emits one finding with `items` for all duplicates). Aggregation stays inside rule logic so semantics remain explicit and are not inferred by the UI.

## Fail-soft behavior
- Potentially unstable API calls (variable bindings, component property definitions, async main component resolution) are wrapped in helpers from `src/scan/implementations/shared.ts`. Nodes that throw are marked via `markNodeUnsafe` and reported by `broken-variable-binding`, while other rules skip them through `isNodeUnsafe`.
- `resetUnsafeNodes()` runs before every lint to avoid leaking state across scans.
- `runScan` catches all runtime errors, posts `STATUS: error`, and notifies the user. Highlighting and export also guard page loading and selection to avoid hard failures.
