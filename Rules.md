# Rules

Rule metadata lives in `src/lint/rules.ts` and is paired with implementations in `src/scan/implementations/*` (registered via `src/scan/index.ts`). Levels are `structural`, `stylistic`, or `ds`. Severities below are defaults; config can disable a rule (severity `off`) or change its severity, but the runtime behavior matches the implementations described here.

## broken-variable-binding
- **Level**: structural  
- **Default severity**: error  
- **Intent**: Detect nodes whose variable bindings or component property definitions cannot be read because the Figma API throws or returns missing data.
- **Behavior**: Iterates every node in the document, triggers variable binding reads (including fills, strokes, effects), and touches component property definitions on components and component sets. Nodes that throw are marked unsafe; each unsafe node produces one finding with the first recorded reason, page, path, and `nodeId`.
- **Aggregation**: One finding per unsafe node.
- **Known limitations**: Only surfaces failures observable via API access; uses the first error reason per node; relies on Figma variable APIs being available. Other rules skip unsafe nodes, so broken data is only reported here.

## component-true-duplicate
- **Level**: ds (disabled until the design-system level or rule override is enabled)  
- **Default severity**: warn  
- **Intent**: Highlight components that belong to the same semantic group and are duplicated masters rather than variants of one set.
- **Behavior**: Uses `config.designSystem.semanticComponents` to collect components by configured ids/keys. Filters out intentionally allowed ids/keys and nodes marked unsafe. If two or more components in a group are not variants of the same `ComponentSet`, each member emits a finding referencing the semantic group id (`component`), with `nodeId`, `path`, and `page`.
- **Aggregation**: One finding per component participating in a duplicate semantic group (no `items` array).
- **Known limitations**: Requires explicit configuration; no name-based or structural inference. Components in the same `ComponentSet` are ignored by design; unsafe nodes are skipped entirely.

## text-mixed-font-family
- **Level**: structural  
- **Default severity**: error  
- **Intent**: Prevent a single text node from mixing font families.
- **Behavior**: Collects styled text segments and counts font families; if more than one family is present, emits a finding with `nodeId`, `path`, and `page`.
- **Aggregation**: One finding per offending text node.
- **Known limitations**: Ignores font size differences; assumes styled text segments are readable (unsafe nodes are skipped).

## text-mixed-color-or-decoration
- **Level**: stylistic  
- **Default severity**: info  
- **Intent**: Flag text nodes that mix color or decoration while keeping typography consistent.
- **Behavior**: Checks text nodes where `textStyleId === figma.mixed`. If the node has exactly one font family and one font size across all segments, it emits a finding (message states mixed color/decoration) with `nodeId`, `path`, and `page`.
- **Aggregation**: One finding per text node.
- **Known limitations**: Does not differentiate color vs. decoration; relies on Figma marking `textStyleId` as mixed. If font family or size is also mixed, the rule intentionally stays silent (the font-family rule covers that case).

## instance-size-override
- **Level**: stylistic  
- **Default severity**: off  
- **Intent**: Optionally warn when an instance’s width or height differs from its main component.
- **Behavior**: For each instance with a resolvable main component, compares width and height; emits a finding when either differs, including `component` (master name), `nodeId`, `path`, and `page`.
- **Aggregation**: One finding per instance.
- **Known limitations**: Ignores responsive intent and constraints; detached/unsafe instances are skipped. Disabled by default to avoid noise.

## instance-detached
- **Level**: structural  
- **Default severity**: error  
- **Intent**: Catch instances that lost their master component.
- **Behavior**: Resolves the main component for each instance; if it returns `null`, emits a finding with `nodeId`, `path`, and `page`.
- **Aggregation**: One finding per detached instance.
- **Known limitations**: Unsafe nodes are skipped; does not attempt to repair or reattach.

## component-structural-duplicate
- **Level**: structural  
- **Default severity**: warn  
- **Intent**: Detect structurally identical master components that are not variants of the same set.
- **Behavior**: Builds a stable signature per component (component properties, variant properties, variable bindings, auto-layout/grid traits, and the full child tree). Groups components by signature and parent `ComponentSet` id to avoid name-based matches. For each group with at least two components outside the same set, chooses the earliest created component as the anchor and emits one finding on that group’s page with `component` (set name or component name) and an `items` array listing duplicate nodes (labels, `nodeId`, `path`, `page`).
- **Aggregation**: One finding per duplicate group; multiple duplicates are listed under `items`. The anchor component itself does not carry a `nodeId`.
- **Known limitations**: Components marked unsafe are excluded; variants within the same `ComponentSet` are ignored; only exact structural matches are reported (minor differences prevent a match). Highlighting is available for listed duplicates, not the anchor.
