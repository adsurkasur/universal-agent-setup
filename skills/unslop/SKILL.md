---
name: unslop
description: "Refactor and upgrade generic, vibecoded, or AI-slop frontends into intentional, production-grade interfaces by systematically fixing color, typography, layout, spacing, and motion."
---

# Unslop: Systematic Frontend Refactoring

Use this workflow when an existing UI looks generic, "vibecoded", or visually cluttered, and needs to be elevated into an intentional, cohesive interface.

## 5-Pass Unslop Audit & Refactor

1. **Pass 1 — Strip AI Tropes**:
   - Remove generic gradient backgrounds, glowing blurs, `New ✨` badges, and decorative emojis.
   - Replace generic stock/placeholder copy with realistic domain-specific content.

2. **Pass 2 — Color & Contrast Discipline**:
   - Collapse competing accent colors into a single primary action color and semantic status colors.
   - Ensure text-to-background contrast meets WCAG AA (`4.5:1` body, `3:1` large text/UI).

3. **Pass 3 — Typographic Hierarchy**:
   - Establish a clear scale (e.g., `12px` mono/meta, `14px` body, `18px` card title, `24px–32px` page title).
   - Tighten line-height on headings (`1.1–1.25`) and relax on body copy (`1.5–1.6`).

4. **Pass 4 — Layout & Spacing Rhythm**:
   - Break monotonous 3-column card grids into purposeful layouts (master-detail, bento with clear focal hierarchy, or clean data tables).
   - Align all gutters and container paddings to a uniform grid.

5. **Pass 5 — Interaction & Polish**:
   - Add missing `focus-visible` rings, subtle `hover` transitions, and clean empty/loading states.
   - Verify mobile responsiveness and remove any horizontal scrollbars.
