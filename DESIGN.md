# Design System Document: The Ink & Paper Dossier

## 1. Overview & Creative North Star: "The Tactical Editorial"
This design system rejects the ephemeral softness of modern SaaS. Our Creative North Star is **The Tactical Editorial**. It is the digital manifestation of a field report—raw, high-status, and authoritative. 

We break the "template" look by abandoning the crutches of modern UI: there are no rounded corners, no blurs, and no elevation shadows. Instead, we achieve depth through **Hard Architecture**. We use intentional asymmetry, massive typographic scales, and heavy-weighted dividers to create a layout that feels like a physical dossier pinned to a wall. This is a system built for "street-level truth"—it is operational, high-contrast, and unapologetically rigid.

---

## 2. Colors: The Ink & Paper Palette
The palette mimics the physical world of printing and field operations. Contrast is our primary tool for hierarchy.

- **Background (`surface` / #fef9f0):** The base paper stock. All work begins here.
- **Ink (`on_surface` / #1d1c16):** The primary color for all critical data and heavy typography. Never use pure #000; Ink has more soul.
- **Stamp Red (`primary` / #9e2016):** Used for urgency, status markers, and "Top Secret" style labels. It is the color of a physical rubber stamp.
- **Dust & Tan (`surface_variant` / `tertiary`):** Used for secondary archival information or highlighting specific "dossier" sections.

### The "Hard-Line" Rule
Contrary to standard modern design, we **prohibit** the use of color shifts to define sections. In this system, boundaries are defined by **1px or 2px solid strokes** using the `outline` (#8d706c) or `on_surface` (#1d1c16) tokens. A section does not "float" or "glow"; it is contained by a hard border, or it is not a section at all.

### The Anti-Glass Constraint
Under no circumstances will Glassmorphism, backdrop blurs, or gradients be used. If an element sits on top of another, it must be opaque `surface_container` (#f2ede4). We prioritize legibility and "printed" permanence over digital transparency.

---

## 3. Typography: Authority Through Weight
Our typography is the backbone of the "Dossier" aesthetic. It should feel like a headline pulled from a 1960s newspaper or a stamped shipping crate.

- **Display & Headline (`epilogue` / Condensed):** Used in All-Caps for `display-lg` through `headline-sm`. This font must feel heavy and urgent. Use tight letter-spacing (-2% to -4%) to increase the "poster-like" impact.
- **Body (`publicSans` / Neutral Grotesk):** For intelligence reports and long-form data. It provides a neutral, clinical contrast to the aggressive headlines.
- **Labels (`spaceGrotesk` / Monospace-adjacent):** Used for metadata, timestamps, and "operational" tags.

**Hierarchy Tip:** To convey high status, jump at least two steps in the scale (e.g., pair a `display-lg` headline directly with `body-md` copy). Avoid "middle-ground" sizing.

---

## 4. Elevation & Depth: Structural Layering
We do not use Z-axis shadows. Depth is communicated through **Physical Stacking** and **Line Weight**.

- **The Stacking Principle:** To show hierarchy, stack elements vertically with heavy `2px` dividers (`on_surface`). Use the `surface_container` tiers only to differentiate document types (e.g., a "Dust" colored card sitting on a "Paper" background).
- **Zero Radius:** Every container, button, and input has a `0px` border radius. Roundness suggests consumer-grade softness; sharp corners suggest professional precision.
- **The Stamp Effect:** Important status indicators should use the `primary` (Stamp Red) color with a heavy border, mimicking a physical ink stamp. These should be placed at slight angles (2-3 degrees) to break the digital grid and reinforce the "manual" feel of the dossier.

---

## 5. Components: Operational Primitives

### Buttons
- **Primary:** Background: `on_surface` (#1d1c16) | Text: `surface` (#fef9f0) | Radius: 0px. All-caps `label-md`.
- **Secondary:** Background: Transparent | Border: 2px `on_surface` | Text: `on_surface`.
- **Tertiary:** Text only, underlined with a 2px stroke.

### Chips & Tags
- Rectangular blocks with `label-sm` text. Use `primary_container` (#c0392b) for high-priority alerts. These should look like labels from a Dymo embosser.

### Input Fields
- Underlined only, or 1px box. No "filled" background states unless the field is disabled. Labels stay persistent above the field in `spaceGrotesk` All-Caps.

### Dividers (The Signature Component)
- **Standard:** 1px `outline_variant`.
- **Structural:** 2px `on_surface`. Use these to separate major content blocks like a newspaper layout.

### Dossier Cards
- No shadows. 1px `outline` border. Use a "Stamp" in the top right corner for status (e.g., "APPROVED", "PENDING", "REDACTED").

---

## 6. Do's and Don'ts

### Do:
- **Use Large Margins:** Give headlines room to breathe, then pack the body data tightly.
- **Embrace Asymmetry:** Align a large headline to the left and small metadata to the far right.
- **Use "Ink" Overlays:** Use `on_surface` with 5% opacity for a subtle "paper texture" look if a section needs to feel distinct.
- **Hard Grids:** Everything must align to a strict 4px or 8px grid.

### Don't:
- **No Gradients:** Color must be flat and "printed."
- **No Softness:** Never use a border radius. Even a 2px radius breaks the "Dossier" authority.
- **No Animation Slop:** Transitions should be "Cut" or "Snap" (0ms - 100ms). Do not use bouncy or elastic easing.
- **No Icons as Decoration:** Icons must be functional (e.g., an arrow indicating a link). Avoid "illustrative" or "playful" iconography. Use utilitarian, line-based sets.