# Changelog

## 0.1.0 - 2026-11-13

Initial Markdown-only shared-memory kit.

- Portable setup and handoff protocol with immutable records, evidence, explicit revision selection, and coordinated checkpoint publication.
- Separate local participant and session identities, with provenance for known platform descriptors and explicit unknown values.
- Scoped user instructions captured throughout work, including amendments, revocations and unresolved changes.
- Readable participant/session filenames, human summaries, an overview of work and changes, and a participant directory showing recorded activity.
- Explicit task, action and question ownership separate from recording and performance attribution.
- Corrected repeated documentation, clarified historical reading and migration, and made template placeholders visible in Markdown.
- Added editorial and staged-content regression checks, strict metadata boundaries, and initialization tests that preserve the actual form structure.
- Audit every Git index entry for public release and check private starter storage before copying it into a host repository.
- Look up selected records by title and kind, open their evidence through exact revision links, and locate later candidates in the audit output.
- A self-contained starter, current and historical fictional examples, an optional standard-library validator, and documented migration from schemas 1 and 2 to schema 3.

File schema: **3**. Earlier schemas are retained for historical reading and migration. Contracts may change during 0.x development; see [versioning](docs/versioning.md). Deterministic validation results and evaluation limits are recorded in the [validation report](docs/validation-report.md).
