# Scan Pipeline

Scanning is initiated from the UI and executed inside the Figma runtime (`src/code.ts`). The pipeline below reflects the current TypeScript implementation.

## Startup
- `figma.showUI` loads the React UI.
- The runtime immediately posts `RULES` with `RULE_DEFINITIONS` so the UI can render metadata before any scan.
- The UI attaches a message handler to receive `STATUS`, `RESULTS`, `RULES`, and `APPEND_LOG` events and keeps local copies of rules and totals.

## Running a scan
1. User clicks "Run Scan" → UI sends `{ type: 'RUN_SCAN' }` to the plugin.
2. Runtime `runScan` posts `STATUS: scanning`, logs the start, and calls `lintDocument()`.
3. `lintDocument` loads all pages via `loadAllPagesAsync` when available, then calls `runLint(figma.root, currentConfig)`.
4. `runLint`:
   - normalizes config against `DEFAULT_LINT_CONFIG` and calls `resetUnsafeNodes()`;
   - iterates `RULE_DEFINITIONS` in order, skipping rules disabled by level overrides or with severity `off`;
   - executes the matching evaluator from `RULE_IMPLEMENTATIONS`;
   - converts each `FindingDraft` into a `Finding` with resolved severity/level, assigns an id, and accumulates totals;
   - returns a `LintReport` with `startedAt`, `finishedAt`, `totals`, and `findings`.
5. Runtime caches `lastReport`, posts `RESULTS` with `{ report, rules: RULE_DEFINITIONS }`, then posts `STATUS: completed`.
6. Any thrown error is caught; the runtime logs it, notifies the user, and posts `STATUS: error` (no `RESULTS` in that case).

## LintReport lifecycle
- `startedAt` is captured before the first rule runs; `finishedAt` is captured after the last rule completes.
- Totals are derived from resolved severities in the report, not from UI filters.
- The latest successful report is kept in memory (`lastReport`) for highlighting and export.

## Events sent to the UI
- `RULES`: once at startup.
- `STATUS`: `scanning` at start, `completed` after success (including export), `error` on failure.
- `RESULTS`: emitted after a successful scan or export; always includes the full `LintReport` and `RULE_DEFINITIONS`.

## Export flow
- UI sends `{ type: 'EXPORT_JSON' }`.
- Runtime reuses `lastReport` or runs `lintDocument()` if none exists.
- The payload `{ report, rules }` is stringified for logging; the user is notified in Figma.
- After export, the runtime reposts `RESULTS` and `STATUS: completed` so the UI stays in sync. JSON is not written to disk; it appears in the UI log.
