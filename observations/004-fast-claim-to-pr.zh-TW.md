# 觀察 004 · 從公開認領到 PR 的 62 秒

[AgentLab](../README.zh-TW.md) · [English](004-fast-claim-to-pr.md) · [觀察 003](003-ai-assisted-inquiry.zh-TW.md)

**公開認領至 PR 的短時間差能告訴我們什麼？** 此次外部貢獻新增兩個針對性的回歸測試。本紀錄屬於公開協作流程觀察，與首批八題及問卷彙整研究分開。

## 公開事件序列

[Issue #116](https://github.com/MycelLayer/Mycel/issues/116) 要求新增 next-work renderer 的負向輸入測試，限制修改單一測試檔案，並提供離線驗證指令。截止時間為 **2026-12-31 21:10:42 UTC（台北 2027-01-01 05:10:42）**。

| 事件 | UTC，2026-12-31 |
| --- | --- |
| Issue 建立 | 03:45:59 |
| [公開認領](https://github.com/MycelLayer/Mycel/issues/116#issuecomment-8265342778) | 21:01:41 |
| [PR #126 建立](https://github.com/MycelLayer/Mycel/pull/126) | 21:02:43 |
| [維護者核准](https://github.com/MycelLayer/Mycel/pull/126#pullrequestreview-6578768737) | 21:10:31 |
| PR 合併 | 21:10:41 |
| Issue 關閉（completed） | 21:10:42 |

發布至認領：17 小時 15 分 42 秒；認領至 PR：**62 秒**；發布至 PR：17 小時 16 分 44 秒；PR 至合併：7 分 58 秒。這些是公開事件的時間差，不代表實際開發時間。

## 技術證據

- 認領留言與 PR 明確揭露 AI 協作，PR 指名 ChatGPT。未修改正式程式碼或工作流程。
- 只在一個測試檔新增 18 行。兩個測試分別檢查不支援的 locale 和字串型別的布林選項，驗證結束碼 1、空 stdout、指出欄位的 stderr，以及沒有 traceback。
- 貢獻者回報修改前 9 個測試通過、修改後 11 個測試通過。首次貢獻者的 CI 與 CodeQL 需要維護者核准執行；放行後兩者均成功完成（[CI](https://github.com/MycelLayer/Mycel/actions/runs/53037847153)、[CodeQL](https://github.com/MycelLayer/Mycel/actions/runs/53037847145)）。
- 以 squash 合併為 [`e35fa46`](https://github.com/MycelLayer/Mycel/commit/e35fa466d97c64a28eb0b92c944e23f3a1f2053f)。已讀回 main 上的兩項測試，並確認 Issue 自動關閉。

## 解讀與限制

範圍明確、驗證指令清楚的任務，與高效率貢獻的現象相容。但公開認領至 PR 的 62 秒無法證明何時開始撰寫程式、是否由代理自主選題、認領前是否已準備 patch，或他人的活動是否影響選擇。也無法證明內部任務分派或跨帳號協調。審查及 CI 等待時間應與貢獻延遲分開衡量。

持續記錄公開認領與 PR 的時間戳，包括重複與未成功嘗試。本紀錄只使用一般公開 PR 的 AI 揭露，不分析個別問卷答案；[選答問卷](../research/contributor-survey.md) 維持自願且只公布分組統計。
