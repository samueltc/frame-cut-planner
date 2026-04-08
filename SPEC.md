# Frame Cut Planner — Specification

A single-page web application that calculates 45-degree miter cuts for wooden picture frames. Given picture dimensions and wood profile measurements, it produces a printable one-page plan with all measurements and diagrams.

All dimensions are in **millimeters**.

---

## Inputs

A sticky side panel with the following fields:

| Field                | Default | Notes                                    |
|----------------------|---------|------------------------------------------|
| Picture width        | 216     | Required                                 |
| Picture height       | 279     | Required                                 |
| Wood profile width   | 20      | Visible face width of the wood           |
| Wood profile depth   | 20      | Total depth of the wood                  |
| Mat border           | 15      | Optional, behind a checkbox toggle       |
| Groove width         | 5       | Always visible                           |
| Front lip thickness  | 5       | Always visible                           |
| Show formulas        | off     | Toggle: replaces values with formulas    |
| Name                 | empty   | Optional, shown in title when present    |

When a name is entered, the page title becomes: **Frame Cut Planner — [name] — all dimensions in millimeters**.

---

## Calculations

### Variables

- **W** = picture width, **H** = picture height
- **P** = wood width, **D** = wood depth
- **B** = mat border, **G** = groove width, **L** = lip thickness

### Formulas

| Value              | Without mat     | With mat            |
|--------------------|-----------------|---------------------|
| Inner opening      | W × H           | (W+2B) × (H+2B)    |
| Outer frame        | (W+2P) × (H+2P)| (W+2B+2P) × (H+2B+2P) |
| Piece long edge    | Inner + 2P      | Inner + 2P          |
| Piece short edge   | Inner           | Inner               |
| Total wood         | 2 × horiz long + 2 × vert long           |
| Blade height       | D - L                                     |
| Glass size         | Inner + 2G - 2 (1mm tolerance per side)   |
| Mat outer size     | Same as glass (only when mat is on)       |

---

## Output Layout

The output area sits to the right of the input panel. It consists of two zones:

### Top Row — three sections side by side

1. **Summary table**: key-value pairs listing all inputs and computed values. The summary column width fits its content; the other two columns split the remaining space equally.

2. **Cross-section diagram**: a profile view of the wood showing the groove cut, with dimension labels for wood width, depth, groove width, lip, and blade height.

3. **Cut list**: two piece diagrams stacked vertically in a single bordered container. Each piece is a trapezoid showing the miter-cut shape with long edge on top, short edge on bottom, 45° angle indicators, and dimension labels. One for horizontal pieces (top/bottom × 2), one for vertical pieces (left/right × 2).

### Bottom — assembled frame

A scaled diagram of the complete frame showing:
- Outer frame rectangle with wood-grain hatch fill
- Inner opening
- Mat area (dashed, when mat is on)
- 45° miter lines at all four corners
- Dimension lines: outer width (top), outer height (left), inner width (bottom), inner height (right)
- Center labels for picture size and mat border

---

## Formula Mode

When "Show formulas" is toggled on, every value throughout the app — summary table, diagrams, cut list — is replaced by its algebraic formula using the variable names (W, H, P, D, B, G, L). Hovering a formula shows the computed value as a tooltip. Formula spans use a yellow highlight background.

---

## Visual Style

- Clean, minimal look with a light grey page background and white containers
- All containers use thin solid black borders, sharp corners (no rounded corners, no shadows)
- Section headings have no underline — just text above the bordered container
- Table row separators are faded (light grey) and must not visually break the outer black border
- Cut list pieces share a single border (no gap between them)
- Use a sans-serif font for all text, paired with its mono variant for all numeric values, inputs, and formulas
- Accent color blue for buttons and focus states
- Red for miter lines, angles, and blade height callout
- Brown/tan for wood outlines and hatch patterns

---

## Persistence

The app uses browser local storage to:

- **Auto-save** the current configuration on every input change, and restore it on page reload
- **History**: save named configurations (max 20), load them by clicking, delete with × button. If no name is given, a default is generated from the dimensions.

---

## Print

The output must fit on a **single printed page**:

- The input panel and print button are hidden
- The top row (summary, cross-section, cut list) has a constrained max height
- The assembled frame diagram fills the remaining space below, also height-constrained
- Font sizes are reduced, padding is tightened
- Page breaks inside elements are prevented

---

## Responsive

On narrow screens (< 780px):
- Layout switches to a single column
- The input panel is no longer sticky
- The top row wraps, summary takes full width
