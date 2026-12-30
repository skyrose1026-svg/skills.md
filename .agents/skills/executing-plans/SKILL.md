---
name: executing-plans
description: Execute an approved multi-step implementation plan in the current session with scoped changes, test evidence, and a resumable progress record.
---
# Executing plans

Keep the approved specification authoritative. Work inline by default to avoid repeatedly loading the full project into new agent contexts. Do not dispatch agents unless authorized and useful. Reuse existing project tools and patterns.

## Before editing
- Confirm the correct repository, branch, baseline revision, working tree and applicable instructions. Preserve unrelated or uncommitted user work. Use an isolated branch if available and consistent with project instructions; do not commit, push or publish without the applicable authorization.
- Read the plan, specification, and relevant interfaces; resolve contradictions and dependencies before implementation. Identify which tests/builds exist. If the target is not accessible, report that blocker rather than create an unrelated repo.
- Use the existing project progress record, or a private, task-scoped record in the project's approved documentation location. Do not include credentials, personal data or private client material in public files.
- If resuming, confirm the progress record against the actual diff, current branch and tests. Resume the first unfinished task, not the start of the plan.

## Task loop
1. Select the next approved task. Note its expected behavior, files/interfaces, tests and dependency on earlier tasks.
2. For behavior changes, write a focused failing test or reproducible check first where feasible. Run and inspect it; confirm the failure is the intended one. If this is a documentation or visual-only change, use the appropriate observable acceptance check instead.
3. Implement the smallest complete change using the existing stack. Apply ponytail for simplicity and systematic-debugging if actual behavior contradicts the plan. Never hide errors, weaken tests or remove functionality just to get a passing result.
4. Run the focused check again, then affected regression checks. Read actual results; if a check cannot run, record why and the unverified behavior. Fix owned failures within scope.
5. Mark only verified tasks complete. Record changed paths, evidence, baseline and current revision/diff, unresolved items and any departures from the plan. Keep logs concise; do not write secrets or unnecessary copies of test output. Commit only when explicitly authorized.
6. Proceed to the next task unless a material scope change, security risk, external side effect or consequential ambiguity requires approval.

## Final review
Review the overall diff against the approved requirements and test each relevant failure mode: edge inputs, error states, accessibility, data preservation, privacy/security and integration as applicable. Use a separate review pass; an independent reviewer is optional when explicitly authorized, and never claim independent review if none occurred. Fix in-scope significant findings, rerun affected checks and the available final suite; list deferred items. Use verification-before-completion for the final evidence gate, then finishing-a-development-branch when integration is relevant. Preserve the progress record and all unrelated work.
