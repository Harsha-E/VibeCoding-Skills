# VibeCoding-Skills

Portable backup of my curated Antigravity agent skills (`63` folders under `skills/`), pruned and consolidated to keep context usage lean while covering UI/animation, planning, engineering, debugging, and codebase exploration.

## Quick Setup on a New Machine

Clone this repo, then copy `skills/` into Antigravity's global skills folder:

### Windows (PowerShell)
```powershell
git clone https://github.com/Harsha-E/VibeCoding-Skills.git
New-Item -ItemType Directory -Path "$env:USERPROFILE\.gemini\config\skills" -Force | Out-Null
Copy-Item -Path ".\VibeCoding-Skills\skills\*" -Destination "$env:USERPROFILE\.gemini\config\skills\" -Recurse -Force
```

### macOS / Linux
```bash
git clone https://github.com/Harsha-E/VibeCoding-Skills.git
mkdir -p ~/.gemini/config/skills
cp -r ./VibeCoding-Skills/skills/* ~/.gemini/config/skills/
```

## Included Custom / Non-Repo Skills

These `8` skills are not available verbatim from the upstream public skill repos and are included directly under `skills/`:

- `advanced-creative-coding` — Spline 3D, Rive state-machine animations, generative art (`p5.js`/Canvas), WebGL optimization, visual regression testing
- `cutting-edge-ui-engineering` — spatial glass UI, spring micro-interactions & magnetic buttons, fluid `clamp()` typography, D3/WebGL data visualizations
- `advanced-web-animations` — Framer Motion, GSAP, Lenis smooth scroll
- `threejs-scene-creation` — Three.js and React Three Fiber (`@react-three/fiber`, `@react-three/drei`, post-processing)
- `awwwards-ui-design` — oversized typography, asymmetric layouts, glassmorphism, Tailwind utilities
- `antigravity-skill-creator` — template & standards for scaffolding new `SKILL.md` directories
- `prompt-enhancer` — turns brief requests into structured implementation specs
- `generating-pptx` — standalone `SKILL.md` for SVG-to-PPTX slide authoring

## Notes

- **Nested plugin-layout folders (`3`):** `accessibility-compliance`, `backend-development`, and `hermes-tweet` use `skills/<subskill>/SKILL.md` instead of a root `SKILL.md`.
- **Plugins & MCP servers:** Install built-in plugins (`chrome-devtools-plugin`, `firebase`, `modern-web-guidance-plugin`, `huggingface-spaces`, etc.) and configure MCP servers separately via Antigravity on the new machine so credentials stay local.
