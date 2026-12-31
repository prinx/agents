# Workflow State

## Current request

## Selected path

## Delivery mode

Default: sequential delivery of the approved numbered journey sprints. Record guided/checkpointed or autonomous modes only when explicitly requested.

## Approved journey plan

Record plan approval and the total numbered sprint count.

## Current sprint, question ticket, and owner

## Handoffs and approvals

## Completed sprint questions and sprints

Log every quality-verified question result and completed sprint here. Keep entries compact. The orchestrator owns this state.

For each question, record:
- **Sprint / ticket / journey ID** and exact acceptance question
- **QA result**: YES, NO, or BLOCKED with evidence reference
- **Review**: APPROVE or REQUEST CHANGES
- **Dependencies and known issues**
- **Sprint outcome**: COMPLETE only when every question is YES, QA is PASS, and review is APPROVE

Example:
```
### Sprint 01 — Account access
- `S01-01` / `NU-AUTH-01`: YES — evidence: qa-report.md
- `S01-02` / `NU-AUTH-02`: YES — evidence: qa-report.md
- Sprint: COMPLETE — QA PASS, review APPROVE
```

## Context window

When starting a new sprint, the orchestrator reads the approved plan and the last 2-3 completed sprint/question entries. This provides continuity:
- What decisions were made that affect the new feature?
- What known issues might interact with the new feature?
- What dependencies exist?

Keep the context window short — 2-3 features is enough. Older features stay in the log for reference but are not actively loaded.

## Next action

At completion of all approved sprints, record the user's choice: test, fix, adjust, or propose more work. Within the approved plan, continue to the next sprint after quality passes unless the human requested checkpoints.
