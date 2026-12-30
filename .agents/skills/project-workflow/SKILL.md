---
name: project-workflow
description: Start, resume, plan, implement, or polish a website, web app, or software project using a repeatable low-overhead workflow with targeted skills, user-approved design, evidence and a resumable progress record. Use for multi-step projects and substantial features; skip heavy stages for routine edits.
---
# Project workflow

Use this as a routing skill, not a reason to load every other skill. Applicable AGENTS.md, the user's current request, approved brief and real repository state govern. Existing project conventions take priority. This workflow is instructions, not an unattended service.

## 0. Choose the mode
- **Kickoff or major feature:** full stages below; reuse previous verified material.
- **Resume:** read the existing brief, plan and progress; inspect current changes and run a focused baseline check. Continue the next unfinished phase. Do not restart research.
- **Quick fix:** inspect/reproduce, make targeted change, verify and record; no market research, mockups or elaborate plan unless needed. Use ponytail and systematic-debugging as relevant.
- **Review-only / plan-only:** deliver findings or the reviewed plan/prompt; never implement just because the workflow contains a build stage.

## 1. Intake and baseline
At the beginning of a coding session, confirm target repo/branch and current revision, applicable instructions, stack, constraints, status/diff, known bugs and previous progress. Perform a bounded audit of affected modules, existing checks and security/data risks. On a new project or unfamiliar feature, inspect architecture and actual documentation. Report pre-existing failures separately; don't repeat expensive repository-wide audits for each small edit.

Reuse the project's brief or [PROJECT template](references/PROJECT.template.md). Decide audience, problem, primary actions, must-haves, exclusions, budget, supported platforms, available assets and acceptance criteria. Treat unconfirmed content as provisional. Never commit private client inputs to public repos.

## 2. Skill routing and research
Check the available skills against the project. Invoke find-skills only at project kickoff or a genuine capability gap; prefer the curated library and already loaded skills. For new third-party skill recommendations use the adoption preference of at least 100,000 verified individual installs AND 30,000 repository stars, then check exact pinned instructions, license, compatibility and security. These metrics aren't ratings or proof of safety. If no candidate qualifies, use existing skills or official docs rather than installing an unvetted one. New installs require authorization.

For substantial new features, examine two or three relevant leading examples and primary documentation as available. Summarize what to borrow in principle, what to avoid, and how it fits the project's identity, constraints and real users. Do not copy protected assets or fabricate research. Skip this on straightforward fixes or when the approved research already covers it.

## 3. Design and scope
For sites, use site-architecture and copywriting when navigation or content changes. Choose frontend-design or frontend-app-builder for new UI; use ui-ux-pro-max and design-md only when visual decisions need them. Make an original visual concept or mockup when appropriate and tools permit; record the approved layout, responsive behavior, typography, palette, spacing, states and exact reference assets. Preserve existing approved direction on polish tasks. Obtain approval for material new visual direction or scope decisions when not already granted. Don't block independent, reversible preparation.

Be-delusional is opt-in for an explicitly requested ambition exercise, never expands approved scope by itself. Use cinematic-web-media when the task actually involves video.

## 4. Plan and review
Use writing-plans for multi-step tasks. Create numbered phases with exact behavior, file/interface mapping, dependencies, exclusions, visual details, failure states and measurable acceptance tests. Use the existing plan format or [plan/progress template](references/PLAN-AND-PROGRESS.template.md). Re-read the plan against the original request and current code; revise conflicts, omissions and vague instructions. For a separate AI prompt review, prepare a sanitized self-contained prompt and review checklist for the user; share nothing outside approved tools without permission. An independent review is useful for high-risk changes if available and authorized; otherwise record self-review honestly.

If the user only wants a Codex prompt, return the revised prompt and stop. If implementation is requested, continue within approved scope.

## 5. Execute
Use executing-plans; inline execution by default, one coherent phase at a time. Reuse existing components and dependencies; use ponytail for the smallest complete solution, systematic-debugging for real failures, security-best-practices for sensitive changes, and vercel-react-best-practices only for the applicable stack. Record exact completed phases and evidence in the existing progress file or a task-specific private record. Avoid repeated status narration, repeated long logs, or loading all skills. Keep existing functionality and saved data safe.

## 6. Review and verify
Use verification-before-completion. For UI, test the affected narrow/wide viewport, keyboard interactions, loading/error/empty states, primary flows and accessibility with webapp-testing / web-design-guidelines as appropriate. Use impeccable for focused visual polish; seo-audit on public-facing search-relevant changes. Compare against the approved design, not a new direction. Run existing build, lint/test and regression checks relevant to the change. For automation, use sample data, test retry/duplicate/conflict/error cases and keep external communications and live changes approval-gated. Record actual results and limitations.

## 7. Handoff and resume
Use finishing-a-development-branch when applicable. Report the change, revision, tests, deferred bugs, and next phase. Commit/push/merge/deploy, spend money, access live customer accounts or contact anyone only when authorized. Preserve current work and write the checkpoint before ending the session, in the project's approved private docs or other authorized persistent location. If persistence isn't available, return the checkpoint in chat. On the next session, use it plus actual Git state to resume.

The intended loop: baseline → select skills/research → design → plan and revise → build → verify → record → repeat. A quick fix can use only baseline, build, verify and checkpoint; don't turn every task into a full ceremony.
