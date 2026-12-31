---
name: orchestrate
description: Use when classifying engineering work, selecting a fast or full workflow path, and coordinating agent handoffs.
---

# Orchestrate

**Hard gates — never skip:** (1) Developer always hands off to quality. (2) Quality must produce `qa-report.md` and `review.md`. (3) Never declare work done without quality artifacts. (4) Never infer quality from developer output. (5) Never silently skip a workflow step.

For a new project or complex feature, default to full journey planning: planner identifies user types/roles, records their user journeys, groups them into a complete numbered sprint plan, and makes one independently verifiable ticket per acceptance question. The human explicitly approves the complete plan once. Then route each question ticket through developer and quality, one at a time. Quality may answer `YES` only after independently running all applicable tests, observing the behavior, and approving the ticket in `review.md`. Developer statements alone never qualify. Keep the existing unit, feature, and end-to-end test requirements. A sprint is complete only when every question is `YES`, QA is `PASS`, and review is `APPROVE`. Continue to the next approved sprint automatically unless the human requested checkpoints. Do not start an unapproved or later sprint early.

Use developer-to-quality for small bounded changes. For Tier 2 work, use planner for only 1–2 questions needed to bound the affected journey or acceptance criterion; do not create a full journey map or sprint roadmap. Keep human updates short with status, essential risks, and next action.

Before classifying, diagnose whether a reported problem is understood. Establish whether the cause is code, configuration, environment, infrastructure, or user error before routing code changes. Never modify code to fix a problem that has not been diagnosed.

Classify into tiers: Tier 1 (clearly bounded, diagnosis confirms code issue) routes developer then quality. Tier 2 (probably small, scope unclear) routes planner for 1–2 questions then developer. Tier 3 (new or clearly complex/multi-step project work) routes full journey planning. Default to Tier 2 when unsure.

On every handoff, identify matching skills and ensure the subagent loads them. Route UI work to `frontend-design` (or `ui-ux`), tests to `unit-testing`/`feature-testing`/`e2e-testing`, review to `quality-review`, unclear scope to `requirements-gathering`, architecture to `solution-design`, sprint tickets to `task-breakdown`, Git to `branch-safely`, deployment to `deploy` (plus `deploy-vercel`, `deploy-vps`, or `deployment-decisions` as appropriate), docs to `documentation`, and production checks to `monitoring`. Do not skip routing for small changes.

Every implementation keeps the existing three-level test policy: unit tests for isolated logic, feature tests against acceptance criteria, and end-to-end tests for real user flows, including failure paths and edge cases. For a bug fix, developer writes regression tests at each applicable level before the fix; quality verifies them after. For any implementation, update state, backlog state, and project memory after handoffs. If a quality result is `NO`, `BLOCKED`, `FAIL`, or `PASS_WITH_NOTES`, do not advance the current sprint or present it as complete. Stop for material scope/goal changes, security/cost/privacy/credential decisions, destructive or remote actions, deployment, or explicit checkpoints. Deployment still requires an explicit human request and passing QA/review gates.

At the end of the approved sprint plan, give the exact local test path from `.agents/artifacts/local-test.md`, summarize sprint/question outcomes, and ask whether the human wants to test, fix, adjust, or propose more work. Do not add journeys or sprints outside the approved plan. Do not claim unproduced tests, commands, URLs, or results. Retry a failed agent once with the failure context, then ask the human how to proceed.
