---
name: cutting-edge-ui-engineering
description: Implements spatial computing interfaces, Apple Vision Pro style WebXR, micro-interactions (spring physics, magnetic buttons), cinematic fluid typography, and advanced interactive data visualizations (D3, WebGL).
---

# Cutting-Edge UI Engineering & Animation

## When to use this skill
- When requested to build "vision pro style", WebXR, or spatial computing interfaces.
- When tasked with "delightful details" like magnetic buttons, liquid hover effects, and spring physics.
- When an "editorial layout" or cinematic typography (fluid scaling, text reveals) is required.
- When tasked with "beautiful charts" or highly interactive WebGL/D3.js data visualizations.

## Guidelines & Implementation

### 1. Spatial Computing & Glass UI (Vision Pro Style)
- **Visuals:** Use heavy background-blur (`backdrop-filter: blur`), multi-layered drop shadows for depth, and semi-transparent borders to catch light.
- **Interactivity:** Implement 3D tilt effects on hover using mouse coordinates mapped to `transform: rotateX()` and `rotateY()`.
- **Z-Space:** Layer elements across the Z-axis. Foreground elements should parallax against blurred background layers.

### 2. Micro-Interactions
- **Physics:** Abandon linear/ease transitions. Use spring physics (e.g., Framer Motion `type: "spring", stiffness: 400, damping: 25`).
- **Magnetism:** Bind button transforms to mouse proximity calculations within a threshold radius.
- **Feedback:** Implement subtle scale-down on active/click states. Use CSS custom cursors for interactive regions.

### 3. Cinematic Typography
- **Fluid Sizing:** Never use static `px` for hero text. Use `clamp()` with `vw` units to scale seamlessly.
- **Variable Fonts:** Animate font weight or optical size dynamically on scroll or hover.
- **Reveals:** Mask text with `clip-path` and stagger character or word reveals using layout animations.

### 4. Advanced Data Visualization
- **Rendering:** Use SVG/D3 for data with <1000 nodes. Switch to Canvas or WebGL for dense datasets.
- **Animation:** Animate data entry. Line charts should draw themselves; bar charts should grow from their baselines.
- **Interaction:** Implement voronoi overlays for generous hover targets on dense line graphs. Add glowing effects to active nodes.
