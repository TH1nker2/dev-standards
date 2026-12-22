---
name: security-standards
description: Apply defensive coding and review controls for external input, authentication, resource permissions, tenant isolation, sensitive data, secrets and build credentials.
---

# Security standards

Identify the actor, input source, permitted actions, resources and data exits affected by the change. Prefer existing framework controls.

## Check each changed boundary

- Validate type, size, range, format and business constraints at trusted boundaries. Limit resource consumption. Encode output for its actual context such as HTML or URLs. Test valid limits and malformed or missing inputs. Rejected requests must leave no writes.
- Authenticate from trusted sessions. Authorize each action and resource on the server, including tenant ownership. Deny by default and grant least privilege. Verify anonymous, unauthorized and cross-tenant requests cannot read or change protected data.
- Bind SQL values and allowlist dynamic identifiers. Pass program arguments separately. Keep file access within approved roots after resolving links. Verify invalid inputs cannot change query structure, execution scope or destinations.
- Inject credentials through approved secret stores. Use placeholders in examples. Minimize logs, responses, snapshots and artifacts. Check both success and failure with synthetic data for unintended disclosure.
- Verify certificates, bound external destinations and timeouts, and scope CI credentials per job. Isolate untrusted code from publishing rights. Check that failures stop dependent actions.

## Handle findings

Report location, impact, evidence and remediation without echoing secrets. Stop further disclosure and recommend authorized revocation or rotation. Keep production data out of tests, prompts and examples. Never disable access, certificate or integrity controls to pass checks.

Use isolated verification. Confirm target, scope, recovery and approval before live changes. History edits, key rotation and external writes need authorization. Check uncertain outcomes before retrying. State unverified controls explicitly.
