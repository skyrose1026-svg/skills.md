---
name: systematic-debugging
description: Investigate a reproducible bug, failing test or unexpected behavior before proposing a fix; isolate its root cause, test one hypothesis at a time, and verify the targeted result.
---

# Systematic debugging

Adapted from obra/superpowers for focused web development without required sibling skills or external scripts.

## Root cause
- Read the exact error and observed user flow. Reproduce with a minimal case; record expected versus actual behavior. Inspect recent changes, stack traces, browser console and network requests as applicable.
- Trace the affected data or event from input through state, API/storage and rendering. Compare with a working path. Instrument only the boundary that needs evidence, without logging secrets or personal data.

## Hypothesis
- State one specific hypothesis grounded in the observed evidence. Test the smallest reversible change or a failing regression test. Change one variable at a time.
- If the hypothesis fails, revert temporary diagnostics where safe and investigate again; don't pile unrelated fixes on top of one another. When repeated attempts point to a shared architectural issue, explain it before undertaking a broad rewrite.

## Fix and verify
- Repair the cause, not merely the error message. Preserve unrelated behavior. Re-run the initial reproduction and relevant existing tests; verify the actual entry point. Use an automated regression test where the current project can support it.
- If a new test tool or dependency would help, request approval rather than installing it automatically. Do not claim a bug is fixed if the real flow could not be checked.
- Report the cause, fix, files changed, verification evidence and remaining limitations.

This standalone adaptation intentionally excludes upstream executable helpers and mandatory sibling skill invocations. See SOURCE.md and LICENSE.txt.
