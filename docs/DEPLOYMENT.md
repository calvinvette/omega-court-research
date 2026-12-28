# Court Research installation design

This repository currently ships the design and review materials. There is no deployable package, image, ingress, cluster manifest or public API. The first environment in the [plan](superpowers/plans/2026-12-20-omega-court-research.md) uses a fictional source and a disposable workspace.

## Proposed installation boundary

- PostgreSQL holds scoped case identities, search outcomes, immutable version references and processing history. RustFS holds evidence bytes. Back up the references and objects together.
- Processing jobs report sanitized state to Core. Query text, party names and case material stay with the solution. Use private networks and verified TLS on externally published protocols.
- Review the exact package digest and requested permissions before loading `court.cases.open.v1`. Message Analysis remains optional. Verify the registry removes an expired or unloaded generation.
- Keep real connectors disabled pending source-specific authorization, retention and redistribution review. Keep credentials and original captures outside Git and container build contexts.

For rollback, stop new captures, preserve incomplete attempts and evidence, and unload the affected generation through the authorized lifecycle. Confirm a prior approved package can read the retained versions before reactivating it. Check the [standalone and linked scenarios](TESTING_PLAN.md) again.
