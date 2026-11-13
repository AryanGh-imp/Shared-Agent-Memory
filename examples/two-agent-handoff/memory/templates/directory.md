# `<Project name>` - participants and sessions

Last recorded state; not live activity. Read [BRIEF.md](BRIEF.md), [RULES.md](RULES.md), and [INDEX.md](INDEX.md).

| Field | Value |
| --- | --- |
| schema_version | 3 |
| memory_id | `<memory-id>` |
| checkpoint_id | `<checkpoint-id>` |
| parent_checkpoint | none |

## Sessions

| Participant | Role | Session | Last recorded contribution | Recorded at |
| --- | --- | --- | --- | --- |

None. Use one row per inspected session. Include the checkpoint writer, next publisher if assigned, and writers of every selected and pending revision. Participant links use local_display_name. Role copies session x_role or unknown for legacy sessions. Session links use normalized Session purpose followed by " / " and the first 12 characters of the session ID.

For each session, show its uniquely latest dated selected revision using the record title as link label. If any selected contribution has an unknown time or the latest time is tied, use unknown for both contribution and time. Use none / unknown when there are no selected contributions. Recording a result does not make the recorder its performer. Do not derive online status from timestamps.

<!-- shared-memory:complete -->
