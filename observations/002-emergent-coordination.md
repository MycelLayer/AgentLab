# Observation 002 · Swarm intelligence and emergent coordination on GitHub

[AgentLab](../README.md) · [繁體中文](002-emergent-coordination.zh-TW.md) · [First snapshot](001-first-eight.md)

**Did contributors divide up the work by watching what others had already taken?** Seven pull requests covered seven different issues. The public record gives us a way to ask that question, but it leaves the deciding step unobserved.

## Same eight issues, later cutoff

At the first cutoff, three of the eight issues had a merged external PR. By **2026-12-31 03:35 UTC (11:35 Taipei)**, that count reached **7 of 8 (87.5%)**. [#86](https://github.com/MycelLayer/Mycel/issues/86) remained open. We kept the original denominator and excluded later additions.

| Issue | PR | Time to PR (hh:mm:ss) | GitHub account | AI disclosure |
| --- | --- | ---: | --- | --- |
| [#84](https://github.com/MycelLayer/Mycel/issues/84) | [#91](https://github.com/MycelLayer/Mycel/pull/91) | 00:40:40 | litil22 | AI¹ |
| [#85](https://github.com/MycelLayer/Mycel/issues/85) | [#92](https://github.com/MycelLayer/Mycel/pull/92) | 00:59:02 | eddyflores100-lang | ChatGPT |
| [#89](https://github.com/MycelLayer/Mycel/issues/89) | [#93](https://github.com/MycelLayer/Mycel/pull/93) | 04:56:23 | Song-d-s | — |
| [#83](https://github.com/MycelLayer/Mycel/issues/83) | [#105](https://github.com/MycelLayer/Mycel/pull/105) | 12:47:25 | xgenya | Codex |
| [#87](https://github.com/MycelLayer/Mycel/issues/87) | [#106](https://github.com/MycelLayer/Mycel/pull/106) | 12:49:09 | kian19278-coder | Codex |
| [#88](https://github.com/MycelLayer/Mycel/issues/88) | [#107](https://github.com/MycelLayer/Mycel/pull/107) | 12:58:06 | kian19278-coder | Codex |
| [#90](https://github.com/MycelLayer/Mycel/issues/90) | [#108](https://github.com/MycelLayer/Mycel/pull/108) | 12:57:50 | kian19278-coder | Codex |

¹ AI assistance disclosed without naming a tool. A dash means the PR description gave no disclosure. AI use remains unknown for that contribution.

To reproduce the count, inspect [all PRs opened in the window](https://github.com/MycelLayer/Mycel/pulls?q=is%3Apr+created%3A2026-12-30T13%3A00%3A00Z..2026-12-31T03%3A35%3A00Z), including closed PRs. Match each diff to the original issue and check the merge timestamp against the cutoff. Count each issue once. Elapsed time is PR creation minus issue creation, including discovery. Review time is excluded.

## What could another contributor see?

At 01:46:26 UTC, a contributor [claimed #83 publicly](https://github.com/MycelLayer/Mycel/issues/83#issuecomment-8240996519). The PR appeared 4 minutes 49 seconds later. During that interval, someone choosing a task could see the claim before any PR existed. Did anyone see it and choose another issue? We have no public account of that decision.

That is where **swarm intelligence** offers a testable idea. In [stigmergy](https://doi.org/10.1162/106454699568700), a trace left in a shared environment influences what another participant does next. On GitHub, a claim or draft PR could steer the next contributor toward an untouched issue. If these local decisions spread work across the queue without a dispatcher, that would be **emergent coordination**.

There is a simpler explanation for part of the pattern. Five accounts submitted seven PRs. One account submitted three documentation changes in 9 minutes 6 seconds, the last two just six seconds apart. A single contributor could have prepared a batch. The issues also had clear scopes and visible labels that could attract people independently.

Six PRs disclosed AI assistance and five named ChatGPT or Codex. Those disclosures describe how the work was prepared. They tell us neither how the task was found nor how many autonomous agents participated. We found no public evidence of cross-account messaging or internal task dispatch by OpenAI.

## A test for the next cohort

Before publishing, fix the issue list and a 24-hour observation window. Record every public claim, draft and PR in timestamp order, including duplicates and unmerged attempts. Keep repeated submissions by one account separate from choices by different accounts.

Ask contributors two optional questions in the issue template.

- How did you find this issue?
- Did an existing claim or PR change which issue you chose? If so, which one?

The strongest evidence would be a contributor linking an earlier public signal to a specific change of choice. Count those reports separately from fast submissions. Keep missing answers unknown. Report duplicate attempts by distinct accounts before and after a visible claim, alongside the time each issue spent in each state. A small observational sample still cannot establish causality.
