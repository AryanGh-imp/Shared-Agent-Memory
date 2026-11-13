# Validation report

Validation date: 2026-11-13. Runtime: Python 3.13 on Windows. The validator uses only the Python standard library and is distributed in [validator.md](validator.md).

## Observed results

All **47 deterministic checks passed**. The starter remains uninitialized; the fictional legacy fixture has nine selected records, fourteen revisions, three checkpoints, and no unresolved candidates. Its compact brief contains 121 whitespace-delimited words. These are word counts, not token measurements.

| Group | Checks | Result |
| --- | --- | --- |
| Structure, history, attribution, conflict inventory, and handoff | 25 | Passed |
| Fresh version 2 initialization from the copied starter | 1 | Passed |
| Instructions received after setup, scope, amendment, revocation, and migration | 21 | Passed |

## Instruction lifecycle

The test introduces a new user instruction after three existing checkpoints, publishes it, amends it, adds a task-scoped rule, preserves an ambiguous change as pending, and explicitly revokes the project-wide rule. The later handoff retains the task rule and the revoked rule's history. Legacy checkpoints remain byte-for-byte unchanged.

Mutation checks reject missing active rules, omitted pending changes, mismatched pointers and checkpoint IDs, non-user authority metadata, unconfirmed operative instructions, ambiguous targets, unsupported archival, invalid revocation, stale copied wording, and a compact brief that omits its rules link. Source text alone does not change selected rules.

## Public package review

The public package uses an explicit path allowlist: README, maintenance instructions, repository ignore rules, documentation, starter forms, and synthetic examples. The package audit checks relative links, heading anchors, file types, English-only public text, and common private-data patterns. Actual memory, user messages, local paths, and raw execution output are excluded from this report and the public kit. Use `--package . --tracked` after staging to audit the actual Git inventory.

## Limits

These results establish the documented file contract on the tested runtime. The handoff checks are deterministic fixture assertions and a reader walkthrough, not an independent model or cross-platform trial. Structural checks do not authenticate users, establish exclusive publication, interpret every scope conflict, or prove arbitrary text is free of private data. No remote service or runtime integration was tested.
