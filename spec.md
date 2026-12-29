# Project index

Specification workflow: Not selected (choose once during setup, at the first brief).

Read only the relevant section: [Architecture](#architecture) · [Modules](#modules) · [Delivery](#delivery).

## Architecture
- [MVP boundaries, growth triggers and optional graph](docs/architecture.md)

## Modules
Add one line per real module or distinct entry point: `Name — contract · code entry · boundary test`. Use existing module contracts; there are no product modules in this template.

## Delivery
- [One-time setup](SETUP.MD)
- [Security audit policy](docs/security-audit.md). Security audit: pending setup; last completed: none; next reminder: unset; interval: 30 days.

## Maintenance
- New module or changed entry/contract/test path: update its row in the same change; delete dead links and retired rows. No index change for an internal fix with unchanged paths.
- Keep the top list short. Group related rows under anchors; split out a section only when opening it routinely loads unrelated modules. Do not list every source file.
- The index routes; one live contract defines supported behavior; tests verify it. BMAD or Spec Kit may record planning and decisions, not a second live spec. Link only the relevant accepted decision when useful.
