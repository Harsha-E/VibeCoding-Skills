---
name: awwwards-ui-design
description: Build premium, high-impact "Awwwards-style" UI designs featuring glassmorphism, dynamic typography, brutalism, and curated aesthetics. Use whenever requested to make a site look visually stunning or premium.
---

# Awwwards UI Design Principles

Elevating UI from standard to award-winning. 

## When to use this skill
- Generating UI components that require high visual impact.
- Designing landing pages, portfolios, or agency websites.
- The user asks for a "premium," "stunning," or "Awwwards" design.

## Core Design Principles

1. **Typography as Art**: 
    - Use striking, modern fonts (e.g., Clash Display, Oakes, Inter, PP Neue Montreal).
    - Implement extreme contrast in font sizes (massive headings, very small but readable body text).
    - Tighten letter spacing on large headings (tracking).

2. **Unconventional Layouts**:
    - Break the grid. Use absolute positioning for decorative elements.
    - Implement asymmetry and overlapping elements to create depth.

3. **Premium Colors & Gradients**:
    - Avoid default CSS colors. 
    - Use monochromatic schemes with one vibrant accent, or complex mesh gradients.
    - For dark modes, use deep off-blacks (e.g., `#09090b`) rather than pure `#000000`.

4. **Micro-interactions & Tactility**:
    - Every interactive element must respond (hover, active, focus).
    - Use custom cursors and magnetic buttons.
    - Incorporate glassmorphism (translucency + background-blur) for overlays.

## Implementation Guidelines (Tailwind)

- **Glassmorphism**: `bg-white/10 backdrop-blur-md border border-white/20`
- **Text Gradients**: `bg-clip-text text-transparent bg-gradient-to-r from-pink-500 to-violet-500`
- **Dynamic Layout**: Favor CSS Grid (`grid-cols-12`) and span elements irregularly for editorial layouts.

## Checklist for Premium UI
- [ ] Are headings oversized and impactful?
- [ ] Is there sufficient white space (breathing room)?
- [ ] Do buttons have subtle scaling or color transition on hover?
- [ ] Are the colors curated and harmonious?
- [ ] Are there subtle borders or noise textures adding depth?
