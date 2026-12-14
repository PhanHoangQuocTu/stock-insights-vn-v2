# Task, evidence and handoff templates

Use stable IDs and concise but complete records. Do not include secrets or real holdings. A task can be BLOCKED before implementation; no guessed values.

## Task brief (before writing)
```text
Task ID / phase / owner authorization:
Runtime/version / outgoing runtime confirmed inactive / effective permissions:
V1 SHA / V2 original code baseline / task base + actual HEAD / branch / worktree / file ownership:
Objective and out of scope:
Feature IDs and affected routes:
Risk classes / gate IDs / assigned roles:
Verified facts (source path/line/commit or official doc version/date):
Unknowns / conflicting evidence / decision IDs:
Financial fields, units, precision, source, as-of, expected output:
UI reuse mapping, tokens, component semantics, client/server boundaries:
API/cache contract, SEO status/canonical/hreflang, privacy/security:
Acceptance criteria (observable Given/When/Then):
Planned tests, negative cases, performance baseline, rollback:
Available approved MCP/skills/plugins and intended evidence:
One writer / independent reviewer / isolated verifier:
Proceed status READY or BLOCKED (reason):
```

## Clarification request
```text
Decision ID and affected task:
What is known + evidence:
What is missing/conflicting:
Why choosing incorrectly matters (numbers, SEO, security, UX, cost):
Safe alternatives and tradeoffs (no guessed winner):
Specific question for owner:
Until answered: affected change BLOCKED; safe independent work:
Owner response/date/approved scope:
```

## Role handoff
```text
Role ID / task ID / base+head SHA / scope and permissions:
Sources actually inspected and relevant tools/skills used:
Facts and reproducible findings:
Unresolved inputs / decision IDs:
Deliverable links or paths:
Recommended next role and required gates:
Status / blockers / not run:
```

## Runtime checkpoint / resume (D16)
```text
Task ID / phase / explicit owner authorization / timestamp + timezone:
Outgoing runtime/version / role / stopped or unknown / running processes:
V1 pinned SHA / V2 code baseline / task base + actual HEAD / branch/worktree:
Staged/unstaged/untracked paths and ownership / diff or fingerprint reference:
Completed acceptance / in-progress / remaining work / changed paths and why:
Evidence IDs / commands + exit/counts / versions/config/fixtures / artifacts:
Independent reviewer identity and reviewed SHA/diff / stale evidence:
Open decisions / findings / blocked or not-run mandatory gates:
Next authorized action / limits / stop conditions / owner question:
Incoming runtime verification of Git/diff, instructions, permission and tools:
Status / interruption or reconciliation notes:
```

Persist only within authorized documentation scope in [handoff](../progress/HANDOFF.md), [state](../progress/CURRENT-STATE.md), [board](../progress/TASK-BOARD.md) and [verification log](../progress/VERIFICATION-LOG.md); use [continuity protocol](AGENT-CONTINUITY.md). Read-only audits return terminal evidence only.

## Review findings
```text
Finding ID / severity (P0..P3) / gate / feature:
Path:line or runtime evidence:
Reproduction / input fixture / expected / actual:
User/financial/SEO/security impact:
Suggested remediation and regression test:
Owner / resolution SHA / reviewer recheck:
```

## Evidence matrix
| Requirement ID | Gate ID | Test or scenario | SHA/env | Command and result | Artifact | Reviewer | Status |
|---|---|---|---|---|---|---|---|
| example only | G03 | exact VND calculation | pending | not run | none | pending | NOT RUN |

## Final report / go-no-go
```text
Scope and approved decisions / changed paths / base+head:
Feature parity verified / inventoried / approved exceptions (separate counts):
Reused/adapted/new components, semantic tags, theme/i18n:
Financial provenance / exact results / independent oracle and mismatches:
SEO manifest and HTML checks / index status / known gaps:
Performance baseline and after (method, actual metrics, variance):
Tool and skill inventory / actual use / fallback / unavailable:
Tests: exact commands, exit code, counts, browser states, evidence paths:
Gate table PASS/FAIL/BLOCKED/NOT RUN/N/A with reasons:
Independent reviewer findings/resolution/retested SHA:
Remaining risks, unresolved inputs, questions, not-run checks:
GO only if required gates pass; otherwise NO-GO/BLOCKED:
Next scope requiring owner approval:
```

No task is complete merely because the agent produced code or documentation. A blocked gate must remain visible to parent and owner.
