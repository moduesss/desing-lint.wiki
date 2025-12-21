# Development Guide

This guide describes how to safely extend or modify Design Lint.

---

## Golden Rule

If you want to change scan results:
- modify how Finding[] is produced.

If you want to change UI behavior:
- modify filtering, grouping, or rendering.

---

## Adding a New Rule

1. Implement the rule in `scanDocument()`
2. Detect issues during document traversal
3. Create one Finding per issue
4. Fill in:
   - severity
   - message
   - path
   - component (if applicable)
   - nodeId (if highlighting is needed)
5. Optionally assign a rule identifier

---

## What NOT to Do

- Do not aggregate findings in the scanner
- Do not encode UI-specific logic into Finding
- Do not rely on grouping order inside the scanner

---

## Mental Model

The UI is a pure projection of Finding[].

If Finding[] is correct, deterministic, and complete —
the UI will behave correctly.
