# Court Research test plan

Current checks cover the documentation, Mermaid diagrams and `git diff --check`. No runtime framework or Makefile is present. The [plan](superpowers/plans/2026-12-20-omega-court-research.md) proposes `make test-standalone` and `make test-linked`.

| Area | Scenario | Required observation |
| --- | --- | --- |
| Search coverage | Replay R1, then fail every request in a separate run | Three planned searches remain visible, zero matches differ from denied or failed queries |
| Provenance | D1 appears under S1 and S3, one URL later changes bytes | Retain both associations and a new immutable version |
| Identity and review | Two courts reuse a number and two parties share a name | Distinct records, supported corrections and separate filing, hearing and capture times |
| Processing | Fail D2, succeed on retry and replay the failure | Zero active failures, one historical failure and S3 still partial |
| Authorization | Revoke source access after saving a worklist | Block a new export and suppress protected details |
| Optional links | Unload the peer, change workspace or expire a reference | No identifying preview and local review remains usable |

First disable all peer requests and exercise the worklist and export with synthetic data. Then repeat with a verified participant in each direction. Record sanitized counts, package revisions and the scope of each decision for human review.
