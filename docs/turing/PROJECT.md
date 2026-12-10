# Turing Enhanced — Atomic Chat integration

Master project roadmap and status live in [juulius/atomic-engine](https://github.com/juulius/atomic-engine/tree/turing-enhanced/docs/turing). Read [roadmap](https://github.com/juulius/atomic-engine/blob/turing-enhanced/docs/turing/ROADMAP.md), [live status](https://github.com/juulius/atomic-engine/blob/turing-enhanced/docs/turing/STATUS.md), [development workflow](https://github.com/juulius/atomic-engine/blob/turing-enhanced/docs/turing/DEVELOPMENT.md) and [benchmarks](https://github.com/juulius/atomic-engine/blob/turing-enhanced/docs/turing/BENCHMARKS.md) before touching code. Do not duplicate the master roadmap here.

## Scope
- Keep main a clean mirror of AtomicBot-ai/Atomic-Chat; turing-enhanced is the fork integration branch, with focused PRs from task branches. No direct main changes.
- P1: see [engine CI/sync audit and activation checklist](https://github.com/juulius/atomic-engine/blob/turing-enhanced/docs/turing/CI_SYNC.md) (available after the engine PR merges). Static inventory completed; new sync workflow awaits review and actual runs. Keep inherited release, linux-repo, msstore and warm-cache workflows disabled initially. Do not run untrusted code on persistent local runners.
- Enable native Automatically delete head branches; preserve main and turing-enhanced, use temporary sync branches and merge commits for upstream ancestry. Review closed-unmerged branches before removal.
- P7: after verified native Atomic Engine SM75 builds and API contract, first test an existing local OpenAI-compatible provider/endpoint. Add native integration only if necessary. Keep native Atomic Engine distinct from the TurboQuant and stock llama.cpp providers.
- Preserve existing UI, backend gating, legacy migrations, stable APIs, provider defaults, and upstream agent rules. No unsupported performance or compatibility claims. Use explicit capability detection and pinned engine version/checksum when packaging is necessary.
- Do not redistribute model weights or use upstream signing credentials. Document rollback, user opt-in and clean-install validation before release.
- Record UI architecture decisions following upstream docs/decisions conventions, and link engine task and exact engine revision in every related PR.

## Local status (2026-12-10)
Bootstrap documentation and static workflow inventory completed; turing-enhanced created from main. Sync workflow submitted for review, not activated or executed. Native engine integration is not implemented or validated. No app build, test, workflow activation or release has been performed. Current action is P1 upstream sync and workflow audit; P7 integration waits for engine validation. Update this section and the master status when this repository changes.

## AI handoff
Read root AGENTS.md first and the master workflow above. Check current branches, open PRs/issues and dependency gates. Select one unblocked task, record the scope, implement in a focused PR, review and validate the exact SHA; explicitly record passed/failed/not run and next action. Update this status and link the master issue. Keep all upstream instructions intact. No speculative refactor or automatic release. Owner reviews merges.
