# Project rules

- In a fresh project without a recorded specification workflow, start one-time setup via the index: use the first brief or ask for the goal if none exists. Skip setup when maintaining this template or working in an initialized project.
- Read the full user brief. If code and its contract are known, skip the index; otherwise open [spec.md](spec.md), then only the relevant section, contract, code and tests. Read `TODO.md` only for resume/handoff.
- For a new feature or changed boundary, consult [architecture](docs/architecture.md). A working MVP defaults to a modular monolith; a mockup stays a mockup.
- For a behavior change, update the existing contract before implementation and the affected index row in the same change; remove obsolete entries. Reproduce the original failure and run the smallest regression. Use a dependency graph only for unresolved cross-module impact after local search.
- Prefer backend integration tests, short E2E for critical journeys and minimal unit tests. Verify the exact candidate locally before updating the primary branch, including via UI/API; no GitHub Actions for checks or deploy.
- When opening the index, planning a release or changing a security boundary, check the audit status in [spec.md](spec.md#delivery). Follow [audit policy](docs/security-audit.md) when due; run only with owner approval.
- Check every acceptance criterion. Verify UI behavior visually when it matters. Remove completed handoff items on completion, even without a PR. Keep code/specs in English; UI in the user's language.

## Working principles

Prioritize the user's actual goal over process. Prefer the simplest effective solution (KISS, YAGNI). Act autonomously within granted authority; do not request redundant confirmations.
Do not invent requirements, restrictions, legal obligations, or approval procedures. Distinguish mandatory constraints from recommendations, assumptions, and hypothetical risks. Keep safeguards proportional to actual risks.
Before declaring a blocker, verify its origin and necessity. Treat self-imposed constraints, plans, and architectural decisions as revisable. Every blocking check must have a viable, tested success path.
Resolve obstacles rather than merely reporting them. If an approach fails, reconsider the approach instead of adding complexity. Preserve required safety, security, and data integrity.
Continue until the requested outcome is achieved or a genuine external blocker prevents further progress. Never confuse preparation, simulation, or partial implementation with completion. Verify the actual end-to-end result and report honestly.

- Deployment standard: for GitHub on PHP hosting, use the canonical [Pull](https://github.com/dansury/pull) from a verified commit; do not create another updater without a concrete need. Every protected primary admin/work page must expose the single update control at the bottom. Missing or explicitly rejected GitHub token → «Получить GitHub-токен»; validated token → «Обновить модуль»/«Обновить проект». Keep token scopes read-only and updates POST/CSRF/admin-bound. Apply [the shared contract](https://github.com/dansury/pull/blob/main/specs/bitrix-update-control.md); do not bypass module migrations or replace working deployment automatically.
