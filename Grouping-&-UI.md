# Grouping & UI Rendering

The UI receives a `LintReport` and renders findings. It never re-runs rules or mutates findings.

## UI structure
- Entry: `ui/main.tsx` -> `ui/App.tsx`.
- Components: `ui/components/*` (Header, Results, StatusBar, QuickFilters).
- Hooks: `ui/hooks/*` (message handling, filtering, grouping).
- Lib:
  - `ui/lib/i18n/translations.ts` (UI text labels).
  - `ui/lib/findings/grouping.ts` (page/component grouping).
  - `ui/lib/format/finding.ts` and `ui/lib/format/report.ts` (Slack/Jira formatting helpers).
  - `ui/lib/plugin/messages.ts` (message types + totals defaults).
  - `ui/lib/types/lint.ts` (shared types from `src/utils/types.ts`).

## Message contract (UI <-> plugin)
- Types live in `src/utils/types.ts` and are re-exported in `ui/lib/types/lint.ts`.
- `ui/hooks/usePluginMessages.ts` handles `PluginToUi` messages (`STATUS`, `RESULTS`, `RULES`, `APPEND_LOG`).
- UI sends `UiToPlugin` messages via `parent.postMessage` (`RUN_SCAN`, `HIGHLIGHT`, `EXPORT_JSON`).

## i18n and rule copy
- UI strings are stored in `ui/lib/i18n/translations.ts`.
- Rule copy lives in `src/rules/copy/en.ts` and `src/rules/copy/ru.ts` and is imported in `ui/App.tsx` via `ruleCopyByLang`.
- Rule copy is used to render titles, descriptions, rationale, and templated messages (see `ui/components/Results/utils.ts`).

## Filtering and ordering
- Severity filters: `ui/hooks/useSeverityFilters.ts`.
- Rule-category filters: `ui/hooks/useRuleFilters.ts` and `ui/hooks/useFilteredFindings.ts`.
  - Filtering uses `RuleMeta.metadata.category` from `RULE_META`.
- Ordering: `ui/hooks/useGroupedFindings.ts` sorts by `RuleMeta.metadata.priority` while preserving original scan order for ties.

## Grouping logic
`ui/lib/findings/grouping.ts` groups findings by page and component:
- Page key: `finding.page` (trimmed) or `"Без страницы"`.
- Component key: `finding.component`, else the last segment of `finding.path`, else `"Без компонента"`.
- Sorting: pages and components are alphabetical; finding order is preserved.

## Results rendering
- `ui/components/Results/Results.tsx` renders page tabs and component sections.
- `ComponentSection` renders per-component counts and severity chips.
- `FindingItem` renders a finding with explanation toggles, copy actions, and highlight buttons.
  - Highlight uses `nodeId` (or `items` for aggregated findings).
  - Copy actions use `ui/lib/format/finding.ts` and `ui/lib/utils/copy.ts`.

## Export and copy
- Export button triggers `EXPORT_JSON` (handled in `src/code.ts`).
- Copy-to-Slack/Jira per-finding uses `formatSlackFinding` / `formatJiraFinding`.
- Report-level formatting helpers live in `ui/lib/format/report.ts`.
