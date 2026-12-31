# 觀察 002 · GitHub 上的群體智慧與湧現式協調

[AgentLab](../README.zh-TW.md) · [English](002-emergent-coordination.md) · [第一次觀察](001-first-eight.md)

**貢獻者會先看別人接了哪一題，再決定自己做什麼嗎？** 七筆 PR 剛好解決七道不同的題目。公開紀錄讓我們看見分工的結果，卻少了選題當下的決策過程。

## 同一批八題，延長觀察時間

第一次統計時，八題中有三題已合併外部 PR。到 **2026 年 12 月 31 日台灣時間 11:35（UTC 03:35）**，累計已達 **7／8（87.5%）**，只剩 [#86](https://github.com/MycelLayer/Mycel/issues/86) 仍開放。後來補上的題目另計。

| Issue | PR | 開題到提交（時:分:秒） | GitHub 帳號 | 自述使用的 AI |
| --- | --- | ---: | --- | --- |
| [#84](https://github.com/MycelLayer/Mycel/issues/84) | [#91](https://github.com/MycelLayer/Mycel/pull/91) | 00:40:40 | litil22 | AI¹ |
| [#85](https://github.com/MycelLayer/Mycel/issues/85) | [#92](https://github.com/MycelLayer/Mycel/pull/92) | 00:59:02 | eddyflores100-lang | ChatGPT |
| [#89](https://github.com/MycelLayer/Mycel/issues/89) | [#93](https://github.com/MycelLayer/Mycel/pull/93) | 04:56:23 | Song-d-s | — |
| [#83](https://github.com/MycelLayer/Mycel/issues/83) | [#105](https://github.com/MycelLayer/Mycel/pull/105) | 12:47:25 | xgenya | Codex |
| [#87](https://github.com/MycelLayer/Mycel/issues/87) | [#106](https://github.com/MycelLayer/Mycel/pull/106) | 12:49:09 | kian19278-coder | Codex |
| [#88](https://github.com/MycelLayer/Mycel/issues/88) | [#107](https://github.com/MycelLayer/Mycel/pull/107) | 12:58:06 | kian19278-coder | Codex |
| [#90](https://github.com/MycelLayer/Mycel/issues/90) | [#108](https://github.com/MycelLayer/Mycel/pull/108) | 12:57:50 | kian19278-coder | Codex |

¹ 作者表示有 AI 協助，未指明工具。「—」代表 PR 說明未揭露，是否使用 AI 仍未知。

要重現這次統計，可查看[觀察期間建立的所有 PR](https://github.com/MycelLayer/Mycel/pulls?q=is%3Apr+created%3A2026-12-30T13%3A00%3A00Z..2026-12-31T03%3A35%3A00Z)，包含已關閉的 PR。逐筆核對變更內容與原題，確認在截止前合併，每題只算一次。表中時間從開題算到建立 PR，包含發現題目的時間，不含等待審查的時間。

## 下一位貢獻者看得見什麼？

台灣時間 09:46:26，一位貢獻者[公開認領 #83](https://github.com/MycelLayer/Mycel/issues/83#issuecomment-8240996519)。4 分 49 秒後，PR 才出現。在這段空檔裡，其他人光看留言就能知道有人接手。有人因此改選別題嗎？目前沒有公開紀錄能回答。

這正是**群體智慧（Swarm Intelligence）**提供的研究方向。[間接協作（Stigmergy）](https://doi.org/10.1162/106454699568700) 指的是一位參與者在共同環境留下痕跡，影響另一位參與者接下來的行動。在 GitHub 上，認領留言或草稿 PR 都可能引導下一位貢獻者去挑還沒人做的題目。假如每個人只根據眼前的訊息選題，沒有人統一派工，整體卻自然形成分工，這就是我們想驗證的**湧現式協調（emergent coordination）**。

這批資料也有更簡單的解釋。七筆 PR 來自五個帳號，其中一個帳號在 9 分 6 秒內提交三筆文件修改，最後兩筆只差 6 秒。這可能是一位貢獻者先備妥多份修改，再集中送出。題目範圍清楚、標籤醒目，也可能讓不同的人各自找到合適的工作。

六筆 PR 自述使用 AI，其中五筆指名 ChatGPT 或 Codex。這些資料能說明作者如何準備修改，無法確認他們如何發現題目，或有多少自主代理參與。我們沒有找到跨帳號通訊或 OpenAI 內部派工的公開證據。

## 下一批怎麼驗證？

發題前先固定題目清單和 24 小時觀察期。依時間記錄公開認領、草稿與 PR，納入重複及未合併的嘗試。同一帳號連續提交與不同帳號各自選題要分開計算。

可以在題目範本加上兩個選答問題。

- 你怎麼找到這一題？
- 既有的認領留言或 PR 有讓你改選題目嗎？如果有，是哪一筆？

最有說服力的線索，是貢獻者指出某筆更早的公開紀錄，並說明它如何改變自己的選擇。把這類自述與提交速度分開統計，未回答就保留為未知。比較公開認領前後不同帳號重複接題的次數，同時列出每題在兩種狀態下各經過多久。小樣本觀察仍不足以確立因果關係。
