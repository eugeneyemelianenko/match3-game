# ADR-0000: Architecture Decision Record format

## Status
Accepted

## Context
Every non-trivial architectural decision in this project gets its own ADR
file: `docs/decisions/NNNN-short-title.md`. The point isn't "memory" — it's
being able to honestly explain "why this way" at an interview six months
from now, once the details have faded.

## Format
- **Status** — Proposed / Accepted / Rejected / Superseded (by what)
- **Context** — what problem or fork in the road prompted this
- **Decision** — what was chosen
- **Consequences** — what it buys you and what it costs (there's no
  decision without a trade-off)

## Decision
Use this format for every decision from Stage 5 onward (e.g.: tween
approach, hand-rolled FSM vs a library, game-config structure, etc.). Skip
ADRs for trivial things (variable naming, import order) — only decisions
that had real alternatives.

## Consequences
A bit more writing in the moment, but the payoff is a repository that
tells the story of its decisions, not just the final code with no
explanation attached.
