# Observation 006 · Who owns the next step after a CodeQL finding?

[AgentLab](../README.md) · [繁體中文](006-maintainer-responsibility.zh-TW.md) · [Observation 005](005-reader-comparison.md)

**External-first development should come with maintainer-first responsibility.**

[Mycel #135](https://github.com/MycelLayer/Mycel/issues/135) asked an outside contributor to parse and format Reader comparison links. [PR #137](https://github.com/MycelLayer/Mycel/pull/137) delivered the two requested files. All eight tests passed, yet CodeQL flagged one of them. The maintainer could ask the author to rewrite the test or assess the finding directly. That choice determined who would spend time on the next step.

## Read the test before assigning work

[CodeQL](https://github.com/MycelLayer/Mycel/pull/137#discussion_r5113737111) noted that the replacement changes only the first occurrence. The [fixed example](https://github.com/MycelLayer/Mycel/blob/1c401432ce349bdcfb1767b3c74e0efaabcd2c30/apps/reader/compare-links.test.mjs#L5-L8) contains two different revision IDs, `rev%3Aaa` on the left and `rev%3Abb` on the right. The [negative test](https://github.com/MycelLayer/Mycel/blob/1c401432ce349bdcfb1767b3c74e0efaabcd2c30/apps/reader/compare-links.test.mjs#L51-L59) deliberately corrupts the left side to check that the parser rejects the link.

```js
example.replace('rev%3Aaa', '%ED%A0%80')
```

The target occurs exactly once. The right revision must remain intact. One substitution produces the intended input. This line handles no reader input and has no responsibility for general encoding. Those facts support the false-positive assessment. Passing tests alone could not settle the finding.

## Maintainer retrospective

The reviewing agent prepared an alternative fixture that also passed all eight tests. When it could not write to the contributor’s branch, it proposed posting a suggested change for the author to apply.

Asking permission before posting gave the maintainer a chance to intervene. Keep that checkpoint. The mistake was treating the agent’s lack of write access as a reason to send work back to the author. The human maintainer could still assess and handle the alert.

The maintainer dismissed the finding as a false positive. The suggestion was never posted and the author did not have to resubmit for this finding. This account of the decision comes from the maintainer retrospective. We cannot infer the contributor’s reaction or quantify time saved.

## Public record

On 1 January 2027, Taipei time, the [CodeQL thread](https://github.com/MycelLayer/Mycel/pull/137#discussion_r5113737111) was resolved. The [approval at 08:32:46](https://github.com/MycelLayer/Mycel/pull/137#pullrequestreview-6580098257) documented the rationale and successful CI, Reader smoke and CodeQL runs. The PR [merged at 08:32:55](https://github.com/MycelLayer/Mycel/commit/1492766d692af44c286a350176a452113f672372) and [#135](https://github.com/MycelLayer/Mycel/issues/135) closed at 08:32:56. The PR retained the original test and a single contributor commit.

## Review practice

1. **Describe the defect first.** Identify the input, expected behavior and observed result. Record a checkable rationale for any false-positive assessment.
2. **Keep maintainer work with maintainers.** Handle false positives, CI environment problems and permission issues internally first. When the agent lacks access, give the human maintainer the evidence, decision needed and smallest useful action.
3. **Involve the author when their input matters.** A reproducible defect, unmet acceptance criterion or unresolved design question can justify a request. Obtain approval before contacting the contributor and include reproduction steps and the expected result. Keep uncertain findings open while investigating.

**Replay exercise.** Suppose a production encoder must replace every occurrence and the input contains two identical targets. Would the same false-positive decision hold? Write the expected output before deciding whether to request a revision.
