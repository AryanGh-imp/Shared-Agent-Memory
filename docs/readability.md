# Read a memory at a glance

Start at `memory/START.md`. Its links select one coherent checkpoint; opening an arbitrary checkpoint folder may show an unpublished or historical view.

## Find the person and the work

| Question | Open | What the answer means |
| --- | --- | --- |
| Who is represented here? | DIRECTORY | Participant names link to immutable registrations. Full UUIDs distinguish equal names. |
| What was their role? | DIRECTORY, then the session link | The declared responsibility for that particular session; it grants no permissions. |
| What did they last record? | DIRECTORY | The latest selected contribution with a known, unique time, or an explicit unknown. It is not online presence. |
| What is done or blocked? | OVERVIEW Work | Every active selected task, action and question, with state and evidence status. Archived items remain in INDEX. |
| Who owns the task? | OVERVIEW Owner, then the record | An evidenced assignment. The person recording a task need not own or perform it. |
| What changed? | OVERVIEW Changes | Selections added or revised since the parent checkpoint, attributed to their recorder and session. |
| What needs review? | OVERVIEW Pending review and INDEX | Reviewed pending candidates in this snapshot. Inventory files to find later arrivals. |
| What must I obey? | RULES | Scoped user rules and unresolved changes. Always read this alongside BRIEF. |

## Names that survive a handoff

New agent registrations look like `fixture-builder--agt-<full-uuid>.md`; sessions look like `check-export--ses-<full-uuid>.md`. The prefix makes the folder readable. The complete ID prevents collisions. Display names and roles do not authenticate identity.

The agent file introduces the participant before metadata. Session files introduce the purpose and declared role. Record files place their Summary first, so opening a revision answers what it says before showing its technical fields. The single metadata table remains machine-readable.

Do not rename historical registrations or make an alias file for the same ID. A returning participant needs an explicit continuity handoff; a new session can declare a changed role without rewriting its prior session. Legacy names remain valid and their registrations are exposed through the directory.

## Example walkthrough

Open [the current example entry point](../examples/readable-handoff/memory/START.md). The overview shows the schema task as blocked because mandatory fields are unknown. Its owner is Fixture Builder. The completed sample check was also performed by Fixture Builder, while Fixture Planner recorded the result during review. Following the record reveals the fictional evidence for both claims.

The directory gives Fixture Planner separate planning and review sessions. The two participants share fictional model and conversation descriptors but remain distinct through local IDs. Unknown time or tied latest contributions stay unknown instead of being guessed from filename order.

## Keep the views reliable

Rebuild both views with each publication and validate copied fields against the selected records. Never edit an old overview to make it appear current. A manual publisher uses the same tables as any optional renderer. There is no extra mutable dashboard to synchronize.

For low-context retrieval, read BRIEF and RULES, then relevant selected records. OVERVIEW and DIRECTORY are optional navigation aids; they do not expand the mandatory initial context. See the [file contract](../starter/memory/REFERENCE.md#overview-and-participant-directory) for exact coverage and last-contribution rules.
