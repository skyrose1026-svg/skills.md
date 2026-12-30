# Shared Codex skills repository

This repository is a library of reusable agent instructions, not an application. The discoverable skills are in .agents/skills/. Use the catalog in SKILLS.md. Pick only the installed skills relevant to the current task; do not load all skills automatically or treat them as permission to do unrelated work.

- Before changing a skill, preserve its upstream pinned source, license, attribution and any references needed for it to work. Record adaptations in SOURCE.md. Review content and dependencies before adding or updating third-party skills.
- Do not run upstream scripts, package installers, deployment commands, automatic network-update procedures or external services unless explicitly authorized. Prefer existing tools; report missing capabilities.
- For project work, the project's own AGENTS.md and current user-approved brief govern scope, content, dependencies, testing and deployment. Existing global skills should not be duplicated blindly.
- Keep credentials, client-specific plans, private source media, booking data and unpublished footage out of this public library. Project-specific instructions belong in the corresponding private repository.
- Test frontmatter and reference paths when adding a skill. Report what was validated and what was not. Do not publish or install to another repository unless the user requests it.

For web projects using this library, follow the selection guidance in [global/AGENTS.md](global/AGENTS.md). Library maintenance itself needs only the applicable checks above.
