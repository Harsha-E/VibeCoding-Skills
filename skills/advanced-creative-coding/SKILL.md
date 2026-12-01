---
name: advanced-creative-coding
description: Implements advanced interactive media including Spline 3D scenes, Rive animations, generative art, and creative coding. Also handles WebGL optimization and visual regression testing for graphical fidelity.
---

# Advanced Creative Coding & Interactive Media

## When to use this skill
- When requested to embed or interact with Spline 3D objects or Rive animation files.
- When tasked with creating generative art or mathematical creative coding sketches (p5.js, Canvas API).
- When a webGL or 3D scene requires advanced optimization (draw call reduction, geometry instancing).
- When visual regression testing is needed to verify graphical output.

## Guidelines & Implementation

### 1. Spline 3D Integration
- Use `@splinetool/react-spline` or the vanilla runtime.
- Always load scenes lazily to prevent blocking the main thread.
- Extract object refs for interactivity (mouse follow, scroll-driven rotation).

### 2. Rive Animations
- Use `@rive-app/react-canvas` for high-performance vector state machines.
- Bind application state to Rive State Machine inputs (booleans, numbers, triggers) instead of manually controlling timelines.

### 3. Generative Art & Creative Coding
- Prefer `p5.js` for rapid prototyping or `Vanilla Canvas 2D` for production web integration.
- Structure sketches using class-based or functional particle systems.
- Use `requestAnimationFrame` with delta time calculation for consistent speeds across refresh rates.

### 4. WebGL Optimization
- **Instancing:** Always use `InstancedMesh` for identical repeated geometry.
- **Draw Calls:** Merge geometries when materials are identical.
- **Textures:** Compress textures to WebP/KTX2 and implement mipmapping.

### 5. Visual Regression Testing
- For complex canvas/WebGL outputs, use a headless browser (Puppeteer/Playwright) combined with pixel-match libraries (e.g., `pixelmatch`).
- Set fixed random seeds for generative art during tests to ensure deterministic visual output.
