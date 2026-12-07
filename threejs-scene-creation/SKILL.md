---
name: threejs-scene-creation
description: Master Three.js and React Three Fiber (R3F) basics and advanced patterns for rendering performant 3D graphics, creating immersive scenes, managing materials, and adding post-processing. Use whenever asked to create 3D scenes or webGL experiences.
---

# Three.js & React Three Fiber Scene Creation

Build highly performant and immersive 3D scenes on the web.

## When to use this skill
- Setting up a WebGL Canvas
- Creating 3D models or scenes
- Implementing custom shaders (GLSL)
- Adding post-processing effects
- Performance tuning WebGL applications

## Workflow
1. **Setup Canvas**: Wrap components in `<Canvas>` from `@react-three/fiber`.
2. **Environment**: Add lighting (ambient, directional) and environments (`<Environment>` from `@react-three/drei`).
3. **Geometry & Materials**: Define meshes. Prefer reusing geometries/materials via `useMemo`.
4. **Animation**: Use `useFrame` for continuous animations.
5. **Post-Processing**: Use `@react-three/postprocessing` for Bloom, Depth of Field, etc.

## Instructions

- Always memoize geometries and materials if rendering multiple instances.
- For complex model loading, use `useGLTF` from `@react-three/drei`.
- Scale and position elements logically; Three.js units are often considered meters.
- Avoid updating state inside `useFrame`. Mutate refs instead.

```jsx
import { Canvas, useFrame } from '@react-three/fiber'
import { useRef } from 'react'

function SpinningCube() {
  const meshRef = useRef(null)
  
  useFrame((state, delta) => {
    meshRef.current.rotation.x += delta
    meshRef.current.rotation.y += delta
  })

  return (
    <mesh ref={meshRef}>
      <boxGeometry args={[1, 1, 1]} />
      <meshStandardMaterial color="hotpink" />
    </mesh>
  )
}

export function Scene() {
  return (
    <Canvas>
      <ambientLight intensity={0.5} />
      <directionalLight position={[10, 10, 5]} intensity={1} />
      <SpinningCube />
    </Canvas>
  )
}
```
