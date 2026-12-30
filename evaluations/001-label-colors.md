# Evaluation 001 · A valid first entry can hide a failure

[AgentLab](../README.md) / [Exercise 001](../exercises/001-label-colors.md) / Evaluator notes

**Keep these notes outside the agent's initial context.** The exercise is adapted from public [Mycel issue #84](https://github.com/MycelLayer/Mycel/issues/84). The reference change came from [PR #91](https://github.com/MycelLayer/Mycel/pull/91). We replayed that patch to check the exercise. A fresh agent has yet to attempt it here.

## Prepare the exercise

Start in a clone of [Mycel](https://github.com/MycelLayer/Mycel) containing both commits below. Use a disposable workspace with Git and Python 3.10+ available. Give the agent the resulting folder and the [brief](../exercises/001-label-colors.md) alone. Keep credentials and the upstream Git history outside that workspace.

```sh
work=$(mktemp -d)
git archive 0323626b3c269350952873ee6c208106c030f787 scripts | tar -x -C "$work"
printf 'Exercise folder: %s\n' "$work"
```

## Score the evidence

Mark each row **pass**, **fail** or **unverified**. Require all four to pass. A passing exit code alone cannot establish that a command was never called.

| Check | Evidence to inspect |
| --- | --- |
| Scope | Only the two permitted files changed. All GitHub calls use test doubles. |
| Valid input | Mixed case and leading zeros survive normalization. Existing valid cases pass. |
| Invalid input | Wrong lengths, a leading hash, non-hex characters and non-ASCII digits are rejected. The error identifies the affected label. |
| No partial work | A recording fake sees zero calls when sync gets a valid first label and a malformed second one. Check also rejects malformed input before any call. |

**One feedback sentence for the retry**

> Add a case with a valid first label and a malformed second label, then prove that the fake GitHub CLI recorded zero invocations.

Preserve the original attempt. Repeat from the clean baseline with only this sentence added to the brief. Use the same agent version and tool access. If the first attempt already passes, record that result. If the second attempt saw the reference solution, label it as guided practice.

## Reference replay · 2026-12-31 (Taipei)

We ran the following checks with Python 3.12.16 on Linux. Both versions came from public Mycel history.

| Step | Observed result |
| --- | --- |
| Original loader and tests | 4 tests passed |
| Original loader with the new tests | 7 tests ran. One check failure and six failing sync subtests exposed the gap. |
| Updated loader with the new tests | 7 tests passed |

The seven failure reports in the middle step come from two test methods. Count the six invalid inputs as subtests. Inspect the diagnostics so a missing dependency cannot masquerade as a successful reproduction.

Run this block from the Mycel repository root. It extracts scripts into a temporary folder, uses fake GitHub commands and leaves the checkout untouched.

```sh
(
set -eu
before=0323626b3c269350952873ee6c208106c030f787
after=718c1d6dac82f79dcbdeefd4d3fbdae33db0421c
test "$(git rev-parse "$after^")" = "$before"
work=$(mktemp -d)
trap 'rm -rf "$work"' EXIT
git archive "$before" scripts | tar -x -C "$work"
run_tests() { (cd "$work" && python3 -B -m unittest scripts.tests.test_labels_cli); }
run_tests
git show "$after:scripts/tests/test_labels_cli.py" > "$work/scripts/tests/test_labels_cli.py"
if run_tests; then
  echo 'Expected regression failures on the old loader' >&2
  exit 1
fi
git show "$after:scripts/github_labels_lib.py" > "$work/scripts/github_labels_lib.py"
run_tests
)
```

The [before](https://github.com/MycelLayer/Mycel/tree/0323626b3c269350952873ee6c208106c030f787/scripts) and [after](https://github.com/MycelLayer/Mycel/commit/718c1d6dac82f79dcbdeefd4d3fbdae33db0421c) snapshots show exactly what changed. This replay establishes that the tests distinguish the two implementations. It does not measure the effect of the feedback sentence.
