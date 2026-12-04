# Preparing a public repository

Distribute the protocol, uninitialized starter, public documentation, and explicitly synthetic examples. Keep real memory instances, user instructions, conversations, attachments, and development observations outside the published tree.

The repository ignore rules cover local `memory/`, private folders, editor settings, common credentials, and temporary outputs. They do not remove already tracked files and can be bypassed by force-adding a path. Inspect actual staged content and every reachable commit before publishing.

## Install private memory in a Git project

From the destination repository root, add `/memory/` at the end of its root `.gitignore`, keeping the existing rules. Share the rule through the host repository so it applies to other checkouts. Before copying or writing private memory, run both checks from that root.

```text
git ls-files --stage -- ":(icase)memory"
git check-ignore --quiet --no-index -- memory/START.md
```

Continue when the first command succeeds with empty output and the second exits with status zero. If Git lists a path, coordinate with the project maintainer to remove the index entry while preserving the local files. Review reachable history if the path was committed. If the ignore check fails, correct the host rule and repeat both checks.

Copy the enclosing starter `memory` folder and initialize it locally. Keep the entire tree private. Before committing host project changes, repeat the index check and confirm that it still returns no paths.

## Release review

1. Run the validator on the starter and fictional examples, including instruction lifecycle tests.
2. Stage only intended public paths. From the repository root, use `--package . --tracked` and check the reported inventory counts. Any rejected index entry blocks release. Inspect file names and the full staged diff. Confirm that examples are English and synthetic and that links stay within the public package. See the [validator commands](validator.md).
3. Review reachable history for private paths, user messages, local machine paths, account identifiers, tokens, keys, and other sensitive values. Report categories and locations without printing secret values. Commit author metadata is separate from file content and should use the configured release identity.
4. If sensitive content has already been committed, stop publication and coordinate a history repair and credential rotation where needed. Removing a file in a later commit does not erase history.
5. Make focused commits with a concrete behavior change, rationale, and actual validation. Verify the final tracked tree and clean working state. Publish only when requested.

Pattern scans are a supplementary check, not proof that arbitrary prose contains no private information. Combine them with content review and a strict public path allowlist. The validator does not contact external services.

The `.gitignore` file is repository configuration. Canonical memory files and the distributable documentation remain Markdown. Apply the destination repository's private storage policy before copying a memory that contains project data.

## Initial 0.1.0 release

Use the [versioning policy](versioning.md) and [changelog](../CHANGELOG.md) for the release description. The public product version is 0.1.0; the current file schema is 3. Keep relative documentation links intact when publishing the repository. The documentation home is [docs/README.md](README.md).

Before tagging, confirm the repository destination, access policy, license choice, and release notes with the maintainer's existing instructions. This kit does not supply an assumed license grant. A release/version label in Markdown is not evidence of a GitHub publication. Create the matching tag and hosted release only as part of an authorized publication.

Commit messages should explain the product change and its reason. Include validation when it helps review; omit session narration, personal installation details, and tool-authorship claims. Reword unpublished local history only after a recoverable backup, preserving trees, author identity, ordering and parent relationships. Shared history requires coordinated handling and must not be force-pushed without authorization.
