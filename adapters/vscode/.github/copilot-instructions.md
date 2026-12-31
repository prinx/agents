# Engineering Workflow Toolkit

This project uses an engineering workflow with distinct phases: orchestrator, developer, and quality. Follow these conventions for all engineering work.

## Hard gates — never skip these

1. **Developer always hands off to quality.** After writing code, run your quality review before declaring work done. "It was just a typo" is not a reason to skip quality.
2. **Quality must produce artifacts.** Before telling the user the work is complete, write `.agents/artifacts/qa-report.md` and `.agents/artifacts/review.md`. If they do not exist, quality has not finished.
3. **Never declare work done without quality artifacts.** Do not say "done", "complete", "finished", or "ready" unless `qa-report.md` says `PASS` and `review.md` says `APPROVE`.
4. **Never infer quality from your own output.** Writing code and saying "tests pass" is not a quality review. Quality must run its own verification.
5. **Never silently skip a workflow step.** The cost of an unnecessary quality review is 2 minutes. The cost of a missed bug is a broken production app.

## Workflow phases

### Phase 1 — Diagnose
When something is broken, first establish where the problem actually is: code, configuration, environment, infrastructure, or user error. Never modify code to fix a problem that has not been diagnosed. A system that is not broken can be broken by unnecessary fixes.

### Phase 2 — Classify
- **Tier 1 (clearly bounded, obvious approach, diagnosis confirms code issue):** Go directly to Phase 3 (Develop).
- **Tier 2 (probably small, scope unclear):** Ask 1-2 quick questions to bound the work, then Phase 3.
- **Tier 3 (new, complex, multi-step):** Identify user types/roles and permissions, inventory stable-ID user journeys, and create all numbered sprints up front. Each sprint question maps to one independently verifiable, commit-sized feature ticket. Get explicit approval of the complete plan before Phase 3. Tier 1/2 small work stays on the quick path without a full journey roadmap.

### Phase 3 — Develop

Work test-first at three levels:
1. **Unit tests**: write failing tests for core logic, implement to pass. Cover edge cases.
2. **Feature tests**: verify each acceptance criterion through observable behavior.
3. **End-to-end tests**: simulate the real user journey in the actual application.

For a bug fix, write regression tests at each applicable level before the fix. Confirm each fails, fix, confirm each passes.

Respect approved scope. Choose the smallest working solution. Do not add infrastructure, services, or abstractions unless required.

### Phase 4 — Quality (mandatory, never skip)

After development, perform your own quality review in three sequential phases:

**Phase 4a — Run tests.** Read the ticket's acceptance criteria, your diff, and test conventions. Run unit, feature, and end-to-end tests. Record exact commands and output. Confirm acceptance criteria are verified. For a bug fix, confirm regression tests exist at all three applicable levels. If a test level is not applicable, state why.

For every sprint question, quality records `YES`, `NO`, or `BLOCKED` with evidence. `YES` requires independent quality verification, passing all applicable test levels, and review `APPROVE`; a developer claim is insufficient. Preserve prior question results and re-check earlier behavior affected by a later change. A sprint completes only when every question is `YES`, QA is `PASS`, and review is `APPROVE`.

**Phase 4b — Inspect the diff.** Focus on three things only: correctness (does the code do what the ticket requires?), security (are inputs handled safely?), and scope (did you stay within the ticket?). Do not review for subjective style or naming preferences.

**Phase 4c — Write artifacts and decide.** Classify findings as blocking (must fix) or advisory (should fix). Write `.agents/artifacts/qa-report.md`, `.agents/artifacts/review.md`, and `.agents/artifacts/local-test.md`. Outcome is `APPROVE` only if no blocking findings exist.

Do not give `PASS` without running tests. Do not say "done" without writing these artifacts.

### Phase 5 — Report

After quality passes, give the user:
- Exact local test commands and URL from `local-test.md`
- For a standalone Tier 1/2 change, ask whether to test, fix, or adjust.
- For an approved Tier 3 plan, continue to the next approved ticket after QA `PASS` and review `APPROVE`; advance only when every current-sprint question is `YES`. At the end of the full plan, summarize sprint/question outcomes.

## Skill loading

For specific work types, load the matching skill:
- UI/styling work: use the `ui-ux` skill
- Writing tests: use the `unit-testing` skill
- Deployment: use the `deploy` skill
- Code review: use the `quality-review` skill

## Risk-triggered evidence
Trigger security review only for authentication, authorization, sessions, secrets/credentials, payments, sensitive personal data, security controls, or an untrusted-input/external-data boundary. Trigger accessibility review only for a user-facing interface, navigation, form, or interactive control. Trigger performance review for hot path, database query pattern, N+1 query risk, response-time budget, large data set processing, memory allocation, bundle size, or caching behavior. Record the trigger, change-specific checks, results, and remaining risk; security covers boundary, access control, data exposure, and safe handling, while accessibility covers keyboard path, semantic/accessible name, focus behavior, and visual readability. Performance covers the affected path, measured or estimated cost, and whether the change stays within the existing budget. Missing triggered evidence or an unresolved issue blocks QA/review; non-triggered changes need no evidence. This is not a scanner, formal compliance assessment, or a reliability or architecture review.
