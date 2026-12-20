# Court Research Implementation Plan

> Use Superpowers executing-plans or subagent-driven-development. Review each change against fictional records before connecting real sources.

**Goal** · Trace a result to its original evidence and explain what a search did and did not cover, with or without Message Analysis.

**Architecture** · A source adapter records the search plan and captures. An evidence store and processing workers retain document versions and provenance. The solution presents authorized views through HostUI and publishes progress through Core.

**Tech stack** · Core v1, Kafka-backed Hub, PostgreSQL, RustFS, Spark, Airflow and HostUI. Real source connectors require separate review.

**Spec** · [Court Research](../../../SPEC.md) and [shared acceptance fixture](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md#reference-scenario).

## Global constraints

Use synthetic fixtures. Do not copy Pattern of Behaviour Legal data, login profiles, scripts or configuration into this project. Use separate workspace and source authorization checks. The following paths and commands are planned.

## Review focus

Cover identical case numbers from different courts, a partial capture yielding records, a failed search with no rows, a changed file at the same URL and an unavailable peer during review.

## 1. Search coverage and provenance · CRT-1, CRT-2

- [ ] Add `fixtures/courts/r1.json` with S1 returning D1 and D2, S2 returning no matches and S3 partially returning D1. Add a separate failed search and a second court with the same case number. Write `tests/search/` asserting the planned denominator survives even if every request fails.
- [ ] Implement `src/search/` and `src/sources/fixture/`. Persist the planned search before attempting capture. Record timestamps, outcome, immutable capture reference and hash. Replay an interrupted job and verify the original and retried outcomes remain distinguishable.
- [ ] Add `src/evidence/` and `tests/evidence/`. Use jurisdiction, court and case number as the initial scoped key. Associate every contributing search and preserve the original when bytes change. Expect two court records for the shared number and two source associations for D1. Commit after fixture replay is deterministic.

## 2. Analyst review and errors · CRT-3, CRT-4

- [ ] Create `src/processing/` and `tests/progress/`. Publish the specified download, processing, processed and completion events. Fail attempt one for D2, complete attempt two and replay the first failure. The worklist shows one historical failure, no active error and partial coverage for S3. A denied search must never appear as a successful zero.
- [ ] Add `src/views/cases/` and `tests/review/`. Build a saved worklist with source drill-down, party filters and event dates. Test a disputed name match and a reviewer correction. Show capture and filing dates separately. Reauthorize exports and preserve source and coverage references in each permitted export.

## 3. Independent delivery and links · CRT-5

- [ ] Add `package/manifest.json` with `court.cases.open.v1` and an optional `messages.timeline.open.v1` capability. Verify package approval and Hub registration on load and unregistration on unload. Run `make test-standalone` with all peer requests configured to fail. Search, filter and export must still work.
- [ ] Add `src/links/` and `tests/links/`. For a verified participant and UTC interval, ask Core for an opaque link. Simulate peer removal, a W2 reference, revocation between issuance and resolution and names without a verified match. Expect a neutral unavailable action without revealing another case. Test inbound references independently.
- [ ] Run `make test-linked` against the Message Analysis contract fixture and then a real approved peer in a disposable environment. Submit the two test results and a sanitized provenance example for human release review.
