# Rules

Rule metadata lives in `src/rules/meta.ts` (`RULE_META`) and is paired with implementations in `src/rules/implementations/*` (registered in `src/rules/index.ts`). The engine iterates `RULE_META` in order.

## broken-variable-binding
- **Level**: structural
- **Default severity**: error
- **Intent**: Detect nodes whose variable bindings or component property definitions cannot be read due to Figma API failures.
- **Behavior**:
  - Iterates every node in the document (`root.findAll`).
  - Touches variable bindings (`extractVariableBindings`) and component property definitions (`getComponentPropertyDefinitionsFor`).
  - Marks nodes unsafe when any API read fails.
  - Emits one finding per unsafe node with the first recorded reason.
- **Aggregation**: One finding per unsafe node.
- **Implementation**: `src/rules/implementations/brokenVariableBinding.ts` + helpers in `src/figma/*`.

## component-true-duplicate
- **Level**: ds
- **Default severity**: warn
- **Intent**: Highlight components that are configured as the same semantic component but are duplicated masters instead of variants.
- **Behavior**:
  - Uses `config.designSystem.semanticComponents` (see `LintConfig`).
  - Resolves members by `componentIds` and `componentKeys` via `getComponentKey`.
  - Filters out `intentionalComponentIds` and `intentionalComponentKeys`.
  - Skips unsafe nodes.
  - Emits a finding for each member that has another member not in the same `ComponentSet` (`areVariantsInSameSet`).
- **Aggregation**: One finding per offending component.
- **Implementation**: `src/rules/implementations/componentStructuralDuplicate.ts` (`componentTrueDuplicate`).

## text-mixed-font-family
- **Level**: structural
- **Default severity**: error
- **Intent**: Prevent a text node from mixing multiple font families.
- **Behavior**: For each text node, counts font families from styled text segments and emits a finding when more than one family is present.
- **Aggregation**: One finding per text node.
- **Implementation**: `src/rules/implementations/mixedStyles.ts` (`textMixedFontFamily`).

## text-mixed-color-or-decoration
- **Level**: stylistic
- **Default severity**: info
- **Intent**: Flag text nodes that mix color or decoration while keeping font family and size consistent.
- **Behavior**:
  - Requires `node.textStyleId === figma.mixed`.
  - Confirms exactly one font family and one font size across segments.
  - Emits one finding per matching text node.
- **Aggregation**: One finding per text node.
- **Implementation**: `src/rules/implementations/mixedStyles.ts` (`textMixedColorOrDecoration`).

## instance-size-override
- **Level**: stylistic
- **Default severity**: off
- **Intent**: Optionally warn when an instance size differs from its main component.
- **Behavior**: Resolves `mainComponent` and compares width and height. Emits a finding if either differs.
- **Aggregation**: One finding per instance.
- **Implementation**: `src/rules/implementations/instances.ts` (`instanceSizeOverride`).

## instance-detached
- **Level**: structural
- **Default severity**: error
- **Intent**: Catch instances that are detached from their main component.
- **Behavior**: Resolves `mainComponent`; if it is `null`, emits a finding.
- **Aggregation**: One finding per instance.
- **Implementation**: `src/rules/implementations/instances.ts` (`instanceDetached`).

## component-structural-duplicate
- **Level**: structural
- **Default severity**: warn
- **Intent**: Detect structurally identical master components that are not variants of the same set.
- **Behavior**:
  - Builds a component signature (`buildComponentSignature`) based on component properties, variant props, variable bindings, and child tree structure.
  - Groups components by signature and parent `ComponentSet` id.
  - Picks the earliest created component (falls back to id ordering) as the anchor.
  - Emits one finding with `items` listing duplicate components not in the same set.
- **Aggregation**: One finding per duplicate group; items carry node ids for highlighting.
- **Implementation**: `src/rules/implementations/componentStructuralDuplicate.ts` (`componentStructuralDuplicate`).

## engine-rule-failure
- **Level**: structural
- **Default severity**: warn
- **Intent**: Surface rule evaluator failures without aborting the scan.
- **Behavior**:
  - The evaluator itself returns an empty list (`src/rules/implementations/engineRuleFailure.ts`).
  - When any rule throws, `runLint` adds a `engine-rule-failure` finding with the failing rule id and error message.
- **Aggregation**: One finding per failing evaluator.
- **Implementation**: `src/lint/engine.ts` (catch block).
