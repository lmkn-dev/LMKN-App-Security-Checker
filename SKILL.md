---
name: app-security-checker
description: Perform defensive, evidence-based security reviews and release gates for owned or authorized web apps, SaaS, mobile apps, APIs, AI agents, Supabase and vibe-coded projects. Use when asked to check whether an app is secure, audit authentication, authorization, RLS, secrets, uploads, prompt injection, admin permissions, deployment hardening, or fix security flaws before launch. Prefer source review and controlled regression tests over intrusive scanning.
---

# App Security Checker

Assume every client, browser, URL parameter, upload, token claim, tool response and model output can be untrusted. Check whether controls actually enforce business invariants on the server, not merely whether the UI looks protected.

## 1. Establish the scope and safety envelope

- Identify owner authorization, target environment, commit/build, assets, users/roles/tenants, valuable data, payments, AI tools and third-party dependencies. Treat unknowns as unknowns.
- Default to source/config inspection and local or staging execution. Use isolated synthetic accounts and records. Limit requests to benign, bounded regression checks.
- Do not probe third-party services, brute-force credentials, retrieve real users' data, extract private secrets, evade monitoring, or alter live systems without proper authorization. Stop if a test exposes real data; redact, record minimal evidence and recommend containment.
- Respect environment/tool restrictions. Do not run broad automated scans, destructive tests or production writes by default. Never send secrets to external services or paste them into the report.
- Audit by default; implement narrow fixes if requested. Do not deploy or rotate credentials without authorization.

## 2. Map trust boundaries

Inventory entry points (UI, routes, APIs, webhooks, realtime channels, database RPC, storage), authentication and session issuance, resource ownership, role checks, service credentials, outbound requests and AI tool actions. Draw a concise data flow when useful.

Define an authorization matrix before testing: anonymous, owner A, distinct user B, tenant admin A, tenant admin B, global admin, service identity. For each sensitive action map which identities may read/create/update/delete/execute and which fields they can change. Distinguish authentication from resource-level and function-level authorization.

## 3. Run the Video Ten

Derived from the user-supplied @timbuildingapps video. Always evaluate each applicable item, even if a scanner reports no vulnerabilities. Read [security-checks.md](references/security-checks.md) for concrete safe regression criteria and additional threats.

| ID | Original concern | Defensive requirement |
|---|---|---|
| S01 | Script in username | Untrusted text stays data in HTML, DOM, attributes, links, markdown, email and admin views. |
| S02 | Changing an ID in a URL | Enforce resource ownership/tenant access on every operation. Random IDs alone are not access control. |
| S03 | Opening admin routes | Authenticate and authorize every privileged page and underlying API/action server-side. |
| S04 | API key in browser | Distinguish intentionally public identifiers/publishable keys from private server credentials; inspect bundles and responses safely. |
| S05 | Table with no RLS | Enforce database access policies and privileges for exposed tenant data; test using real app roles, not an elevated connection. |
| S06 | AI instruction override | Treat model input/output as untrusted; verify data/tool permissions at the execution boundary. |
| S07 | Self-assigning admin | Allowlist writable fields and enforce roles/entitlements with trusted server-side state. |
| S08 | Guessing login codes | Bound verification attempts, expiry, resend, replay, account enumeration and abuse. |
| S09 | .env in Git | Detect secret leakage in tracked files, build artifacts and authorized history without displaying values. |
| S10 | Non-image upload | Enforce server-side content/type/size validation, private storage/access rules and safe rendering. |

Extend the checklist with auth lifecycle, CSRF, SSRF, injection, webhook signing, business logic, dependency/supply chain, rate and spending limits, backups, logs, retention and failure modes. Prioritize by architecture; mark non-applicable with rationale.

## 4. Evidence-driven verification

- Record source path and line, affected endpoint, actor, precondition, expected invariant, observed result and evidence classification.
- Use two synthetic users with known disjoint resources to verify denial of cross-user access and success for allowed access. Include read/write/delete/list/export/bulk variants where applicable.
- Verify effective production configuration only using authorized read-only evidence; local configuration may differ.
- Distinguish confirmed, source-supported, suspected, not tested, blocked and not applicable. No scanner result, route existence or missing header alone proves exploitability.
- Where possible pair failing negative test with a successful positive control. Retest after changes. Record test runner command and summarized output without confidential data.

## 5. Release decision

Rank findings by plausible impact, exposure, prerequisites, and evidence; do not fabricate CVSS. Critical: credible unauthorized sensitive access or execution with major blast radius; High: material privilege/data compromise or severe workflow abuse; Medium: constrained but meaningful weakness; Low: defense-in-depth or limited impact; Info: observation.

Mark critical/high confirmed findings, or unverified critical protections involving public exposure, sensitive multi-tenant records, financial actions or privileged AI tools, as NO-GO until addressed or explicitly accepted by an authorized owner with safeguards. Otherwise distinguish CONDITIONAL and READY WITHIN TESTED SCOPE. Never certify an app as universally secure. No aggregate score may conceal a release blocker.

## 6. Deliver

Provide:
1. Executive verdict and scope/limitations.
2. Video Ten coverage table (PASS/FAIL/BLOCKED/NOT RUN/N/A with evidence).
3. Prioritized finding list with impact, evidence, root cause, specific fix, regression test, status, and owner/action.
4. Remaining risks and release gates.
5. If asked to fix: apply smallest correct patch; tests before/after; note migrations, rollback and operational tasks (e.g., revoke leaked key). Avoid unrelated redesign.

Use [platform-playbook.md](references/platform-playbook.md) for edge/serverless, Supabase, agentic AI and deployment specifics and authoritative verification references. Follow current documentation for exact framework APIs.
