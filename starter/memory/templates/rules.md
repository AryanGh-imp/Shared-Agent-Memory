# `<Project name>` - user instructions

| Field | Value |
| --- | --- |
| schema_version | 3 |
| memory_id | `<memory-id>` |
| checkpoint_id | `<checkpoint-id>` |
| parent_checkpoint | none |

Read every active row before work. Check scope and selected records for conditions. Direct current user instructions take precedence over stale memory. This view does not grant additional authority.

## Active instructions

| Instruction | Revision | State | Scope | Applies to | Validation | Rule |
| --- | --- | --- | --- | --- | --- | --- |

None. Include every selected instruction except retired ones; copy its Summary exactly into Rule as a single whitespace-normalized cell.

## Pending instruction changes

| Instruction | Revision | Issue |
| --- | --- | --- |

None. Copy instruction candidates and their issues from INDEX. Inventory later arrivals before dependent work.

<!-- shared-memory:complete -->
