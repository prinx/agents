# Engineering Workflow Toolkit

This project uses an engineering workflow with distinct phases. Follow the conventions in `.github/copilot-instructions.md` for all engineering work.

## Quick reference

- **Hard gates**: developer always hands off to quality; quality must produce qa-report.md and review.md; never declare done without quality artifacts.
- **Three-tier routing**: Tier 1 (bounded) → develop. Tier 2 (unclear) → ask questions. Tier 3 (complex) → plan first.
- **Three-level testing**: unit tests, feature tests, end-to-end tests. Bug fixes require regression tests at all applicable levels.
- **Quality phases**: run tests → inspect diff (correctness, security, scope) → write artifacts with blocking/advisory findings.
- **Journey-first for full plans**: approve the complete user-role and journey map with all numbered sprints once, then execute approved question tickets sequentially through developer and QA. Small fixes keep the quick path.
- **Risk-triggered evidence only**: security triggers are authentication, authorization, sessions, secrets/credentials, payments, sensitive personal data, security controls, or an untrusted-input/external-data boundary; accessibility triggers are a user-facing interface, navigation, form, or interactive control. Performance triggers are hot path, database query pattern, N+1 query risk, response-time budget, large data set processing, memory allocation, bundle size, or caching behavior. Record the trigger, change-specific checks, results, and remaining risk. Performance covers the affected path, measured or estimated cost, and whether the change stays within the existing budget. Missing triggered evidence or an unresolved issue blocks QA/review; non-triggered changes need no evidence. This is not a scanner, formal compliance assessment, or a reliability or architecture review.
