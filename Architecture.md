# Architecture

Design Lint consists of two main layers:

1. **Main (Figma runtime)** — `src/code.ts`
2. **UI (React)** — `ui/*`

They communicate via `postMessage`.

---

## High-level Flow

User
↓
UI → RUN_SCAN
↓
Main (scanDocument)
↓
Finding[]
↓
UI (RESULTS)
↓
filter → grouping → render

---

## Main (code.ts)

Responsibilities:

- launch scans;
- traverse the Figma document;
- execute lint rules;
- produce `Finding[]`;
- send results to the UI.

The Main layer **does not know anything about UI grouping or layout**.

---

## UI (React)

Responsibilities:

- filter findings by severity and rule;
- group findings by page and component;
- render results;
- handle user actions (highlight, copy, export).

The UI **does not contain scanning logic**.