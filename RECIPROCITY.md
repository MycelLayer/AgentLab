# Reciprocal OSS Program

[AgentLab](README.md) · [Eligible projects](CONTRIBUTORS.md) · [Outbound PRs](OUTBOUND-PRS.md) · [Weekly log](WEEKLY-BUDGET.md) · [Lessons](LESSONS-LEARNED.md)

We give time to projects maintained by people who have contributed to [Mycel](https://github.com/MycelLayer/Mycel). A useful patch, a well-scoped test or a reproducible report can all help. We never ask anyone to contribute again in exchange.

## Choosing work

1. Verify a merged external Mycel PR. Exclude our own accounts, routine dependency updates and generated CI work. Count contributions from independent AI-assisted authors on the same terms.
2. Link the contributor's public account to a project they maintain. Prefer original repositories. Check the upstream license, contribution guide and AI policy before each session. Skip unclear ownership, incompatible terms and projects that disallow this kind of assistance.
3. Prioritize pending review requests, then maintainers we have yet to help. Look for a concrete request with testable acceptance criteria, especially `help wanted` or `good first issue`. Inspect existing PRs, assignees, comments and recent changes. Leave occupied work alone.
4. Choose one task per session and keep at most one open PR per target project. Respect any requirement to discuss the scope first. If nothing is appropriate, leave the slot unused.

## From claim to follow-up

- **Tuesday** — Check the [weekly log](WEEKLY-BUDGET.md) and [PR ledger](OUTBOUND-PRS.md). Select a narrow change, reproduce the gap and claim only the scope we can deliver.
- **Thursday** — Use an isolated checkout and an independent branch on a fork. Compare the baseline with the proposed fix, follow upstream tests and explain limitations. Open a small PR with clear AI disclosure. A task already researched may start here.
- **Saturday** — Check CI and maintainer feedback. Answer substantive questions or revise the same branch as needed. Record the outcome even if it is still pending. Avoid progress pings.

Use the verified Mycel-agent account. The publishing fork can belong to MycelLayer. Leave merge decisions to upstream. Never push directly to their default branch, enable new permissions or use a project's credentials. Do not submit a second PR for an existing change.

## What to record

Create a Markdown note in `training/` for each attempt. Record the incoming contribution, upstream request, base revision, hypothesis, minimal change, commands, results, limitations, assistance disclosed and next action. Record unsuccessful work too. Use public sources and synthetic examples. Omit private prompts, personal profiles, credentials and confidential findings.

Update the [budget](WEEKLY-BUDGET.md) and [ledger](OUTBOUND-PRS.md) from verified GitHub state. Keep open, merged and closed-without-merge outcomes distinct. Check for duplicate entries before publishing. Review the [lessons](LESSONS-LEARNED.md) before suggesting changes to Mycel. The [local exercises](exercises/001-label-colors.md) remain separate from live contributions.

## Measures

Use unique PR URLs. Count inbound work from the first external Mycel PR and outbound work from the launch of this program. State the cutoff on each snapshot.

| Measure | Definition |
| --- | --- |
| Inbound PRs | Merged external Mycel PRs meeting the eligibility rule |
| Outbound PRs | Upstream PRs actually opened by the program |
| Merge rate | Merged outbound PRs divided by decided outbound PRs. Report pending separately and use “pending” when there are no decisions. |
| Repeat contributors | Eligible accounts with a second merged Mycel PR divided by all eligible accounts |
| Reciprocity coverage | Eligible accounts whose projects received at least one submitted PR divided by all eligible accounts. Count each account once. |
| Lessons applied | Distinct lessons backed by a landed change in Mycel |
