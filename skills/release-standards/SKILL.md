---
name: release-standards
description: Choose SemVer versions, evaluate compatibility, build minimal release packages, inspect artifacts and verify installation or publication.
---

# Release standards

## Choose a version

Find the authoritative version, last stable release and promised API, CLI, config and format contracts. Compare the entire release interval. For advice only, leave files, tags and releases untouched.

For stable versions take the highest applicable impact. From `1.4.2` use `1.4.3` for compatible fixes, `1.5.0` for compatible public additions or deprecations, and `2.0.0` for incompatible changes. Reset lower fields and explain migration.

- Check whether docs, tests or internal refactors warrant release. Avoid inferring a bump from a single commit. Never overwrite a published version.
- Follow project policy during `0.x.y` development and disclose breaks and assumptions. Define the public contract at `1.0.0`.
- Require three nonnegative integers without redundant leading zeros. Exclude tag prefix `v`. For the same core, `alpha.1` precedes `beta.1` then `rc.1` then stable. Compare numeric identifiers numerically, so `rc.10` follows `rc.9`. Ignore build metadata like `+build.007` for precedence.

## Build and verify

1. Confirm commit, platform, architecture, version and Release versus Debug. Use the project toolchain, locked dependencies and clean isolated output. Preserve the worktree. Check for automatic publishing before triggering CI.
2. Build an independent allowlist for installation, runtime, distribution and legal needs. Keep required libraries, resources, launchers, licenses and notices. Exclude unrelated docs, tests, caches, debug residue, credentials and local config. Investigate unknown files. Adjust packaging without deleting sources.
3. Compare both staging and final archive to the list. Check missing, extra and duplicate paths, case, permissions, sensitive content, names, platform, tags and embedded versions. Generate checksums and verify integrity and signatures as required.
4. Test installation, startup, critical paths and upgrades on a clean target when possible. Report untested platforms and gaps separately from build success.
5. Publish only to approved channels with authorization. Otherwise deliver local artifacts or findings. Confirm actual version, files and status before retrying any uncertain upload.
