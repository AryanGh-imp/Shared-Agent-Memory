# Git privacy and publication

## Install private memory

From the destination repository root, add `/memory/` to the end of its root `.gitignore` and keep existing ignore rules. Share the updated ignore rule with the project.

```text
/memory/
```

Before copying or initializing memory, run both checks in the destination repository.

```text
git ls-files --stage -- ":(icase)memory"
git check-ignore --quiet --no-index -- memory/MEMORY.md
```

Continue when the first command prints nothing and the second exits with status zero. An ignore rule leaves existing tracked files in the index. If either check fails, resolve the index or ignore rule with the maintainer before writing memory. Keep personal evidence inside the private memory and follow the host's access and backup policy.

## Review before release

1. Stage named public files and inspect `git status --short`, `git diff --cached --check`, and the staged diff.
2. Verify that tracked paths and reachable history for the refs being shared contain only intended public files. Check for actual memory, real user messages, local paths, editor settings, credentials, and temporary outputs. Keep example identities and evidence synthetic.
3. Check relative links and read both examples starting from MEMORY.md with the expected answers closed.
4. Confirm the repository destination, access policy, and release notes with the maintainer. Keep the [MIT License](../LICENSE) at the repository root. Publish only the authorized branch and version tag after approval.
