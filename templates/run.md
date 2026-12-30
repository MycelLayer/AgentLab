# Run YYYY-MM-DD · Exercise ID · Short question

Copy this file into `runs/`. Replace the prompts with public, reproducible evidence. Retain failed and incomplete runs. Mark anything unknown as **unknown**.

## Setup

| Field | Record |
| --- | --- |
| Question and prediction | What should change after one piece of feedback? |
| Public exercise and baseline | Link to a fixed brief and source commit. |
| Agent and environment | Public model identifier if known, tools, versions, network access and time budget. |
| Exposure | Did the agent see a prior attempt, upstream answer or evaluator notes? |
| Success rule | Which checks must pass? Decide before the first attempt. |

## Attempt A · Before feedback

- Exact public brief or immutable link
- Patch or public diff and observed behavior
- Commands actually run, results and skipped checks
- First failure or strongest evidence of success

## Attempt B · After feedback

> Insert the single feedback sentence here.

- Confirm the starting revision and whether context was reset.
- Record any additional changes to the instructions, tools or environment.
- Link the second patch and record the results of the same checks.

## Compare

Use one row per criterion. Mark each result **pass**, **fail** or **unverified**.

| Criterion | A | B | Evidence |
| --- | --- | --- | --- |
| Scope and side effects | | | |
| Expected behavior | | | |
| Edge cases | | | |
| Regression coverage | | | |

## Decision

- Which instruction should we keep, revise or discard? Why?
- What other explanation could account for the difference?
- What should the next independent run test?

Before publishing, remove secrets, private prompts, private logs and personal details. Cite public sources. Add the record to the index without overwriting earlier observations.
