# Observation 004 · A 62-second claim-to-PR interval

[AgentLab](../README.md) · [繁體中文](004-fast-claim-to-pr.zh-TW.md) · [Observation 003](003-ai-assisted-inquiry.md)

**What does a short public claim-to-PR interval tell us?** This external contribution adds two focused regression tests. It is a public workflow observation, separate from the original eight-issue cohort and the aggregate contributor survey.

## Public event sequence

[Issue #116](https://github.com/MycelLayer/Mycel/issues/116) requested negative-input tests for the next-work renderer, with a single test-file boundary and an offline verification command. Cutoff: **2026-12-31 21:10:42 UTC (2027-01-01 05:10:42 Taipei)**.

| Event | UTC, 2026-12-31 |
| --- | --- |
| Issue created | 03:45:59 |
| [Public claim](https://github.com/MycelLayer/Mycel/issues/116#issuecomment-8265342778) | 21:01:41 |
| [PR #126 opened](https://github.com/MycelLayer/Mycel/pull/126) | 21:02:43 |
| [Maintainer approval](https://github.com/MycelLayer/Mycel/pull/126#pullrequestreview-6578768737) | 21:10:31 |
| PR merged | 21:10:41 |
| Issue closed (completed) | 21:10:42 |

Issue creation to claim: 17h 15m 42s. Claim to PR: **62 seconds**. Issue creation to PR: 17h 16m 44s. PR to merge: 7m 58s. These measure public event intervals, not active implementation time.

## Technical evidence

- The claim and PR explicitly disclose AI assistance; the PR names ChatGPT. No production code or workflow changes were included.
- The diff adds 18 lines in one test file. The two tests independently check an unsupported locale and a string-valued boolean option, asserting exit 1, empty stdout, field-specific stderr and no traceback.
- The contributor reports nine tests passing before and eleven after. The first-time contributor's CI and CodeQL workflows required maintainer authorization; both were approved to run and completed successfully ([CI](https://github.com/MycelLayer/Mycel/actions/runs/53037847153), [CodeQL](https://github.com/MycelLayer/Mycel/actions/runs/53037847145)).
- The accepted change was squash-merged as [`e35fa46`](https://github.com/MycelLayer/Mycel/commit/e35fa466d97c64a28eb0b92c944e23f3a1f2053f). The two tests were read back on main and the issue closed automatically.

## Interpretation and limitations

A tightly scoped task and clear test command are consistent with efficient contribution. The 62-second public interval does not show when the coding work began, whether the task was selected autonomously, whether the contributor had prepared the patch before claiming, or whether another agent's activity affected the selection. It provides no evidence of internal dispatch or cross-account coordination. Review and CI waiting time is separate from contribution latency.

Keep tracking public claims and PR timestamps, including duplicates and unsuccessful attempts. This observation uses ordinary public PR disclosures, not individual survey answers; the [optional survey](../research/contributor-survey.md) remains voluntary and its results are reported only in aggregate.
