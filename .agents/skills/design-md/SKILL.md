---
name: design-md
description: Document a project's approved design system in DESIGN.md from real assets, rendered screenshots or authorized Stitch designs; maintain visual consistency across pages.
---

# Design MD — portable design-system documentation

Use to capture an existing or approved visual identity, or make an agreed design direction reusable. Do not reinterpret a brand by default. A DESIGN.md is a project artifact, not a replacement for the project's instructions.

1. Locate any existing DESIGN.md or design tokens. Read approved brief, brand assets, typography/color definitions and available screenshots. If using Stitch, only use the project's authorized MCP connection if available and requested; inspect relevant screens and metadata. Without it, use existing screenshots and source; label approximations or missing evidence.
2. Describe the overall visual direction and the user-facing purpose in a few concrete sentences. Translate implementation-specific styling into readable design intent. Record exact color values when observable; distinguish estimated from verified values and include usage/contrast roles. Identify source fonts and fallbacks, type scale with line lengths, grid and section rhythm, spacing, radius/shadows, imagery/cropping, navigation/control patterns, responsive states, and motion/accessibility constraints.
3. Write or update a clear DESIGN.md at the project-approved location. Suggested headings: Purpose & brand; color roles; typography; layout & spacing; components & states; images & icons; mobile behavior; motion & accessibility; examples and anti-patterns; source evidence and open decisions. Describe what to preserve and what is allowed to vary. Never change an approved direction just because a new page is requested.
4. Cross-check values and component descriptions against actual reference screens and source CSS where available. Preserve approved text and assets. If a discrepancy exists, record it rather than claiming consistency. Ask only for a decision that cannot be resolved from the evidence.
5. Use DESIGN.md alongside AGENTS.md and the user's task brief on future pages; validate actual output via browser screenshots when possible.

This portable adaptation can operate without Stitch; it does not install a connector, create or upload remote designs, download screenshots, or change application code by itself. No external services or credentials are included. See SOURCE.md.
