# Two agents, one chat

All participants, messages, and evidence are fictional. Start at [MEMORY.md](memory/MEMORY.md). Use the files under memory/ to answer the questions before opening the answers.

1. What is the project goal?
2. Which project rule applies, and what task-specific rule arrived after the sample check?
3. What work is complete, and what evidence supports it?
4. Who performed and who recorded that work?
5. Which finding is confirmed, and which claim is still a hypothesis?
6. Which decision was superseded, and why?
7. What blocks the demo export, and who owns it?
8. What is the next action, and who takes it?
9. How do the files distinguish the two agents when their platform, model, and chat match?

<details>
<summary>Expected answers</summary>

| Question | Answer and evidence |
| --- | --- |
| Goal | Export project notes into a local Markdown handoff digest. [Memory](memory/MEMORY.md#current-snapshot) |
| Rules | Keep all notes offline. After the sample check the fictional user limited the demo to fictional input. [R-01](memory/RULES.md#r-01) · [R-02](memory/RULES.md#r-02) |
| Completed work | All three sample titles matched the local digest. [T-01](memory/WORK.md#t-01) · [Comparison](memory/sources/fixture-notes.md#local-sample-check) |
| Roles | Fixture Builder performed the check in ses-002. Fixture Planner recorded it in ses-003. [T-01](memory/WORK.md#t-01) |
| Finding and hypothesis | Three titles matched. The proposed preview might reduce reading time and has no timed trial. [F-01](memory/KNOWLEDGE.md#f-01) · [F-02](memory/KNOWLEDGE.md#f-02) |
| Replaced decision | Alphabetical order gave way to source order to keep related discussion in sequence. [D-01](memory/KNOWLEDGE.md#d-01) · [D-02](memory/KNOWLEDGE.md#d-02) |
| Blocker and owner | Mandatory metadata fields are unknown. Fixture Builder owns the demo export. [T-02](memory/WORK.md#t-02) |
| Next action | Fixture Planner asks the user which fields are mandatory. Fixture Builder proceeds after the answer. [T-02](memory/WORK.md#t-02) |
| Identity | agt-planner and agt-builder have distinct local IDs and sessions. Both use Fixture Host, Fixture Model, and fixture-chat-01. The Builder's session timestamp is unknown. [Participants](memory/PARTICIPANTS.md#sessions) |

</details>
