# MF Friendly Web Kit

Agent guidance, design tokens, and copy-paste snippets for implementing the MF Friendly Web design system.

## What This Repo Is For

- Give implementation partners a fast path to Friendly Web-aligned output
- Prioritize AI agent alignment in low-governance environments like experiments, merchandising tools, and embedded surfaces
- Reduce design drift by centering implementation around the documented Rhythm system instead of one-off visual interpretation

## Implementation Kit

The implementation kit centers on the Friendly design-system reference and the materials that help people or agents produce compliant implementation quickly.

- [`implementation-kit/mf-design-system-reference.md`](./implementation-kit/mf-design-system-reference.md): source-backed design-system contract for Friendly Web tokens, components, and implementation rules
- [`implementation-kit/styles/`](./implementation-kit/styles/): shared CSS token and baseline style files
- [`implementation-kit/prompts/`](./implementation-kit/prompts/agent-prompts.md): starter prompts for codegen agents
- [`implementation-kit/snippets/`](./implementation-kit/snippets/README.md): copy-paste UI patterns for low-governance implementation environments
- [`AGENTS.md`](./AGENTS.md): repo-wide agent guidance for staying inside Friendly constraints

## Operating Principles

- Prefer semantic tokens over primitive values
- Prefer documented components over bespoke constructions
- Avoid arbitrary values and one-off visual solutions
- Treat Figma and the token export as the source of truth and this repo as the easiest path to compliant implementation

## First Targets

- Buttons
- Cards
- Promo blocks
- Section shells
- Product merchandising patterns
