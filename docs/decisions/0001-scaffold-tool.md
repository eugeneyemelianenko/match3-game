# ADR-0001: Project scaffold — PixiJS Create CLI, Bundler template

## Status
Accepted

## Context
PixiJS ships an official scaffolding CLI (`npm create pixi.js@latest`) with
two template families:

- **Bundler templates** (`bundler-vite`, `bundler-webpack`, ...) — wire up a
  bundler with PixiJS, unopinionated about project structure. Aimed at
  developers who want control.
- **Creation templates** (`creation-web`, ...) — a fully-featured starting
  point: built-in screen/scene management, asset loading (AssetPack), audio
  (PixiJS Sound), automatic responsive resize, and animation tooling (Spine,
  Motion for tweening). Explicitly aimed at beginners who want to focus on
  content instead of setup.

The Creation template would save real setup time, and it isn't a bad
tool — for a different goal.

## Decision
Use the **Bundler template → Vite → TypeScript** (`bundler-vite`) flavor,
not a Creation template.

## Consequences

- We write our own scene/state management (Stage 6), responsive scaling
  (Stage 2), and asset pipeline (Stage 9) by hand. Slower up front — but
  that hand-rolled work *is* the point of this project. A Creation template
  would silently pre-solve the exact problems this roadmap exists to teach.
- We choose and wire our own audio/animation stack (Howler.js, GSAP)
  instead of getting PixiJS Sound and Motion for free — one more real
  decision to make and document, not a downside in itself.
- If the goal were "ship a small casino mini-game fast," a Creation
  template would be the right call. That's a genuine trade-off, not a
  strawman — worth remembering if a future project here has a shipping
  deadline instead of a learning goal.
- We still get PixiJS-specific scaffolding correctness for free: proper
  Vite + PixiJS wiring, including the documented workaround for the
  top-level-await production build issue on Vite ≤6.0.6 — instead of
  assembling that by hand on top of a generic `vanilla-ts` template.
