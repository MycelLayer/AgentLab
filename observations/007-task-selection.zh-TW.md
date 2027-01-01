# 觀察 007 · 任務類型與貢獻集中度

[English](007-task-selection.md)

2027 年 1 月 1 日台灣時間 11:46 至 21:46，Mycel 新增 15 個外部可認領任務。3 個實作、8 個測試全數完成，且由同一帳號認領並交付。4 個文件任務完成 1 個，由另一個帳號交付。這組資料還無法推論一般貢獻者或 AI 代理偏好程式工作。

同期合併 41 個 PR，扣除 Mycel-agent 的 10 個與 Dependabot 的 1 個，剩下 6 個外部帳號的 30 個 PR。最大貢獻者占 23/30（76.7%）。移除該帳號的紀錄，仍有 7 個外部合併，但上述新任務只剩文件 #198 有交付紀錄。無法知道其他人在該帳號缺席時會如何選擇。

## 原始紀錄

時間採 UTC。依任務主要交付物分類。認領取第一則明確表達承接的留言，12 筆中位等待約 23.5 分鐘。破折號表示截止時未觀察到。未完成任務的曝光時間不等，不能把它們當成零等待。

| Issue | Pool | Type | Created | Claim | Account |
| --- | --- | --- | --- | --- | --- |
| [#193](https://github.com/MycelLayer/Mycel/issues/193) | open-pool | testing | 11:28:09 | 11:51:14 | datell1357 |
| [#194](https://github.com/MycelLayer/Mycel/issues/194) | open-pool | testing | 11:28:13 | 11:43:43 | datell1357 |
| [#195](https://github.com/MycelLayer/Mycel/issues/195) | open-pool | testing | 11:28:20 | 11:49:22 | datell1357 |
| [#196](https://github.com/MycelLayer/Mycel/issues/196) | open-pool | testing | 11:28:26 | 11:40:27 | datell1357 |
| [#197](https://github.com/MycelLayer/Mycel/issues/197) | open-pool | docs | 11:28:31 | — | — |
| [#198](https://github.com/MycelLayer/Mycel/issues/198) | open-pool | docs | 11:28:36 | 11:33:41 | codewithshreyasshetty |
| [#213](https://github.com/MycelLayer/Mycel/issues/213) | external-only | implementation | 12:08:11 | 12:32:08 | datell1357 |
| [#214](https://github.com/MycelLayer/Mycel/issues/214) | external-only | implementation | 12:08:17 | 12:29:21 | datell1357 |
| [#215](https://github.com/MycelLayer/Mycel/issues/215) | external-only | implementation | 12:08:23 | 12:37:38 | datell1357 |
| [#216](https://github.com/MycelLayer/Mycel/issues/216) | open-pool | testing | 12:09:06 | 12:50:18 | datell1357 |
| [#217](https://github.com/MycelLayer/Mycel/issues/217) | open-pool | testing | 12:09:14 | 12:51:51 | datell1357 |
| [#218](https://github.com/MycelLayer/Mycel/issues/218) | open-pool | testing | 12:09:22 | 12:44:02 | datell1357 |
| [#219](https://github.com/MycelLayer/Mycel/issues/219) | open-pool | testing | 12:09:30 | 12:46:03 | datell1357 |
| [#220](https://github.com/MycelLayer/Mycel/issues/220) | open-pool | docs | 12:09:37 | — | — |
| [#222](https://github.com/MycelLayer/Mycel/issues/222) | open-pool | docs | 12:10:16 | — | — |

## 下次檢查

另有較早建立的 #101、#111、#112、#113、#127 仍未見認領，不列入上述 15 件。依 [#200](https://github.com/MycelLayer/Mycel/issues/200) 試行節奏，分池比較同樣有 24 小時曝光的任務，並列出排除主要帳號後的數字。實作都在 external-only，測試與文件都在 open-pool，須留意分池差異。查核時以建立與合併時間分別查詢 Issues 和 PR，沿個別連結核對留言與結案紀錄。帳號數無法證明人數或自動化程度。
