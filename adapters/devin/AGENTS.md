# Engineering Workflow Toolkit

This project uses an engineering workflow with distinct phases: orchestrator, developer, and quality. Follow these conventions for all engineering work.

## Hard gates — never skip these

1. **Developer always hands off to quality.** After writing code, run your quality review before declaring work done. "It was just a typo" is not a reason to skip quality.
2. **Quality must produce artifacts.** Before telling the user the work is complete, write `.agents/artifacts/qa-report.md` and `.agents/artifacts/review.md`. If they do not exist, quality has not finished.
3. **Never declare work done without quality artifacts.** Do not say "done", "complete", "finished", or "ready" unless `qa-report.md` says `PASS` and `review.md` says `APPROVE`.
4. **Never infer quality from your own output.** Writing code and saying "tests pass" is not a quality review. Quality must run its own verification.
5. **Never silently skip a workflow step.** The cost of an unnecessary quality review is 2 minutes. The cost of a missed bug is a broken production app.

## Workflow

### Phase 1 — Diagnose
When something is broken, first establish where the problem actually is: code, configuration, environment, infrastructure, or user error. Never modify code to fix a problem that has not been diagnosed.

### Phase 2 — Classify
- **Tier 1 (clearly bounded, obvious approach):** Go directly to development.
- **Tier 2 (probably small, scope unclear):** Ask 1-2 quick questions first.
- **Tier 3 (new or complex/multi-step):** Planner identifies user types/roles and permissions, inventories stable-ID journeys, and creates all numbered sprints with one testable question ticket per feature. Get explicit approval of the complete plan before development. Tier 1/2 small work stays on the quick path without a full journey roadmap.

### Phase 3 — Develop
Work test-first at three levels:
1. **Unit tests**: write failing tests for core logic, implement to pass. Cover edge cases.
2. **Feature tests**: verify each acceptance criterion through observable behavior.
3. **End-to-end tests**: simulate the real user journey in the actual application.

For a bug fix, write regression tests at each applicable level before the fix.

### Phase 4 — Quality (mandatory)

Three sequential phases. Do not skip a phase.

**Phase 4a — Run tests.** Read sprint/ticket/journey IDs and the exact acceptance question, the diff, and test conventions. Run applicable unit, feature, and end-to-end tests. Record exact commands and output. Confirm acceptance criteria are verified. For a bug fix, confirm regression tests exist at all applicable levels. If a level is not applicable, state why.

For every sprint question, quality records `YES`, `NO`, or `BLOCKED` with evidence. `YES` requires quality to independently verify the behavior, pass all applicable test levels, and approve the ticket in `review.md`. A developer claim is not enough. A sprint completes only when every question is `YES`, QA is `PASS`, and review is `APPROVE`.

**Phase 4b — Inspect the diff.** Focus on three things only: correctness (does the code do what the ticket requires?), security (are inputs handled safely?), and scope (did you stay within the ticket?). Do not review for subjective style or naming preferences.

**Phase 4c — Write artifacts and decide.** Classify findings as blocking (must fix) or advisory (should fix). Write `.agents/artifacts/qa-report.md`, `.agents/artifacts/review.md`, and `.agents/artifacts/local-test.md`. Outcome is `APPROVE` only if no blocking findings exist.

### Phase 5 — Report
For a standalone Tier 1/2 change, after quality passes give exact local test commands and URL, then ask what to test, fix, or adjust next. For an approved Tier 3 plan, continue to the next approved ticket after each ticket gets QA `PASS` and review `APPROVE`; continue into the next numbered sprint only after every question in the current sprint is `YES`. At the end of the approved plan, summarize the question and sprint outcomes and give exact local test commands and URL.

## Commands
- Install: (check package.json or equivalent)
- Test: (check package.json scripts)
- Build: (check package.json scripts)
- Dev server: (check package.json scripts)

## Conventions
- Respect existing code patterns and naming
- Choose the smallest working solution
- Do not add infrastructure or abstractions unless required
- Deployment requires explicit human request

## Risk-triggered evidence
Trigger security review only for authentication, authorization, sessions, secrets/credentials, payments, sensitive personal data, security controls, or an untrusted-input/external-data boundary. Trigger accessibility review only for a user-facing interface, navigation, form, or interactive control. Trigger performance review for hot path, database query pattern, N+1 query risk, response-time budget, large data set processing, memory allocation, bundle size, or caching behavior. Record the trigger, change-specific checks, results, and remaining risk; security covers boundary, access control, data exposure, and safe handling, while accessibility covers keyboard path, semantic/accessible name, focus behavior, and visual readability. Performance covers the affected path, measured or estimated cost, and whether the change stays within the existing budget. Missing triggered evidence or an unresolved issue blocks QA/review; non-triggered changes need no evidence. This is not a scanner, formal compliance assessment, or a reliability or architecture review.
