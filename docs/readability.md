# Read and inspect a memory

Open `memory/START.md` in the project you intend to inspect. Read the selected BRIEF and RULES for the goal and applicable user constraints. The selected INDEX maps each record to the revision used for current work.

## Find a claim and its evidence

1. Search the selected INDEX by **Title** and **Kind**. Look for project terms, concepts and related work. The optional lookup returns exact revision paths and the recorded state, validation and retention. [Lookup command](validator.md#look-up-selected-knowledge)
2. Open the selected revision and read **Summary**, then **Evidence and attribution**. A confirmed finding points to supporting evidence. A hypothesis or disputed claim calls for checking the source and the reported uncertainty.
3. Follow **Related records** for another subject. Before relying on a linked claim as current, check its record ID in the selected INDEX.
4. Trace a change through the revision's **parents**, or use **parent_checkpoint** for an earlier publication. The INDEX's **Dispositions** table gives the reasons for rejected and duplicate candidates. Archived selections remain available for review.
5. Check the candidate inventory before acting on a potentially changed claim or rule. The audit output gives later arrivals their own paths. [Candidate discovery](../starter/memory/REFERENCE.md#discover-pending-work-without-rereading-history)

If a title search misses a likely record, use a different term or browse by kind. For a further pass, search only the selected revisions and consider their source links. Use a separate START and index for each independent memory.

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

Open the example at START. Find the confirmed title-preservation finding through the index and follow its evidence locator. Compare its parent to see how performer attribution was corrected. Then open the work overview to find the blocked export schema, the owner, and the missing decision. [Current example](../examples/readable-handoff/memory/START.md)

The directory gives Fixture Planner separate planning and review sessions. The two participants share fictional model and conversation descriptors but remain distinct through local IDs. Unknown time or tied latest contributions stay unknown instead of being guessed from filename order.

## Keep the views reliable

Rebuild both views with each publication and validate copied fields against the selected records. Never edit an old overview to make it appear current. A manual publisher uses the same tables as any optional renderer. There is no extra mutable dashboard to synchronize.

For low-context retrieval, read BRIEF and RULES, then relevant selected records. OVERVIEW and DIRECTORY are optional navigation aids; they do not expand the mandatory initial context. See the [file contract](../starter/memory/REFERENCE.md#overview-and-participant-directory) for exact coverage and last-contribution rules.
