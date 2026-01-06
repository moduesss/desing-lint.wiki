# Development Guide

This guide reflects the current code structure. All paths below are real and mapped to the repository.

## Local build and dev workflow
The plugin is built into `dist/`, which is referenced by `manifest.json` (`main: dist/code.js`, `ui: dist/ui.html`).

### Scripts (from `package.json`)
- `npm run dev`
  - Cleans `dist/`, builds UI and code once, then starts watchers.
  - Runs `vite build --watch` for the UI and `esbuild.config.mjs --watch` for the runtime.
- `npm run build`
  - `vite build` -> produces `dist/ui.js` + `dist/design-lint.css`.
  - `scripts/make-inline-ui.mjs` -> inlines JS/CSS into `dist/ui.html`.
  - `esbuild.config.mjs` -> bundles `src/code.ts` into `dist/code.js` and inlines `dist/ui.html` for `figma.showUI`.
- `npm run typecheck`
  - Runs `tsc --noEmit` for the whole project.
- `npm run check:rules`
  - Bundles and compares `RULE_META` vs `RULE_IMPLEMENTATIONS` to ensure rule ids match.
- `npm run check:rulecopy`
  - Validates `src/rules/copy/en.ts` and `src/rules/copy/ru.ts` against `RULE_META` and required fields.
- `npm run sanity:engine`
  - Bundles `runLint` and executes it against a stub `figma` environment to confirm report shape.

### Build pipeline detail
```
vite build (ui/ -> dist/ui.js + dist/design-lint.css)
  -> scripts/make-inline-ui.mjs (dist/ui.html)
  -> esbuild.config.mjs (src/code.ts -> dist/code.js)
```

## Adding a rule
All rules live under `src/rules/`.

1. **Add RuleMeta** in `src/rules/meta.ts`.
   - Add a new entry in `RULE_META` with `id`, `level`, `defaultSeverity`, and `metadata`.
   - `RuleId` is derived from this list, so the id becomes part of the type system.
2. **Implement evaluator** in `src/rules/implementations/<ruleName>.ts`.
   - Use `RuleEvaluator` and return `FindingDraft[]`.
   - Use `isNodeUnsafe`/`safeAccess` to avoid cascading Figma API failures.
3. **Register the evaluator** in `src/rules/index.ts`.
   - Add the `RuleId` -> evaluator mapping in `RULE_IMPLEMENTATIONS`.
4. **Add rule copy** in `src/rules/copy/en.ts` and `src/rules/copy/ru.ts`.
   - Required fields: `title`, `description`, `rationale`, `whenTriggered`, `message`.
5. **Run checks**:
   - `npm run check:rules`
   - `npm run check:rulecopy`

### Evaluator template
```ts
import type { RuleEvaluator, FindingDraft } from '../../figma';
import { getPageName, getNodePath, isNodeUnsafe } from '../../figma';

export const myRule: RuleEvaluator = ({ root }) => {
  const findings: FindingDraft[] = [];
  const nodes = root.findAll(() => true);

  for (const node of nodes) {
    if (isNodeUnsafe(node)) continue;
    // ... inspect node, push findings
    findings.push({
      message: 'Example rule message',
      page: getPageName(node),
      path: getNodePath(node),
      nodeId: node.id,
    });
  }

  return findings;
};
```

### Rule safety constraints (from code)
- **No name-based heuristics for semantic checks**. `RULE_META` explicitly notes this for `component-true-duplicate` and `component-structural-duplicate`.
- **Fail-soft by default**. Use `safeAccess` and `isNodeUnsafe` to avoid throwing inside evaluators.
- **Do not call `figma.loadAllPagesAsync()` inside rules**. The engine handles this in `src/lint/engine.ts`.

## CI and quality gates
CI is defined in `.github/workflows/ci.yaml` and runs on every push/PR to `master`.

### Steps executed
- `npm ci`
- `npm run typecheck`
- `npm run build`
- `npm run check:rules`
- `npm run check:rulecopy`
- `npm run sanity:engine`

### Quality gates
A change is accepted only if all of the above steps pass. These checks guarantee:
- Type safety across runtime and UI.
- A reproducible build pipeline.
- Rule definitions, implementations, and copy stay in sync.
- The lint engine can execute with a minimal Figma stub.

### Adding new checks
- Add a new script in `package.json`.
- Wire it into `.github/workflows/ci.yaml` in the same job.
