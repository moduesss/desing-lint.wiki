# Design Lint

Design Lint is a Figma plugin that runs a TypeScript lint engine over the current document to catch structural breakage and drift in components.

## What it solves
- Surfaces unreadable variable bindings and component property definitions before they silently diverge.
- Spots component duplication (semantic duplicates via design system configuration and structural clones).
- Calls out risky text styling (mixed font families, mixed color/decoration) and instance hygiene issues (detached instances, optional size overrides).
- Keeps totals and highlighting consistent so teams can navigate fixes in large files.

## Who this wiki is for
- Plugin and rule developers who maintain the lint engine and UI.
- Design system engineers configuring semantic component groups for duplicate detection.
- Contributors who need an accurate view of runtime behavior (the code is the source of truth).

## Where to read next
- Architecture: `Architecture.md`
- Scan pipeline: `Scan‐Pipeline.md`
- Data model: `Data‐Model‐(Finding).md`
- Rules: `Rules.md`
- Grouping & UI rendering: `Grouping‐&‐UI‐Rendering.md`
- Development guide: `Development‐Guide.md`
