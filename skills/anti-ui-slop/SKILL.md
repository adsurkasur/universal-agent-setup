---
name: anti-ui-slop
description: "Anchor AI-generated interfaces in real product-specific design systems and enforce hard finish gates before shipping UI code. Use when building or reviewing web UI to eliminate generic AI slop."
---

# Anti-UI-Slop: Production Design Anchoring & Finish Gates

Prevent generic, template-driven "AI slop" interfaces by anchoring every UI decision in a concrete product design system and passing strict pre-ship finish gates.

## 1. The Anti-Slop Blacklist (Strictly Banned)
- **No generic purple/indigo-to-pink linear gradients** on hero sections, buttons, or cards.
- **No floating glassmorphism blobs** or meaningless glowing background orbs.
- **No predictable 3-column feature card grids** with identical icon-title-paragraph structure unless content genuinely demands a 3-way comparison.
- **No decorative emoji peppering** (`✨`, `🚀`, `🔥`) in headings, badges, or buttons.
- **No unmotivated default fonts** (`Inter`, `Roboto`, `Arial`) without deliberate typographic pairing and hierarchy.

## 2. Product-Specific Design Anchoring
Before writing JSX/HTML/CSS, explicitly establish:
1. **Aesthetic Direction**: e.g., Swiss editorial, industrial utilitarian, warm organic, or high-density SaaS.
2. **Color Discipline**: 1 dominant neutral surface, 1 crisp text hierarchy, and at most 1–2 intentional accent tokens.
3. **Layout Rhythm**: Vary section structures (asymmetric splits, editorial tables, dense data grids, or focused single-column flows).

## 3. Hard Finish Gates (Self-Audit Before Shipping)
Do not present UI code as complete until verified against all four gates:
- **Responsiveness**: Cleanly adapts across mobile (`375px`), tablet (`768px`), and desktop (`1280px+`) without horizontal overflow.
- **Interactive States**: Every clickable element has explicit `hover`, `focus-visible`, `active`, and `disabled` states.
- **Data & Empty States**: Handles loading skeletons, empty states, and long text truncation (`truncate` / `line-clamp`) gracefully.
- **Accessibility**: Semantic HTML (`<button>`, `<nav>`, `<main>`), sufficient contrast (`>= 4.5:1`), and keyboard navigation support.
