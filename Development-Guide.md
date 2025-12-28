# Development Guide

This guide reflects the current architecture: the runtime (`src/code.ts` and `src/lint/*`) owns scanning, while the React UI renders whatever the runtime emits. The source of truth is the TypeScript code.

## Adding a rule
1. **Create a definition** in `src/lint/rules.ts` with a stable `id`, `level` (`structural` | `stylistic` | `ds`), `defaultSeverity` (`error` | `warn` | `info` | `off`), `title`, `description`, `rationale`, `whenTriggered`, optional `notes`, and `metadata` (`category`, `priority`, `labels`). Metadata powers UI grouping/quick filters; choose a `category` that matches existing filters (`duplicate`, `mixed`, `instance`, `other`).
2. **Implement the evaluator** in `src/scan/implementations/<name>.ts` using `RuleEvaluator`. Return `FindingDraft[]` (everything except `id`, `ruleId`, `level`, `severity` is filled). Use helpers from `shared.ts` such as `getPageName`, `getComponentKey`, `resolveMainComponent`, `isNodeUnsafe`, and `markNodeUnsafe` to keep behavior consistent and fail-soft.
3. **Register the implementation** in `src/scan/index.ts` by mapping the rule id to the evaluator in `RULE_IMPLEMENTATIONS`. If the rule is not registered, `runLint` will skip it even if the definition exists.
4. **(Optional) UI strings**: add user-facing titles/messages to `ui/lib/i18n/translations.ts` for better display. Without this, the UI falls back to metadata in the definition.

## Implementation patterns
- Use `FindingDraft` so the engine can inject `ruleId`, `level`, and resolved `severity`. Do not set these manually.
- Include `nodeId` whenever highlighting is meaningful. For aggregated relationships, prefer one finding with an `items` array of related nodes (see `component-structural-duplicate`).
- Always consult `isNodeUnsafe` before deep inspection. If an API call throws, catch it and call `markNodeUnsafe` so `broken-variable-binding` can surface it and other rules avoid cascading failures.
- Prefer helpers that encapsulate async Figma APIs (`resolveMainComponent`, variable access helpers) rather than direct property access; they already handle optional async methods.
- Use `component` when the finding should be grouped under a logical component/semantic id. Use `path` from `getNodePath` for human-readable context.

## Async and Figma API constraints
- `runScan` loads all pages via `loadAllPagesAsync` when available, but rule implementations should still be defensive against missing nodes/components.
- Many Figma APIs are async or can throw (variables, component properties). Avoid unbounded parallel calls; iterate deterministically as `broken-variable-binding` does.
- `resolveMainComponent` supports both async and sync APIs; prefer it over `instance.mainComponent`.

## Common mistakes to avoid
- Forgetting to register a new rule in `RULE_IMPLEMENTATIONS` or to supply metadata in `RULE_DEFINITIONS`.
- Ignoring lint levels and severities: the engine decides enablement based on `level` and config; do not hardcode severity inside a rule.
- Assuming one finding per node. Use `items` when a single issue spans multiple nodes; totals count findings, not items.
- Coupling to names for duplicate detection. Current duplicate logic is structural or configuration-driven; avoid name-based heuristics.
- Running rule logic on nodes marked unsafe, which can rethrow the same API errors and hide the root cause reported by `broken-variable-binding`.
