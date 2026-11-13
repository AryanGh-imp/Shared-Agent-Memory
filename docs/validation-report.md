# Validation report - release 0.1.0

Validation date: 2026-11-13. Runtime: Python 3.13 on Windows. Current file schema: 3. The optional validator uses only the Python standard library and is distributed in [validator.md](validator.md).

## Observed results

All **78 deterministic checks passed**. Tests operate on disposable copies; the audit entry points did not modify their input files.

| Group | Checks | Result |
| --- | --- | --- |
| Legacy structure, history, attribution, conflicts and handoff | 25 | Passed |
| Initialization from the current copied starter | 1 | Passed |
| Instruction lifecycle and schema 1 to 2 to 3 migration | 23 | Passed |
| Readable names, ownership, snapshot views and attribution | 29 | Passed |

The starter is uninitialized. The legacy fixture retains nine selected records, fourteen revisions and three checkpoints. The current readable fixture has two participants, three sessions, seven selected records, nine revisions and three checkpoints. Both fixtures have no pending candidates at their selected snapshots. The current compact brief has 132 whitespace-delimited words; this is not a token measurement.

## What the checks establish

The instruction lifecycle introduces rules after an existing history, amends and revokes them, preserves scoped instructions and unresolved interpretations, then migrates its schema 2 result to schema 3. Every earlier structured file remains byte-for-byte unchanged. Legacy registration paths remain intact.

The readable fixture rejects missing or inconsistent views, duplicate identities or rows, nonportable registration filenames, incorrect task owners, missing assignment basis, invented roles and work states, omitted changes, metadata leaking into summaries, and next actions linked to superseded records. Unknown times cannot support a claimed latest contribution. Equal display names remain distinct by full IDs. A selected-finding check verifies corrected performer attribution and preserved history without claiming another test run. Later candidate files and registrations do not silently rewrite an old snapshot.

Current and legacy handoff checks confirm that the fixture exposes goals, rules, completed work, writer-versus-performer attribution, blockers and the next action. The current example was also reviewed as a reader walkthrough against its source records.

## Public package review

The reviewed public package contains 116 files under an explicit allowlist: README, changelog, maintenance instructions, repository ignore rules, documentation, starter, and fictional examples. Checks cover local relative links and anchors, exact path case, allowed file types, public-language patterns, common private-data patterns and synchronized operating copies. Historical fixture records and checkpoints are preserved.

Actual project memory, source conversations, personal paths, private validation output and execution scripts are excluded from the public kit. Before publication, use `--package . --tracked` and inspect the staged diff and reachable Git history. Pattern checks supplement content review; they cannot prove that arbitrary prose contains no private information.

## Limits

These are deterministic file-contract checks and a reader walkthrough, not an independent model or cross-platform trial. No live agent integration, cloud synchronization, network publication or hosted documentation service was tested. Structural checks cannot authenticate identity, establish exclusive publication, interpret every instruction conflict, or prove that evidence supports a semantic claim. Those remain explicit responsibilities of the deployment and reviewer.
