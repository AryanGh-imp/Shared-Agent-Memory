# Instructions received after setup

This example is entirely fictional. The automated lifecycle test starts from the existing three-checkpoint note-exporter fixture; no new operating rule exists at that baseline.

| Stage | Fictional user message | Required memory behavior |
| --- | --- | --- |
| Mid-development | Use release/* branch names for this project. | Create a project/all instruction and publish it in RULES. |
| Later review | Change the branch prefix to feature/* throughout the project. | Append an amendment to the same record; preserve the old revision. |
| Narrow request | Use ASCII headings for the export-schema task only. | Add a task-scoped instruction; do not apply it to unrelated tasks. |
| Ambiguous update | Maybe the earlier branch rule should change again. | Keep the proposed change pending; do not silently replace the accepted rule. |
| Explicit revocation | The project branch-prefix rule is revoked. | Append a retired revision with the user source; remove only that rule from active RULES. |
| Next session | Continue the schema work. | Read the surviving task rule and its scope; the revoked project rule must not return. |

The test checks late candidate discovery, exact rules coverage, stale views, missing authority evidence, revocation history, source injection resistance, and a version 1 to version 2 transition. It runs only on disposable copies; it is not a claim about a live conversation or a model's behavior.
