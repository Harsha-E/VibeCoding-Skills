---
name: advanced-web-animations
description: Implement complex web animations using Framer Motion, GSAP, and smooth scrolling techniques like Lenis. Use when creating dynamic transitions, scroll-based animations, or high-fidelity interactive elements.
---

# Advanced Web Animations

Creating buttery smooth, 60fps animations for premium web experiences.

## When to use this skill
- Implementing scroll-linked animations
- Building complex page transitions
- Staggering reveals of UI elements
- Parallax effects

## Core Tools
- **Framer Motion**: For React-based declarative animations.
- **GSAP (GreenSock)**: For complex, timeline-based sequencing and scroll-triggers.
- **Lenis**: For smooth scrolling.

## Instructions

### 1. Framer Motion Best Practices
- Use `layoutId` for shared element transitions across components.
- Prefer `transform` and `opacity` for animations. Avoid animating `width`, `height`, or `top`/`left` to prevent layout thrashing.
- Use `useScroll` and `useTransform` for scroll-linked effects.

```jsx
import { motion } from 'framer-motion'

export const FadeIn = ({ children }) => (
  <motion.div
    initial={{ opacity: 0, y: 20 }}
    whileInView={{ opacity: 1, y: 0 }}
    viewport={{ once: true, margin: "-100px" }}
    transition={{ duration: 0.6, ease: [0.22, 1, 0.36, 1] }}
  >
    {children}
  </motion.div>
)
```

### 2. Lenis Setup (React)
- Always initialize smooth scrolling at the root of the app.

```jsx
import { ReactLenis } from '@studio-freight/react-lenis'

function Layout({ children }) {
  return (
    <ReactLenis root>
      {children}
    </ReactLenis>
  )
}
```

### 3. Performance
- Use `will-change: transform` sparingly on elements that animate frequently.
- Keep the DOM shallow where possible.
