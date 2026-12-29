# Skill catalog

Select only the skills relevant to a task, to avoid unnecessary context and repeated work.

| Skill | Use | Source / scope |
| --- | --- | --- |
| [frontend-design](.agents/skills/frontend-design/SKILL.md) | Designing a distinct interface, visual system or landing page | [Anthropic, pinned](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design) — upstream, Apache-2.0 |
| [web-design-guidelines](.agents/skills/web-design-guidelines/SKILL.md) | UX/accessibility review of changed files | [Vercel, pinned](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/web-design-guidelines) — upstream with bundled rules, MIT |
| [webapp-testing](.agents/skills/webapp-testing/SKILL.md) | Browser testing, screenshots and user-flow verification | [Anthropic, pinned](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/webapp-testing) — standalone adaptation, Apache-2.0 |
| [systematic-debugging](.agents/skills/systematic-debugging/SKILL.md) | Reproduce and isolate bugs, verify the fix | [obra, pinned](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging) — standalone adaptation, MIT |
| [security-best-practices](.agents/skills/security-best-practices/SKILL.md) | Explicit security review or secure-by-default frontend work | [OpenAI, pinned](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/security-best-practices) — upstream skill with JS/React frontend references, Apache-2.0 |
| [cinematic-web-media](.agents/skills/cinematic-web-media/SKILL.md) | Optional video tours and fast accessible media experiences | Original project-independent skill; no client-specific content |

## How to use
For new UI, apply frontend-design. For user-facing code, run actual browser checks with webapp-testing when available and use web-design-guidelines for a targeted UX audit. Invoke systematic-debugging on real bugs and security-best-practices for a security-specific task. For video-centered web experiences, add cinematic-web-media.

The React optimization skill is optional if the actual project uses React; avoid adding frameworks solely to use a skill. Project-specific details stay in that project's own skill.

No executable scripts or runtime installations are included. The security skill bundles only JavaScript/React frontend guidance; obtain other relevant official references if a future project needs them. The two standalone adaptations deliberately avoid unbundled scripts and sibling invocations. Consult the per-skill SOURCE.md for changes and pinned versions.
