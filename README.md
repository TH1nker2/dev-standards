# Dev Standards

English · [简体中文](README.zh-CN.md)

Eight independent [Agent Skills](https://agentskills.io/) for software engineering. Install just the rules you need. Each skill ships as one English `SKILL.md` with no scripts, runtime dependencies or links to other skills.

## Quick start

With Node.js and npx available, run this from your project to select only the Git skill.

```sh
npx skills add TH1nker2/dev-standards-skill --skill git-standards
```

Then try a read-only prompt in your agent.

```text
$git-standards Draft a commit message for the staged changes only.
If nothing is staged, say so. Do not stage files or commit.
```

## Skills

| Skill | Use it to |
| --- | --- |
| [workflow-standards](skills/workflow-standards/SKILL.md) | Plan changes, protect work and verify delivery |
| [coding-standards](skills/coding-standards/SKILL.md) | Review naming, design, errors, logging and dependencies |
| [testing-standards](skills/testing-standards/SKILL.md) | Design unit, integration, end-to-end and regression tests |
| [security-standards](skills/security-standards/SKILL.md) | Check identity, permissions, inputs and sensitive data |
| [database-standards](skills/database-standards/SKILL.md) | Review schemas, queries, transactions and migrations |
| [git-standards](skills/git-standards/SKILL.md) | Manage GitHub Flow, commits, PRs and merges |
| [documentation-standards](skills/documentation-standards/SKILL.md) | Maintain Markdown, comments and accurate project docs |
| [release-standards](skills/release-standards/SKILL.md) | Choose SemVer versions and verify minimal releases |

## Install with Skills CLI

Use a terminal that can reach GitHub. Choose the target agent and scope when prompted. Node.js runs the installer. The skills themselves contain only instructions.

**List available skills**

```sh
npx skills add TH1nker2/dev-standards-skill --list
```

**Choose interactively**

```sh
npx skills add TH1nker2/dev-standards-skill
```

**Install a selection**

```sh
npx skills add TH1nker2/dev-standards-skill --skill coding-standards testing-standards git-standards
```

**Install all eight**

```sh
npx skills add TH1nker2/dev-standards-skill --skill '*'
```

**Install one globally**

```sh
npx skills add TH1nker2/dev-standards-skill --skill git-standards -g
```

Use `-g` for a user-wide install. For a project install, run in the target project without `-g`. In a non-interactive shell, name the desired skills explicitly. The CLI may create a project lockfile outside the installed skill folders.

## Use and combine

The examples use Codex syntax. In other agents choose the same names using their skill controls. Automatic matching depends on the host. Name the skills explicitly when the selection matters.

```text
$coding-standards $testing-standards
Fix the shipping threshold, cover the boundary and run related tests.
Keep the public API unchanged. Do not commit.
```

| Task | Suggested selection |
| --- | --- |
| QA review | `testing-standards` |
| Frontend change | `coding-standards`, `testing-standards`, `documentation-standards` |
| Backend migration | `database-standards`, `security-standards`, `testing-standards` |
| Release coordination | `workflow-standards`, `git-standards`, `documentation-standards`, `release-standards` |

## Worked examples

**1. Fix a boundary condition**

> $coding-standards $testing-standards Shipping costs 800 cents below 10000 cents and is free from 10000. Reproduce the bug at exactly 10000, fix it and rerun tests.

Check 9999, 10000 and 10001 cents. Expected fees are 800, 0 and 0. A strict `>` comparison fails only the middle case. Verify the failure before changing it to `>=`.

**2. Separate commit scope from release scope**

> $git-standards $release-standards Only the shipping fix is staged. The working tree also removes a public endpoint. Draft the staged commit and suggest versions from 1.4.2. Do not write files.

A suitable title is `fix(order): include threshold in free shipping`. The compatible fix alone suggests `1.4.3`. Shipping the removal as well suggests `2.0.0` and migration notes.

**3. Review a tenant migration**

> $database-standards $security-standards Review a global unique index on request IDs that restart per tenant. The service trusts a tenant ID in JSON and logs the whole payload. Read only.

Check existing duplicates and nulls, tenant-scoped uniqueness, trusted identity, conflict lookups and log redaction. Require isolated concurrency and migration tests before recommending rollout.

**4. Inspect a release**

> $release-standards Compare app.zip to the approved manifest. Check 1.5.0-rc.10+build.002 against 1.5.0-rc.9. Do not publish.

The candidate ranks higher. Missing `LICENSE` and unexpected `.env` still fail the manifest check. Verify startup separately.

## Migrate from dev-standards

The former `$dev-standards` entry point was removed. There is no dispatcher. Existing copies can remain on disk. Back up customizations, install selected replacements and update prompts and `AGENTS.md`. Use `workflow-standards` for planning and acceptance, then name any specialized skills you need. Verify the new names before removing the old copy.

## Update and remove

Use `npx skills list` to check the project and `npx skills list -g` for user scope. Run `npx skills check` to inspect updates. To refresh selected skills, repeat the corresponding add command and review overwrite prompts. Use `npx skills remove git-standards` to remove an example project skill. Add `-g` for a global copy.

## FAQ

**Why is a skill missing or duplicated?** Verify agent, scope and installed name. Refresh the agent if needed. Check both project and user copies.

**Does installation enforce policy or grant access?** Skills guide the agent. Keep required checks in CI and branch protection. Installation grants no permission to change production, commit or publish.
