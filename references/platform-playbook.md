# Platform playbook

## Supabase / PostgreSQL
- Inspect schema migrations and actual environment metadata where access permits; inventory exposed schemas, table grants, RLS enablement and policy expressions per operation, storage buckets/objects, views, RPCs and security-definer functions.
- Public/publishable/anon keys are intended for clients only with correctly configured policies and grants. Privileged service-role/secret keys must stay on trusted servers. Never assume a publicly visible project URL is a leaked credential.
- Enforce both existing-row and new-row ownership where relevant; avoid trusting client-controlled user metadata for role assignment. Review functions' execution grants and search path; assess view security semantics for the deployed Postgres version.
- Run actor-matrix test using fixture JWTs or equivalent isolated role simulation, including storage access, realtime and cross-tenant joins. Never test RLS only as table owner or service role.

## Cloudflare Workers / edge / other serverless
- Identify public routes, binding permissions, secrets vs public variables, cache scope, Durable Objects/KV/database access, environment boundaries, origin trust, scheduled jobs, and debug/preview deployments.
- Ensure private personalized responses cannot enter shared caches. Authorize before returning cached data; make cache keys tenant/user-aware when necessary.
- Verify API-to-API authentication, trusted forwarded headers, webhook replay protection, and bounded concurrency/requests/spend. Inspect worker logs for accidental key/token/PII output.
- Never disable or change a production deployment as an audit side effect.

## AI apps and agents
- Map system instructions, user input, retrieval documents, tools, memory and external websites as separate trust sources. No retrieved text may grant authorization.
- Model output is a proposal, not executable permission. Require typed schemas, explicit resource/recipient/action scopes, independent server checks, safe rendering, bounded tool calls and external side-effect confirmation.
- Test only with dummy secrets/records: indirect injection in imported documents, cross-tenant retrieval, unsafe tool arguments, outbound data transfer, unbounded cost, and instruction conflicts. Verify data isolation at retrieval and tool layers, not only prompt instructions.
- Log tool decisions without secrets; make irreversible effects auditable and cancellable where practical. Treat model refusal as a weak signal, not the security boundary.

## References
Consult the current versions when performing real security work:
- OWASP ASVS: https://asvs.owasp.org/
- OWASP API Security: https://owasp.org/projects/api-security-project/
- OWASP GenAI Security: https://genai.owasp.org/
- Supabase roles and policies: https://supabase.com/docs/guides/database/postgres/row-level-security
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
