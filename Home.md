# Design Lint — Figma Plugin

Design Lint is a Figma plugin that scans design files for common structural
and design-system issues, such as:

- duplicate components;
- mixed styles (fills, strokes, text styles);
- instance inconsistencies;
- detached or modified instances.

The plugin follows a **lint-style architecture**:
scan → collect findings → filter → group → render.

---

## Core Principles

- 🔹 Single source of truth — `Finding[]`
- 🔹 No business logic in UI rendering
- 🔹 Filtering happens **before** grouping
- 🔹 Grouping is deterministic and UI-only

---

## Wiki Navigation

- [Architecture](./Architecture)
- [Scan Pipeline](./Scan-Pipeline)
- [Data Model (Finding)](./Data-Model-(Finding))
- [Grouping & UI Rendering](./Grouping-&-UI-Rendering)
- [Rules](./Rules)
- [Development Guide](./Development-Guide)
