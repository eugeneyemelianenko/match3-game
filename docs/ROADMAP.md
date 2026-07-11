# ROADMAP — PixiJS Match-3: Beginner → Pro

The goal of this project isn't "a finished game" — it's measurable hard-skill
growth: from basic Pixi rendering to production patterns that actually get
asked about in iGaming interviews (config-driven games, testable logic,
backend state sync, perf profiling).

Total estimate: ~71–106 hours across 14 core stages, plus an optional
~15–20 h stretch stage. Pace is yours, but **don't skip stages**, even when
something feels "obvious already" — the boring basics (tests, FSM, config)
are exactly what separates a middle from a senior at interview time.

**When to start applying:** don't wait for Stage 13. Once Stage 5's
Definition of Done is met (a full playable loop), the repo is already a
legitimate work-in-progress portfolio piece — point to it honestly as
"in progress, here's the roadmap, here's what's done." The market doesn't
wait for 100 hours of polish, and a visible, well-documented WIP says more
about process than a finished toy project with no history.

**Scope note:** this roadmap's content is frozen as of Stage 0. Further
"what's missing" passes are deliberately deferred until real progress
exists past Stage 3–4 — more planning without practice has diminishing
returns compared to actually writing code.

---

## How we communicate (a rule, not a preference)

- Before each new stage, the concept gets explained first and you get
  **asked questions** to check understanding — only then do we move to code.
- You try it yourself first, even if it comes out rough. A ready-made
  solution isn't the first response — only after a genuine attempt, and
  only if you're actually stuck.
- End of each stage: a 3–5 question mini check on what was covered, plus an
  entry in `LEARNING-LOG.md`.
- Asking "write component X" without "explain" or "help me understand
  first" gets a follow-up question about whether you've tried it yourself.
  Not bureaucracy — it's the only reason this project produces real growth
  instead of the illusion of it.

---

## Stage 0 — Environment & Foundations · Beginner · ~3–5 h

**Concepts:** git hygiene, reproducible environment, commit conventions.

- [ ] `git init`, `.gitignore` (node_modules, dist, .env) — ✅ already done
- [ ] GitHub repo, first push — ✅ already done
- [ ] `.nvmrc` — pin the Node version
- [ ] PixiJS + Vite scaffold via the official CLI: `npm create pixi.js@latest` → **Bundler Template → bundler-vite** → TypeScript. Not the Creation Template — see `docs/decisions/0001-scaffold-tool.md` for why.
- [ ] ESLint + Prettier — **check what the official scaffold already set
      up before adding anything.** Recent `create-pixi` releases added
      Prettier to all bundler templates by default; don't blindly redo
      what's already there, just verify and adjust to strict rules if needed.
- [ ] `tsconfig.json` in strict mode (`strict: true`, `noUncheckedIndexedAccess: true`)
- [ ] Base folder structure — ✅ already done (`src/engine`, `src/state`, `src/scenes`, `src/entities`, `src/config`)
- [ ] Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`) — discuss why this isn't just formality
- [ ] Husky + lint-staged — pre-commit hook that runs ESLint/Prettier automatically
- [ ] `.gitmessage` commit template — a Conventional Commits prompt built into `git commit`, no plugin needed

**Definition of Done:** `npm run dev` opens a blank page with no console
errors, `npm run build` succeeds, `npm run lint` is clean, a commit
triggers the pre-commit hook.

**Talk-back:** discuss TS strict mode — why `noUncheckedIndexedAccess`
matters specifically for the `board[r][c]` access pattern.

---

## Stage 1 — TypeScript for Games · Beginner · ~4–6 h

**Concepts:** enum vs union literal types, generics (minimal but real), null-safety.

- [ ] Compare `enum GemType` vs `type GemType = 'ruby' | 'sapphire' | ...` — pick one and justify it
- [ ] `Partial`, `Record`, `Readonly` — where they'll actually be used here
- [ ] Null/undefined discipline for empty board cells
- [ ] Mini katas (4–5 small TypeScript typing exercises, no Pixi involved)

**Definition of Done:** katas solved, you can explain enum vs union without
looking it up.

---

## Stage 2 — PixiJS Fundamentals · Beginner → Junior · ~8–12 h

**Concepts:** display object tree, textures, game loop, event system, responsive rendering.

- [ ] `pixi.js` via npm (not CDN) — proper bundling this time
- [ ] `Application` lifecycle: init, resize, resolution/devicePixelRatio
- [ ] `Container` → `Sprite` → `Graphics` → `Text` — display object hierarchy
- [ ] `Texture` vs `Sprite` — why they're not the same thing
- [ ] Coordinates, `anchor`, `pivot` — a common source of beginner bugs
- [ ] `app.ticker` — game loop, `deltaTime` vs `deltaMS`
- [ ] `eventMode`, pointer events
- [ ] **Responsive / multi-resolution scaling** — fit the board to different
      viewport sizes without breaking aspect ratio (games run inside
      iframes on a huge range of screens in production)
- [ ] **`BitmapText` vs `Text`** — when to use each, and why perf matters
      for frequently-updated text like score counters or timers
- [ ] Mini-exercise: a grid of colored squares with hover effects, **no**
      game logic yet

**Definition of Done:** a standalone "Pixi playground" scene, resizes
cleanly across at least three viewport sizes, and you can explain the path
from `Graphics` to a texture on screen from scratch.

**Why iGaming asks about this:** UPSTARS lists deep knowledge of rendering,
sprites, containers, and textures as a core requirement, almost word for
word. Responsive scaling and BitmapText perf come up constantly once a
game leaves the "demo" stage.

**Heads up:** PixiJS + Vite has a documented gotcha — top-level await breaks
production builds on Vite ≤6.0.6. Wrap the app bootstrap in an `async`
function instead of using top-level `await`. The official `bundler-vite`
template from Stage 0 already does this correctly — worth reading *why*
before copying the pattern elsewhere.

---

## Stage 3 — State & Data Modeling · Junior · ~4–6 h

**Concepts:** separating model from view (the same principle as Redux —
state separate from UI).

- [ ] `src/state/board.ts` — **pure functions**, zero imports from `pixi.js`
- [ ] `createBoard()`, `findMatches()`, `applyGravity()` — data and
      algorithms, zero rendering
- [ ] Discuss: why this is architecturally the same thing as your Redux
      layer in Planit

**Definition of Done:** the `state/` module can be imported into a Node
script and run without a browser.

---

## Stage 4 — Testing Culture · Junior · ~3–5 h

**Concepts:** unit tests on pure logic, edge cases, TDD mindset.

- [ ] Vitest setup
- [ ] Tests for `findMatches`: L-shapes, a full row, no matches, multiple
      simultaneous runs
- [ ] Tests for gravity/cascade
- [ ] TDD practice: one new rule (e.g. a special tile for a 4-in-a-row) —
      test first, implementation second

**Definition of Done:** `npm test` is green, coverage is enabled (`--coverage`).

**Talk-back:** this is the stage 90% of tutorials skip — worth discussing
why testable logic is a marker of senior-level code at interview time.

---

## Stage 5 — Rendering Layer & View-Model Sync · Junior → Middle · ~6–8 h

**Concepts:** view subscribed to model, sprite pooling, your own tween.

- [ ] `BoardView` — creates/destroys sprites based on model changes
- [ ] Input: click-to-select, swap adjacent tiles
- [ ] Your own mini Tweener (as in the prototype) **or** a deliberate
      library choice — with an ADR explaining why
- [ ] Briefly touch on sprite pooling (needed again in Stage 11)
- [ ] **Touch input** — verify swap works on a touch device, and set
      `touch-action: none` on the canvas so the browser doesn't try to
      scroll the page on a swipe. iGaming traffic is majority mobile —
      untested touch input is a real gap, not a nice-to-have.

**Definition of Done:** a full playable loop on top of the tested model
from Stage 3–4, verified on both mouse and touch input.

---

## Stage 6 — Finite State Machine for Game Flow · Middle · ~4–6 h

**Concepts:** an explicit finite state machine instead of scattered boolean flags.

- [ ] States: `Boot → Menu → Playing → Resolving → GameOver`
- [ ] Discuss why the `locked = true/false` flag from the prototype is an
      anti-pattern at scale
- [ ] Write your own typed FSM (no libraries — understand the pattern by
      hand first)

**Definition of Done:** the entire game flow is driven by an explicit state
machine, the `locked` flag is gone.

---

## Stage 7 — Configuration-Driven Design · Middle · ~5–7 h

**Concepts:** the game as data, not hardcoded values.

- [ ] `config/game-config.json` — board size, gem types, scoring rules, win
      conditions
- [ ] Runtime config validation (**Zod** fits perfectly here — a direct
      link to your NestJS/Zod experience)
- [ ] Verify: switching the board from 8×8 to 6×10 is a config-only change,
      no code touched
- [ ] **Text localization** — externalize UI strings instead of hardcoding
      them, and handle varying string lengths breaking layout (iGaming is
      inherently a multi-market business — this comes up in almost every
      real product)

**Definition of Done:** config changes the game with zero new code, and UI
strings can be swapped to a second language without touching layout code.

**Why iGaming asks about this:** UPSTARS explicitly asks for a
configuration-driven system for defining game behavior that minimizes code
duplication across projects — that's literally the language used to
describe senior-level work in this niche.

---

## Stage 8 — Polish & Game Feel · Middle · ~8–12 h

**Concepts:** "juice" — what turns a working prototype into a game that feels alive.

- [ ] Squash/stretch on swap, particles on match, optional screen shake
- [ ] Sound via Howler.js: swap/match/invalid-move, mute toggle
- [ ] Combo counter UI with escalating feedback
- [ ] **Filters** (blur, glow, color matrix) — used for win/celebration
      effects in almost every casino game
- [ ] **Particle system** (`@pixi/particle-emitter`) — confetti/spark burst
      on a match, a visible quality marker in a portfolio
- [ ] **`RenderTexture` & masks** — reveal effects, clipping, a common
      technique in casino-game UI

**Definition of Done:** the game feels alive — sound, feedback, combo
visuals, at least one filter-based effect, one particle effect, and one
mask-based reveal.

---

## Stage 9 — Asset Pipeline · Middle → Senior-track · ~4–6 h

**Concepts:** a real asset pipeline instead of textures generated on the fly.

- [ ] A real sprite atlas (TexturePacker or a free alternative) instead of
      `Graphics`-generated textures
- [ ] `PIXI.Assets` — manifest-based loading, a loading screen

**Definition of Done:** assets load from a manifest, there's a loading screen.

**Why iGaming asks about this:** "sprite sheets, texture atlases" is a
near-verbatim line from PixiJS job postings in this niche.

---

## Stage 9.5 — Stretch: Skeletal Animation & Reusable Framework · Optional · ~15–20 h

Not required to consider the project "Pro" — but closes the gap between
"one polished game" and "the kind of reusable framework thinking" that
senior iGaming job postings describe. Skip it, or come back to it after
Stage 13.

- [ ] Spine or DragonBones integration — skeletal animation for a casino
      symbol/character (not needed for match-3 gems themselves, but a
      near-constant "nice to have" in job postings for this niche)
- [ ] Generalize the config-driven core from Stage 7 to support a second,
      distinct mini-game (e.g. a simple wheel-of-fortune or slot reel),
      sharing the same engine/state separation as match-3

**Definition of Done:** a second mini-game runs on the same engine core
with minimal duplicated code, and at least one character/symbol uses
skeletal animation instead of static sprites.

---

## Stage 10 — Backend Integration · Senior-track · ~10–15 h

**Concepts:** syncing game state with a server — the reason this project is
worth doing given your Nest/Prisma background.

- [ ] A small NestJS service: `POST /score`, `GET /leaderboard`
- [ ] Prisma schema: `Player`, `Score`
- [ ] WebSocket gateway — live leaderboard updates (a direct parallel to
      your socket bus architecture in Planit, just a different domain)
- [ ] Client: wiring fetch/WebSocket into the game
- [ ] **Basic anti-cheat validation** — the server must not blindly trust a
      client-submitted score. At minimum, sanity-check the score against
      elapsed time / move count before persisting it. This is a naive,
      learning-scale version of a real concern — in iGaming specifically,
      trusting client-reported outcomes is the kind of mistake that costs
      real money, so this isn't a generic "best practice" checkbox, it's
      close to the actual domain risk.

**Definition of Done:** score survives a page reload, the leaderboard
updates live in a second open tab, and a manually-forged absurd score
(submitted directly via `curl`/Postman) gets rejected.

**Why iGaming asks about this:** SweepTech explicitly asks for integration
with backend services to handle RNG results, game state synchronization,
and persistence — the same pattern.

---

## Stage 11 — Performance & Profiling · Senior-track · ~6–9 h

**Concepts:** deliberate optimization, not "it works, ship it."

- [ ] Walk through the Chrome DevTools Performance tab on your own game
- [ ] Object pooling for tiles (reuse instead of destroy/create on every cascade)
- [ ] Awareness of texture memory
- [ ] **Memory discipline** — proper `destroy()` calls, texture GC,
      avoiding leaks across scene transitions (a common real-world bug
      source on long play sessions)
- [ ] **WebGL context loss handling** — simulate a lost context and recover
      gracefully (a genuine production case, especially on mobile browsers)
- [ ] **No-WebGL fallback** — different from context loss: some devices/
      browsers can't initialize WebGL at all. Wrap `Application` init in a
      try/catch and show a plain-language fallback message instead of a
      blank white screen.

**Definition of Done:** a note in `docs/decisions/` — before/after
profiling, with actual numbers. A simulated context loss no longer crashes
the game, and forcing WebGL to fail shows a real fallback message instead
of a blank screen.

---

## Stage 12 — CI/CD & Deployment · Senior-track · ~3–4 h

- [ ] GitHub Actions: lint + test + build on every PR
- [ ] Deploy to GitHub Pages or Vercel

**Definition of Done:** a public, playable link, a green CI badge in the README.

---

## Stage 13 — Portfolio Packaging · Pro · ~3–5 h

- [ ] README: demo gif, architecture diagram, a "what I'd do with more
      time" section
- [ ] A short write-up based on your ADRs — which decisions, and why
- [ ] Mock interview: technical questions about this codebase, like a real
      interview

**Definition of Done:** the repo is genuinely interview-ready — a history
of deliberate decisions, not a tutorial.

---

## Level legend

| Label | Meaning |
|---|---|
| Beginner | Touching the concept for the first time |
| Junior | Can apply it with guidance |
| Middle | Applies it independently, understands the trade-offs |
| Senior-track | Can explain and defend the decision at interview |
| Pro | Repo and explanation are genuinely interview-ready |
