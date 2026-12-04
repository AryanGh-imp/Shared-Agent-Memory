# File contract and operating reference - schema 3 (release 0.1.0)

Use UTF-8 Markdown, portable relative links, and lowercase ASCII IDs. Normal prose may use the user's chosen language. All filenames below are case-sensitive for portability, even on a case-insensitive host.

## Layout and identifiers

```text
memory/
  START.md
  PROTOCOL.md
  REFERENCE.md
  templates/{agent,session,record,instruction,brief,index,rules,overview,directory}.md
  agents/<display-name>--agt-<uuid>.md
  sessions/<short-purpose>--ses-<uuid>.md
  records/rec-<uuid>/rev-<uuid>.md
  checkpoints/cp-<uuid>/{BRIEF,INDEX,RULES,OVERVIEW,DIRECTORY}.md
  sources/<descriptive-name>.md                 optional
```

Actual IDs use a prefix and a full UUID version 4, for example `agt-2c3568b2-0b38-4d6d-91b4-9e883f619a42`. Prefixes are `mem`, `agt`, `ses`, `rec`, `rev`, and `cp`. Mint IDs with the host's UUID facility or receive unique IDs from the coordinator; check for an existing path and never overwrite on collision. IDs are scoped to the memory instance. Two independent memories may not be silently merged.

Metadata is the single `Field | Value` table in the file; a second metadata table is invalid. Keys are unique and stable. Use plain IDs, comma-and-space-separated parent IDs, and the exact enum strings below. Do not put multiline text or unescaped `|` characters in table cells. Use `none` only for a known empty relationship, and `unknown` for unavailable information. Placeholders in `templates` must be replaced before publication. Backticks keep angle-bracket placeholders visible in Markdown; replace the entire marked placeholder, including its backticks and angle brackets, with the plain value. Rewrite instructional body text for the actual record. Additional information belongs in body sections or `x_` extension fields; required keys retain their meaning.

Every completed identity, session, revision, checkpoint file, and `START.md` ends with `<!-- shared-memory:complete -->`. The footer detects an ordinary interrupted write; it is not a checksum or security boundary. Protocol, reference, template, and source documents do not require this footer.

## Required fields

| File | Required fields |
| --- | --- |
| All structured files | `schema_version` (3 for new files; 1 and 2 retained for legacy history), `memory_id` |
| START | `current_checkpoint`, `brief`, `index`, `rules`, `overview`, `directory` |
| Agent | `agent_id`, `local_display_name`, `registered_at`, `registered_by`, `identity_basis` |
| Session | `session_id`, `agent_id`, `registered_at`, `started_at`, `previous_session`, `continuity_basis`, `platform`, `model_name`, `model_version`, `conversation_id`, `external_session_id`, `x_role` |
| Record revision | `record_id`, `revision_id`, `kind`, `state`, `validation`, `retention`, `priority`, `parents`, `agent_id`, `session_id`, `recorded_at`, `change_reason` |
| BRIEF | `checkpoint_id`, `parent_checkpoint`, `created_by`, `session_id`, `created_at`, `next_publisher_session`, `publication_basis`, `language`, `detail_mode`, `read_budget_tokens`, `settings_basis` |
| INDEX / RULES / OVERVIEW / DIRECTORY | `checkpoint_id`, `parent_checkpoint` |
| Task / action / question revision | Normal record fields plus `x_owner`, `x_owner_basis` |
| Instruction revision | Normal record fields plus `x_authority`, `x_scope`, `x_applies_to`, `x_change_type` |

An uninitialized starter has `memory_id: unassigned`, `current_checkpoint: none`, `brief: none`, `index: none`, `rules: none`, `overview: none`, and `directory: none`. No other structured instance may use `unassigned` as a memory ID. A published START links to the BRIEF, INDEX, RULES, OVERVIEW, and DIRECTORY within its named checkpoint. All five carry the same memory ID, checkpoint ID, and parent checkpoint. Dates are UTC ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`) when available, otherwise `unknown`. Do not invent time precision; use `unknown` and put a known partial date in prose.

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

## Find current knowledge

Choose the intended project's START before searching. In its selected INDEX, use record kind and words from the Title to find likely matches. Read the exact selected revision's Summary and supporting evidence. To widen a search, browse related records by ID or search the text of selected revisions. Recheck selection before relying on a related or historical link as current.

Use lifecycle fields to decide what a match supports. Validation records the strength of the available evidence. Retention controls whether an item normally appears in active work. Use parents to inspect why a record changed and the published Dispositions table to review rejected or duplicate candidates. Compare an existing claim and its evidence before opening a new record for the same subject.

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

Schema 2 and 3 instructions require `x_authority: user`, `x_scope: project|task|session`, a concrete `x_applies_to`, and `x_change_type: issue|amend|revoke|clarify`. Project scope uses `all`; task/session scope names the target. These are separate literal values, not a combined string. A proposal by a contributor belongs in a decision, not a confirmed user instruction.

Every instruction has nonempty `User wording` and `Applicability` sections and user evidence. Accepted instructions are confirmed, active, and critical. Proposed/disputed instructions remain active and critical while awaiting clarification. Retired instructions require confirmed revocation evidence, archived retention, and `revoke`; only retired instructions may use `revoke`. Amendments, clarifications, and revocations require parents. Never change an instruction record back into another kind to remove its protection.

RULES has `Active instructions` columns **Instruction, Revision, State, Scope, Applies to, Validation, Rule**. Include exactly every selected instruction whose state is not retired, including proposed instructions visibly marked as such. Revision links target the same selections as INDEX; metadata and whitespace-normalized Summary text must match. This prevents accidental omission or stale duplicated wording. Retired instructions stay in INDEX and history.

The `Pending instruction changes` table has **Instruction, Revision, Issue** and exactly mirrors instruction candidates in INDEX. Later files are found by the ordinary pending inventory; a direct new instruction still controls before publication. All scopes are shown; applicability must be checked before acting. Empty tables use a following `None.` paragraph. A schema 2 or 3 brief has `Explicit user instructions` with a link to its checkpoint's RULES.md, even with no instructions.

RULES is part of the immutable checkpoint, with matching schema, memory, checkpoint and parent IDs. START points to it. Its word count is separate from the brief target; compact mode must never omit rules to fit that target. Structural checks cannot prove user identity, assess scope intent, or establish that every chat message was captured.

## Version 2 migration

Historical schema 2 introduced RULES alongside BRIEF and INDEX. It could select unchanged schema 1 records while representing operative user rules as instruction revisions. The validator retains this format for historical reading and migration tests. New publications use [schema 3](#schema-3-migration); do not create new schema 2 checkpoints or downgrade the publication chain.

## Readable registration names

For new schema 3 agent and session files, use a lowercase ASCII slug of 1-48 characters: words containing a-z and 0-9 joined by single hyphens. Append `--` and the full prefixed UUID. For example, `fixture-builder--agt-2c3568b2-0b38-4d6d-91b4-9e883f619a42.md`. Two equal names remain distinct through their full IDs. IDs in metadata, not labels or slug fragments, resolve identity.

Keep existing schema 1 and 2 registration paths unchanged. There must be exactly one registration per ID; do not create an alias copy. Never rename an established registration to reflect a role change: a later session declares the new role. A context correction may explain a wrong name without overwriting history. `agents/README.md` and `sessions/README.md` are optional static navigation guides, excluded from registry discovery.

An agent/session file begins with a short human introduction; a record starts with its `Summary` before the first metadata table. The single `Field / Value` table remains the metadata source. Session `x_role` is a declared responsibility or `unknown`, not authenticated identity or permission. Keep the `Session purpose` section short enough to use as a directory link label.

## Work ownership

Schema 3 task, action, and question revisions require `x_owner` and `x_owner_basis`. An owner is a registered agent ID, `user`, `unassigned` (known not assigned), or `unknown` (assignment unavailable). A named owner needs an identifiable assignment basis. Evidence identifies who actually performed work separately. The recorder's ID must never be substituted for an unknown owner. Legacy records without these fields display `unknown`; migrate a known assignment through a new supported revision.

## Overview and participant directory

Every schema 3 checkpoint includes immutable `OVERVIEW.md` and `DIRECTORY.md`. Both carry matching checkpoint metadata and the sentence **Last recorded state; not live activity.** BRIEF links to both. START links to all five checkpoint files; readers validate those links before trusting a view. Views are checked copies of source data, not independent facts. Checking the view headers and links is required; loading their full bodies is optional for compact machine retrieval. BRIEF and RULES remain mandatory.

OVERVIEW has the exact tables in its template:

- `Work`: every selected active task, action, and question, including completed active work. Item links use the exact selected revision's title. Copy kind, state, validation and normalized Summary; owner comes from x_owner or unknown for legacy data. Registered owners link to their registration with local_display_name as label.
- `Changes`: every added or revised selection compared with the parent checkpoint; initial publication lists all selections as added. Copy the title and Summary. Link the actual writer by local_display_name and session by normalized Session purpose plus ` / ` plus the first 12 characters of the session ID. This is recording attribution, not a performer claim.
- `Pending review`: exactly the INDEX pending table, with no omitted issue or owner. Later candidates are outside this reviewed snapshot and require inventory.
- `Next action`: concise prose supported by selected records, including owner and prerequisite or explicit unknown. This section cannot create assignments or override RULES.

DIRECTORY has one `Sessions` table with **Participant, Role, Session, Last recorded contribution, Recorded at**. One row represents one inspected session. Include the checkpoint writer, designated next publisher, and writers of all selected and listed pending revisions. Additional inspected sessions may be listed, including sessions of assigned owners. A later registration does not retroactively change a historical roster. Work links the registration of each known owner even when that participant has no inspected session in this directory.

Participant and session links use the same labels as Changes. Role copies session x_role, or unknown for a legacy session. For each listed session, consider only revisions selected by this checkpoint and written by that session. Show the uniquely latest recorded_at revision using its title as label. If any relevant time is unknown or the latest time is tied, use unknown in both last-contribution and time cells; if there are no contributions use none / unknown. Never choose a winner by filename or filesystem modification time. This is the latest recorded contribution within the snapshot, not a heartbeat or guarantee of present activity. The directory does not assert which session is currently running.

A manually maintained view follows the same contract as an optional renderer. Empty tables are followed by `None.`. Escape literal vertical bars in cells. A validator checks all copied fields, links, coverage and change rows; a human still checks assignment evidence and the next action.

## Schema 3 migration

Release 0.1.0 uses schema 3. Product releases and integer file schemas are separate identifiers. Schema 1 and 2 remain readable historical formats, with no promise that future 0.x releases preserve every authoring contract.

Inventory and back up the current memory; coordinate one publisher. Preserve old identities, sessions, revisions and checkpoints byte for byte. Update the portable protocol, reference and templates. Register any new writer/session using readable paths. Review user rules (including a schema 1 memory's existing requirements) and uncertain imported claims. Create instruction revisions where needed, and new work revisions for verified ownership; never fabricate a missing source or role.

Create a schema 3 checkpoint with the old checkpoint as parent, carrying every selection and disposition forward. Existing schema 1/2 records may remain selected. Build RULES plus the two readable views, validate them, and replace START last with schema 3 and all five links. Keep legacy paths and original IDs; do not relabel old files as schema 3. Older writers must stop at an unknown schema. Recovery from a failed migration uses the last known published pointer, not the newest folder. A later publication must never downgrade schema.
