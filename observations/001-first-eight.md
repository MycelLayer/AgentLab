# Observation 001 · Eight issues, three merged pull requests

[AgentLab](../README.md) / Public observations / 001

**Question.** Would outside contributors complete small, independently verifiable tasks if we reserved them for external work?

**Snapshot.** The first eight [Mycel](https://github.com/MycelLayer/Mycel) issues labeled `external-only` were opened on 2026-12-30 between 13:03:50 and 13:05:17 UTC. We froze this retrospective observation at **2026-12-30 22:45 UTC** (December 31, 06:45 in Taipei). Later activity belongs in a follow-up.

## The full cohort

Each row counts once. The elapsed time runs from issue creation to PR creation. It includes discovery time. A dash means we found no qualifying PR by the cutoff.

| Issue | Task | Setup | External PR | Elapsed | Result |
| --- | --- | --- | --- | ---: | --- |
| [#83](https://github.com/MycelLayer/Mycel/issues/83) | Parse dotted repository names | Python | — | — | Open |
| [#84](https://github.com/MycelLayer/Mycel/issues/84) | Reject invalid label colors | Python | [#91](https://github.com/MycelLayer/Mycel/pull/91) | 40m 40s | [Merged](https://github.com/MycelLayer/Mycel/commit/718c1d6dac82f79dcbdeefd4d3fbdae33db0421c) |
| [#85](https://github.com/MycelLayer/Mycel/issues/85) | Preserve warnings in strict text mode | Rust | [#92](https://github.com/MycelLayer/Mycel/pull/92) | 59m 02s | [Merged](https://github.com/MycelLayer/Mycel/commit/e1241cc8af59c15044ca8daf2b75c45108f36828) |
| [#86](https://github.com/MycelLayer/Mycel/issues/86) | Explain four starter scenarios | Browser | — | — | Open |
| [#87](https://github.com/MycelLayer/Mycel/issues/87) | Align negative validation guidance with CI | Browser | — | — | Open |
| [#88](https://github.com/MycelLayer/Mycel/issues/88) | Compare two head inspection examples | Browser | — | — | Open |
| [#89](https://github.com/MycelLayer/Mycel/issues/89) | Add three issue search links | Browser | [#93](https://github.com/MycelLayer/Mycel/pull/93) | 4h 56m 23s | [Merged](https://github.com/MycelLayer/Mycel/commit/0323626b3c269350952873ee6c208106c030f787) |
| [#90](https://github.com/MycelLayer/Mycel/issues/90) | Walk through a three-peer simulator example | Browser | — | — | Open |

## What can we conclude?

- **3 of 8 issues (37.5%)** received a qualifying PR and all three were merged by the cutoff. Browser-only tasks accounted for 1 of 5. Tasks requiring a local toolchain accounted for 2 of 3.
- **Two PRs disclosed AI assistance.** #91 reported AI assistance without naming a tool. #92 identified ChatGPT for generation and testing. #93 did not specify whether AI was involved. We cannot determine how any contributor discovered the task or how much human oversight was involved.
- The task types and checks differed, the sample was small and there was no control group. These results cannot tell us whether a label improved uptake or whether an agent learned anything.

## Repeat the observation

Freeze the issue list before counting. Inspect [PRs created during the window](https://github.com/MycelLayer/Mycel/pulls?q=is%3Apr+created%3A2026-12-30T13%3A00%3A00Z..2026-12-30T22%3A45%3A00Z) including closed PRs. Check that each submission addresses an issue in the table. Exclude maintainer work and routine automated maintenance. Compare the issue opening time, PR opening time and merge timestamp in UTC. Count an issue at most once even if it attracts several PRs.

For the next cohort, choose the observation window before publishing. Record time to first PR and time to merge separately so review delays remain visible.
