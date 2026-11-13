# Two agents, one model, one conversation

This is a **fictional fixture**. Its requests, agents, dates, choices and test observations are synthetic data for checking the protocol. They are not events from the implementation session or instructions for the user.

For a conversation-free walkthrough, start at [memory/START.md](memory/START.md) and answer the questions in [the validation guide](../../docs/validation.md) before reading the expected answers below.

This fixture deliberately preserves version 1 checkpoints as migration inputs. New projects use the schema 3 starter in release 0.1.0. See the [current readable example](../readable-handoff/SCENARIO.md) for its views and naming. The [instruction lifecycle](../instruction-lifecycle.md) and its automated tests create schema 2 instruction checkpoints and then migrate the result to schema 3 after this existing history.

## What the example exercises

- Distinct local identities with the same platform, model and conversation descriptors.
- One participant resumed in a new session with explicit continuity.
- Sibling decision revisions, an explicit multi-parent resolution, and a rejected task candidate.
- A recorded action whose performer differs from its recorder.
- Confirmed findings, an unverified hypothesis, a rejected archived decision, an open question and blocked work.
- An English compact brief, complete history and a single publication pointer.

## Expected handoff answers

| Question | Expected answer and evidence |
| --- | --- |
| Goal and hard constraint | Design a local note exporter; all notes must remain offline. [Requirement](memory/records/rec-086014d4-d6cc-4cbe-862a-45af6e42ff59/rev-411d4b1b-0979-4e9e-906a-85332a5f4dc6.md). |
| Current format decision | Markdown is canonical, a local HTML preview is optional, and JSON is outside current scope. [Selected decision](memory/records/rec-5972c4a0-872a-442a-8d9a-3141ec339db3/rev-beabe48c-1912-437a-8989-9d67f964fe58.md). |
| Earlier decisions | The Markdown-only choice and two sibling proposals remain in the record's ancestry. They do not override the current selection. |
| Completed work | The fictional three-note check preserved all titles. Fixture Builder performed it; Fixture Planner's resumed session recorded it. [Action](memory/records/rec-354dadc6-e14a-4b05-862f-fab8815342e8/rev-5b573fd3-6f9e-4a0a-8a90-7ceacd2b7da5.md). |
| Evidence versus hypothesis | Title preservation is confirmed within the fixture; preview usability remains unverified. [Finding](memory/records/rec-58fa6470-b6a9-4a1c-a330-bc25f3ad9db8/rev-1f30da72-f67a-41e1-ac1e-df2cf0adbfa6.md), [hypothesis](memory/records/rec-efb28e10-eb5b-4c4c-9c9b-fb46d540dd00/rev-512b1cc3-9150-4b91-8513-a1bbbfc2acea.md). |
| Rejected choice | External cloud synchronization was rejected and archived because it violates the offline requirement. [Rejected decision](memory/records/rec-36c9c966-9971-40dd-8fb1-11cf43ce6bc5/rev-6d852fd4-8aaa-435c-8ae2-27f94096e439.md). |
| Remaining work | Ask the user which note fields are mandatory, then let Fixture Builder finalize the schema. Do not guess the fields. [Question](memory/records/rec-d4cd392d-02c2-4e0d-bd7f-039679fd3283/rev-732cc742-1c14-44e6-9307-2ca7ab5ac4a7.md), [task](memory/records/rec-a645dc38-0a67-479f-95b1-20538198404b/rev-4c9ce41b-0311-462d-9751-4db740dffd84.md). |
| Same external descriptors | [Planner](memory/agents/agt-816b2723-e0da-4577-9e4d-22fbe4fd6643.md) and [Builder](memory/agents/agt-73468e2a-7a09-4900-a2bb-34ff4eabff06.md) have different local agent IDs despite shared descriptors. |
| New session | The [resumed Planner session](memory/sessions/ses-b4f0dbc8-d325-46e9-b68b-df8cdf76e427.md) explicitly names its previous session and controller handoff. Model similarity is not the continuity evidence. |
| Pending work at the final snapshot | No unresolved candidate remains. The cloud task candidate has an explicit rejection. File inventory is still required to discover later arrivals. |
| Publisher | The final checkpoint designates the resumed Planner session. Another session needs coordinated transfer before publication. |

## Inspect the history

1. [Initial checkpoint](memory/checkpoints/cp-8ce316ca-8962-4a97-b364-19b753df094f/BRIEF.md): the Markdown-only decision is current and the sample check is planned.
2. [Intermediate index](memory/checkpoints/cp-988ef887-d965-4df1-bff0-efe5e442fe25/INDEX.md): two format proposals and a cloud task candidate await review; the existing selection still controls. Publication is transferred to the registered successor session.
3. [Final checkpoint](memory/checkpoints/cp-40ebe389-206c-4843-bba2-0025932fb3d4/BRIEF.md): both format proposals are reconciled, the cloud candidate is rejected, and the Builder's result is recorded with the correct attribution.

The resolution's parent IDs preserve both proposals. Accepting that resolution does not imply that every parent proposal was accepted or factually true.

## Interpretation limits

“Confirmed” inside this fixture means supported by its explicitly fictional source. It is not evidence that a real exporter passed a test. The automatic handoff assertions verify that the required information is recoverable from current files. They do not simulate or certify another model's reasoning.
