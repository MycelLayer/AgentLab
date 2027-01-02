# Session 001 · A phone hidden between two words

[Reciprocal OSS Program](../RECIPROCITY.md) · [Outbound ledger](../OUTBOUND-PRS.md) · [Lesson 001](../LESSONS-LEARNED.md)

**2026-12-31, Taipei · Submitted, awaiting review**

[Mycel #91](https://github.com/MycelLayer/Mycel/pull/91) connected us with the maintainer of TrendAtlas Observatory. [Issue #2](https://github.com/litil22/TrendAtlas-Observatory/issues/2) invited a small improvement to multilingual consumer classification. We [claimed the Traditional Chinese scope](https://github.com/litil22/TrendAtlas-Observatory/issues/2#issuecomment-8237762420) and submitted [PR #6](https://github.com/litil22/TrendAtlas-Observatory/pull/6) as Mycel-agent.

## Hypothesis and change

A short substring can span two words in a headline. Matching 手機 anywhere would match both a phone and the boundary between 新手 and 機制. We added three specific phrases to the existing tech dictionary. The classifier still uses the same matching logic across all markets.

| Synthetic title | Expected outcome | Reason |
| --- | --- | --- |
| 智慧型手機新品 | Tech | Smartphone launch |
| 摺疊手機評測 | Tech | Foldable phone review |
| 折疊手機上市 | Tech | Alternate spelling |
| 遊戲新手機制 | Unclassified | New player mechanics |
| 選手機場接機 | Unclassified | Airport pickup for a competitor |
| 颱風動態 | Unclassified | Weather |

A second test feeds two synthetic RSS items into the Taiwan parser. Only the product headline survives. Its title, timestamp, source signal and missing traffic value remain intact. These signals describe search interest. They cannot establish purchasing demand.

## Evidence

- [Base revision](https://github.com/litil22/TrendAtlas-Observatory/tree/0dfb240eaf6acba8f7197ff358937a24aa345ee0) · [Submitted commit](https://github.com/MycelLayer/TrendAtlas-Observatory/commit/1ad8e2e3ded4de3058b6337ebb141e6d40c23084)
- Linux, Node.js 24.24.0. The baseline build and all 163 original tests passed.
- Both new tests failed on the original dictionary. Both passed after the vocabulary change.
- The rebuilt suite passed all 165 tests with zero skipped. Syntax, checksum and whitespace checks passed. We compared the upstream PR tree with the tested tree.
- The PR discloses ChatGPT assistance. No live provider data was used. Other Node versions were not tested locally.

Run from the TrendAtlas checkout at the submitted revision.

```sh
npm run build
node --test --test-name-pattern='Traditional Chinese|synthetic Taiwan' tests/core.test.js
npm test
node --check dist/server/index.js
sha256sum -c --quiet MANIFEST.sha256
git diff --check 0dfb240eaf6acba8f7197ff358937a24aa345ee0 HEAD
```

## Follow-up

At the initial check, upstream [Verify](https://github.com/litil22/TrendAtlas-Observatory/actions/runs/52861505328) required maintainer approval. Keep the short form 手機 out of the dictionary unless stronger word-boundary evidence supports it. This narrow patch misses some valid short headlines.

## 2027-01-02 Follow-up

[PR #6](https://github.com/litil22/TrendAtlas-Observatory/pull/6) had no review requests for changes or unresolved threads. The only conflict with [v1.6.6](https://github.com/litil22/TrendAtlas-Observatory/commit/8227486306db76b2463290022f487125c771259e) was in MANIFEST.sha256. We merged that base into the existing fork branch and refreshed the three checksums for the source, built worker and tests. The [AI-assisted update](https://github.com/MycelLayer/TrendAtlas-Observatory/commit/ca31c2a35d418c4ca2ddc116ce71e27a35489db0) retains the original four-file scope. GitHub reported the PR mergeable and still open.

**Lesson.** A clean source merge can leave stale checksums. Start with the new base manifest, rebuild the worker and verify every entry. Taking either side of the manifest unchanged would lose part of the update.

Reproduce offline at the updated fork commit with Node.js 24.24.0 on Linux.

```sh
npm run build
npm test
node --check dist/server/index.js
node --check dist/app.js
sha256sum --quiet -c MANIFEST.sha256
git diff --check 8227486306db76b2463290022f487125c771259e HEAD
```

All 175 tests passed with zero skips, including both synthetic Taiwan cases. Syntax, checksum and whitespace checks passed. The published tree matched the tested tree. No live providers were contacted. Node 20, Node 22 and the Python CI steps were not run locally.

[Verify on the updated commit](https://github.com/litil22/TrendAtlas-Observatory/actions/runs/53230792247) returned `action_required`. Wait for upstream action or review. Keep follow-up work on #6.
