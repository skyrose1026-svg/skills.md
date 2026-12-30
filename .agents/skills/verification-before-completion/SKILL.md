---
name: verification-before-completion
description: Before claiming a change is finished, fixed, passing, or ready to hand off, obtain and report fresh evidence for the actual state.
---
# Verification before completion

Evidence before claims. Check the exact code, branch or artifact you are delivering; earlier runs on another revision are not proof.

1. Identify the acceptance criterion and the check that proves it.
2. Run the appropriate existing check after the final relevant edit, or inspect the exact artifact if the task is documentation-only.
3. Read the output and exit status or observable result. A successful build is not a passing test suite; a passing suite is not proof of an untested requirement.
4. Verify every material requirement against its check. For a bug, reproduce the original symptom before fixing it where feasible and then confirm it no longer occurs. Do not revert user work to manufacture a failing test.
5. Report what actually passed, failed, or was not run and why. Never claim all tests passed if only a subset ran. If an environment prevents verification, state the limitation and the smallest next check needed.

| Claim | Required evidence |
| --- | --- |
| Build works | Actual build on the final code succeeded |
| Tests pass | Named test command and verified exit status/results |
| Bug fixed | Original reproduction or regression check now passes |
| UI works | Relevant rendered flow, viewport, and interaction checked |
| Requirements met | Acceptance checklist checked against actual result |
| Changes landed | Read the intended branch or deployed target after update |

Run the relevant existing checks rather than adding unnecessary tooling. Where user data or permissions matter, use safe sample data and verify failure states without exposing real private information. Do not overwrite files or install tools merely to perform a check. For reviews from other agents, verify the diff and evidence yourself. Re-run checks invalidated by later edits. Before an authorized commit, integration or deployment, verify the relevant revision again.
