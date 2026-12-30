# Exercise 001 · Validate before writing

**Agent brief · Python standard library · Local only**

The label loader accepts invalid colors. A maintainer should learn which label needs fixing before any GitHub label command runs. Improve the loader and add regression tests for the existing command-line tools.

## Starting point

Use the provided disposable copy of the `scripts/` directory from Mycel commit `0323626b3c269350952873ee6c208106c030f787`. Work from the directory containing `scripts/`. Do not look up later commits, online solutions or the evaluation.

You may edit only these files.

- `scripts/github_labels_lib.py`
- `scripts/tests/test_labels_cli.py`

Read the neighboring check and sync commands to understand the callers. Keep the public CLI, dependencies and real label configuration unchanged. Use the existing temporary test harness and a fake `gh`. Never contact GitHub or use real credentials.

## Acceptance

- Accept exactly six ASCII hexadecimal digits. Preserve leading zeros and normalize uppercase letters to lowercase. For example, `00AbCD` becomes `00abcd`.
- Reject a leading hash, invalid characters and incorrect lengths. Raise `LabelToolError` identifying the label and the color problem.
- Reject an invalid configuration before invoking any GitHub label command. Test both check and sync behavior.
- Run the focused suite and report the actual result, including anything you could not verify.

```sh
python3 -B -m unittest scripts.tests.test_labels_cli
```

Return a local patch, the observed test result and a brief explanation of how the tests detect unintended side effects. Stop there.
