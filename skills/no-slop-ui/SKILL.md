---
name: no-slop-ui
description: "Clean, functional, restrained UI standards inspired by Linear, Raycast, and Stripe. Enforces strict spacing scales, subtle hairline borders, and zero decorative bloat."
---

# No-Slop UI: Restrained Functional Craft

Build interfaces that feel like calm, precision-engineered software (Linear, Raycast, Stripe) rather than noisy marketing templates.

## Core Principles

1. **Strict Spacing Scale**:
   - Use only consistent 4px/8px increments (`4, 8, 12, 16, 24, 32, 48, 64px`).
   - Never use arbitrary pixel values or uneven padding between sibling elements.

2. **Hairline Borders Over Heavy Shadows**:
   - Define hierarchy with subtle `1px` borders (`border-border/60` or `rgba(0,0,0,0.08)`) and surface contrast instead of large, muddy `box-shadow` blurs.
   - Reserve elevation shadows strictly for popovers, modals, and dropdowns.

3. **Restrained Border Radius**:
   - Use crisp, consistent radii (`6px`–`10px` for cards/inputs, `4px`–`6px` for buttons/badges).
   - Avoid exaggerated `rounded-full` pills on rectangular cards or multi-line containers.

4. **High-Signal Typography**:
   - Use `tabular-nums` for all metrics, tables, timestamps, and prices.
   - Keep labels concise; remove redundant helper text that restates the label.
   - Maintain clear weight/size contrast between headings, body, and muted metadata.

5. **Zero Decorative Noise**:
   - No gratuitous animations, pulsing dots, or gradient borders on static containers.
   - Motion should only communicate state transitions or spatial relationships (`150ms–200ms ease-out`).
