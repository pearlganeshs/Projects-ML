---
name: design-taste
description: Audit and refine UI designs and frontend code to remove generic AI styling and enforce crisp typography, spacing, and visual hierarchy.
---

# Taste / GPT Taste

## Objective
Eliminate generic "AI-generated" UI tropes and upgrade interfaces to sharp, intentional, editorial-grade visual hierarchy.

## Anti-Patterns to Remove
- Generic purple/indigo-to-pink gradients, glowing neon borders, and unnecessary glassmorphism.
- Identical 3-column feature grids with generic icons above every heading.
- Cluttered dashboards with competing card borders, heavy drop shadows, and inconsistent padding.
- Wall-of-text paragraphs inside narrow UI cards.

## Design Rules to Enforce
1. **Typography Hierarchy:** Use clear scale contrast (e.g., tight tracking on large headings, 1.5–1.6 line-height on body text, tabular numbers for metrics).
2. **Restrained Palette:** Limit to 1 primary neutral surface scale, 1 high-contrast text hierarchy, and 1 intentional accent color.
3. **Whitespace & Alignment:** Use consistent spacing increments (4px/8px grid) and align elements strictly along shared vertical axes.
4. **Progressive Disclosure:** Surface primary actions immediately; tuck secondary controls into menus, drawers, or subtle inline triggers.

## Execution Steps
1. Audit the target component or page against the anti-patterns above.
2. Refactor layout, spacing, color tokens, and typography directly in the code.
3. Summarize the visual hierarchy improvements made.
