# Architecture for a first MVP

## Start with one working slice

- Prototype: approved UI and minimal local interactions, no production internals. Working MVP: one deployable application and, if persistence is needed, one database initially. Keep framework defaults and existing working components.
- Split by business capability, not by technical layers. Create only modules with current responsibilities. Each owns its data and rules. Other modules use a small in-process interface, not private classes or direct access to another module's tables; avoid dependency cycles.
- Prefer direct calls. Put an external provider behind a small adapter where it helps isolate a real dependency. No empty layers, module-per-table, invented plug-in platform, network hops, broker, CQRS or event sourcing by default.
- For a new boundary, answer in the existing contract or story: what does it own, who calls it, what happens on failure, and what test proves the useful scenario? Test the contract through the module entry point. Add a cheap stack-native boundary check when violations start recurring.

## Grow only on evidence

First try simpler changes inside the monolith: optimize the hot path, index queries or isolate slow work in an existing job runner. Revisit deployment boundaries only for a demonstrated bottleneck, a required isolation boundary or a real need for independent release. Compare cost of staying together versus extraction; record a short decision in the existing BMAD or Spec Kit workflow. No new architecture document for routine edits.

## Optional impact graph

Start with the index and targeted search (`rg` or equivalent). Use a graph only when a shared contract, provider or data flow changes and callers or relevant tests remain unclear. [code-review-graph](https://github.com/tirth8205/code-review-graph) is an optional local tool: build on demand, refresh from code changes only when needed, and request a compact one- or two-hop result. Confirm dynamic references in source and run the nearest boundary/regression tests. Do not commit the graph or require it at startup, in hooks, CI or production.

## Optional architecture skills

- **Default for designing a tricky boundary:** Matt Pocock's [codebase-design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md). Prefer an interface that hides real complexity and is the same surface callers and tests use.
- **For an existing, tangled codebase:** [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md). Use for a targeted architecture review, not to scaffold an MVP.
- **For a consequential trade-off:** [architectural-principles](https://github.com/Aaronontheweb/architecture-assessment/blob/master/skills/architectural-principles/SKILL.md) as a review checklist. [architecture-designer](https://github.com/Jeffallan/claude-skills/blob/main/skills/architecture-designer/SKILL.md) is a broader alternative when comparing several viable system shapes; do not stack both on routine work.
- **Reference, not an agent skill or an MVP starter:** [Modular Monolith with DDD](https://github.com/kgrzybek/modular-monolith-with-ddd), especially the dependency and boundary tests. Do not copy its full .NET architecture.

Read only the relevant skill on demand. No package install, auto-loading or extra artifact is required.
