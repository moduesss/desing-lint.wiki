# Data Model - Finding

Findings and lint reports are the single source of truth for everything rendered in the UI. The shapes below come directly from `src/utils/types.ts`.

## Type definitions
```ts
export type LintLevel = 'structural' | 'stylistic' | 'ds';

export type Finding = {
  id: string;
  ruleId: string;
  level: LintLevel;
  severity: 'error' | 'warn' | 'info';
  message: string;
  page?: string;
  path?: string;
  component?: string;
  nodeId?: string;
  items?: Array<{
    label: string;
    nodeId: string;
    path?: string;
    page?: string;
  }>;
};

export type Totals = {
  total: number;
  errors: number;
  warns: number;
  infos: number;
};

export type LintReport = {
  startedAt: number;
  finishedAt: number;
  totals: Totals;
  findings: Finding[];
};
```

## Field meaning
- `id`: unique within a scan, generated as `<ruleId>:<running index>` in scan order. Used for React keys and stable ordering.
- `ruleId`: stable rule identifier matching `RuleDefinition.id` and the implementation in `RULE_IMPLEMENTATIONS`.
- `level`: lint level from the rule definition (`structural`, `stylistic`, `ds`); unaffected by severity overrides.
- `severity`: resolved per rule after config overrides. Totals are derived from this value.
- `message`: rule-generated text shown in the UI.
- `page`: page name detected by helpers; if absent, the UI falls back to a placeholder ("Без страницы").
- `path`: full hierarchy string (`Page / Frame / Node`). Used for grouping fallback and display.
- `component`: logical grouping label. For example, a semantic component id (`component-true-duplicate`) or a component name used as the anchor for structural duplicates.
- `nodeId`: primary node to highlight for this finding. Some aggregated findings omit it and expose highlightable `items` instead.
- `items`: optional list of related nodes when one finding represents multiple nodes (e.g., structural duplicates). Each item carries its own `nodeId`, optional `path` and `page`, and a display `label`.

## Aggregation semantics
- Totals count findings, not `items`. A single finding with many `items` still increments totals by one.
- Rule implementations choose whether to aggregate. Most rules emit one finding per node; `component-structural-duplicate` emits one finding per duplicate group with multiple `items`.
- The UI never re-aggregates findings; it only groups them for navigation.

## LintReport lifecycle
- `startedAt` and `finishedAt` capture the wall-clock time around `runLint`.
- `findings` hold the full payload returned by each rule implementation after severity resolution.
- `totals` are computed from resolved severities in `runLint` (or recomputed in the UI if a report arrives without totals, though the runtime currently always fills them).
