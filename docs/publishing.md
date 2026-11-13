# Preparing a public repository

Distribute the protocol, uninitialized starter, public documentation, and explicitly synthetic examples. Keep real memory instances, user instructions, conversations, attachments, and development observations outside the published tree.

The repository ignore rules cover local `memory/`, private folders, editor settings, common credentials, and temporary outputs. They do not remove already tracked files and can be bypassed by force-adding a path. Inspect actual staged content and every reachable commit before publishing.

## Release review

1. Run the validator on the starter and fictional examples, including instruction lifecycle tests. Audit the public package using an explicit tracked-file inventory.
2. Stage only intended public paths. Inspect file names and the full staged diff. Confirm examples are English and synthetic, and links do not point into private memory.
3. Review reachable history for private paths, user messages, local machine paths, account identifiers, tokens, keys, and other sensitive values. Report categories and locations without printing secret values. Commit author metadata is separate from file content and should use the configured release identity.
4. If sensitive content has already been committed, stop publication and coordinate a history repair and credential rotation where needed. Removing a file in a later commit does not erase history.
5. Make focused commits with a concrete behavior change, rationale, and actual validation. Verify the final tracked tree and clean working state. Publish only when requested.

Pattern scans are a supplementary check, not proof that arbitrary prose contains no private information. Combine them with content review and a strict public path allowlist. The validator does not contact external services.

The `.gitignore` file is repository configuration. Canonical memory files and the distributable documentation remain Markdown. A copied memory may deliberately contain another project's private data and should receive its own sharing policy.

## Initial 0.1.0 release

Use the [versioning policy](versioning.md) and [changelog](../CHANGELOG.md) for the release description. The public product version is 0.1.0; the current file schema is 3. Keep relative documentation links intact when publishing the repository. The documentation home is [docs/README.md](README.md).

Before tagging, confirm the repository destination, access policy, license choice, and release notes with the maintainer's existing instructions. This kit does not supply an assumed license grant. A release/version label in Markdown is not evidence of a GitHub publication. Create the matching tag and hosted release only as part of an authorized publication.

Commit messages should explain the product change and its reason. Include validation when it helps review; omit session narration, personal installation details, and tool-authorship claims. Reword unpublished local history only after a recoverable backup, preserving trees, author identity, ordering and parent relationships. Shared history requires coordinated handling and must not be force-pushed without authorization.

## Initial 0.1.0 release

Use the [versioning policy](versioning.md) and [changelog](../CHANGELOG.md) for the release description. The public product version is 0.1.0; the current file schema is 3. Keep relative documentation links intact when publishing the repository. The documentation home is [docs/README.md](README.md).

Before tagging, confirm the repository destination, access policy, license choice, and release notes with the maintainer's existing instructions. This kit does not supply an assumed license grant. A release/version label in Markdown is not evidence of a GitHub publication. Create the matching tag and hosted release only as part of an authorized publication.

Commit messages should explain the product change and its reason. Include validation when it helps review; omit session narration, personal installation details, and tool-authorship claims. Reword unpublished local history only after a recoverable backup, preserving trees, author identity, ordering and parent relationships. Shared history requires coordinated handling and must not be force-pushed without authorization.

## Initial 0.1.0 release

Use the [versioning policy](versioning.md) and [changelog](../CHANGELOG.md) for the release description. The public product version is 0.1.0; the current file schema is 3. Keep relative documentation links intact when publishing the repository. The documentation home is [docs/README.md](README.md).

Before tagging, confirm the repository destination, access policy, license choice, and release notes with the maintainer's existing instructions. This kit does not supply an assumed license grant. A release/version label in Markdown is not evidence of a GitHub publication. Create the matching tag and hosted release only as part of an authorized publication.

Commit messages should explain the product change and its reason. Include validation when it helps review; omit session narration, personal installation details, and tool-authorship claims. Reword unpublished local history only after a recoverable backup, preserving trees, author identity, ordering and parent relationships. Shared history requires coordinated handling and must not be force-pushed without authorization.

## Initial 0.1.0 release

Use the [versioning policy](versioning.md) and [changelog](../CHANGELOG.md) for the release description. The public product version is 0.1.0; the current file schema is 3. Keep relative documentation links intact when publishing the repository. The documentation home is [docs/README.md](README.md).

Before tagging, confirm the repository destination, access policy, license choice, and release notes with the maintainer's existing instructions. This kit does not supply an assumed license grant. A release/version label in Markdown is not evidence of a GitHub publication. Create the matching tag and hosted release only as part of an authorized publication.

Commit messages should explain the product change and its reason. Include validation when it helps review; omit session narration, personal installation details, and tool-authorship claims. Reword unpublished local history only after a recoverable backup, preserving trees, author identity, ordering and parent relationships. Shared history requires coordinated handling and must not be force-pushed without authorization.

## Initial 0.1.0 release

Use the [versioning policy](versioning.md) and [changelog](../CHANGELOG.md) for the release description. The public product version is 0.1.0; the current file schema is 3. Keep relative documentation links intact when publishing the repository. The documentation home is [docs/README.md](README.md).

Before tagging, confirm the repository destination, access policy, license choice, and release notes with the maintainer's existing instructions. This kit does not supply an assumed license grant. A release/version label in Markdown is not evidence of a GitHub publication. Create the matching tag and hosted release only as part of an authorized publication.

Commit messages should explain the product change and its reason. Include validation when it helps review; omit session narration, personal installation details, and tool-authorship claims. Reword unpublished local history only after a recoverable backup, preserving trees, author identity, ordering and parent relationships. Shared history requires coordinated handling and must not be force-pushed without authorization.
