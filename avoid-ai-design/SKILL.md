---
name: avoid-ai-design
description: Anti-AI-slop design auditor, UI/UX pruner, and frontend rewriter. Eliminates first- and second-order AI design tells (purple gradients, Inter, cream/terracotta, near-black/lime, cookie-cutter grids, emoji icons, vanity stats), prunes duplicate/dead-end buttons and fake CTAs, and enforces human-grade typography, 8pt geometry, and 8-state micro-interactions. Use when building, styling, refactoring, or auditing web UIs, SaaS dashboards, landing pages, or when asked to "de-slop", "avoid AI design", "fix my UI", "prune buttons/CTAs", or "make it look professional". Includes zero-dependency scanner (scripts/detect.mjs).
license: MIT
---

# Avoid AI Design & UX Anti-Slop

Audit and refactor frontend UI (HTML/CSS/JS, React/Tailwind/shadcn, or equivalent component libraries) to strip generic AI tropes, prune unnecessary controls, and commit to one subject-grounded design direction.

**Core Principle:** Replace unchosen defaults with deliberate decisions. Both first-order defaults (purple/indigo gradients, `Inter`, centered hero over 3 identical cards, untouched shadcn) and second-order "tasteful AI" escapes (cream + terracotta, near-black + acid green/vermilion, tracked ALL-CAPS mono labels, one colored headline word, decorative `01/02/03`) are tells. Never trade one cliché for another.

---

## 1. Modes & Automated Scanner

- **`rewrite` (default):** Audit, prune clutter/CTAs, commit to a subject-grounded direction, rewrite code preserving all logic/props/state/routing, and re-scan.
- **`detect`:** Audit and score only (no file edits) when asked to "just audit", "scan", or "flag only".

Run the zero-dependency scanner first whenever Node 18+ is available:
```bash
node <skill-dir>/scripts/detect.mjs <files or folders>        # grouped P0/P1/P2 report (exit 2 on P0/P1)
node <skill-dir>/scripts/detect.mjs --json <files or folders>  # machine-readable JSON
```
Use `avoid-ai-design-ignore: <ID>` comments only when the user brief explicitly asks for a flagged pattern. Treat scanner output as the code-certain half; render/inspect pixels for palette weight, rhythm, and structure (**Silhouette Test**: shrink to small blocks—if it could be any SaaS page, the layout is generic). Without a render, mark visual findings as inferred.

---

## 2. Context Profiles

Auto-detect and calibrate rewrite intensity:
- `landing` / `artifact`: Full strength—distinct subject-grounded direction, bold hierarchy, zero template clichés.
- `marketing-page`: Full strength on type, color, layout, and sharp non-fluff copy.
- `app-component`: Surgical—fix tells and missing interactive states; preserve component API/structure.
- `inside-design-system`: Surgical—match existing `DESIGN.md` / `:root` tokens strictly; flag system tells separately.
- `dashboard`: Prioritize information density, tabular legibility (`tabular-nums`), and fast task completion over decoration.

---

## 3. UX Pruning & Structural Axioms

### A. Button & CTA Pruner (Strict Necessity Gate)
1. **Inventory** every `<button>`, `<a>`, and clickable card on the page.
2. **Enforce Action Uniqueness:** Allow **at most 1 primary CTA per viewport/section**. Never repeat identical CTA labels across navbar, hero, and consecutive cards pointing to the same route/modal/scroll target.
3. **Eliminate Dead-End / Fake Controls:** Delete `href="#"`, empty `onClick` handlers, `TODO` stubs, and placeholder destinations. Remove decorative "Watch Demo" or "Learn More" buttons next to a primary CTA unless a real video or dedicated detail route exists in the codebase (otherwise make the card itself a single link or use plain typography).
4. **Necessity Gate:** Keep a control only if it directly advances the user's primary task on that page. Group **4+ secondary actions** into a dropdown or overflow menu.

### B. Commercial UX & Anti-Clutter Laws
- **1-to-3 Rule:** Per zone/card: `1` dominant focal action + at most `3` supporting metadata/secondary controls.
- **85% Prioritization:** Keep the primary 85%-frequency workflow zero-click accessible; tuck 15% edge actions into popovers/secondary tabs.
- **Single Source of Truth:** One brand mark, one page-level filter/date bar synchronizing all cards (no per-card filter pollution), and no duplicated KPI counters across header/sidebar/cards.
- **Strip Noise:** Replace raw emojis (`🚀`, `🔥`, `💡`) with unified 1.5px/2px SVG icons (Lucide/Phosphor). Delete fabricated vanity stats (`"99.9% Uptime"`, `"10x Faster"`), redundant status pills where a dot suffices, useless button helper captions, ghost wrapper cards, and `via.placeholder.com` / broken stock images (build crisp HTML/CSS mini-mockups or inline SVGs instead).

---

## 4. Visual Craft, Geometry & Motion

1. **Subject-Grounded Direction (and Multi-Page Consistency):**
   - Check for `DESIGN.md`, `:root` tokens, or sibling pages first—if present, treat them as a strict contract to avoid **design-system drift**.
   - Otherwise derive `4–6` named role colors, max `2` font families (Display/Body + `tabular-nums` Mono for telemetry), layout structure, and `1` signature detail from the product's actual domain—referencing `references/aesthetic-directions.md` for vocabulary and `references/design-md-template.md` for multi-page contracts.
2. **Typography & Spacing Math:**
   - Body copy `65ch–75ch`, tight heading tracking (`-0.02em`), relaxed body leading (`1.5–1.6`). Sentence-case labels over tracked ALL-CAPS screaming.
   - Strict `4px`/`8pt` spatial rhythm (`8/12/16/24/32/48/64`). Minimum `16px` internal card padding.
   - Nested corner radius rule: `R_inner = max(0, R_outer - padding)` (e.g., `16px` card with `8px` pad -> `8px` inner button).
3. **8-State Feedback & Timing Matrix:**
   Every interactive control must handle: **Default, Hover, Focus-Visible (`2px` ring, never `outline: none` alone), Active (`scale(0.97)`), Disabled, Loading, Error, Success**.
   - `100+/day` actions (row select, command palette): **0ms** (never animate).
   - Tooltips/popovers: **120–180ms** (`transform-origin` anchored to trigger). Modals/drawers: **200–250ms**.
   - Never use `ease-in`; use crisp `ease-out` (`cubic-bezier(0.23, 1, 0.32, 1)`). Respect `prefers-reduced-motion`.

---

## 5. Execution Workflow & Quality Gate

1. **Scope & Scan:** Read target files, check existing `DESIGN.md`/tokens, run `scripts/detect.mjs`.
2. **Prune & Plan:** Apply the Button Pruner & Anti-Clutter strip; commit to a direction (checked against `references/ai-tells-catalog.md` so it doesn't hit P0 or unrequested SD1–SD9 clusters).
3. **Rewrite:** Apply structural, typographic, spacing, and 8-state upgrades while preserving 100% of working logic and accessibility (WCAG AA contrast, `<label>`, `aria-label` on icon buttons, 44x44px mobile touch targets, zero horizontal overflow).
4. **Verify:** Re-run `scripts/detect.mjs` (`0` P0/P1 findings unless explicitly ignored), confirm all buttons pass the Necessity Gate, and verify the result is **justified, coherent, non-default, and consistent** across pages.
