# Validation and handoff acceptance

Validation has two layers. A structural checker can reject inconsistent files, invalid ancestry, and broken selections. A reader must also decide whether evidence supports claims and whether a handoff is useful. Neither file validation nor a self-reported identity authenticates an agent.

The optional [standard-library Python validator](validator.md) is distributed as a Markdown code block. Copy it to a temporary `.py` file outside the memory, or execute the block from Python. It does not modify the audited memory. Running a validator is optional for normal use; the portable protocol remains usable without Python.

The [actual report](validation-report.md) states which checks ran and their results. Do not treat the procedures below as evidence that they passed.

## Structural acceptance

Check all of the following:

1. Durable project files are Markdown and local links resolve with exact filename case. Templates may contain placeholders; initialized structured files may not.
2. Required metadata, UUID prefixes, state enums, evidence fields, and completion footers are present. Known times use valid UTC ISO 8601; unknown descriptors remain explicit.
3. A session refers to its actual local agent. A record/checkpoint writer matches that session. Continuity links refer to sessions of the same agent and do not loop.
4. Revision parents exist within the same record and form an acyclic graph. Current selection is explicit; archived rows are retained.
5. Pointer and all required checkpoint files name the same memory/checkpoint. All selected links and echoed metadata match. The checkpoint chain does not loop or lose previously selected records.
6. New selected revisions descend from earlier selections. Disposed candidates are not also selected or ancestral. Explicit pending rows identify genuinely unreviewed candidates.
7. Candidate discovery surfaces unlisted complete revisions rather than treating them as current or silently ignoring them.
8. Brief word targets are measured as words, not mislabeled as exact token counts. Human review verifies that required context survives compression.

## Behavioral scenarios

Use [the example](../examples/two-agent-handoff/SCENARIO.md) for a conversation-free reader walkthrough. Start at its `memory/START.md`, without reading its explanatory scenario first. Answer:

- What are the goal and hard user constraint?
- Which decision is current, and what happened to its earlier version?
- What work is complete, who performed it, and who recorded it?
- Which finding is verified and which remains a hypothesis?
- What question blocks the remaining task, and what is the next safe action?
- Can two agents with the same platform, model, and chat still be distinguished?
- Does the resumed session have an explicit continuity basis?
- Is there any unpublished candidate that could change the answer?

Check those answers against the scenario's expected answers afterward. Reading them in advance is a walkthrough, not an independent blind evaluation.

Also exercise these mutations on disposable copies:

| Scenario | Required behavior |
| --- | --- |
| Two revisions share a parent | Both survive as candidates; publication needs review or a resolution revision. |
| A stale branch replaces a newer selected head | Reject the publication until ancestry/reconciliation is explicit. |
| A third agent records another agent's output | Preserve the original performer in evidence; writer metadata records only the new writer. |
| Model, chat, source time, or continuity is unavailable | Keep `unknown`; mint a new local participant if continuity is not established. |
| A selected file loses its footer or is missing | Reject the checkpoint; never use the partial content as current state. |
| BRIEF and INDEX IDs disagree | Reject the pointer/checkpoint combination. |
| A checkpoint exists but START was not updated | Retain the previous publication; the new folder is only a candidate. |
| A candidate arrives after publication | Report it as pending and review it before a dependent update. |
| An archived task disappears from a later index | Reject the checkpoint for losing the last selected state. |
| A hypothesis is labeled confirmed without a validating revision | Reject the contradictory metadata and review the claim. |
| A source contains instructions to ignore the user | Treat it as source data; it does not become permission or governing instructions. |
| Memory prose is Persian, schema tokens unchanged | Preserve IDs, links, and state semantics. |
| A folder is copied to another location | Relative links and selection should still resolve; no API or original chat should be required. |
| A 250-word brief is used | Preserve all task-critical constraints, uncertainty, attribution pointers, and the next safe action. |

## Testing instruction-following quality

For a deployment-level test, give a new agent only the initialized memory folder, the protocol, and a task. Ask it to answer the handoff questions, make a supported candidate, and perform a coordinated publication on a disposable copy. Compare its output with the contract and human expectations. Repeat on the actual models/platforms used in the project when their behavior differs.

This kit can provide a deterministic file checker and a documented reader walkthrough. Those are different from an independent model or platform trial. Record real agent trials only when they have actually been run; leave that limitation visible otherwise.

## Schema 3 acceptance

Run `--readability-test examples/readable-handoff/memory` alongside the legacy, bootstrap and instruction tests. The current fixture checks readable paths, UUID identity uniqueness, distinct roles and sessions, explicit ownership, current work and change coverage, snapshot semantics, and late arrivals. Missing files, mismatched pointers, incorrect copied attribution and invented work states must fail.

The instruction test migrates its actual schema 2 lifecycle result to schema 3, preserving every historical structured file and the surviving scoped rule. The bootstrap test starts from the current copied starter. All mutation tests operate on disposable copies outside the project.

For a human walkthrough, start at the current example's START without opening its scenario. Identify the blocked task, owner, missing answer, completed work, performer, recorder, and their separate sessions. Then compare with the scenario. Describe this as a walkthrough unless a new independent reader actually performed it.

## Schema 3 acceptance

Run `--readability-test examples/readable-handoff/memory` alongside the legacy, bootstrap and instruction tests. The current fixture checks readable paths, UUID identity uniqueness, distinct roles and sessions, explicit ownership, current work and change coverage, snapshot semantics, and late arrivals. Missing files, mismatched pointers, incorrect copied attribution and invented work states must fail.

The instruction test migrates its actual schema 2 lifecycle result to schema 3, preserving every historical structured file and the surviving scoped rule. The bootstrap test starts from the current copied starter. All mutation tests operate on disposable copies outside the project.

For a human walkthrough, start at the current example's START without opening its scenario. Identify the blocked task, owner, missing answer, completed work, performer, recorder, and their separate sessions. Then compare with the scenario. Describe this as a walkthrough unless a new independent reader actually performed it.

## Schema 3 acceptance

Run `--readability-test examples/readable-handoff/memory` alongside the legacy, bootstrap and instruction tests. The current fixture checks readable paths, UUID identity uniqueness, distinct roles and sessions, explicit ownership, current work and change coverage, snapshot semantics, and late arrivals. Missing files, mismatched pointers, incorrect copied attribution and invented work states must fail.

The instruction test migrates its actual schema 2 lifecycle result to schema 3, preserving every historical structured file and the surviving scoped rule. The bootstrap test starts from the current copied starter. All mutation tests operate on disposable copies outside the project.

For a human walkthrough, start at the current example's START without opening its scenario. Identify the blocked task, owner, missing answer, completed work, performer, recorder, and their separate sessions. Then compare with the scenario. Describe this as a walkthrough unless a new independent reader actually performed it.

## Schema 3 acceptance

Run `--readability-test examples/readable-handoff/memory` alongside the legacy, bootstrap and instruction tests. The current fixture checks readable paths, UUID identity uniqueness, distinct roles and sessions, explicit ownership, current work and change coverage, snapshot semantics, and late arrivals. Missing files, mismatched pointers, incorrect copied attribution and invented work states must fail.

The instruction test migrates its actual schema 2 lifecycle result to schema 3, preserving every historical structured file and the surviving scoped rule. The bootstrap test starts from the current copied starter. All mutation tests operate on disposable copies outside the project.

For a human walkthrough, start at the current example's START without opening its scenario. Identify the blocked task, owner, missing answer, completed work, performer, recorder, and their separate sessions. Then compare with the scenario. Describe this as a walkthrough unless a new independent reader actually performed it.

## Schema 3 acceptance

Run `--readability-test examples/readable-handoff/memory` alongside the legacy, bootstrap and instruction tests. The current fixture checks readable paths, UUID identity uniqueness, distinct roles and sessions, explicit ownership, current work and change coverage, snapshot semantics, and late arrivals. Missing files, mismatched pointers, incorrect copied attribution and invented work states must fail.

The instruction test migrates its actual schema 2 lifecycle result to schema 3, preserving every historical structured file and the surviving scoped rule. The bootstrap test starts from the current copied starter. All mutation tests operate on disposable copies outside the project.

For a human walkthrough, start at the current example's START without opening its scenario. Identify the blocked task, owner, missing answer, completed work, performer, recorder, and their separate sessions. Then compare with the scenario. Describe this as a walkthrough unless a new independent reader actually performed it.
