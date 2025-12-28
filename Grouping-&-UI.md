# Grouping & UI Rendering

Grouping is UI-only. The runtime ships a `LintReport`; the UI filters, sorts, and groups findings without changing their content or aggregation.

## Processing order
- Receive `RULES` (startup) and `RESULTS` (after scans/exports).
- Apply UI filters: severity toggles (`error`/`warn`/`info`) and category toggles (duplicate/mixed/instance via rule metadata).
- Sort filtered findings by rule priority (from metadata) while keeping original order stable within the same priority.
- Group via `groupByPageAndComponent`.
- Render page tabs → component cards → findings (including `items` where present).

## Grouping logic (`groupByPageAndComponent`)
- **Page key**: `finding.page` trimmed; fallback `"Без страницы"`. Pages are sorted alphabetically.
- **Component key**: `finding.component` if present; otherwise the last segment of `path`; fallback `"Без компонента"`. Components are sorted alphabetically within a page.
- **Findings order**: preserved from the filtered+sorted list passed into grouping.
- **Shape**:
```ts
type ComponentGroup = { name: string; findings: Finding[] };
type PageGroup = { page: string; components: ComponentGroup[] };
```

## Rendering behavior
- Page tabs show the number of filtered findings in that page; only the active page is expanded.
- Component cards display counts and per-severity chips based on their own findings.
- Findings render the message, hints (rule title + severity label), path badge if present, and severity badge. `nodeId` shows a "Show" button. `items` render as nested badges with highlight buttons for each related node.
- Placeholders ensure findings without page/component/path still appear under fallback buckets.

## Counters and totals
- The status bar totals come from the `LintReport.totals` provided by the runtime (or recomputed from the full results if a report lacks totals). Filters do not change these numbers.
- Grouped counts (page/component badges) reflect the currently filtered findings only.

## Decoupling from rule aggregation
- Rule implementations decide when multiple nodes belong to one finding (`items`). The UI never merges or splits findings; grouping is purely organizational (page → component → finding).
