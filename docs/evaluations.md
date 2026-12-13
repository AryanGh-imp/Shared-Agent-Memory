# Evaluations

## Trial 1 — Blind fixture handoff with Claude (2026-12-08)

Claude received five `memory/` files from `examples/two-agent-handoff`. The input omitted `SCENARIO.md` and the prior conversation.

Claude recovered the goal of exporting notes into a local Markdown digest and identified `R-01` as project-scoped and `R-02` as task-scoped. It reported `T-01` as done, with `agt-builder / ses-002` as Performer and `agt-planner / ses-003` as Recorder. It distinguished the confirmed `F-01` from the `F-02` hypothesis and explained that `D-02` superseded `D-01` so source order would keep related discussion in sequence. It identified the unknown mandatory metadata fields as the `T-02` blocker. The planner asks the user which fields are required, then the builder generates the digest after the answer. Claude reported the `ses-002` timestamp as `unknown`.

Claude reported distinct agent and session IDs for both contributors. The prompt did not explicitly ask how the files distinguish agents sharing a model and chat.

## Trial 2 — Live cross-model sandbox handoff (Codex → Claude, 2026-12-08)

Following the README setup, Codex installed the kit in an isolated Git repository with a small Python CLI and `sample.md`. The Git checks confirmed that `/memory/` was ignored. Codex recorded `R-01`, `R-02`, and the replacement of `D-01` by `D-02`. A real run returned 3 done and 2 open items, which Codex recorded as `T-01` (`done`) and `F-01` (`confirmed`). It recorded `F-02` as `proposed` / `hypothesis`, kept `T-02` `blocked`, and used `unknown` for missing fields in `PARTICIPANTS.md`. [README setup](../README.md)

In a fresh chat, Claude received only the `memory/` files and `main.py`. The first session's conversation was withheld. It accurately recovered the state, decisions, hypothesis, and blocker. It cited `R-02` and explicitly declined to change `main.py`. It proposed `agt-claude / ses-002` as a fresh identity with the role `Reviewer (read-only)` and reported that it could not verify `.gitignore`.

Claude left `Chat` as `unknown`, entered `web/mobile` for platform, supplied a model name, and recorded a date without a time. The two sessions used `unknown` differently when metadata was incomplete.

## Limits

- The evidence covers two small, single-project trials. Multi-team performance remains unmeasured.
- The second live session was a blind read with suggestions in chat. Concurrent writes and automated CI runs remain untested.
- Reliability depends on agents following the Markdown instructions and the host maintaining Git hygiene.
- To try a handoff on your own model, use the two example scenarios. [Two-agent handoff](../examples/two-agent-handoff/SCENARIO.md) · [Compact Persian handoff](../examples/compact-persian/SCENARIO.md)
