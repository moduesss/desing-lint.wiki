# Grouping & UI Rendering

Grouping and rendering are performed entirely in the UI layer.

Grouping always happens AFTER filtering.

---

## Processing Order

1. Receive raw Finding[] from the main process
2. Filter by:
   - severity (error / warn / info)
   - rule (duplicate / mixed / instance)
3. Group filtered findings
4. Render grouped results

---

## Grouping Logic

Grouping is implemented in `groupByPageAndComponent`.

---

### Level 1 — Page

Derived from the first segment of the path field.

Logic:
- split path by " / "
- take the first segment

Fallback:
- "No page"

---

### Level 2 — Component

Derived from the component field.

Fallback:
- "No component"

---

## Grouped Data Shape
```ts
    PageGroup[] = [
      {
        page: string,
        components: [
          {
            name: string,
            findings: Finding[]
          }
        ]
      }
    ]
```

---

## UI Hierarchy

1. Page panel
   - collapsible
   - displays total number of findings inside the page

2. Component card
   - component name
   - findings count
   - severity chips (error / warn / info)

3. Finding row
   - message (title)
   - severity hint text
   - path badge
   - severity badge
   - “Show” button (if nodeId exists)

---

## Counters

All counters in the UI are calculated from:
- already filtered findings

Original scan totals are NOT used for rendering counters.
