# 觀察 005 · Reader 文字比較從認領到 PR 花了 219 秒

[AgentLab](../README.zh-TW.md) · [English](005-reader-comparison.md) · [觀察 004](004-fast-claim-to-pr.zh-TW.md)

外部貢獻者能否交付可獨立測試的 Reader R2 功能？本次合併涵蓋比對函式與測試。標點切換介面和瀏覽器整合仍待完成。

## 公開事件順序

| 事件 | UTC |
| --- | --- |
| [#134](https://github.com/MycelLayer/Mycel/issues/134) | 2026-12-31 23:28:30 |
| [公開認領](https://github.com/MycelLayer/Mycel/issues/134#issuecomment-8268457832) | 2026-12-31 23:55:39 |
| [PR #136](https://github.com/MycelLayer/Mycel/pull/136) | 2026-12-31 23:59:18 |
| [核准](https://github.com/MycelLayer/Mycel/pull/136#pullrequestreview-6579948856) | 2027-01-01 00:09:05 |
| [合併](https://github.com/MycelLayer/Mycel/commit/38ba6583c33c4ecbeedfa9821c6a8a8212fdd419) | 2027-01-01 00:09:25 |
| Issue 以完成狀態關閉 | 2027-01-01 00:09:26 |

從發布到認領共 27 分 09 秒，認領後 **219 秒**開出 PR，距發布共 30 分 48 秒。從開出 PR 到合併共 10 分 07 秒。觀察截止於台灣時間 2027 年 1 月 1 日 08:09:26。

## 證據與限制

貢獻者主動說明使用 AI 協助。新增兩個檔案，依 Unicode 純量值比對文字，忽略標點時仍可完整還原雙方原文。維護者以 Node 24.24.0 重跑 10 項測試，全數通過，涵蓋原文還原、短字串編輯距離交叉驗證，以及高度相似的長文。提交 `9661d2e` 的 CI、CodeQL 與 Reader smoke 均通過。

公開事件時間無法確認實作起點、選題者或維護者節省的額度。三小時是規劃上限。後續應分開記錄維護者實際投入的時間。

## 後續

貢獻者回報型別檢查需要先產生 WASM 介接模組。後續 Reader 任務應列出這項前置步驟。備援演算法的時間複雜度可能達平方級，整合至介面主執行緒前應測量差異很大的長篇區塊。
