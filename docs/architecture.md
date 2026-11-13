# Architecture and decisions

## Design target

Transfer enough reliable context for another participant to resume useful work. Optimize for readable files, explicit provenance, inexpensive retrieval, and recoverable changes. The [coverage table](requirements.md) defines the public requirements.

There are three data layers:

1. **Current view:** `START.md` selects one immutable checkpoint. Its `BRIEF.md` is the reading entry point; its `INDEX.md` selects exact record revisions.
2. **Evidence and history:** one full record revision per Markdown file. Revisions form a parent graph within each record. Checkpoints form a separate publication chain.
3. **Participation:** independently assigned local agent IDs and session IDs, with external identity fields left unknown when unavailable.

An agent follows this path:

`START → PROTOCOL → current BRIEF and RULES → relevant INDEX rows → selected records → sources if needed`

Before writing or relying on a potentially stale claim, it also checks for unpublished candidates. A new contribution follows:

`register identity → create revision candidate → review base and evidence → create checkpoint → update START last`

## A1. Markdown is the storage format

Use ordinary headings, tables, and relative links. Metadata is a small Markdown table, not an embedded database. All durable files, including optional evidence and instructions, have a `.md` extension. Reference existing code and artifacts by locator instead of copying them into memory.

**Benefit:** any model, editor, or human can read the memory, and moving the folder with the project preserves local links.

**Cost:** files do not validate or update themselves. A participant must follow the protocol; a project may later add an optional adapter without changing the canonical format. No adapter is required or shipped as a runtime.

## A2. Separate a brief from the revision index

Every schema 3 checkpoint contains five publication files: `BRIEF.md`, `INDEX.md`, `RULES.md`, `OVERVIEW.md`, and `DIRECTORY.md`. They carry the same memory and checkpoint IDs. All five are completed and validated before `START.md` points to them.

**Benefit:** a small-context agent reads the brief, then searches the index rather than loading history. The larger index records precise selections, including completed and archived material.

**Cost:** the index repeats a few fields from records for navigation. These are checked copies, not another source of truth. The selected revision supplies the content; the checkpoint supplies the selection.

The brief must cite selected revisions for substantive statements. If it conflicts with a selected record, pause reliance and repair the checkpoint. A summary never overrides its evidence.

## A3. Append revisions; serialize publication

Revisions and checkpoints are immutable once completed. Corrections create another file with a reason and parent references. Each revision is a full, concise statement of the current record, so readers do not replay deltas. `START.md` is the only routinely replaced control file.

Contributors can write candidates concurrently to fresh paths. Only the session designated by the currently published checkpoint may publish the next checkpoint. It rechecks the entry point before replacing it. The protocol requires real coordination for exclusive publication; a check followed by a write is not an atomic lock.

**Benefit:** attribution and conflicting work survive, while readers see one coherent snapshot. Interrupted candidate writes cannot become current merely by appearing in a folder.

**Cost:** publication is serialized. A file protocol cannot prevent an uncooperative process from overwriting files or prove who wrote them. Cross-device synchronization and file permissions are host responsibilities.

## A4. Distinguish currentness, meaning, and evidence

- **Currentness:** the published index selects a revision. Older revisions remain historical even if their original state says `accepted` or `confirmed`.
- **State:** depends on the record kind, such as an accepted decision or an open question.
- **Validation:** indicates evidence strength, such as `confirmed`, `unverified`, or `disputed`.
- **Retention:** `active` or `archived`; archiving does not erase the last selected revision.

**Benefit:** an accepted decision is not accidentally described as a proven fact; a finished task is distinguishable from an abandoned task; a hypothesis remains explicit.

**Cost:** a few separate fields require discipline. The [reference](../starter/memory/REFERENCE.md) limits their vocabulary and provides templates.

## A5. Identity is locally assigned, not inferred

Mint a local agent ID independently of model, platform, and chat. Mint a fresh local session ID for each work session. Reuse an agent ID only with an explicit continuity handoff from that participant or its controller. Two contributors with the same model and chat still get separate local agent and session IDs.

External metadata is descriptive and its basis is recorded. Unknown data stays `unknown`. Local registration is self-asserted bookkeeping, not authentication. The writer in a revision does not automatically become the original investigator, performer, approver, or user.

**Benefit:** the system works without proprietary identifiers and prevents common attribution mistakes.

**Cost:** it cannot prove that two sessions represent the same underlying actor. If continuity cannot be established, create a new agent identity and explain the uncertainty.

## A6. Keep evidence close without duplicating available material

Store concise claims and pinpoint sources. Preserve otherwise ephemeral evidence in `sources/*.md` when appropriate. Identify a user instruction, an observation, a test output, and an agent proposal as different kinds of sources. Do not promote a repeated claim to confirmed status merely because several agents repeated it.

**Benefit:** another participant can verify the basis of a claim without rereading everything.

**Cost:** external evidence can disappear. Record that loss and reassess affected claims when it matters; do not silently recreate missing evidence.

## A7. Compress the active view, preserve the ledger

Use compact, standard, or extended reading modes. Keep the goal, hard constraints, current state, material uncertainty, controlling decisions, and next safe action in every brief. Archive inactive records through new revisions; keep their selected rows in the index. Search completed actions and findings before repeating work.

**Benefit:** context costs follow the current task more closely than project age.

**Cost:** an index and historical metadata still grow. For unusually large projects, use separate memory roots per independent workstream with an explicit parent-project pointer. Define cross-root references as external; do not silently merge their IDs or authority. Automatic indexing and semantic search remain optional future adapters.

## A8. Documentation is the portable interface

The starter includes its protocol, schema reference, and templates so a copied memory root can operate without this repository. Platform-specific agent-instruction files merely point to the same entry point.

**Benefit:** the workflow survives a switch of model, chat, editor, or host.

**Cost:** instruction-following quality varies. The validation suite checks the file contract and worked handoff scenarios. An actual deployment should additionally exercise its chosen agents and file transport.

## Deliberate boundaries

Release 0.1.0 has no background process, automatic identity discovery, authentication, distributed lock, automatic merge, token billing, or guaranteed model behavior. Git may provide an additional backup, but correct operation does not require it. The system supports cooperative agents and human review on files; its guarantees depend on that cooperation and reliable storage.

## A9. Explicit instructions have a permanent reading path

Schema 2 introduced an `instruction` record kind and a `RULES.md` view inside each checkpoint. Instructions can arrive in any message, review, or handoff. They are captured before dependent work, carry a declared scope and source, and stay visible until an evidenced amendment or revocation changes them.

The view repeats each selected non-retired instruction's summary and metadata for inexpensive retrieval. A validator checks exact coverage and text against the selected revisions. Details and original wording remain in records; a summary is never independent authority. A concise brief always points to the rules, including in compact mode.

This costs one small publication file and an additional read. It prevents a late instruction from disappearing among ordinary findings or being omitted to meet a brief word target. Schema 1 and 2 history remains readable; new publications use schema 3 without rewriting old files.

## A10. Readable views belong to the checkpoint

The overview lists selected work, owners, changes from the parent, and pending review. The directory joins registration names with session roles and selected recorded contributions. Keeping both inside the checkpoint prevents a separately mutable dashboard from disagreeing with the published index. Their copied values are validated against their sources.

Readable filename prefixes help folder browsing while full IDs retain uniqueness. Existing registration paths remain stable. Session roles can change across sessions; task owners are recorded separately from writers and performers. Unknown times prevent a claim about the latest contribution.

This adds two publication files but no required initial machine read or runtime. People can navigate them; a compact agent still reads BRIEF, RULES and task-relevant records. These views report the selected snapshot and never imply live presence. Product release 0.1.0 and file schema 3 have distinct meanings, documented in the versioning policy.

## A10. Readable views belong to the checkpoint

The overview lists selected work, owners, changes from the parent, and pending review. The directory joins registration names with session roles and selected recorded contributions. Keeping both inside the checkpoint prevents a separately mutable dashboard from disagreeing with the published index. Their copied values are validated against their sources.

Readable filename prefixes help folder browsing while full IDs retain uniqueness. Existing registration paths remain stable. Session roles can change across sessions; task owners are recorded separately from writers and performers. Unknown times prevent a claim about the latest contribution.

This adds two publication files but no required initial machine read or runtime. People can navigate them; a compact agent still reads BRIEF, RULES and task-relevant records. These views report the selected snapshot and never imply live presence. Product release 0.1.0 and file schema 3 have distinct meanings, documented in the versioning policy.

## A10. Readable views belong to the checkpoint

The overview lists selected work, owners, changes from the parent, and pending review. The directory joins registration names with session roles and selected recorded contributions. Keeping both inside the checkpoint prevents a separately mutable dashboard from disagreeing with the published index. Their copied values are validated against their sources.

Readable filename prefixes help folder browsing while full IDs retain uniqueness. Existing registration paths remain stable. Session roles can change across sessions; task owners are recorded separately from writers and performers. Unknown times prevent a claim about the latest contribution.

This adds two publication files but no required initial machine read or runtime. People can navigate them; a compact agent still reads BRIEF, RULES and task-relevant records. These views report the selected snapshot and never imply live presence. Product release 0.1.0 and file schema 3 have distinct meanings, documented in the versioning policy.

## A10. Readable views belong to the checkpoint

The overview lists selected work, owners, changes from the parent, and pending review. The directory joins registration names with session roles and selected recorded contributions. Keeping both inside the checkpoint prevents a separately mutable dashboard from disagreeing with the published index. Their copied values are validated against their sources.

Readable filename prefixes help folder browsing while full IDs retain uniqueness. Existing registration paths remain stable. Session roles can change across sessions; task owners are recorded separately from writers and performers. Unknown times prevent a claim about the latest contribution.

This adds two publication files but no required initial machine read or runtime. People can navigate them; a compact agent still reads BRIEF, RULES and task-relevant records. These views report the selected snapshot and never imply live presence. Product release 0.1.0 and file schema 3 have distinct meanings, documented in the versioning policy.

## A10. Readable views belong to the checkpoint

The overview lists selected work, owners, changes from the parent, and pending review. The directory joins registration names with session roles and selected recorded contributions. Keeping both inside the checkpoint prevents a separately mutable dashboard from disagreeing with the published index. Their copied values are validated against their sources.

Readable filename prefixes help folder browsing while full IDs retain uniqueness. Existing registration paths remain stable. Session roles can change across sessions; task owners are recorded separately from writers and performers. Unknown times prevent a claim about the latest contribution.

This adds two publication files but no required initial machine read or runtime. People can navigate them; a compact agent still reads BRIEF, RULES and task-relevant records. These views report the selected snapshot and never imply live presence. Product release 0.1.0 and file schema 3 have distinct meanings, documented in the versioning policy.
