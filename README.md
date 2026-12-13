# Shared Agent Memory

A small Markdown handoff kit for people and agents. Carry project rules, decisions, evidence, blockers, and the next action across sessions. Any tool that can read and edit files can use it. The first release is 1.0.0.

## One-step setup with an agent (recommended)

Open your destination project in your agent and paste this prompt. Use the path to your downloaded or cloned copy of this kit, or its repository URL.

```text
Set up Shared Agent Memory in the current project using <kit path or URL>.

1. If the project uses Git, add /memory/ to the root .gitignore and keep
   existing rules. Run both checks from the Git root.
   git ls-files --stage -- ":(icase)memory"
   git check-ignore --quiet --no-index -- memory/MEMORY.md
   The first must succeed with no output and the second must exit 0.
   If either check fails, stop and report what needs fixing.
2. If memory/MEMORY.md exists, resume it. Otherwise, copy the contents of
   starter/memory/ into memory/ at the project root, preserving existing files.
3. If your tool supports Agent Skills, copy the skills/shared-memory-*
   folders to its project skill directory, such as .agents/skills/ or
   .claude/skills/. In any existing project instruction file such as
   AGENTS.md or CLAUDE.md, append a line to start at memory/MEMORY.md
   and follow memory/PROTOCOL.md. Preserve all existing instructions.
4. Follow memory/PROTOCOL.md. For new or empty memory, record the project's
   actual goal, current state, blockers, and next action. Use unknown
   for facts you cannot establish.
```

## Manual setup or chat without skills

For Git projects, run the [Git privacy checks](docs/publishing.md) first. Copy the [starter memory folder](starter/memory/MEMORY.md) to your project root as `memory/`, or reuse your existing memory.

Paste this at the start of each session or add it to `AGENTS.md` or `CLAUDE.md`.

> Start at `memory/MEMORY.md` and follow `memory/PROTOCOL.md`. Initialize empty memory and read applicable rules before work. Record user updates and leave the blocker, owner, and next action at handoff.

## Skills and examples

Use the [init skill](skills/shared-memory-init/SKILL.md) to set up, [read](skills/shared-memory-read/SKILL.md) to resume, [update](skills/shared-memory-update/SKILL.md) to record changes, and [handoff](skills/shared-memory-handoff/SKILL.md) to close a session.

- [Two-agent handoff](examples/two-agent-handoff/SCENARIO.md) shows separate contributors on the same platform, model, and chat.
- [Compact Persian handoff](examples/compact-persian/SCENARIO.md) shows a short brief with localized prose.
- [Design](docs/design.md) explains statuses, attribution, language, and reading depth.
- [Evaluations](docs/evaluations.md) records the blind and cross-model handoff trials and their limits.

## License

Shared Agent Memory is licensed under the MIT License. See [LICENSE](LICENSE).
