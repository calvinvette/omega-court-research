---
id: SPEC-omega-court-research
companions: []
sources: []
---

# Court Research specification

## Why

An analyst needs to explain how a court record was found, which searches were incomplete and why a party appears in a result. This solution has an independent release and must support that review without Message Analysis.

## Capabilities

| ID | Intent | Success |
|---|---|---|
| CRT-1 | Plan and track authorized searches. | Every planned court and query has a stable search ID. The worklist distinguishes complete zero-hit responses, partial captures, denied searches and errors. Resuming an interrupted run preserves earlier attempts. |
| CRT-2 | Inspect a case and its source material. | A case retains source jurisdiction, court, case number, capture time, original reference, content hash and search associations. The same number in two courts stays separate. Two queries returning one record preserve both paths. A changed document creates a new version. |
| CRT-3 | Review parties and dates responsibly. | A reviewer can distinguish an observed relationship from a proposed identity match, open the supporting source and record a correction. The timeline labels filing, hearing and capture time separately. No display-name-only merge creates an identity link. |
| CRT-4 | Investigate processing failures. | Download, processing and completion are separately observable in HostUI. A failed extraction links to the relevant attempt and source. A subsequent success leaves history and incomplete search coverage intact. |
| CRT-5 | Move between authorized solutions. | Advertise `court.cases.open.v1`. If `messages.timeline.open.v1` is available, a verified participant and interval can open a related timeline by reference. The reverse action rechecks court access. Loss of the peer does not disrupt court review. |

## Constraints

Install and unload using the [shared Hub and link contracts](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md). Bind searches, downloads, derived records and exports to one workspace and explicit source permissions. Do not send query text, party details or case material through external notifications. Public examples must use fictional records and inert source adapters.

## Non-goals

No required live court account for the acceptance demonstration. No automatic legal conclusions, automatic transfer of evidence into Message Analysis, or adaptation of Pattern of Behaviour Legal before platform acceptance.

## Success signal

An analyst can explain why three searches produced two distinct documents, show both references for the duplicate, identify incomplete coverage after a retry, and verify the same case number can refer to a different court. Repeat without any message service installed.

## Open details

Confirm source-specific access, retention and redistribution rules before enabling a real collector. Keep corrections separate from captured bytes and identify the reviewing principal.
