# Project rules

- A fresh project’s first brief requires a one-time workflow choice. Follow setup via the index if no choice is recorded; do not run project setup when maintaining this template itself.
- Read the full user brief. If code and its contract are known, skip the index; otherwise open [spec.md](spec.md), then only the relevant section, contract, code and tests. Read `TODO.md` only for resume/handoff.
- For a new feature or changed boundary, consult [architecture](docs/architecture.md). A working MVP defaults to a modular monolith; a mockup stays a mockup.
- For a behavior change, update the existing contract before implementation and the affected index row in the same change; remove obsolete entries. Reproduce the original failure and run the smallest regression. Use a dependency graph only for unresolved cross-module impact after local search.
- Prefer backend integration tests, short E2E for critical journeys and minimal unit tests. Verify the exact candidate locally before updating the primary branch, including via UI/API; no GitHub Actions for checks or deploy.
- Check every acceptance criterion. Verify UI behavior visually when it matters. Remove completed handoff items on completion, even without a PR. Keep code/specs in English; UI in the user's language.
