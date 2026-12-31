---
name: engineering-workflow
description: Full engineering workflow — diagnose, classify, develop, quality review, report. Use for all engineering tasks.
trigger: When working on any engineering task, feature, bug fix, or code change in this repository.
---

# Engineering Workflow

Follow these phases in order. Never skip a phase.

## Hard gates
1. Developer always hands off to quality.
2. Quality must produce qa-report.md and review.md.
3. Never declare work done without quality artifacts.
4. Never skip the quality phase.

## Phase 1 — Diagnose
When something is broken, establish where the problem is before changing code. Check: environment (server running, Docker up, database connected), configuration (env vars set, config valid), user error, then code.

## Phase 2 — Classify
- Tier 1 (bounded, obvious): go to Phase 3.
- Tier 2 (small but unclear): ask 1-2 questions about the affected work, then use the quick path without a full journey map.
- Tier 3 (new, complex, or multi-step): identify user types/roles and permissions, inventory stable-ID user journeys, then create all numbered sprints up front. Each sprint question is one independently verifiable, commit-sized feature ticket. Get explicit approval of the complete plan before development; all approved tickets are Ready, and the orchestrator sends them one at a time.

## Phase 3 — Develop
Work test-first at three levels:
- Unit tests: failing test → implement → pass. Cover edge cases.
- Feature tests: verify each acceptance criterion.
- E2E tests: simulate real user journey.

For bug fix: regression tests at each level before the fix.

## Phase 4 — Quality
1. Run all tests at all levels, record results.
2. Inspect diff for correctness, regressions, security.
3. Write `.agents/artifacts/local-test.md`.
4. Write `.agents/artifacts/qa-report.md` (PASS/FAIL/BLOCKED/PASS_WITH_NOTES).
5. Write `.agents/artifacts/review.md` (APPROVE/REQUEST CHANGES).

For each sprint question, record `YES`, `NO`, or `BLOCKED` with evidence. `YES` requires independent quality verification, passing all applicable test levels, and review `APPROVE`; a developer claim is insufficient. Preserve earlier question results and re-check any earlier behavior affected by a later change. A sprint completes only when every question is `YES`, QA is `PASS`, and review is `APPROVE`.

### Risk-triggered evidence
Trigger security review only for authentication, authorization, sessions, secrets/credentials, payments, sensitive personal data, security controls, or an untrusted-input/external-data boundary. Trigger accessibility review only for a user-facing interface, navigation, form, or interactive control. Trigger performance review for hot path, database query pattern, N+1 query risk, response-time budget, large data set processing, memory allocation, bundle size, or caching behavior. Record the trigger, change-specific checks, results, and remaining risk; security covers boundary, access control, data exposure, and safe handling, while accessibility covers keyboard path, semantic/accessible name, focus behavior, and visual readability. Performance covers the affected path, measured or estimated cost, and whether the change stays within the existing budget. Missing triggered evidence or an unresolved issue blocks QA/review; non-triggered changes need no evidence. This is not a scanner, formal compliance assessment, or a reliability or architecture review.

## Phase 5 — Report
For a standalone Tier 1/2 change, give exact test commands and URL after quality passes, then ask what to test, fix, or adjust next. For an approved Tier 3 plan, continue to the next approved ticket after QA `PASS` and review `APPROVE`, and advance sprints only after every question in the current sprint is `YES`. At the end of the approved plan, summarize the question and sprint outcomes with exact test commands and URL.
