# Data Model

Types are shared between runtime and UI via `src/utils/types.ts` (re-exported in `ui/lib/types/lint.ts`).

## Rule metadata and copy
```ts
export type RuleCategory = 'duplicate' | 'mixed' | 'instance' | 'other';

export type RuleMetadata = {
  category: RuleCategory;
  priority: number;
  labels: string[];
};

export type RuleMeta = {
  id: string;
  level: LintLevel;
  defaultSeverity: SeveritySetting;
  notes?: string;
  metadata: RuleMetadata;
};

export type RuleCopy = {
  title: string;
  description: string;
  rationale: string;
  whenTriggered: string;
  message: string;
};
```

`RuleId` is a literal union derived from `RULE_META` in `src/rules/meta.ts`.

## Lint config
```ts
export type LintConfig = {
  levels?: {
    structural?: boolean;
    stylistic?: boolean;
    ds?: boolean;
  };
  rules?: Record<string, { enabled?: boolean; severity?: SeveritySetting }>;
  designSystem?: {
    semanticComponents?: Record<string, {
      id: string;
      componentIds?: string[];
      componentKeys?: string[];
      intentionalComponentIds?: string[];
      intentionalComponentKeys?: string[];
      notes?: string;
    }>;
  };
};
```

## Findings and reports
```ts
export type Finding = {
  id: string;
  ruleId: string;
  level: LintLevel;
  severity: Severity;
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

export type LintReport = {
  startedAt: number;
  finishedAt: number;
  totals: { total: number; errors: number; warns: number; infos: number };
  findings: Finding[];
};
```

## FindingDraft
Rule evaluators return `FindingDraft[]` (see `src/figma/safeAccess.ts`).
```ts
export type FindingDraft = Omit<Finding, 'id' | 'ruleId' | 'level' | 'severity'>;
```
`runLint` injects `id`, `ruleId`, `level`, and resolved `severity`.

## Aggregation semantics
- Totals count findings, not `items`.
- Aggregation is rule-specific; the UI never merges or splits findings.
- `items` are used when one finding represents multiple related nodes (see `component-structural-duplicate`).
