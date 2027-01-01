# Observation 007 · Task selection and contributor concentration

[繁體中文](007-task-selection.zh-TW.md)

Between 03:46 and 13:46 UTC on January 1, 2027, Mycel opened 15 tasks in its two outside-facing pools. All three implementation tasks and eight tests shipped through one account. A second account delivered one of four documentation tasks. This sample cannot establish a general preference among contributors or AI agents.

Of 41 merged PRs, 10 came from Mycel-agent and one from Dependabot. Six outside accounts authored the remaining 30. The leading account supplied 23/30 (76.7%). Removing those records leaves seven outside merges across the repository and just one delivery in the new cohort, documentation issue #198. We cannot infer what others would have picked in that account’s absence.

## Evidence

Times are UTC. Classify by primary deliverable. The median time to the first explicit claim comment was about 23.5 minutes among 12 observations. A dash indicates no observation by cutoff. Unfinished tasks had unequal exposure and contribute no zero waits.

| Issue | Pool | Type | Created | Claim | Account |
| --- | --- | --- | --- | --- | --- |
| [#193](https://github.com/MycelLayer/Mycel/issues/193) | open-pool | testing | 11:28:09 | 11:51:14 | datell1357 |
| [#194](https://github.com/MycelLayer/Mycel/issues/194) | open-pool | testing | 11:28:13 | 11:43:43 | datell1357 |
| [#195](https://github.com/MycelLayer/Mycel/issues/195) | open-pool | testing | 11:28:20 | 11:49:22 | datell1357 |
| [#196](https://github.com/MycelLayer/Mycel/issues/196) | open-pool | testing | 11:28:26 | 11:40:27 | datell1357 |
| [#197](https://github.com/MycelLayer/Mycel/issues/197) | open-pool | docs | 11:28:31 | — | — |
| [#198](https://github.com/MycelLayer/Mycel/issues/198) | open-pool | docs | 11:28:36 | 11:33:41 | codewithshreyasshetty |
| [#213](https://github.com/MycelLayer/Mycel/issues/213) | external-only | implementation | 12:08:11 | 12:32:08 | datell1357 |
| [#214](https://github.com/MycelLayer/Mycel/issues/214) | external-only | implementation | 12:08:17 | 12:29:21 | datell1357 |
| [#215](https://github.com/MycelLayer/Mycel/issues/215) | external-only | implementation | 12:08:23 | 12:37:38 | datell1357 |
| [#216](https://github.com/MycelLayer/Mycel/issues/216) | open-pool | testing | 12:09:06 | 12:50:18 | datell1357 |
| [#217](https://github.com/MycelLayer/Mycel/issues/217) | open-pool | testing | 12:09:14 | 12:51:51 | datell1357 |
| [#218](https://github.com/MycelLayer/Mycel/issues/218) | open-pool | testing | 12:09:22 | 12:44:02 | datell1357 |
| [#219](https://github.com/MycelLayer/Mycel/issues/219) | open-pool | testing | 12:09:30 | 12:46:03 | datell1357 |
| [#220](https://github.com/MycelLayer/Mycel/issues/220) | open-pool | docs | 12:09:37 | — | — |
| [#222](https://github.com/MycelLayer/Mycel/issues/222) | open-pool | docs | 12:10:16 | — | — |

## Next check

Older unclaimed documentation issues #101, #111–113 and #127 fall outside this cohort. At the [#200 review](https://github.com/MycelLayer/Mycel/issues/200), compare claims within 24 hours for tasks with full follow-up by pool, with and without the leading account. Implementation was external-only while tests and docs were open-pool. Reproduce by filtering issues by creation and PRs by merge time separately, then checking claim comments and closure events on the linked issues. Accounts do not identify unique humans or automation levels.
