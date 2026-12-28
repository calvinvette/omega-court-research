# Review the first Court Research fixture

Use Git and a Markdown viewer. Keep this design exercise offline with fictional cases. No court account, browser profile or live collector is required.

```sh
git status --short --branch
git log -1 --oneline
git diff --check
```

Start at [CRT-1 and CRT-2](../SPEC.md). Sketch the expected `fixtures/courts/r1.json` using the [first phase](superpowers/plans/2026-12-20-omega-court-research.md).

| Search | Result | Document references |
| --- | --- | --- |
| S1 | Complete | D1, D2 |
| S2 | Complete, no matches | None |
| S3 | Partial | D1 |

Keep the three planned rows even if all captures fail. Add a separate failed search, a denied one and a second court that reuses the case number. Compare outcomes against the [atlas](CODE_ATLAS.md) before implementing the fixture adapter.

There is no executable, mock server, build target or environment file yet. If document totals differ in a prototype, compare unique versions with search associations and processing attempts before changing the fixture.
