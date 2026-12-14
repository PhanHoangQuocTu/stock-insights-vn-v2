# Personal data and storage migration

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

V1 local storage keys confirmed in src/constants/app.ts:
| Key | Meaning |
|---|---|
| stockflow.portfolio.transactions.v1 | transactions |
| stockflow.portfolio.prices.v1 | cached prices |
| stockflow.portfolio.history.v1 | daily value snapshots |
| stockflow.portfolio.v1 | pre-transaction legacy items |
| stock_watchlist | watched symbols and price snapshots |
| stockflow.priceAlerts.v1 | client-side alerts and trigger state |

Inventory remaining keys (locale, guide progress, cookie/analytics consent, theme, service-worker caches, others) from complete pinned source. Do not invent key names. Same-origin rollout is required for direct localStorage access; different domain/subdomain/protocol/port cannot read old localStorage. D02 covers any origin change.

Prefer compatible read/write shapes and exact keys where feasible. If schema change needed, parse as unknown, validate, migrate idempotently, preserve IDs/timestamps/units/trigger state, write safely then read back before retiring old representation. No delete/overwrite of user data merely because parse fails; safe fallback with explicit recoverable state. Legacy portfolio items are BUY transactions; verify exact V1 conversion and sanitization, decimal arithmetic, duplicate IDs and invalid input. Preserve buy/sell history. Price snapshots must not be presented as current. No personal data on server or analytics; no hydration mismatch from reading storage at SSR. Client state loads after mount with stable shell, session fallback for disabled storage; do not request notifications until user intent and preserve dedup. Preserve cross-tab semantics if V1 supports them.

Tests: empty, valid current, legacy, corrupt JSON, wrong shape, nulls, quota/access denied, reload, repeated migration, rollback, multiple tabs, locale changes, old service worker, original origin and staged migration simulation. Use synthetic fixtures only; no copying real personal records. Offer export/backup before any destructive migration; owner approval for irreversible schema change. Verify rollback V1 can still read retained keys.

Financial values in storage use [DATA-INTEGRITY](../business-rules/DATA-INTEGRITY.md): validate actual decimal units and legacy meaning before conversion; compare exact expected amounts, IDs and timestamps using independently established fixtures. Unknown or conflicting legacy fields require owner clarification, never inferred zero or unit. Do not lose, overwrite or silently reinterpret user records for parity or SEO.
