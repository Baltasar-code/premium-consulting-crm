# Design System Documentation: The Precision Lens

## 1. Overview & Creative North Star

### The Creative North Star: "The Precision Lens"
This design system is built to transform complex data into an authoritative, editorial experience. For a top-tier consulting firm, "standard" is the enemy. We are moving away from the rigid, boxy constraints of traditional CRMs and toward **"The Precision Lens"**—a philosophy where depth, clarity, and motion define the interface. 

We break the "template" look through:
*   **Intentional Asymmetry:** Off-center typography and staggered card layouts that guide the eye naturally rather than forcing it into a grid.
*   **Overlapping Architecture:** Elements breathe and layer over one another, suggesting a multi-dimensional workspace.
*   **High-Contrast Scale:** Using massive `display` type against minute, razor-sharp `labels` to create a sense of hierarchy found in high-end financial journals.

---

## 2. Colors & Surface Philosophy

The palette is rooted in a sophisticated dark-mode foundation, punctuated by the vibrant energy of Electric Blue and Deep Indigo.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Boundaries must be defined solely through:
1.  **Tonal Shifts:** Placing a `surface-container-low` card against a `surface` background.
2.  **Negative Space:** Using the spacing scale to create "invisible" boundaries.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of frosted glass.
*   **Base:** `surface` (#121317) is your canvas.
*   **The Nesting Principle:** To create depth, stack tiers. A `surface-container-low` section should house `surface-container-highest` cards. This "inner-glow" effect creates natural focus without artificial outlines.
*   **Glassmorphism:** For floating elements (modals, dropdowns, or pinned metrics), use a semi-transparent `surface-container` with a `backdrop-blur` (20px–40px). This allows the Deep Indigo and Electric Blue accents to bleed through the UI, creating "visual soul."

### Signature Textures
Main CTAs and high-level metrics should utilize a linear gradient transition from `primary` (#adc6ff) to `primary_container` (#4b8eff) at a 135-degree angle. This adds a "lithographic" quality that flat hex codes cannot achieve.

---

## 3. Typography: The Editorial Edge

We utilize the **Outfit** font family (referencing the Manrope scale for technical sizing) to bridge the gap between technical precision and premium elegance.

*   **Display (lg/md):** Use for hero metrics (e.g., Total AUM or Pipeline Value). Tracking should be set to -2% to feel tight and authoritative.
*   **Headline & Title:** These are your "Editorial Markers." Use `headline-lg` for section starts, often positioned with generous asymmetric left-padding to break the grid.
*   **Labels (md/sm):** These should be treated as "Data Metadata." Use them in all-caps with +5% letter spacing when paired with `primary` or `tertiary` colors to denote status or categories.

---

## 4. Elevation & Depth

### Tonal Layering
Forget shadows as a default. Depth is achieved by stacking `surface-container` tiers. 
*   **Low Importance:** `surface-container-lowest` (#0d0e12)
*   **Standard Card:** `surface-container-low` (#1a1b20)
*   **High Interaction:** `surface-container-high` (#292a2e)

### Ambient Shadows
When an element must float (e.g., a "New Lead" modal), use an **Ambient Shadow**:
*   **Blur:** 40px - 80px.
*   **Opacity:** 4% - 8%.
*   **Color:** Use a tinted version of `on-surface` or `primary` rather than pure black. This mimics how light interacts with high-end materials.

### The "Ghost Border" Fallback
If accessibility requires a container definition, use a **Ghost Border**: the `outline-variant` (#414755) token at 15% opacity. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary-container`) with `on-primary-container` text. Border-radius: `md` (0.375rem).
*   **Secondary:** Ghost style. No fill, `outline-variant` ghost border (20% opacity), text in `primary`.
*   **Interaction:** On hover, increase the `backdrop-blur` of the button’s container rather than just changing the color.

### Premium Cards
*   **Constraint:** No dividers. Use 24px–32px of vertical padding to separate header from content.
*   **Background:** Use `surface-container-low` with a subtle 1px "inner glow" on the top edge using `outline-variant` at 10% opacity.

### Input Fields
*   **Styling:** Fields should not be "boxes." Use a `surface-container-highest` background with a `none` border, and a 2px bottom-accent of `primary` only upon focus.
*   **Micro-copy:** `label-sm` should sit 8px above the field, always in `on-surface-variant`.

### Signature Component: The "Consultant Pulse"
A custom visualization tool for this system. A blurred, glassmorphic card containing a sparkline graph using the `tertiary` (#00daf3) color, layered over a slow-moving radial gradient of `secondary_container`. This represents real-time data health.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use overlapping elements. A chart can slightly overflow its card container to create a sense of scale.
*   **Do** use `tertiary` (#00daf3) for "Success" or "Positive Growth" states instead of a generic green. It fits the high-end tech aesthetic.
*   **Do** prioritize whitespace. If a dashboard feels crowded, increase the padding to the next step on the scale before removing data.

### Don't
*   **Don't** use 100% opaque white text on a dark background. Use `on-surface-variant` (#c1c6d7) for body text to reduce eye strain and maintain a premium "inked" look.
*   **Don't** use standard "Drop Shadows." They look cheap. Use Tonal Layering.
*   **Don't** use dividers (`<hr>`). Separate content blocks by shifting the background from `surface-container-low` to `surface-container-lowest`.

---

## 7. Roundedness Scale
To maintain the "Authoritative" feel, we avoid overly bubbly corners.
*   **Default (Cards/Buttons):** `0.25rem` (sm) for a sharp, architectural feel.
*   **Large (Modals):** `0.75rem` (xl) to soften significant structural changes.
*   **Full:** Reserved only for status chips and search bars.