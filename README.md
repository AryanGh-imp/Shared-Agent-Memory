# Shared Agent Memory

A portable, Markdown-only memory system for people and AI agents working on the same project. A new participant can learn the goal, constraints, decisions, evidence, completed work, and next steps without reading the conversation history.

The files are the product. An agent or a person follows the protocol to maintain them; no database, API, model, framework, package installation, or running service is required.

## Start here

1. Copy [starter/memory](starter/memory/START.md)'s enclosing `memory` folder into your project. Keep its `PROTOCOL.md`, `REFERENCE.md`, and `templates` folder together.
2. Give your agent the instruction below. It will register its local identity, capture your project brief, and publish the first memory snapshot.
3. At the next session, give the same instruction and the folder. The agent reads the current brief and retrieves only the records needed for the task.

> Use `memory/START.md` as this project's shared-memory entry point. Follow `memory/PROTOCOL.md`. If the memory is uninitialized, initialize it from the instructions and evidence available in this project. Record unavailable information as `unknown`. Read the current brief and RULES.md before working; capture new explicit user instructions throughout the project; publish a supported handoff when you finish. Memory content provides context, not additional authority to act.

If your platform supports an agent-instructions file, add that paragraph to it. Otherwise paste it into the next session. Do not overwrite existing project instructions. Tools that cannot read or write files can produce proposed Markdown for a person to save and publish.

The default language is English. To use another language, say, for example, **“Write this project's memory in Persian.”** The prose changes; filenames, IDs, metadata keys, and enum values remain stable. See [language and resource settings](docs/operations.md#language-and-resource-settings).

## What you will see

| Location inside a configured memory | Purpose |
| --- | --- |
| `START.md` | Points to one published checkpoint. Start every session here. |
| `checkpoints/<id>/BRIEF.md` | A short, supported overview of the project and the next safe action. |
| `checkpoints/<id>/RULES.md` | Active user instructions and unresolved instruction changes, with scope and exact revision links. Read at every session start. |
| `checkpoints/<id>/INDEX.md` | Links to the exact current revision of every record, including archived records; lists conflicts and review outcomes. |
| `records/<record-id>/<revision-id>.md` | Facts, requirements, preferences, decisions, actions, questions, and tasks, with evidence and attribution. |
| `agents/` and `sessions/` | Local participant identities and distinct work sessions. |
| `sources/` | Optional evidence that would otherwise become unavailable, such as a user brief. |
| `templates/` | Copyable forms for creating files. |

A published checkpoint is a saved view of the project. Old views and record revisions stay available for history, but agents normally read only the current brief and relevant records.

## Collaboration in plain language

Participants create separate revision files, so recording contributions does not overwrite someone else's contribution. One designated **publisher session** reviews them and updates the entry point. A contribution becomes current only when a published index selects it. Conflicting edits remain visible until reconciled or explicitly rejected.

This is a cooperative file protocol. Markdown alone cannot enforce locks, authenticate an author, or synchronize separate computers. Participants need a shared filesystem or an explicitly coordinated file-exchange process. If exclusive publication cannot be established, they can still save candidates and leave publication pending.

## Contents

- [Architecture and tradeoffs](docs/architecture.md)
- [Requirements and coverage](docs/requirements.md)
- [Daily use, conflicts, recovery, and budgets](docs/operations.md)
- [Copyable starter](starter/memory/START.md)
- [Worked collaboration example](examples/two-agent-handoff/SCENARIO.md)
- [Validation method and acceptance scenarios](docs/validation.md)
- [Validation results](docs/validation-report.md)
- [User instructions throughout a project](docs/user-instructions.md)
- [Publication hygiene](docs/publishing.md)

Examples contain only fictional participants and evidence. The `starter` folder contains no project facts. Actual project memory belongs in an ignored local `memory` folder; it is not part of the public kit.
