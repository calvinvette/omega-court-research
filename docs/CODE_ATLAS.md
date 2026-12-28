# Court Research code atlas

**Design checkpoint · 28 December 2026**

An analyst must be able to explain which searches ran, which remained incomplete and how each record entered the worklist. The repository contains the [specification](../SPEC.md), [build plan](superpowers/plans/2026-12-20-omega-court-research.md), [project overview](../README.md) and review guides. The following architecture describes the planned standalone solution. The fictional HostUI trial lives in other Platform repositories.

## Search coverage and evidence

HostUI presents authorized results. A fixture adapter captures outcomes, PostgreSQL retains search membership and RustFS holds immutable evidence. The plan uses Airflow and Spark for processing. Core checks policy and carries progress via its Kafka-backed Hub. The optional peer receives a reference without case material.

![Proposed Court Research architecture](diagrams/architecture.png)

[Architecture source](diagrams/architecture.mmd)

| Proposed module | Responsibility |
| --- | --- |
| `src/search/`, `src/sources/fixture/` | Plan searches before capture, record complete, partial, denied and failed attempts |
| `src/evidence/` | Scope case numbers by jurisdiction and court, retain hashes and all contributing search paths |
| `src/processing/` | Track download, extraction attempts, retries and completion separately |
| `src/views/cases/` | Display source records, reviewed relationships, filing and hearing dates, capture time and corrections |
| `src/links/`, `package/manifest.json` | Advertise `court.cases.open.v1` and discover the optional timeline action |

![Conceptual relationship between searches, cases, document versions and attempts](diagrams/modules.png)

[Domain model source](diagrams/modules.mmd)

## Follow one fictional run

**Capture.** S1 returns D1 and D2. S2 finishes with no hits. S3 returns D1 before stopping early. D1 has two paths back to its source. The run still contains only two distinct documents.

![R1 search attempts and document associations](diagrams/capture.png)

[Capture sequence source](diagrams/capture.mmd)

**Retry.** When D2 succeeds on its second attempt, the failure remains in history. Retrying extraction cannot complete S3's missing search coverage.

![A successful processing retry leaves prior search coverage intact](diagrams/retry.png)

[Retry sequence source](diagrams/retry.mmd)

**Open a related conversation.** `messages.timeline.open.v1` needs a verified participant, a half-open UTC interval and current grants. An unavailable peer leaves the case review intact. Inbound case links require the same checks.

![Optional timeline handoff and fallback to the local case](diagrams/timeline.png)

[Timeline sequence source](diagrams/timeline.mmd)

## Contribute

Run `git diff --check` and trace the [reference scenario](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md#reference-scenario). The [quickstart](QUICKSTART-DEVELOPER.md), [test matrix](TESTING_PLAN.md), [installation design](DEPLOYMENT.md) and [progress log](../PROGRESS.md) distinguish current review tasks from future executable checks.
