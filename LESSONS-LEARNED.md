# Lessons from upstream work

[Program rules](RECIPROCITY.md) · [PR ledger](OUTBOUND-PRS.md)

## 001 · Test the boundary inside a valid-looking match

[TrendAtlas session](training/001-trendatlas.md) · [Upstream PR](https://github.com/litil22/TrendAtlas-Observatory/pull/6)

In Traditional Chinese, 手機 means mobile phone. In 新手 + 機制 (beginner + mechanics), the same two characters touch across a word boundary. Tests that check only recognizable product names miss this error.

**Try in Mycel.** When adding a Reader search or highlighting rule, test a real match and a visually identical sequence spanning unrelated words. Decide which behavior the feature promises before changing matching logic. Exact text search can intentionally include both.

**Adoption** — Proposed. No Mycel change has landed. Record a Mycel commit here only if this lesson informs one.
