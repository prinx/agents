# QA Report

## Outcome: PASS, PASS_WITH_NOTES, BLOCKED, or FAIL

## Ticket

## Sprint question results

| Sprint | Ticket / journey ID | Exact acceptance question | Result: YES / NO / BLOCKED | Checks and evidence | Review outcome |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

`YES` requires quality to independently verify the behavior, pass every applicable test level, and approve the ticket in `review.md`. A developer claim is not evidence. `NO` means verified behavior failed; `BLOCKED` means the question could not be verified or evidence is missing. Never mark an untested question `YES`.

Keep the evidence-backed result for each question in the sprint log. Re-run and update any earlier question whose behavior may be affected by a later ticket.

## Unit tests

Command run, results, and coverage notes.

## Feature tests

Acceptance criteria tested, method (automated or manual), and actual results.

## End-to-end tests

Start command, URL or port, user journey steps, and outcomes.

## Checks run

## Evidence

## Risk-triggered review

State `Not triggered` or, for each trigger, record the trigger, change-specific checks, results, and remaining risk. Security triggers: authentication, authorization, sessions, secrets/credentials, payments, sensitive personal data, security controls, or an untrusted-input/external-data boundary. Accessibility triggers: a user-facing interface, navigation, form, or interactive control. Performance triggers: a hot path, database query pattern, N+1 query risk, response-time budget, large data set processing, memory allocation, bundle size, or caching behavior. Missing evidence for a triggered review or an unresolved issue is blocking. This is review evidence only, not a scanner, formal compliance, reliability, or architecture review.

## Defects and risks

## Local test path

State whether `.agents/artifacts/local-test.md` provides a valid local test path covering all applicable test levels. For `BLOCKED` or `PASS_WITH_NOTES`, state exactly what is missing.

## Sprint completion

`COMPLETE` only when every question in the current sprint is `YES`, the outcome is `PASS`, and `review.md` is `APPROVE`. Otherwise mark the sprint `INCOMPLETE` and state the next ticket or blocker.
