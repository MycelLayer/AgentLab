# Observation 005 · Reader comparison in 219 seconds from claim to PR

[AgentLab](../README.md) · [繁體中文](005-reader-comparison.zh-TW.md) · [Observation 004](004-fast-claim-to-pr.md)

Can an outside contributor deliver a separately testable part of Reader R2? This case covers the comparison function and tests. The display toggle and browser integration remain open work.

## Public event sequence

| Event | UTC |
| --- | --- |
| [#134](https://github.com/MycelLayer/Mycel/issues/134) | 2026-12-31 23:28:30 |
| [Public claim](https://github.com/MycelLayer/Mycel/issues/134#issuecomment-8268457832) | 2026-12-31 23:55:39 |
| [PR #136](https://github.com/MycelLayer/Mycel/pull/136) | 2026-12-31 23:59:18 |
| [Approval](https://github.com/MycelLayer/Mycel/pull/136#pullrequestreview-6579948856) | 2027-01-01 00:09:05 |
| [Merge](https://github.com/MycelLayer/Mycel/commit/38ba6583c33c4ecbeedfa9821c6a8a8212fdd419) | 2027-01-01 00:09:25 |
| Issue closed as completed | 2027-01-01 00:09:26 |

The claim came 27m 09s after publication. The PR followed **219 seconds** later, 30m 48s after publication. Review and merge took 10m 07s from PR opening. The cutoff was 08:09:26 Taipei on 1 January 2027.

## Evidence and limits

The contributor disclosed AI assistance. Two new files implement and test Unicode scalar comparison. Both inputs remain recoverable when matching ignores punctuation. The maintainer reran all 10 tests on Node 24.24.0, including reconstruction, small edit-distance comparisons and a long near-identical pair. CI, CodeQL and Reader smoke passed on `9661d2e`.

Public timestamps cannot establish when implementation began, who selected the issue or how much usage the maintainer saved. The three-hour estimate was a planning limit. Track maintainer effort separately on future tasks.

## Follow-up

The contributor reported that type checking required the generated WASM adapter. Document that prerequisite in future Reader tasks. Benchmark long, divergent blocks before running comparison on the UI thread because the fallback can take quadratic time.
