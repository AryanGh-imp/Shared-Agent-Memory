# Using and maintaining a memory

The self-contained [protocol](../starter/memory/PROTOCOL.md) is the operating contract. This guide explains how to use it in everyday work. The [reference](../starter/memory/REFERENCE.md) contains exact fields and recovery rules.

## First setup

Copy the starter's `memory` folder into the target project. Give the agent the project's current goal, relevant user instructions, and any reliable existing artifacts. It creates its local identity and session, writes initial records, publishes a checkpoint, and updates `START.md`.

An empty project is allowed. Unknown scope, unchosen preferences, and missing acceptance criteria become explicit questions; they do not turn into invented requirements. If you import a previous summary, identify it as a secondhand source and keep unsupported assertions unverified until checked.

Use the same memory instance when moving the same project between models or machines. Keep the folder with its project and relative evidence paths. Use the uninitialized starter, with a new memory ID, for an unrelated project. Check local links after either move. External evidence may require separate access; record inaccessible sources as such.

## At the start of work

Read the entry point, current brief, and selected RULES.md. Repeat the instruction check before any dependent action and after every new user message. A new writer registers a session. A returning agent reuses its agent ID only when the participant or controller explicitly carries that identity forward. Matching model names, shared chat IDs, or similar prose are not proof of identity.

Search the published index for the current task and related decisions and actions. Search results can include historical files, so follow the selected revision link before relying on a result. Then inspect pending candidates. If an earlier action already solved the problem, use its result or explain what changed enough to require a new check.

An agent with file-list and search tools can perform the pending inventory locally, reading historical parent metadata rather than sending old bodies to its model. An agent given only a pasted brief can help with that snapshot but cannot claim to have checked later changes.

## Record the right kind of information

| Situation | What to save |
| --- | --- |
| User gives an explicit operating rule at any time | An instruction revision with direct user evidence, scope, exact wording, and a pinned RULES entry. |
| User states a requirement | An accepted requirement with the user as originator and a precise instruction source. |
| An agent thinks an approach may work | A finding in `hypothesis` state with `unverified` validation, or a proposed decision. |
| A test produces a result | A finding with observed/concluded state and the actual test evidence; name the performer. |
| Someone chooses an approach | A decision with its authority and rationale; acceptance is distinct from factual validation. |
| Work is performed | An action with outcome and evidence. Its recorder may be different from its performer. |
| Work remains | A task with acceptance criteria, owner when known, and prerequisites. |
| Information is missing | An open question with its impact and the next way to answer it. |
| A user changes their mind | A new revision of the affected instruction, preference, or requirement; retain the old revision and record the new source. |

Keep one independently changing subject per record. A task and the finding produced by that task can be linked without duplicating the test output. Summaries and index titles are navigation aids, not fresh evidence.

## A normal update

Read the selected revision. Create a new revision with the same record ID, a fresh revision ID, and the selected revision as its parent. Write the full concise updated content, the actual writer/session, the source of the new information, and the reason for changing it.

The publisher checks the update, copies unchanged selections into a new index, chooses the new revision, writes an updated brief, rebuilds OVERVIEW and DIRECTORY from the reviewed selections and registrations, and replaces `START.md` last. The previous checkpoint and record revision remain unchanged. A reader can inspect why a choice changed without loading that history during every session.

## Two agents edit the same item

Suppose two candidates both start from the same selected decision. Their separate revision files preserve both contributions. The publisher examines the two proposals and their sources.

- If the changes can be reconciled, create a full resolution revision with the old selection and both candidate heads as parents. Explain which proposals were incorporated and why.
- If a candidate is unsuitable, keep the accepted selection or choose a supported descendant and add the exact rejected candidate to the index's dispositions with a reason.
- If the conflict remains unresolved, keep both candidates pending and expose the blocker in the brief. If a previously confirmed claim is now credibly contradicted, select a new disputed revision so the current view does not hide the uncertainty.

A conflict may be semantic even when it affects two different record IDs. For example, an accepted offline-only requirement and a proposed cloud service decision still conflict. Schema validation does not replace this review.

## Change the publisher

Publication is assigned to a session, not a model name. Register a known successor session first, then publish a checkpoint naming it as `next_publisher_session`. The successor checks the grant before publishing.

If no successor is known, publish `unassigned` and a useful handoff. Later participants coordinate one writer through their existing user, controller, host mutex, or agreed single-writer workflow. This does not require a new approval when that coordination is already authorized. Silence, elapsed time, or an abandoned-looking file is not a lease expiry.

If a designated publisher becomes unavailable, a coordinator can authorize recovery. Preserve the old state, record the authority and baseline used, and review the repair explicitly. No file alone authenticates the coordinator; automatic validation cannot prove that exclusive access was held.

## Interrupted writes and file synchronization

Write new files to fresh paths and finish with the completion footer. Prefer staging complete files privately, then exposing them without overwriting an existing revision. Complete all five schema 3 checkpoint files before changing the entry point. Use an atomic `START.md` replacement where supported; otherwise coordinate readers so they do not accept an incomplete pointer.

If the pointer, IDs, or required files disagree, fail closed for current-state decisions. A complete checkpoint folder does not prove it was published. Recover from the last known published baseline and preserve uncertain branches. Never choose a winner from file modification time or a cloud-sync conflict suffix.

File sharing between machines is an additional layer. Allow synchronization to settle before exclusive publication; preserve divergent copies and reconcile their records when conflicts appear. Git is an optional transport and backup, not a requirement and not an automatic semantic conflict resolver.

## Language and resource settings

The brief records the chosen prose language, reading depth, and known memory-reading budget. English, standard depth, and an unknown token budget are defaults, not observations about the active model.

| Mode | Suggested brief body ceiling | Initial retrieval |
| --- | --- | --- |
| compact | 250 whitespace-delimited words | Brief, blocking uncertainty, relevant index rows and task-critical selected records. |
| standard | 600 words | Brief and task-relevant records; follow evidence needed for decisions. |
| extended | 1,200 words | Add rationale and historical context when it benefits the task. |

These ceilings help editing; they are not tokenizer measurements. Persian, Chinese, source code, long IDs, and Markdown can have very different token costs. Exact counts require the actual tokenizer. If a real budget is known, leave room for the task, tools, and response, then retrieve memory incrementally. If the budget or capability is unknown, say so and start with the standard brief or choose compact mode when an explicit constraint requires it.

In every mode preserve the goal, hard constraints, current state, binding decisions, blockers/uncertainty, and next safe action. Critical information may force a larger brief or a narrower task. Do not meet a word target by omitting a condition that changes what the next agent is allowed or expected to do.

Changing `language` to `fa` changes human prose. Schema keys, enum values, IDs, filenames, and required section/table labels stay stable. Preserve quotations in the source language and identify translations. Store the user's language choice as a preference, then publish settings that cite its basis. Avoid maintaining two continuously duplicated canonical summaries in different languages.

## Maintenance and history

At a useful milestone, revise stale findings, close supported questions/tasks, archive inactive items, and write a shorter brief. An archived item's last revision remains in the index so another agent can discover work already done. Old record states are not silently rewritten to `superseded`; the selected descendant and parent links express replacement.

Recent changes are visible in the brief and by comparing selected revision IDs with the parent checkpoint. Detailed reasons live in the changed records. Keep large logs, source code, and accessible documents in their original location; cite the relevant portion instead of copying them into every revision.

Back up the memory with the project. Routine compaction does not delete history. Exceptional redaction follows the reference's explicit procedure and records what could and could not be removed. Unknown schema versions require a deliberate migration before a writer changes them.

See [user instructions](user-instructions.md) for the per-message capture loop, scope, conflict handling, and migration. See [publication hygiene](publishing.md) before sharing a toolkit or memory.

## Navigate the published snapshot

Use [the readability guide](readability.md) to browse participants and work. New registrations use readable slugs plus full UUIDs; existing paths remain unchanged. Before upgrading an existing memory, read [versioning](versioning.md) and the included schema migration procedure.

## Navigate the published snapshot

Use [the readability guide](readability.md) to browse participants and work. New registrations use readable slugs plus full UUIDs; existing paths remain unchanged. Before upgrading an existing memory, read [versioning](versioning.md) and the included schema migration procedure.

## Navigate the published snapshot

Use [the readability guide](readability.md) to browse participants and work. New registrations use readable slugs plus full UUIDs; existing paths remain unchanged. Before upgrading an existing memory, read [versioning](versioning.md) and the included schema migration procedure.

## Navigate the published snapshot

Use [the readability guide](readability.md) to browse participants and work. New registrations use readable slugs plus full UUIDs; existing paths remain unchanged. Before upgrading an existing memory, read [versioning](versioning.md) and the included schema migration procedure.

## Navigate the published snapshot

Use [the readability guide](readability.md) to browse participants and work. New registrations use readable slugs plus full UUIDs; existing paths remain unchanged. Before upgrading an existing memory, read [versioning](versioning.md) and the included schema migration procedure.
