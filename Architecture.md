# Architecture

Design Lint consists of two main layers:

1. **Main (Figma runtime)** — `src/code.ts`
2. **UI (React)** — `ui/*`

They communicate via `postMessage`.

---

## High-level Flow