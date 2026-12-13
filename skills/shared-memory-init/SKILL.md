---
name: shared-memory-init
description: Initialize a private shared Markdown memory for a project that has no saved handoff yet.
---

# Initialize shared memory

1. Find the project root. Resume an existing memory from its MEMORY.md. For Git, append `/memory/` to the root .gitignore, preserving other rules. Require empty output from `git ls-files --stage -- ":(icase)memory"` and a successful `git check-ignore --quiet --no-index -- memory/MEMORY.md` before copying or writing.
2. Copy the portable starter as memory/. If only this skill is available, create MEMORY.md for settings and the handoff, RULES.md for user rules, WORK.md for tasks and questions, KNOWLEDGE.md for decisions and findings, and PARTICIPANTS.md for identities. Put the file map in MEMORY.md and keep an operating protocol in PROTOCOL.md.
3. Set `language: en` unless requested otherwise, `detail_mode: standard` unless specified, and `token_budget` to the known limit or `unknown`. Record the actual goal, state, blockers, and next action. Record explicit user rules and preferences with short R-IDs, scope, target, status, and source.
4. Register a local agent and a fresh session with short IDs, role, platform, model, chat, and timestamp. Use `unknown` for missing facts. Verify that the entry point leads to the applicable rules and current work.
