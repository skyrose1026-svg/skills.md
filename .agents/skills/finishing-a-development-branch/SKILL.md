---
name: finishing-a-development-branch
description: When implementation and verification are complete, summarize the changes and safely hand off the branch for an authorized integration decision.
---
# Finishing a development branch

## Verify and preserve
- Confirm repo, branch, base and exact revision; inspect status/diff, including untracked and ignored work that might exist only in the workspace.
- Use verification-before-completion: run the project's appropriate available final checks and report exact results. If tests fail or essential checks are unrun, do not describe the change as production-ready. Fix in-scope regressions, or explain what remains.
- Keep all unrelated changes, user files, progress records and scratch work. Never discard a branch, clean files, reset history, force-push, remove a workspace, or delete uncommitted work just because implementation finished. A refused cleanup is evidence to preserve the workspace, not permission to override it.

## Handoff
Make a short report of completed requirements, changed files, tests, limitations, decisions, deployment considerations and deferred items. Name the branch and intended base. If Git is unavailable, describe the actual artifact and handoff rather than fabricate branch state.

If the user has already specifically authorized the applicable integration action, verify its scope and proceed. Otherwise offer the relevant choices: keep the current branch, request review through a pull request, or merge to the confirmed base when authorized. Never infer approval for push, merge, production deployment or client communication from an implementation request.

## Authorized integration
Verify remote/base status and preserve concurrent changes. Prefer non-destructive integration, follow the repository's conventions, and never force through a conflict or rejected push. Re-run the applicable checks against the merged revision and verify the actual target. If checks fail, preserve the work and report the failure; do not publish a known-broken result.

Preserve worktrees and branches by default. If the user specifically requests cleanup or discard, show precisely what would be lost, including uncommitted/ignored files and commits, and require clear confirmation before deletion. Do not clean unrelated workspaces. Report the final branch, PR or revision and what was actually verified.
