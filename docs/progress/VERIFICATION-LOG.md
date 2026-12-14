# Verification evidence register

Initial sanitized entries, 2026-12-14. Append new evidence or superseding/stale status; never overwrite failed checks. No credentials, user account paths or private data. See [templates](../engineering/TASK-TEMPLATES.md) and [quality gates](../engineering/QUALITY-GATES.md). Evidence below is historical and scoped; PASS does not roll forward automatically.

| ID | Revision / environment | Evidence | Status and limitation |
| --- | --- | --- | --- |
| VFY-001 | V2 main 9c80bca60c222e9ea6e4a4fc6d98fa5897098e00 | GitHub [CI run 49211063903](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49211063903); Quality and builds + Docker image conclusions success | PASS for those jobs at that revision; raw local commands not independently rerun |
| VFY-002 | pinned V1 and pre-D16 V2 main; CodeGraph 1.6.7 | owner CLI reports: explicit projectPath exact-symbol queries/source cross-check in Claude, Codex, agy; see ENV-04/05 | PASS sample; not comprehensive graph or product verification |
| VFY-003 | Claude 2.1.346 | 17 IDs, native researcher, source reads; ENV-06 | PARTIAL audit (not a gate pass); tool isolation and full context gaps |
| VFY-004 | Codex 0.177.4 | 17 TOMLs parsed, native researcher with managed ro/never policy, source calls cross-checked; ENV-07 | PARTIAL audit; effective host toggle/external tool gaps |
| VFY-005 | agy 1.5.30 | AGENTS.md load, graph sample, plan UI, external report created; ENV-08 | PARTIAL audit; no-write constraint failed; sandbox/permissions unresolved |
| VFY-006 | local skill/hook/toolchain state | ENV-09 through ENV-12 | BLOCKED affected execution; no full integrity, privacy or pinned environment validation |
| VFY-007 | Step 11 PR | static docs review / CI / independent review at actual PR head | NOT RUN in initial snapshot; inspect PR checks and record actual evidence after execution |
| VFY-008 | Product migration gates G00–G10 | P0 evidence and applicable builds/tests/browser/financial/SEO/security evidence | NOT RUN for product migration; prior baseline CI is not migration certification |

For each new check record task, gate, applicability, exact SHA plus dirty diff/fixture/config/environment versions, command, exit code, counts/warnings, artifact reference/hash, writer/verifier/reviewer, findings and status (PASS/FAIL/BLOCKED/NOT RUN/N/A with justification). An audit summary's PARTIAL is not a gate status; classify mandatory missing evidence as BLOCKED/NOT RUN. [Full readiness snapshot](../engineering/ENVIRONMENT-READINESS.md).
