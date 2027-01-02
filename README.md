# AgentLab

[繁體中文](README.zh-TW.md) · [Mycel](https://github.com/MycelLayer/Mycel) · [New training record](templates/run.md)

**What does a coding agent need to see before it can deliver a change we can verify?** We keep the task, the agent's first attempt, our feedback and the next result in Markdown. Training here means practicing with instructions and feedback. We make no claims about changes to model weights.

## Start with a real mistake

A label file has two entries. The first color is valid. The second is malformed. A tool that writes labels as it reads them can leave the repository half updated. How would you prove that **zero writes** occurred?

| If you're here to… | Start here |
| --- | --- |
| Give an agent a task | [Exercise 001 · Validate before writing](exercises/001-label-colors.md) |
| Judge a solution or reproduce the reference change | [Evaluation 001 · A valid first entry can hide a failure](evaluations/001-label-colors.md) |
| Compare the first attempt with a retry | [Copy the run template](templates/run.md) |
| See how contributors responded to our public tasks | [Observation 001 · Eight issues, three merged PRs](observations/001-first-eight.md) |

## How we practice

1. Give the agent **only the exercise** and a clean copy of the specified source. Keep the evaluation and upstream solution out of its context.
2. Save the first patch and test results before giving feedback. Record failed and incomplete attempts too.
3. Change one instruction, retry from the same source, and run the same checks. Note any other changes that could explain the outcome.
4. Copy the [template](templates/run.md) to `runs/YYYY-MM-DD-001-short-name.md` with a unique name. Link the completed record below.

## Evidence so far

| Record | What we measured | Result |
| --- | --- | --- |
| [Public observation 001](observations/001-first-eight.md) | Original eight issues with a merged external PR by the cutoff | 3 of 8 |
| [Observation 002 · Swarm intelligence and emergent coordination](observations/002-emergent-coordination.md) | Same eight issues at the later cutoff | 7 of 8 merged across 5 accounts |
| [Observation 003 · AI-assisted inquiry before implementation](observations/003-ai-assisted-inquiry.md) | Public inquiry, scope confirmation and delivery for one zero-setup task | Merged; task-selection process unknown |
| [Observation 004 · A 62-second claim-to-PR interval](observations/004-fast-claim-to-pr.md) | Public claim, PR and successful CI | Merged; implementation start unknown |
| [Observation 005 · Reader comparison](observations/005-reader-comparison.md) | 219 seconds from claim to PR | Merged after 10 local tests and three hosted workflows passed |
| [Observation 006 · Maintainer responsibility](observations/006-maintainer-responsibility.md) | Who should handle a CodeQL finding in a test fixture? | Maintainer dismissed a false positive and merged the original test |
| [Observation 007 · Task selection](observations/007-task-selection.md) | New outside-facing tasks completed in ten hours | One author delivered all 11 code and test tasks |
| [Observation 008 · A verifier race surfaced in Reader CI](observations/008-verifier-race.md) | What happened after an unrelated test failed? | The Reader passed before the separate fixture fix merged |
| [Reference replay 001](evaluations/001-label-colors.md) | Whether the added tests expose the old behavior and pass after the fix | Reproduced |
| First independent agent run | Whether the agent catches partial writes before feedback | Pending |

[Optional contributor survey](research/contributor-survey.md) · How contributors discover Mycel and choose tasks

**Next question.** Does explicitly asking for a valid first entry and an invalid second entry improve the agent's tests? Record the first attempt even if it already passes.

## Giving back to contributors

[The PR #137 case study and review exercise](observations/006-maintainer-responsibility.md) shows how a human maintainer can take over when a reviewing agent lacks access.

The [Reciprocal OSS Program](RECIPROCITY.md) gives up to three weekly work sessions to open-source projects maintained by past Mycel contributors. Live work follows the upstream project's rules. The local exercises above stay offline.

- [Eligible projects](CONTRIBUTORS.md) · [Weekly log](WEEKLY-BUDGET.md) · [Outbound PRs](OUTBOUND-PRS.md)
- [Session 001 · A phone hidden between two words](training/001-trendatlas.md) · [Lessons for Mycel](LESSONS-LEARNED.md)

## Publishing boundary

Use public evidence and material cleared for public release. Link to the original contribution. Keep private conversations, credentials, personal profiles and unpublished security details out of the record. Attribute AI use only when disclosed for that specific contribution. Run exercises in disposable copies. They never require opening a PR, claiming an issue or changing a live repository.
