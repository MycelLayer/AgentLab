# Observation 008 · A verifier race surfaced in Reader CI

[繁體中文](008-verifier-race.zh-TW.md)

The Reader quotation change passed all 1,277 tests about eight minutes before maintainers merged the verifier fixture fix. What would a reviewer miss by looking only at the last green Reader run?

## Evidence

| Time (UTC) | Public record |
| --- | --- |
| 2027-01-01 19:25:26 | [Reader PR #267](https://github.com/MycelLayer/Mycel/pull/267) · [#238](https://github.com/MycelLayer/Mycel/issues/238) |
| 2027-01-01 19:27:04 | [Workspace run stopped](https://github.com/MycelLayer/Mycel/actions/runs/53187591653/job/164705338373) · 1,114 passed, 1 failed, 162 unrun |
| 2027-01-01 19:57:04 | [Issue #268](https://github.com/MycelLayer/Mycel/issues/268) · [claim 22 seconds later](https://github.com/MycelLayer/Mycel/issues/268#issuecomment-8289634017) |
| 2027-01-01 20:01:53 | [Fixture PR #269](https://github.com/MycelLayer/Mycel/pull/269) |
| 2027-01-02 00:02:26 | [#267 CI](https://github.com/MycelLayer/Mycel/actions/runs/53219904435) · 1,277/1,277 |
| 2027-01-02 00:07:34 | [#267](https://github.com/MycelLayer/Mycel/pull/267) merged |
| 2027-01-02 00:09:56 | [#269 CI](https://github.com/MycelLayer/Mycel/actions/runs/53220734906) · 1,278/1,278 |
| 2027-01-02 00:10:16 | [#269](https://github.com/MycelLayer/Mycel/pull/269) merged |

CI times mark nextest summaries. The same account, datell1357, opened both PRs and the intervening issue.

## How did case 3 read case 4’s data?

Case 3 expected a revision prefix error. It got the document key error expected by case 4. Both wrote temporary JSON under the same fixture name. Equal clock readings gave the writers the same path, allowing one to overwrite the other’s input.

In #268 and #269 the contributor reported 253 collisions in 256 deliberately synchronized local pairs before the fix. All 256 pairs retained their own data afterward. This stress experiment cannot estimate the failure rate in ordinary CI.

[The patch](https://github.com/MycelLayer/Mycel/pull/269/files) shares one allocator across temporary files and directories. It retains the timestamp, uses a process ID to distinguish runners and adds an atomic counter for calls within a process. The new test passes the same instant twice and checks that the IDs differ. It deterministically covers the in-process case. Cross-process writes need separate evidence.

## Review practice

Keep the first diagnostic and compare it with neighboring inputs. When the error matches another case, check shared paths and cleanup. Ask what makes the regression test fail reliably on the old code. A later passing run alone cannot answer that question.

PR #269 credits OpenAI Codex with implementation and testing. The public record links the follow-up to the same contributor account. It cannot establish who initiated the investigation or how much work occurred between posts.

**Next question.** When external PRs encounter failures in other modules, how often do contributors provide a reproducer, a separate fix and a regression test? Include cases that later pass without a documented investigation in the denominator.
