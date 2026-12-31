---
name: solution-design
description: Use when translating approved requirements into a solution design, architecture fit, risks, and test strategy.
---

# Solution Design

For full project planning, design a simple solution consistent with the complete approved actor/role map and user journeys. In `plan.md`, group journey questions into all numbered, sequential sprints, show dependencies and risks, and describe only the stack, interfaces, data implications, and implementation needed across those sprints. Each question must map to one independently verifiable feature ticket. Include a proportionate test strategy for each question: unit tests for isolated logic, feature tests for acceptance criteria, and end-to-end tests for user-observable journeys, including failure paths. For Tier 2 quick scope, plan only the affected journey or acceptance criterion. For a bug fix, plan regression tests at all applicable levels before the fix. Keep ideas outside the approved journey map short and non-binding. Do not add infrastructure, services, abstractions, or modules unless required. Escalate unresolved irreversible, security, cost, privacy, or credential decisions.
