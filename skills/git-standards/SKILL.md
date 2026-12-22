---
name: git-standards
description: Manage Git branches and GitHub Flow, review staged changes, draft Conventional Commits, prepare pull requests and verify CI and merge readiness.
---

# Git standards

## Match the requested scope

- For a worktree review check `git --no-optional-locks status -sb -uall`, `git diff`, `git diff --cached` and untracked contents. For a PR verify base, merge base and latest head.
- Draft from the specified diff. For staged-only requests use only `git diff --cached`. Report an empty index without substituting unstaged work. Drafting and reviewing leave Git state unchanged.
- Follow repository rules. Default to GitHub Flow on GitHub. Verify the baseline and reuse a suitable branch or create an authorized short-lived one like `feat/user-login` or `fix/token-expiration`. Never automatically discard, stash or carry unrelated edits.
- Keep commits atomic. Stage only intended paths or hunks. Recheck cached stats and full content. Existing staged files need explicit scope. If mixed edits cannot be separated safely, pause that commit. Avoid blanket staging, resets and bypassing hooks.
- Push, open PRs and merge only as authorized. Explain motivation, changes, verification, risk and migration. Check required reviews, CI, conflicts and protections on the latest head. Resolve blockers without bypasses. With prior auto-merge approval merge when eligible and verify the result. Never force-push, rewrite shared history or delete branches without authorization.

## Commit messages

Use the requested or repository language. Apply these conventions on top of Conventional Commits.

1. Write `type(scope): subject`. Omit parentheses without scope. Use a lowercase module or filename without spaces.
2. Choose `feat` for features, `fix` for defects, `refactor` for internal restructuring, or `docs`, `style`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
3. Limit the subject alone to 50 characters. Use a present imperative, lowercase initial where applicable and no final period. In Chinese start with a verb.
4. Body and footers are optional for simple changes. Separate sections by a blank line. Explain why and what in body lines up to 72 characters. Use `Closes #123` or `Fixes #456` only for real issues being closed.
5. Breaking changes require both `!` before the colon and a `BREAKING CHANGE:` footer describing impact and migration.

```text
feat(auth)!: remove deprecated v1 token API

The v1 endpoint no longer receives updates.
Route token requests through v2.

BREAKING CHANGE: clients must switch to the v2 token API.
```
