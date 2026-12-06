# LMKN App Security Checker

**An evidence-driven security review skill for AI-built applications, SaaS, APIs and agents.**

A working demo is not a security guarantee. App Security Checker maps trust boundaries, checks ten common vulnerabilities, and produces prioritized findings, practical fixes and a release decision.

## Capabilities

- Authentication, resource ownership, admin authorization and privilege integrity
- XSS prevention, private credentials, database policies and multi-tenant RLS
- AI prompt injection and independently authorized tool actions
- Verification-code abuse, safe uploads and secret handling
- Cloudflare Workers, Supabase, API and agent-specific security guidance
- Evidence-based release gates aligned with OWASP ASVS and API Security guidance

## Usage

Import the skill folder into a compatible agent-skills environment or give your coding agent access to this repository and ask it to follow [SKILL.md](SKILL.md).

Example: “Use app-security-checker to review my Supabase SaaS before launch. Audit the code and test with synthetic accounts in staging. Prioritize findings and recommend fixes.”

## Repository structure

- [SKILL.md](SKILL.md): core audit workflow, evidence and release decisions
- [Security checks](references/security-checks.md): acceptance criteria and regression cases
- [Platform playbook](references/platform-playbook.md): platform-specific guidance and authoritative references

## Scope

For defensive reviews of owned or authorized systems only. Prefer source inspection and controlled test fixtures. Do not scan unrelated systems or expose secrets. Findings are limited to tested scope; this is not a security certification or a substitute for a professional assessment.

Developed by LMKN.
