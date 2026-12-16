# API and BFF migration

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items and [legacy integration evidence](evidence/P0/legacy-integrations.md) for the pinned edge/direct AI matrix, four product MCP contracts and risk/fixture backlog L01–L06.

See [provider semantics and financial data verification](evidence/P0/provider-semantics-and-financial-data.md) for the expanded provider/data inventory, observed scale/freshness/period/adjustment and source-specific cache differences, proposed FSD-01–FSD-12, rights/reliability questions and authoritative evidence required. No new provider, field interpretation, contract or publication right is approved. Carry verified source, instrument, period, as-of, revision and availability through the normalized boundary; the specific schema, policy and selection rules remain proposals pending D03/D04/D10.

Initial map uses actual V1 handler filenames. Keep existing same-origin /api paths as compatibility endpoints initially; internal domain names are V2 conventions. Confirm exact method, parameters, shape, origin behavior, status, cache headers, units and callers from pinned code before implementation. Never assume a provider response from its name.

| V1 handler | Proposed V2 Route Handler | Domain | Required behavior to verify |
|---|---|---|---|
| api/exchange-stocks.ts | app/api/exchange-stocks/route.ts | market | symbol batch/exchange validation, deadline, concurrency, partial rows, ETag/304 and cache |
| api/price-proxy.ts | app/api/price-proxy/route.ts | stock | symbol allowlist, history range/resolution, bucket, timeout and freshness |
| api/company-proxy.ts | app/api/company-proxy/route.ts | company | profile mapping, missing names, upstream errors |
| api/financial-ratios.ts | app/api/financial-ratios/route.ts | financials | ratios normalization, nulls and reporting periods |
| api/news-proxy.ts | app/api/news-proxy/route.ts | news | source whitelist, paging, validation, sanitized URLs |
| api/technical-signals.ts | app/api/technical-signals/route.ts | technical-signals | upstream contract, interpretation and absence |
| api/stock-analysis.ts | app/api/stock-analysis/route.ts | aiReport | server-only credentials, limits, structured output, failure fallback |
| supabase/functions/stock-ai-report | existing V2-target `/api/stock-analysis` BFF; D05 | aiReport | Lovable Gateway/edge transport excluded (D15); preserve verified user-facing report schema, factual inputs, validation and fallback, reconcile direct and cloud contracts; no Lovable dependency |
| supabase/functions/mcp | no Lovable-generated port; decision D06 | integration | inventory external consumers and four tool contracts; independent compatible replacement only if owner confirms; no V1 endpoint shutdown |

Verified from price-proxy.ts: V1 uses D/W/M plus 1/5/15/30/60 intraday resolutions, 60s daily vs 15s intraday in-process TTL, 60-second bucket; preserve unless measured and approved. Exchange handler uses a 22s budget within existing 30s deployment limit and ETag; inspect full loader. Upstream helper has timeout, dedup, retry, failure TTL, limited concurrency; preserve semantics not necessarily implementation. Validate duplicates, symbols, bounds, exchange, resolution, content types and body lengths; abort on deadline, honor upstream quota/Retry-After, bounded retries for idempotent operations, normalize errors without leaking internals. Invalid input 4xx; upstream failure distinguish 502/503/504 per contract; don't return fake successful zero data.

Explicit provider hosts/config via server-only env after D03. No generic URL forwarding, no client-supplied authorization to unrelated upstream. Origin checks are not authentication. Apply rate/burst/batch limits and request budgets; validate schema at boundary, no unbounded fanout. Error response normalized through V2 IApiError where appropriate; preserve legacy response where consumers rely on it. Test malformed/duplicates, quota, timeouts, abort, upstream HTML, partial/missing, 304, invalid method. Compare fixtures and real smoke calls with V1. No write/mutation endpoint unless feature requires it.
