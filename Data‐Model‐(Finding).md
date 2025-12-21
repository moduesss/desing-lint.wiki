# Data Model — Finding

`Finding` is the core data structure of the entire Design Lint plugin.
All scanning, filtering, grouping, and rendering logic is built around this type.

---

## Type Definition

TypeScript definition (for reference):

    type Finding = {
      id: string;
      severity: 'error' | 'warn' | 'info';
      message: string;
      path?: string;
      component?: string;
      nodeId?: string;
    };

---

## Field Descriptions

### id

Unique identifier of the finding.

Used for:
- stable ordering;
- React list keys.

IDs are generated sequentially during scan execution.

---

### severity

Defines the criticality level of the issue.

Possible values:
- error — critical issue
- warn — requires attention
- info — informational notice

Used by:
- severity filters;
- counters;
- visual badges and hints.

---

### message

Human-readable description of the issue.

Displayed as:
- the main title of a finding;
- the primary explanation for the user.

The message should clearly explain:
- what is wrong;
- why it matters.

---

### path

Represents the node path in the Figma document hierarchy.

Format:
- Page / Frame / … / Node

Used for:
- grouping findings by page;
- showing context in the UI;
- helping users locate the issue.

If missing, the finding is grouped under “No page”.

---

### component

Optional component name related to the finding.

Used as:
- the second-level grouping key in the UI.

Examples:
- master component name (for instances);
- duplicated component name.

If not provided, the UI groups the finding under “No component”.

---

### nodeId

Figma node ID associated with the finding.

Used to:
- highlight the node in the editor;
- scroll and zoom into view when the user clicks “Show”.

If omitted, the “Show” button is not rendered.
