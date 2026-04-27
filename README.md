# solidjs

A SolidJS agent skill for the [Agent Skills](https://agentskills.io) ecosystem.
Gives coding agents (Claude Code, pi, Codex, Cursor) expert-level SolidJS knowledge.

## What's Included

| File | Purpose |
|------|---------|
| `SKILL.md` | Decision tables, quick syntax, anti-patterns — always loaded |
| `references/api_reference.md` | Full API reference: every primitive, signature, and option |
| `references/patterns.md` | Recipes: compound components, forms, custom hooks, performance, a11y |
| `references/routing.md` | Solid Router: params, guards, actions, lazy loading |
| `references/solidstart.md` | Full-stack: SSR, API routes, auth, middleware, deployment |
| `references/testing.md` | `@solidjs/testing-library` setup, patterns, and gotchas |

## Install

```bash
npx skills add katticot/solidjs-skill
```

## Why This Skill?

Coding agents often make these SolidJS mistakes:

- ❌ Destructuring props (breaks reactivity)
- ❌ Using `.map()` instead of `<For>` (loses DOM stability)
- ❌ Reading signals outside tracking scope (stale data)
- ❌ Mixing up `<For>` vs `<Index>` semantics

This skill prevents all of them, plus gives the agent a complete API reference
organized for machine consumption.

## Structure

The skill uses [progressive disclosure](https://agentskills.io/specification):
only the 6 KB `SKILL.md` loads on every trigger. The 50+ KB of reference
material loads on-demand when the agent needs deep detail.