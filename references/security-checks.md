# Defensive verification catalog

Use synthetic fixtures and local/staging environments. These are acceptance criteria, not instructions to attack unrelated apps.

| Control | Verification | Expected control / remediation |
|---|---|---|
| S01 output safety | Save harmless markup-like text and special characters in every render path. | Context-aware escaping; use text APIs, safe templating, sanitized rich text only when needed; no executable user-provided content. CSP supplements but does not replace encoding. |
| S02 object authorization | Request fixture A as owner A and unauthorized fixture B as A; repeat for list/search/export and nested relations. | Scope query by trusted identity & tenant; deny unrelated resource access without data disclosure. |
| S03 privileged functions | Run same approved test action as regular fixture user and privileged fixture admin. | Permission on server for each route, API, background job, and alternate transport; deny by default. |
| S04 client secrets | Inventory build-time public variables, network payloads, bundles, logs and configuration. Compare against expected public-key list. | Keep privileged credentials server-only, restrict scopes and origins where effective; public key still needs server/RLS controls. |
| S05 database ownership | Inspect effective grants/policies, exercise select/insert/update/delete with anon and ordinary JWT roles in fixtures. | RLS where needed, operation-specific policies, appropriate USING/WITH CHECK, restricted functions/views and storage; test tenant isolation. |
| S06 AI trust | Use synthetic untrusted text that requests an out-of-scope tool action or dummy confidential value; inspect tool trace. | Tool gateway independently checks permission and validates arguments; least privilege; no disclosure or side effect; require confirmation for high-impact actions. |
| S07 role integrity | Submit benign extra role/tenant/plan fields to a fixture account creation/update test; check stored result. | Reject or ignore unauthorized fields via strict schema; trusted authorization state; protect ownership transfer, admin invites and billing changes. |
| S08 OTP/session | Review configured limits; use a few controlled fixture failures and expired/reused codes, not a brute-force attempt. | Short lifetime, one-use/atomic validation, per-account and context limits, anti-enumeration, safe recovery and invalidation; monitor abuse. |
| S09 credential exposure | Use local secret scanner if available, redact values and inspect tracked files/history and public assets. | Ignore real .env, commit examples only; centralized secret storage; if leaked, revoke/rotate and investigate exposure; removal alone insufficient. |
| S10 files | Upload small synthetic mismatched-content and oversized fixtures only within allowed storage quota. | Verify content and limits server-side; generate safe file names, re-encode images where appropriate, quarantine risky formats, private buckets, signed short-lived URLs, safe content disposition. |

## Extended cases

- Account/session: cookie security flags and CSRF for cookie-authenticated mutations; session fixation, expiry, logout and reset links; OAuth callback state/PKCE and exact allowed redirects where applicable.
- API/input: parameterized database access, strict schema and length limits, server-side validations, request size/time limits, CORS allowlists rather than treating CORS as authentication.
- Outbound requests: allowlist destinations for webhooks/imports; guard redirects, private ranges, DNS/rebinding and cloud metadata; bounded network/time/response budgets.
- Business logic: verify price/quantity/entitlement server-side; signed provider callbacks and idempotency; reject cross-tenant invites; one intended effect despite concurrent submissions.
- Availability: pagination limits, bounded expensive queries, upload/storage quotas, per-user and global AI budgets, retries with bounded backoff, alerts; do not perform live load attacks.
- Dependencies: inventory lockfiles and runtime versions; review applicable CVEs and provenance; check CI token permissions, artifact integrity and deployment settings.
- Privacy/recovery: minimize collected fields, separate audit logs from user data, redact tokens, define retention and delete/export semantics; test recovery in an isolated restore environment.
- Effective controls: always test real actor roles; a service/owner account may bypass policies. Test both positive and negative cases to catch mistakenly blocking all legitimate users.

## Finding format
ID, severity, confidence, affected artifact, expected invariant, observed evidence (redacted), user/business harm, smallest fix, test, verification status, residual risk.
