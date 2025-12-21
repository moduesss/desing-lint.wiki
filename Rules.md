# Rules

Each lint rule produces one or more Finding objects.

Rules may optionally define a `rule` identifier,
used for quick filtering in the UI.

---

## Duplicate Components

Rule key:
- duplicate

Logic:
- all components are grouped globally by name;
- the earliest created component is treated as the original;
- every later component produces its own Finding.

Severity:
- warn

---

## Mixed Styles

Rule key:
- mixed-style

Triggered when a node has mixed values:
- fills
- strokes
- effects
- fontName
- textStyleId

Severity:
- warn

---

## Instance Size Mismatch

Rule key:
- instance-size

Triggered when an instance’s size differs from its main component.

Severity:
- info

---

## Detached Instance

Rule key:
- instance-detached

Triggered when an instance has no main component.

Severity:
- info
