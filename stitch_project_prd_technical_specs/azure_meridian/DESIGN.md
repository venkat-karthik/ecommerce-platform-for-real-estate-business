# Design System Document: The Architectural Concierge

## 1. Overview & Creative North Star
The "Creative North Star" for this design system is **The Architectural Concierge**. In the dual-world of high-stakes real estate and precision logistics (cab booking), the interface must act as a silent, expert facilitator. We are moving away from the "cluttered dashboard" aesthetic toward a "high-end editorial" experience.

This system breaks the standard enterprise template through **Intentional Asymmetry** and **Tonal Depth**. We prioritize breathing room over information density, using the "Power of the Void" to guide the user’s eye. Instead of rigid grids and harsh dividers, we use soft layering and sophisticated typography scales to create a sense of secure, quiet luxury.

---

## 2. Colors: The Tonal Foundation
This system eschews the "flat UI" trend for a more atmospheric, layered approach. 

### The Palette
- **Primary (`#1a3460`):** The "Midnight Anchor." Used for high-level navigation and moments of absolute authority.
- **Secondary (`#006c4a`):** The "Growth Emerald." Reserved strictly for success states, commission growth, and financial health.
- **Tertiary (`#542a00`):** The "Amber Hearth." Used for calls to action and booking triggers—it provides a warm, human contrast to the cool blues.
- **Surface Tiers:** Use `surface-container-lowest` to `surface-container-highest` to build physical hierarchy.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to define sections or cards. Boundaries must be defined solely through:
1.  **Background Color Shifts:** A `surface-container-low` card sitting on a `surface` background.
2.  **Tonal Transitions:** Using the `surface-variant` to gently lift an element.
3.  **Negative Space:** Utilizing the `spacing-8` or `spacing-10` tokens to create natural separation.

### Glass & Gradient Signature
To elevate the "enterprise" feel, floating elements (like booking modals or property filters) should utilize **Glassmorphism**. Apply `surface-container-lowest` at 80% opacity with a `backdrop-filter: blur(20px)`. 
*Signature Polish:* Main Action Buttons or Hero Headers should use a subtle linear gradient from `primary` to `primary-container` at a 135-degree angle to add "soul" and depth.

---

## 3. Typography: The Editorial Voice
We utilize a dual-font strategy to balance character with utility.

- **Display & Headline (Manrope):** The "Architectural" voice. Wide, geometric, and authoritative. Use `display-lg` for property titles and `headline-md` for section headers to create an editorial feel.
- **Body & Label (Inter):** The "Utility" voice. Highly legible and neutral. Inter handles the heavy lifting of data tables and booking forms.

**Hierarchy as Identity:**
- Use `title-lg` (Inter) for property names in card views to ensure instant recognition.
- Use `label-sm` (Inter) in all-caps with `letter-spacing: 0.05em` for data headers in commission tables to evoke a premium, ledger-like quality.

---

## 4. Elevation & Depth: Tonal Layering
We reject the "drop shadow" of the 2010s. Depth is achieved through the **Layering Principle**.

### The Layering Principle
Think of the UI as stacked sheets of fine, semi-translucent paper.
- **Base Layer:** `surface` (#f7f9fb)
- **Content Sections:** `surface-container-low` (#f2f4f6)
- **Interactive Cards:** `surface-container-lowest` (#ffffff)
- **Active/Hover States:** `surface-container-high` (#e6e8ea)

### Ambient Shadows
If a component must float (e.g., a "Book Now" FAB), use an **Ambient Shadow**:
- `color: on-surface` (at 6% opacity)
- `blur: 24px`
- `offset-y: 8px`
This mimics natural light rather than a digital effect.

### The Ghost Border Fallback
If accessibility requires a border, use a "Ghost Border": `outline-variant` (#c3c6d4) at **15% opacity**. Never use 100% opacity for structural lines.

---

## 5. Components: Bespoke Elements

### Property Cards
- **Structure:** Zero borders. Use `surface-container-lowest` for the card body.
- **Image:** Apply `rounded-lg` (0.5rem) to the property image.
- **Content:** No dividers between price and location. Use `spacing-4` to separate text blocks.
- **Hover:** Transition background to `surface-container-highest` and apply a subtle `0.625rem` (spacing-2.5) upward shift.

### Commission Data Tables
- **Forbid Dividers:** Do not use horizontal lines. Use alternating row colors (`surface` and `surface-container-low`) for readability.
- **Headers:** Use `label-md` in `on-surface-variant`. 
- **Success States:** Use `secondary` (Emerald) for positive commission deltas, but only for the text/icon, never a full background fill.

### Booking Form Elements
- **Inputs:** Use `surface-container-lowest` with a `px` Ghost Border. When focused, the border transitions to `primary` at 100% opacity.
- **Buttons:**
    - **Primary (Booking/Action):** `tertiary` (Amber) background with `on-tertiary` text. `rounded-md`.
    - **Secondary (Management):** `primary` background with `on-primary` text.
- **Chips:** For "Available" or "Booked" status, use `secondary-container` and `error_container` respectively, with `rounded-full` for a pill shape.

---

## 6. Do’s and Don’ts

### Do
- **Do** use `spacing-12` and `spacing-16` for page margins to create a high-end, spacious feel.
- **Do** use "Manrope" for all numerical data in property prices to give them a unique, branded look.
- **Do** utilize `surface-dim` for "disabled" states rather than just lowering opacity; it keeps the UI looking intentional and solid.

### Don’t
- **Don’t** use pure black (#000000) for text. Always use `on-surface` (#191c1e) to maintain a sophisticated tonal range.
- **Don’t** use standard 1px dividers. If you feel the need for a line, try a 4px gap using the spacing scale instead.
- **Don’t** use sharp corners. Every interactive element must have at least a `rounded-sm` (0.125rem) or `rounded-md` (0.375rem) to feel approachable and modern.