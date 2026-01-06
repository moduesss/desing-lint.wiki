# Design Lint

Design Lint is a Figma plugin that runs a TypeScript lint engine over the current document and renders findings in a React UI.

## What it is
- A runtime scan engine (`src/code.ts`, `src/lint/*`) that produces a `LintReport`.
- A UI (`ui/*`) that renders findings, filters them, and sends user actions back to the runtime.

## What this wiki is for
- Engineers maintaining the lint engine and rule implementations.
- Contributors extending rules, UI, or build scripts.
- Anyone who needs a code-accurate map of how scans run and how results flow.

## Where to read next
- Architecture: `Architecture.md`
- Scan pipeline: `Scan-Pipeline.md`
- Data model: `Data-Model.md`
- Rules: `Rules.md`
- UI and grouping: `Grouping-&-UI.md`
- Development and CI: `Development-Guide.md`
