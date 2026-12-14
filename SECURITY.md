# Security and privacy migration policy

Preserve existing local-only user data. No account, cloud sync, server portfolio storage or authentication scope without owner approval. Do not disclose user data, keys, tokens, credentials, full upstream error payloads or private source in logs or AI prompts. Never commit secrets or real personal fixtures. Report suspected vulnerabilities privately to the repository owner through an owner-approved private channel (contact/process not yet specified; do not invent response SLA).

## BFF boundary
Fixed/allowlisted configured upstream origins; reject arbitrary URLs, redirects to untrusted hosts, unbounded ranges/batches, malformed queries and bodies. Validate symbol, timeframe and source; rate limit and budget public endpoints; explicit timeout, cancellation, bounded retry, safe error response. Origin/CORS is not auth. Forward only required headers. Server-only env/API keys and modules; verify built browser assets have no secret. Review CSP, security headers, image remotePatterns (currently wildcard), third-party scripts, XSS/JSON-LD serialization, dependency and container scans. No broad bypass of lint/validation to unblock migration.

## AI / data
Treat provider output, news and user input as untrusted; validate structured report, constrain input, defend prompt injection, enforce quota/cost limits, don't expose secret or let generated content override rule-based verdict. Data freshness and partial failures visible. GA/ads/consent behavior, privacy and terms require explicit verification. No telemetry of holdings, watchlist or alert values. No public staging index or private data. Reversible storage migration; retain old keys until validated. See [API](docs/migration/API-MAPPING.md), [data](docs/migration/DATA-MIGRATION.md) and [release](docs/release/RELEASE-PLAN.md).

Release gate: no unresolved critical/high exploitable issue; document findings, reproduction, impact, remediation, test and independent review. If risk cannot be resolved, block release and ask owner.

Agent tooling is also a trust boundary: follow [TOOLING](docs/engineering/TOOLING.md) for permissions, MCP/skills/plugins, prompt injection and private data minimization. No auto-install, broad permissions or sending private source/financial user records to external services without approval. Follow [server reliability](docs/architecture/SERVER-RELIABILITY.md) and [data integrity](docs/business-rules/DATA-INTEGRITY.md); verify rights and provider terms before publication. No role or tool may bypass security or accuracy gates.
