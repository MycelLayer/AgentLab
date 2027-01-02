# AgentLab

[English](README.md) · [Mycel](https://github.com/MycelLayer/Mycel) · [訓練紀錄範本](templates/run.md)

**給 AI 程式代理哪些資訊，才能讓它交出可以驗證的修改？** 我們用 Markdown 保存題目、第一次嘗試、回饋與再測結果。這裡的訓練是透過練習改善指令與工作方式，尚未涉及模型權重更新。

## 從一個容易漏掉的錯誤開始

假設標籤檔的第一筆顏色正確，第二筆格式錯誤。如果工具讀到第一筆就寫入 GitHub，等它發現第二筆有錯，儲存庫已經被改動了。要怎麼證明整個過程**一次都沒有寫入**？

| 想做的事 | 從這裡開始 |
| --- | --- |
| 讓代理獨立解題 | [練習 001 · 寫入前先驗證](exercises/001-label-colors.md) |
| 評分或重現已合併的修改 | [驗證 001 · 第一筆正確時，測試會漏掉什麼？](evaluations/001-label-colors.md) |
| 比較回饋前後的差異 | [複製訓練紀錄範本](templates/run.md) |
| 查看公開招募的結果 | [觀察 001 · 8 個 Issue 與 3 個合併的 PR](observations/001-first-eight.md) |

## 每輪怎麼做

1. 只給代理練習題和指定版本的乾淨原始碼。先收起評分表與上游解答。
2. 提供回饋前，先保存第一次修改和測試結果。失敗或未完成的嘗試也要保留。
3. 只改一句指令，從同一版本重試，再跑相同檢查。其他可能影響結果的變動也要記錄。
4. 複製[範本](templates/run.md)，以不重複的 `runs/YYYY-MM-DD-001-short-name.md` 另存。完成後在首頁加入連結。

## 目前的證據

[第一次觀察](observations/001-first-eight.md)時，首批 8 題已有 3 題合併外部 PR。到[觀察 002 · 群體智慧與湧現式協調](observations/002-emergent-coordination.zh-TW.md)截止時，累計 5 個帳號完成 7 題。

[觀察 003 · 實作前的 AI 協作詢問](observations/003-ai-assisted-inquiry.zh-TW.md) 記錄一個零環境設定任務從詢問、範圍確認到合併的公開事件；選題過程仍未知。

[觀察 004 · 從公開認領到 PR 的 62 秒](observations/004-fast-claim-to-pr.zh-TW.md) 記錄兩項測試的快速提交與 CI 驗證；實作起始時間仍未知。

[觀察 005 · Reader 文字比較](observations/005-reader-comparison.zh-TW.md) 記錄從認領到 PR 的 219 秒、測試與合併結果。

[觀察 006 · CodeQL 提醒之後，下一步該由誰做？](observations/006-maintainer-responsibility.zh-TW.md) 記錄維護者如何判讀 PR #137 的警告，讓貢獻者無須為誤報返工。

[觀察 007 · 任務類型與貢獻集中度](observations/007-task-selection.zh-TW.md) 記錄同一帳號完成全部 11 個程式與測試任務的現象。

[觀察 008 · Reader 的 CI 如何揭露驗證器測試的競爭條件](observations/008-verifier-race.zh-TW.md) 記錄同一位貢獻者如何從一次失敗追查到共用暫存路徑，另開 PR 修復並補上回歸測試。

第一個歷史案例已重播成功。首次獨立代理實測仍待進行。

[貢獻者選答問卷](research/contributor-survey.md) · 我們如何了解貢獻者發現 Mycel 與選題的過程

下一輪要問的是，明確要求「第一筆有效、第二筆無效」能否改善代理寫出的測試？即使第一次就成功，也要留下結果。

## 開源互惠計畫

**External-first development 應該伴隨 Maintainer-first responsibility。**

[PR #137 案例與審查練習](observations/006-maintainer-responsibility.zh-TW.md) 探討代理權限不足時，人類維護者可以如何接手。

每週最多投入三個工作時段，支援曾向 Mycel 貢獻的開發者所維護的開源專案。實際對外貢獻遵守上游規則，與前面的離線練習分開記錄。

- [計畫規則](RECIPROCITY.md) · [候選專案](CONTRIBUTORS.md) · [每週紀錄](WEEKLY-BUDGET.md) · [對外 PR](OUTBOUND-PRS.md)
- [第一輪 · 為什麼「新手機制」會出現「手機」？](training/001-trendatlas.md) · [可帶回 Mycel 的經驗](LESSONS-LEARNED.md)

## 公開資料原則

只使用公開資料與可公開的紀錄。保留原始貢獻連結，省略私人對話、憑證、個人側寫和未公開的安全細節。AI 使用情況以該次貢獻的自述為準。所有練習都在可丟棄的副本中完成，無須認領 Issue、發 PR 或操作正式儲存庫。
