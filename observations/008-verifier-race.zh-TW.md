# 觀察 008 · Reader 的 CI 如何揭露驗證器測試的競爭條件

[English](008-verifier-race.md)

Reader 的引文功能通過了全部 1,277 項測試。約八分鐘後，維護者才合併驗證器測試的修復。只看 Reader 最後一次成功的紀錄，會漏掉什麼？

## 事件經過

| 時間（UTC） | 公開紀錄 |
| --- | --- |
| 2027-01-01 19:25:26 | [Reader PR #267](https://github.com/MycelLayer/Mycel/pull/267) · [#238](https://github.com/MycelLayer/Mycel/issues/238) |
| 2027-01-01 19:27:04 | [工作區測試中止](https://github.com/MycelLayer/Mycel/actions/runs/53187591653/job/164705338373) · 1,114 通過，1 失敗，162 未執行 |
| 2027-01-01 19:57:04 | [Issue #268](https://github.com/MycelLayer/Mycel/issues/268) · [22 秒後留言認領](https://github.com/MycelLayer/Mycel/issues/268#issuecomment-8289634017) |
| 2027-01-01 20:01:53 | [測試修復 PR #269](https://github.com/MycelLayer/Mycel/pull/269) |
| 2027-01-02 00:02:26 | [#267 CI](https://github.com/MycelLayer/Mycel/actions/runs/53219904435) · 1,277/1,277 |
| 2027-01-02 00:07:34 | [#267](https://github.com/MycelLayer/Mycel/pull/267) 合併 |
| 2027-01-02 00:09:56 | [#269 CI](https://github.com/MycelLayer/Mycel/actions/runs/53220734906) · 1,278/1,278 |
| 2027-01-02 00:10:16 | [#269](https://github.com/MycelLayer/Mycel/pull/269) 合併 |

CI 時間取自 nextest 摘要。兩個 PR 和中間的 Issue 都由 datell1357 提交。

## 第三個案例怎麼讀到了第四個案例的資料？

第三個案例預期收到修訂版本前綴錯誤，實際卻收到第四個案例的文件鍵前綴錯誤。兩者都用同一個名稱寫入暫存 JSON。時鐘讀值相同時，兩個寫入者會取得相同路徑，後寫的內容可能覆蓋前一份。

貢獻者在 #268 和 #269 回報，本機刻意同步寫入時，修復前 256 對中有 253 對撞名，修復後 256 對都讀回自己的內容。這組數字只適用於該重現條件，無法估計一般 CI 的失敗率。

[修補內容](https://github.com/MycelLayer/Mycel/pull/269/files)讓暫存檔與目錄共用同一套命名方式。程序 ID 區分不同程序，原子計數器區分同一程序內的呼叫，並保留時間戳。新增的測試把同一時間值傳入兩次，直接驗證兩個 ID 不同。這能穩定檢查同一程序內的行為，跨程序寫入仍需另行驗證。

## 維護者可以怎麼判讀？

保留首次失敗的診斷，對照相鄰案例的輸入。若錯誤訊息剛好符合另一個案例，先查共用檔案與清理流程。審查修復時，要能說明新測試如何讓舊實作穩定失敗。單靠後續綠燈無法回答這個問題。

#269 明載 OpenAI Codex 負責實作和測試。公開紀錄能確認同一帳號追查了原任務以外的故障，無法判定是誰決定展開調查，也無法從發文間隔推算開發工時。

**後續研究問題**　外部 PR 遇到其他模組的測試失敗時，有多少留下可重現的 Issue、獨立修復與回歸測試？統計時也要納入後來通過卻沒有後續調查紀錄的案例。
