# Versioning and compatibility

The public kit starts at **0.1.0**. It is an early release: practical experience and changes in agent capabilities may require substantial changes to the layout, protocol, templates, or validation rules.

## Product release versus file schema

| Identifier | Current value | Purpose |
| --- | --- | --- |
| Product release | 0.1.0 | The documentation, starter, examples and optional validator distributed together. |
| schema_version | 3 | The exact fields and interpretation of newly written memory files. |
| Historical schemas | 1 and 2 | Earlier files retained for reading and explicit migration. |

Schema 1 introduced immutable records and checkpoints. Schema 2 added scoped user instructions and RULES. Schema 3 adds readable registration paths, explicit work ownership, OVERVIEW and DIRECTORY. These schema iterations precede the first public product release; they are not product releases 1.0.0, 2.0.0 or 3.0.0.

## Changes during 0.x development

- A patch release (`0.1.x`) should fix documentation or validation defects without deliberately changing valid authoring contracts. Stricter rejection of already-invalid data must be described.
- A minor release (`0.2.0`, for example) may change contracts incompatibly. Document the impact, schema support and migration procedure before adoption.
- Increase schema_version when the meaning or required structure of valid files changes. A documentation-only release need not change the schema.
- Do not promise stable 1.0 contracts before sufficient practical evaluation. Preserve history through migrations unless an explicit authorized redaction requires otherwise.

Readers may inspect known historical schemas. Writers must understand the selected schema and refuse unsupported publication. The included validator reads schemas 1, 2 and 3. New memories and new checkpoints use schema 3; unchanged legacy records can remain selected. Never rewrite a historical file's schema number to simulate migration.

## Upgrade and release procedure

Back up the memory, read the changelog, coordinate one publisher, and follow [schema 3 migration](../starter/memory/REFERENCE.md#schema-3-migration). Validate the new checkpoint before replacing START. If migration fails before pointer replacement, the known previous checkpoint remains current.

For a public release, keep this page, the README, documentation home, changelog and release notes on the same product version. Review the public tree and reachable Git history, then create a matching `v0.1.0` tag and GitHub release when publication is authorized. A local version label does not mean a remote release exists. Hosted documentation should identify the released version and distinguish later development changes.
