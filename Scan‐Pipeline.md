# Scan Pipeline

Scanning is triggered from the UI and fully executed in the Figma main thread
inside `src/code.ts`.

---

## Scan Lifecycle

1. User clicks “Run Scan” in the UI.

2. UI sends a message to the plugin main process:

    { type: 'RUN_SCAN' }

3. Main process calls `scanDocument()`.

4. The scanner:
   - traverses the entire document tree;
   - applies all lint rules;
   - appends one Finding per detected issue.

5. Scan result payload:
```ts
    {
      results: Finding[],
      totals: Totals
    }
```

6. UI receives the RESULTS message and updates state.

---

## Core Rule

The scanner must NOT aggregate findings for presentation.

Each logical issue:
- produces exactly one Finding.

All grouping, aggregation, and counting logic belongs to the UI layer.
