# File contract and operating reference — version 2

Use UTF-8 Markdown, portable relative links, and lowercase ASCII IDs. Normal prose may use the user's chosen language. All filenames below are case-sensitive for portability, even on a case-insensitive host.

## Layout and identifiers

```text
memory/
  START.md
  PROTOCOL.md
  REFERENCE.md
  templates/{agent,session,record,instruction,brief,index,rules}.md
  agents/agt-<uuid>.md
  sessions/ses-<uuid>.md
  records/rec-<uuid>/rev-<uuid>.md
  checkpoints/cp-<uuid>/{BRIEF,INDEX,RULES}.md
  sources/<descriptive-name>.md                 optional
```

Actual IDs use a prefix and a full UUID version 4, for example `agt-2c3568b2-0b38-4d6d-91b4-9e883f619a42`. Prefixes are `mem`, `agt`, `ses`, `rec`, `rev`, and `cp`. Mint IDs with the host's UUID facility or receive unique IDs from the coordinator; check for an existing path and never overwrite on collision. IDs are scoped to the memory instance. Two independent memories may not be silently merged.

Metadata is the first `Field | Value` table in the file. Keys are unique and stable. Use plain IDs, comma-and-space-separated parent IDs, and the exact enum strings below. Do not put multiline text or unescaped `|` characters in table cells. Use `none` only for a known empty relationship, and `unknown` for unavailable information. Placeholders in `templates` must be replaced before publication. Additional information belongs in body sections or `x_` extension fields; required keys retain their meaning.

Every completed identity, session, revision, checkpoint file, and `START.md` ends with `<!-- shared-memory:complete -->`. The footer detects an ordinary interrupted write; it is not a checksum or security boundary. Protocol, reference, template, and source documents do not require this footer.

## Required fields

| File | Required fields |
| --- | --- |
| All structured files | `schema_version` (2 for new files; 1 retained for legacy history), `memory_id` |
| START | `current_checkpoint`, `brief`, `index`, `rules` |
| Agent | `agent_id`, `local_display_name`, `registered_at`, `registered_by`, `identity_basis` |
| Session | `session_id`, `agent_id`, `registered_at`, `started_at`, `previous_session`, `continuity_basis`, `platform`, `model_name`, `model_version`, `conversation_id`, `external_session_id` |
| Record revision | `record_id`, `revision_id`, `kind`, `state`, `validation`, `retention`, `priority`, `parents`, `agent_id`, `session_id`, `recorded_at`, `change_reason` |
| BRIEF | `checkpoint_id`, `parent_checkpoint`, `created_by`, `session_id`, `created_at`, `next_publisher_session`, `publication_basis`, `language`, `detail_mode`, `read_budget_tokens`, `settings_basis` |
| INDEX / RULES | `checkpoint_id`, `parent_checkpoint` |
| Instruction revision | Normal record fields plus `x_authority`, `x_scope`, `x_applies_to`, `x_change_type` |

An uninitialized starter has `memory_id: unassigned`, `current_checkpoint: none`, `brief: none`, `index: none`, and `rules: none`. No other structured instance may use `unassigned` as a memory ID. A published START links to the BRIEF, INDEX, and RULES within its named checkpoint. All three carry the same memory ID, checkpoint ID, and parent checkpoint. Dates are UTC ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`) when available, otherwise `unknown`. Do not invent time precision; use `unknown` and put a known partial date in prose.

`next_publisher_session` names a registered local session or is `unassigned`. `created_by` and a record's `agent_id` must match the agent registered for their `session_id`. A reused agent's session lists its prior session when known and an explicit continuity basis. External identity descriptors are session observations, not permanent identity keys. Describe the basis for them in `Metadata provenance`; use `unknown` for descriptors you cannot access.

## Record vocabulary

| kind | Meaning | allowed state |
| --- | --- | --- |
| instruction | Explicit user operating rule captured at any stage | proposed, accepted, retired |
| context | Goal, scope, or project state | proposed, accepted, retired |
| requirement | Binding request, constraint, acceptance condition | proposed, accepted, retired |
| preference | User's chosen working or presentation preference | proposed, accepted, retired |
| finding | Observation, conclusion, fact, or hypothesis | hypothesis, observed, concluded, withdrawn |
| decision | A choice and its authority/rationale | proposed, accepted, rejected, retired |
| action | Work attempted or performed | planned, in_progress, blocked, done, failed, cancelled |
| question | An uncertainty to answer | open, answered, deferred |
| task | Remaining work or tracked obligation | todo, in_progress, blocked, done, cancelled |

`validation`: `confirmed`, `unverified`, `disputed`, `unknown`, or `not_applicable`.

`retention`: `active` or `archived`. `priority`: `critical`, `normal`, or `optional`.

A confirmed fact is a finding supported by evidence; a hypothesis stays `state: hypothesis` until revised. Hypotheses may not be marked confirmed. Accepted decisions must identify the decision maker and authority; their validation concerns the evidence recorded, not proof that the decision is optimal. A rejection is a decision state when the choice itself was rejected. Rejecting a revision candidate in an index is a separate review outcome.

The `Summary` is a concise complete statement of this revision. `Evidence and attribution` identifies a precise source or `unknown`, what it supports, its originator/performer, and source time when known. Attribute secondhand reports as reports. `Details` carries rationale, limits, consequences, or acceptance/completion evidence. `Related records` lists relevant IDs/links or `none`.

`confirmed` revisions require at least one identifiable supporting source; an unknown source cannot alone justify confirmation. `action/task: done` needs a completion locator or explicit outcome in evidence. A validator can check presence and structure, but a reviewer must assess whether the evidence actually supports the claim. A summary, file size, confidence number, or another unverified assertion is not independent evidence.

## Revisions and index semantics

Each revision is a complete version of one record. Its path agrees with its record/revision IDs. All parents exist within that record and memory, the parent graph is acyclic, and each later selected revision descends from the previous selection. Parentless revisions start new records. A competing parentless revision for an existing record is a conflict, not another independent record.

INDEX has these tables, even when empty:

- `Selected records`: **Record, Revision, Kind, State, Validation, Retention, Priority, Title**. Exactly one selected revision per record. Revision is a relative link. Echoed metadata must match the selected file.
- `Pending candidates`: **Record, Revision, Against, Issue, Owner**. Revision is a relative link; Against is a selected/base revision ID or `none`. Owner is a registered agent/session, `user`, or `unknown`.
- `Dispositions`: **Revision, Outcome, Reason**. Outcomes are `rejected` or `duplicate`. Link the exact candidate and give a reason. Do not delete it.

Use an empty table, followed by a plain `None.` paragraph, for no entries. Do not add a fake `none` data row. Titles and summaries are human prose, not extra state enums.

Every previously selected record remains selected in later checkpoints; archive it instead of dropping its row. Carry forward review dispositions. Never mark a revision both selected (or an ancestor of a selection) and disposed. To reconsider rejected content, create a new revision from the accepted base, link the rejected proposal as evidence, and explain what changed; preserve the earlier rejection. A pending candidate may not also be selected, historical, or disposed in the same index.

Currentness is determined by the published selection, not the state inside an old file. `superseded` is a relationship to a newer selected descendant, not a mutation of the old revision. Checkpoint parent links preserve prior publications. Completed but unreferenced checkpoint folders are publication attempts, not proof that they were published.

## Discover pending work without rereading history

1. List record revision filenames. Ignore templates and private staging files.
2. From the selected revisions, walk **parent metadata only** to form their ancestor set. Do not load historical bodies. Read the current index's exact disposition IDs.
3. `pending = all complete revisions - selected revisions and their ancestors - disposed revisions`.
4. Compare that set with the published pending table. Extra candidates arrived outside the snapshot; inspect their metadata and relevant content before a write or dependent action. Missing or partial files are integrity problems, not accepted records.
5. For the affected record, compare each candidate's base with the current selected revision. Siblings and stale branches need review even when the text looks compatible.

A filesystem tool may compute sets locally and return just matches; it need not send every historical body to the model. With no file-list capability, do not claim the checkpoint is synchronized or safe to publish. The candidate inventory can change immediately after a scan, so the brief represents its checkpoint, not a live database.

## Reading depth and language

`detail_mode` is `compact`, `standard`, or `extended`. Suggested maximum brief body sizes are 250, 600, and 1,200 whitespace-delimited words respectively. These are editing targets, not token limits, especially for non-English prose. Metadata, links, and tables also consume context.

`read_budget_tokens` is a known positive integer or `unknown`; `settings_basis` identifies who supplied a limit/preference or that defaults were used. A real tokenizer is needed for a precise count. Do not invent a model's context limit, price, or remaining balance. When known, reserve capacity for the user's task, tools, and answer before allocating memory reads. Compact mode retrieves only task-critical records; standard adds relevant evidence; extended adds rationale/history as needed. More history is never mandatory solely because the model has spare capacity.

Use `language: en` by default or a chosen language tag such as `fa`. Translate prose and explanations, not IDs, paths, metadata keys, section names used by validators, or enum values. Keep original quotations and source language intact; label translations. Record a changed language or budget preference, then publish a new checkpoint. The protocol and templates may stay in English and still produce memory prose in another language.

## Recovery, corrections, and trust

- **Interrupted candidate:** leave it unselected; preserve it in a staging area if useful, and create a new complete revision at a new ID. Do not select a file lacking required fields or the completion footer.
- **Checkpoint written, pointer unchanged:** the previous published checkpoint still controls. Review the unused checkpoint before retrying; never promote it on timestamp alone.
- **Torn or inconsistent START:** stop using it for current state. Inspect the last previously known published pointer/checkpoint or host history. A coordinator chooses a supported recovery baseline; if the prior publication is unknowable, record that uncertainty. Preserve candidates and publish a validated repair through one writer. Do not guess the newest folder was published.
- **Two publishers or diverging synced copies:** stop publication, preserve both branches, establish one writer, compare record candidates and checkpoints, and reconcile in a new checkpoint. Different devices do not get implicit merge rights from sharing a memory ID.
- **Wrong identity metadata:** preserve the original file; record a context correction and revise affected records. New sessions record corrected descriptors. Never repurpose an ID to represent a different actor or silently rewrite an old attribution.
- **Missing evidence:** state what is unavailable, reassess validation if needed, and record the reason. Archive stale results rather than pretending they remain current.
- **Sensitive information:** use a safe locator instead of copying secrets or needless personal data. Authorized removal of already-stored sensitive content is an exception to immutability: coordinate redaction of affected revisions/checkpoints/backups and leave a non-sensitive explanation. Do not claim complete erasure if backups cannot be checked.
- **Unknown schema version:** read as context if safe, but do not publish with a writer that does not understand the version. Migrations need an explicit plan, preserved history, and a new compatible checkpoint.

Host permissions, identity authentication, atomic filesystem operations, transport, and backups are outside the Markdown contract. Cooperation and an agreed single-writer publication process are required.

## Instruction records and rules view

Version 2 instructions require `x_authority: user`, `x_scope: project|task|session`, a concrete `x_applies_to`, and `x_change_type: issue|amend|revoke|clarify`. Project scope uses `all`; task/session scope names the target. These are separate literal values, not a combined string. A proposal by a contributor belongs in a decision, not a confirmed user instruction.

Every instruction has nonempty `User wording` and `Applicability` sections and user evidence. Accepted instructions are confirmed, active, and critical. Proposed/disputed instructions remain active and critical while awaiting clarification. Retired instructions require confirmed revocation evidence, archived retention, and `revoke`; only retired instructions may use `revoke`. Amendments, clarifications, and revocations require parents. Never change an instruction record back into another kind to remove its protection.

RULES has `Active instructions` columns **Instruction, Revision, State, Scope, Applies to, Validation, Rule**. Include exactly every selected instruction whose state is not retired, including proposed instructions visibly marked as such. Revision links target the same selections as INDEX; metadata and whitespace-normalized Summary text must match. This prevents accidental omission or stale duplicated wording. Retired instructions stay in INDEX and history.

The `Pending instruction changes` table has **Instruction, Revision, Issue** and exactly mirrors instruction candidates in INDEX. Later files are found by the ordinary pending inventory; a direct new instruction still controls before publication. All scopes are shown; applicability must be checked before acting. Empty tables use a following `None.` paragraph. A version 2 brief has `Explicit user instructions` with a link to its checkpoint's RULES.md, even with no instructions.

RULES is part of the immutable checkpoint, with matching schema, memory, checkpoint and parent IDs. START points to it. Its word count is separate from the brief target; compact mode must never omit rules to fit that target. Structural checks cannot prove user identity, assess scope intent, or establish that every chat message was captured.

## Version 2 migration

The validator reads versions 1 and 2. Preserve version 1 revisions and checkpoints. New publications use version 2; unchanged version 1 records may stay selected. Update the protocol, reference, and templates, review available user evidence, and create instruction revisions for operative explicit rules. An unsupported import remains proposed. Create a version 2 checkpoint with BRIEF, INDEX, RULES and the previous checkpoint as parent; carry all selections and dispositions forward. Replace START last with version 2 and all three links. Do not downgrade a version 2 publication chain or relabel an instruction as an ordinary record.
