# skills.md

A curated, reusable skills library for Codex and other compatible coding agents.

## Contents

See [SKILLS.md](SKILLS.md) for the source-pinned list, local adaptations and when to use each skill. Actual skill folders live in [.agents/skills](.agents/skills).

## Use in a project

Copy just the relevant skill folders (including their references, licenses and SOURCE.md files) into the project's .agents/skills/ directory. Keep project-specific instructions in that project's AGENTS.md. Existing global skills do not need to be duplicated.

Open a new Codex session in the target repository and check available skills with /skills. Use e.g. $frontend-design or $cinematic-web-media for an applicable task. Merely referencing this repository's URL does not install its skills.

This library contains static documentation only, not an installer. Review instructions before use. Don't execute optional external commands automatically. The original authors retain their licenses; adapted files identify the source and changes. No client-specific or sensitive material belongs here.

## Reuse across Codex projects

For a user account on a separate computer, copy relevant folders below from .agents/skills/ to ~/.agents/skills/ if missing. Merge [the web project rules](global/AGENTS.md) into ~/.codex/AGENTS.md (or the configured CODEX_HOME). Preserve existing instructions and avoid duplicate copies. Verify the skill list in a fresh session.

- frontend-design
- webapp-testing
- web-design-guidelines
- web-motion-design (when animation is needed)
- impeccable
- ui-ux-pro-max
- seo-audit
- copywriting
- site-architecture
- writing-plans
- project-workflow
- executing-plans
- verification-before-completion
- finishing-a-development-branch
- vercel-react-best-practices

## Repeatable development workflow

[Project workflow](.agents/skills/project-workflow/SKILL.md) is the entry point. Copy the whole folder (including its templates) and the relevant supporting skills into the target project, or your user skill directory. Start a session with `$project-workflow Start or resume this project. [goal]`. Use the short path for routine changes, plan-only mode for prompts, and checkpoints to resume. No automation runs in the background and no client repo is changed by this library alone.
