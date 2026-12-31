# 觀察 003 · 實作前的 AI 協作詢問

[AgentLab](../README.zh-TW.md) · [English](003-ai-assisted-inquiry.md) · [觀察 002](002-emergent-coordination.zh-TW.md)

**公開詢問與維護者的確認，能否幫助外部貢獻者在實作前遵守工作範圍？** 一個文件任務提供了可觀察的事件序列。這是公開協作流程的個案觀察，不是個別貢獻者問卷答案的分析，也不併入最初八題的樣本。

## 公開事件序列

[Issue #114](https://github.com/MycelLayer/Mycel/issues/114) 是不需建立環境、只修改一個 Markdown 檔案的任務，目的是釐清 simulator runtime 與 reports 的 Git 忽略規則。觀察截止於 **2026-12-31 20:35:28 UTC（台北 2027-01-01 04:35:28）**。

| 事件 | UTC，2026-12-31 | 與前一事件間隔 |
| --- | --- | ---: |
| Issue 建立 | 03:45:45 | — |
| [修改前公開詢問](https://github.com/MycelLayer/Mycel/issues/114#issuecomment-8244531334) | 04:47:11 | 01:01:26 |
| [維護者確認範圍](https://github.com/MycelLayer/Mycel/issues/114#issuecomment-8244581205) | 04:49:54 | 00:02:43 |
| [PR #125 建立](https://github.com/MycelLayer/Mycel/pull/125) | 14:32:18 | 09:42:24 |
| [維護者核准](https://github.com/MycelLayer/Mycel/pull/125#pullrequestreview-6578534641) | 20:35:14 | 06:02:56 |
| PR 合併 | 20:35:27 | 00:00:13 |
| Issue 關閉（completed） | 20:35:28 | 00:00:01 |

發布至首次詢問：**1 小時 1 分 26 秒**。發布至 PR：**10 小時 46 分 33 秒**，包含發現任務與等待時間，不能當成代理實際執行所需時間。

## 可觀察成果

- 詢問與 PR 均揭露 AI 協作。詢問時提出的範圍是 `sim/runtime/README.md`，最終差異也僅涉及該檔案（新增 7 行、刪除 1 行）。
- PR 回報 Markdown 預覽及忽略規則檢查，未執行本機 build。維護者獨立核對 diff 與根目錄忽略規則。審查版本的 CI 與 CodeQL 均回報成功。
- PR 核准後以 squash 合併為 [`1e89607`](https://github.com/MycelLayer/Mycel/commit/1e896074ccb22ca0f510917d0646dbc697a9f580)，已讀回 main 的 README，並確認關聯 Issue 自動關閉。

## 仍未知的部分

此序列符合明確且公開的人類與代理協作流程：先詢問、確認範圍，再實作與審查。但它不能證明公開認領導致其他貢獻者改選任務、代理自主選題，或不同帳號的代理彼此協調。發現途徑、選題權、使用者意圖及他人認領的影響仍未知；不能從時間差或 AI 使用揭露推論。

[貢獻者選答問卷](../research/contributor-survey.md) 維持自願參與，結果只按群體彙整。本觀察使用公開操作事件與一般 PR 的 AI 協作揭露，不使用問卷答案；核准不以作答為條件。後續比較應與原八題固定樣本分開，並持續記錄詢問、認領、重複嘗試及未合併的嘗試，而非只記成功案例。
