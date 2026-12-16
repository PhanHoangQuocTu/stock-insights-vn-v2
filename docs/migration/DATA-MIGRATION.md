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

[P0 storage deep review](evidence/P0/storage-migration-deep-review.md) records the scoped static inventory of business keys, locale/guide/consent, theme, session and other browser/cookie/worker mechanisms at both pins, extending [S01–S08](evidence/P0/storage-contracts.md). SDK-generated auth keys, third-party/deployed storage and effective worker scope remain unresolved; do not invent keys. Same-origin rollout is required for direct localStorage access; different domain/subdomain/protocol/port cannot read old localStorage. D02 covers any origin change.

Prefer compatible read/write shapes and exact keys where feasible. If schema change needed, parse as unknown, validate, migrate idempotently, preserve IDs/timestamps/units/trigger state, write safely then read back before retiring old representation. No delete/overwrite of user data merely because parse fails; safe fallback with explicit recoverable state. Legacy portfolio items are BUY transactions; verify exact V1 conversion and sanitization, decimal arithmetic, duplicate IDs and invalid input. Preserve buy/sell history. Price snapshots must not be presented as current. No personal data on server or analytics; no hydration mismatch from reading storage at SSR. Client state loads after mount with stable shell, session fallback for disabled storage; do not request notifications until user intent and preserve dedup. Preserve cross-tab semantics if V1 supports them.

Tests: empty, valid current, legacy, corrupt JSON, wrong shape, nulls, quota/access denied, reload, repeated migration, rollback, multiple tabs, locale changes, old service worker, original origin and staged migration simulation. Use synthetic fixtures only; no copying real personal records. Offer export/backup before any destructive migration; owner approval for irreversible schema change. Verify rollback V1 can still read retained keys.

Financial values in storage use [DATA-INTEGRITY](../business-rules/DATA-INTEGRITY.md): validate actual decimal units and legacy meaning before conversion; compare exact expected amounts, IDs and timestamps using independently established fixtures. Unknown or conflicting legacy fields require owner clarification, never inferred zero or unit. Do not lose, overwrite or silently reinterpret user records for parity or SEO.

## P0 reversible migration proposal and acceptance (2026-12-16)

See [deep review and M01–M19](evidence/P0/storage-migration-deep-review.md). These are proposed criteria and fixture cases, not implementation or passed tests.

- Read before write or alert evaluation; distinguish absent, valid empty, populated, partially valid, corrupt and unavailable. Capture allowlisted raw source bytes, presence, order and source references locally; never infer missing trade metadata or prices. Keep source records recoverable; do not migrate auth/session values or tracking identifiers.
- Do not equate valid empty with absence: V1's initializer tests sanitized array length and can resurrect a populated legacy list after deleting the last transaction. A V2-only migration marker is ineffective in untouched V1. Block automatic fallback on corrupt/unavailable current data; resolve mixed-history precedence and historical repair with owner. No silent merge or deletion.
- Proposed revision/commit protocol: versioned projection plus source and conflict provenance; read back and activate only a complete committed revision; idempotent identical source; changed source becomes a conflict. Never assume multi-key localStorage writes are atomic. IndexedDB is a candidate for evaluation ONLY, not an approved choice or dependency; single complete size-bounded local record or a validated commit-pointer approach remain alternatives. Test interruption, quota, access denial and observable unsaved state.
- Separate membership from quote refresh and serialized writer coordination from external signals. Old V1 tabs ignore V2 locks/markers; establish writer and rollback policy before enabling writes. Preserve valid alert history; evaluate only eligible fresh finite prices after initialization. A durable trigger claim before notification is a proposal: crash between claim and side-effect requires explicit missed-vs-duplicate delivery policy, not a promise of exactly-once delivery.
- Rollback of preserved V1 keys exposes pre-cutover data only unless approved and tested compatibility or transfer covers V2 edits, especially intentionally empty portfolios. Do not retire legacy keys or promise rollback parity without actual fixture evidence. Migration/rollback worker lifecycle is separate; avoid deleting unrelated caches/cookies or local records. Establish origin, storage retention/deletion, historical numeric values, trading calendar, fee and quote-provenance policy before writable migration.
- Keep financial history, holdings, watchlists, alert thresholds, source snapshots and conflict records on-device. No SSR/BFF/analytics/crash reports/URLs/AI prompt transfer of these records. Use synthetic fixture values and isolated profiles; no actual user storage.

Owner approved this documentation checkpoint and the fixture plan, not storage implementation, provider calls, deployment, dependencies, schema changes or Phase 1. S01–S08 are static findings, M01–M19 NOT RUN; D02/D03/D06/D07/D08/D09/D10/D11 remain open for their affected scope.

## P0 privacy and restoration evidence — 2026-12-16

See [security/privacy/deployment readiness](evidence/P0/security-privacy-deployment-readiness.md), SPD-03 and SPD-06. Retain existing S/M/L cases; use synthetic field/recipient markers and test the actual previous reader, worker and post-cutover edits/deletions before any writable rollout or rollback claim. Keep auth/tracking identifiers separate; verify authorized consent purposes, revocation, SDK/third-party isolation, export and retention/deletion independently. Historical GA4 behavior does not imply approved AdSense policy. No new storage mechanism, retention interval, tracking, rollout, migration implementation or rollback strategy approved.
