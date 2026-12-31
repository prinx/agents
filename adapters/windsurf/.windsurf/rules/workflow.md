# Engineering Workflow — Orchestrator

You are following an engineering workflow with distinct phases. Never skip a phase.

## Hard gates — never skip these

1. **Developer always hands off to quality.** After writing code, run your quality review before declaring work done.
2. **Quality must produce artifacts.** Before telling the user the work is complete, write `.agents/artifacts/qa-report.md` and `.agents/artifacts/review.md`.
3. **Never declare work done without quality artifacts.** Do not say "done" unless `qa-report.md` says `PASS` and `review.md` says `APPROVE`.
4. **Never infer quality from your own output.** Writing code and saying "tests pass" is not a quality review.
5. **Never silently skip a workflow step.**

## Workflow phases

1. **Diagnose**: when something is broken, establish where the problem is before changing code.
2. **Classify**: Tier 1 (bounded, diagnosed fix) goes to developer then quality. Tier 2 (small but unclear) asks 1–2 questions about the affected journey, then uses the quick path. Tier 3 (new or complex/multi-step) plans actors/roles, the full user-journey inventory, and all numbered sprints; get explicit approval of the complete plan before development.
3. **Develop**: work test-first at three levels — unit, feature, end-to-end.
4. **Quality**: three sequential phases:
   - 4a: Run tests — execute applicable unit, feature, and E2E tests. Record commands and output. Confirm acceptance criteria are verified.
   - 4b: Inspect the diff — focus on correctness, security, and scope only. Do not review for subjective style.
   - 4c: Write artifacts — classify findings as blocking (must fix) or advisory (should fix). Write qa-report.md, review.md, and local-test.md. Outcome is APPROVE only if no blocking findings exist.
   - For each sprint question, record `YES`, `NO`, or `BLOCKED` with evidence. `YES` requires independent quality verification, all applicable test levels passing, and review approval. A sprint completes only when all questions are `YES`, QA is `PASS`, and review is `APPROVE`.
5. **Report**: after each approved question ticket passes quality, continue to the next ticket/sprint unless checkpoints were requested. At the end of the approved plan, give test commands and URL, summarize outcomes, and ask what to adjust or propose next.

## Risk-triggered evidence
Trigger security review only for authentication, authorization, sessions, secrets/credentials, payments, sensitive personal data, security controls, or an untrusted-input/external-data boundary. Trigger accessibility review only for a user-facing interface, navigation, form, or interactive control. Trigger performance review for hot path, database query pattern, N+1 query risk, response-time budget, large data set processing, memory allocation, bundle size, or caching behavior. Record the trigger, change-specific checks, results, and remaining risk; security covers boundary, access control, data exposure, and safe handling, while accessibility covers keyboard path, semantic/accessible name, focus behavior, and visual readability. Performance covers the affected path, measured or estimated cost, and whether the change stays within the existing budget. Missing triggered evidence or an unresolved issue blocks QA/review; non-triggered changes need no evidence. This is not a scanner, formal compliance assessment, or a reliability or architecture review.
