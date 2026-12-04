# Validation report - release 0.1.0

Original validation date: 2026-11-13. Runtime: Python 3.13 on Windows. Current file schema: 3. The optional validator uses only the Python standard library and is distributed in [validator.md](validator.md).

## Review findings and corrections

A full public-file review found repeated sections in README, architecture, operations, publishing and validation guidance, repeated migration prose, and duplicated requirements rows detached from their table. Repeated preparation had appended content to its previous output. The earlier 78 checks passed but did not cover these editorial failures; that result was insufficient to establish documentation quality.

The review removed the repetitions, restored one 25-row requirements table, aligned mandatory reading with each historical schema, and made schema 3 the clear destination for new publications. Template placeholders now remain visible in rendered Markdown. Copies of the portable protocol, reference, templates and registry guides are synchronized. Preparation from the same frozen input produces identical output.

The validator now checks editorial structure, requires schema 3 view templates, rejects a second metadata table, stops a missing section table from borrowing the next section's table, and accepts harmless blank lines before metadata. Its staged-package audit reads Git index blobs rather than working files. Bootstrap fills the actual form structure with test content instead of rebuilding it independently.

## Observed results

All **103 deterministic checks passed**. Tests use disposable copies and a temporary Git repository; audits leave the source package and index unchanged.

| Group | Checks | Result |
| --- | --- | --- |
| Legacy structure, history, attribution, conflicts and handoff | 25 | Passed |
| Initialization using the current copied forms | 1 | Passed |
| Instruction lifecycle and schema 1 to 2 to 3 migration | 23 | Passed |
| Readable views, attribution, metadata and required templates | 34 | Passed |
| Editorial structure, form regressions and staged package content | 20 | Passed |

The starter is uninitialized. The legacy fixture retains nine selected records, fourteen revisions and three checkpoints. The current readable fixture has two participants, three sessions, seven selected records, nine revisions and three checkpoints. Both fixtures have no pending candidates at their selected snapshots. The current compact brief has 132 whitespace-delimited words; this is not a token measurement.

## What the checks establish

The instruction lifecycle introduces rules after an existing history, amends and revokes them, preserves scoped instructions and unresolved interpretations, then migrates its schema 2 result to schema 3. Every earlier structured file remains byte-for-byte unchanged. Legacy registration paths remain intact.

The readable fixture rejects missing or inconsistent views, duplicate identities or rows, nonportable registration filenames, incorrect task owners, missing assignment basis, invented roles and work states, omitted changes, metadata leaking into summaries, and next actions linked to superseded records. Unknown times cannot support a claimed latest contribution. Equal display names remain distinct by full IDs. A selected-finding check verifies corrected performer attribution and preserved history without claiming another test run. Later candidate files and registrations do not rewrite an old snapshot.

The package suite reproduces repeated README sections and paragraphs, detached and duplicate requirement rows, malformed tables, differing staged and working content, staged private-data patterns, untracked link targets, portable-copy drift, and staged symlinks. Valid fenced examples and identical rows in separate tables remain allowed. Two tests corrupt the starter form's section structure and verify that initialization fails.

Current and legacy handoff checks confirm that the fixtures expose goals, rules, completed work, writer-versus-performer attribution, blockers and the next action. Their source records, registrations and checkpoint history were also read during the review.

## Public package and rendering review

All 116 public files were covered by the review: 115 Markdown files and `.gitignore`. Identical portable copies were verified by content equality. The package audit checks local links and anchors, exact path case, allowed paths and file types, editorial structure, public-language patterns, common private-data patterns and operating-copy synchronization. Historical fixture records and checkpoints are unchanged.

A separate local render check parsed all 115 Markdown files with Marked. Browser assertions confirmed six README headings, one requirements table with 25 rows, and visible record-template placeholders. The rendered README, requirements and record template were visually inspected. These authoring tools and generated outputs are outside the distributable kit and add no runtime dependency.

Actual project memory, source conversations, personal paths, private validation output and execution scripts are excluded from the public kit. Before publication, use `--package . --tracked` and inspect the staged diff and reachable Git history. The staged check validates the exact proposed commit even if working files differ. Pattern checks supplement content review; they cannot prove that arbitrary prose contains no private information.

## P0 release privacy follow-up

On 2026-12-04, all **108 deterministic checks passed** on Windows with Python 3.13.18. This includes the previous 103 checks, the schema 1 to 2 to 3 migration, and five new checks.

| New check | Observed result |
| --- | --- |
| Staged private paths | A disposable package index had 121 entries. The five fictional paths under `memory/`, `private/`, `local/`, `.idea/` and `.vscode/` were all rejected. |
| Working tree and Git index | The draft audit accepted the working tree with the same local private folders present. The tracked audit accepted the clean baseline index with 116 entries and zero inventory rejections. |
| Empty Git index | The audit rejected the empty inventory and reported zero entries. |
| Private starter setup | In a fresh Git repository, normal staging added the public files and the host ignore rule. The starter and a fictional local note stayed outside the index. |
| Existing memory entry | The index check detected a tracked starter file while the ignore check confirmed the rule. |

An additional CLI check rejected a disposable four-entry Git index, reported all three disallowed paths, and exited with status 1. The setup and release guidance was also rendered and checked for links, ordered steps, and command formatting.

The release audit checks the entire staged path inventory and scans the approved blobs for common private-data patterns. Review staged prose and reachable history before public sharing.

## Scoped retrieval follow-up

On 2026-12-04 the release suite passed 117 checks on Windows. The [engineering review](engineering-review.md#f-scenario-results) records the new regressions, twelve scenario outcomes, lookup measurements and remaining gaps.

## Limits

These are deterministic file-contract checks, a source review and a local rendering review. Independent model and cross-platform trials remain unperformed. No live agent integration, cloud synchronization, network publication or hosted documentation service was tested. Structural checks cannot authenticate identity, establish exclusive publication, interpret every instruction conflict, or prove that evidence supports a semantic claim. Those remain responsibilities of the deployment and reviewer.
