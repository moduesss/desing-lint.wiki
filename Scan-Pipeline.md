# Scan Pipeline

Scanning is initiated from the UI and executed inside the Figma runtime (`src/code.ts`). This page mirrors the current TypeScript flow.

## Startup
- `figma.showUI` loads `dist/ui.html`.
- The runtime immediately posts `RULES` with `RULE_META` so the UI can render metadata before scanning.
- The UI listens to `PluginToUi` events via `window.onmessage` (see `ui/hooks/usePluginMessages.ts`).

## Message contract
The message types live in `src/utils/types.ts` and are re-exported to the UI via `ui/lib/types/lint.ts` and `ui/lib/plugin/messages.ts`.

## Running a scan
1. UI sends `{ type: 'RUN_SCAN' }` via `parent.postMessage` (see `ui/App.tsx`).
2. Runtime `runScan` posts `STATUS: scanning`, logs the start, and calls `lintDocument()` (`src/code.ts`).
3. `lintDocument()` calls `runLint(figma.root, currentConfig)` (`src/lint/engine.ts`).
4. `runLint` performs:
   - `resetUnsafeNodes()` to clear previous scan state.
   - `ensurePagesLoaded()` which calls `figma.loadAllPagesAsync()` before any traversal.
   - config normalization against `DEFAULT_LINT_CONFIG` (`src/lint/config.ts`).
   - iteration over `RULE_META` in order, resolving enablement and severity per rule.
   - execution of the matching evaluator from `RULE_IMPLEMENTATIONS`.
   - conversion of each `FindingDraft` to a `Finding` with resolved severity, id, and rule metadata.
   - fail-soft handling: if an evaluator throws, a `engine-rule-failure` finding is added and the scan continues.
5. `runScan` caches the report in `lastReport`, posts `RESULTS`, then `STATUS: completed`.
6. Errors at the scan level are caught; the runtime logs, notifies the user, and posts `STATUS: error`.

## Dynamic-page invariant
`manifest.json` sets `documentAccess: "dynamic-page"`. The engine must call `figma.loadAllPagesAsync()` on every scan before any traversal. Rule implementations must not call it or cache page state.

## Export flow
1. UI sends `{ type: 'EXPORT_JSON' }`.
2. Runtime uses `lastReport` or runs a fresh lint if missing.
3. Payload `{ report, rules }` is stringified and logged via `APPEND_LOG`.
4. `figma.createNodeFromSvg('<svg/>')` is called before logging (see `src/code.ts`).
5. Runtime posts `RESULTS` and `STATUS: completed` to keep UI state in sync.

## Highlight flow
UI sends `{ type: 'HIGHLIGHT', nodeId }`. The runtime loads pages if needed, resolves the node, switches pages, and selects it (see `src/code.ts`).
