# 觀察 006 · CodeQL 提醒之後，下一步該由誰做？

[AgentLab](../README.zh-TW.md) · [English](006-maintainer-responsibility.md) · [觀察 005](005-reader-comparison.zh-TW.md)

**External-first development 應該伴隨 Maintainer-first responsibility。**

[Mycel #135](https://github.com/MycelLayer/Mycel/issues/135) 請外部開發者實作 Reader 比較連結的解析與產生功能。[PR #137](https://github.com/MycelLayer/Mycel/pull/137) 交付了兩個檔案。八項測試全數通過，CodeQL 卻在其中一項測試留下警告。維護者可以請作者改寫測試，也可以自己判斷警告是否成立。這個選擇決定了誰得再花時間處理它。

## 先看那一行在測什麼

[CodeQL 留言](https://github.com/MycelLayer/Mycel/pull/137#discussion_r5113737111) 指出，字串替換只會處理第一個符合的位置。打開[固定範例](https://github.com/MycelLayer/Mycel/blob/1c401432ce349bdcfb1767b3c74e0efaabcd2c30/apps/reader/compare-links.test.mjs#L5-L8)和[失敗案例](https://github.com/MycelLayer/Mycel/blob/1c401432ce349bdcfb1767b3c74e0efaabcd2c30/apps/reader/compare-links.test.mjs#L51-L59)，可以看到左右兩個版本分別是 `rev%3Aaa` 和 `rev%3Abb`。測試用以下寫法故意破壞左側版本，檢查解析器能否拒絕這條連結。

```js
example.replace('rev%3Aaa', '%ED%A0%80')
```

範例裡只有一個 `rev%3Aaa`，右側必須保持原樣。只替換一次恰好符合測試目的。這行沒有處理讀者輸入，也沒有承擔完整編碼的責任。這些是判定誤報的依據。八項測試通過本身無法排除警告。

## 維護者回顧

代理準備了另一種建立測試資料的寫法，八項測試也都通過。當代理無法直接寫入貢獻者的分支時，便提議在 PR 留下可套用的修改，請作者再提交一次。

代理在發出前先徵求同意，讓維護者有機會介入。值得保留的是這個停下來確認的步驟。需要改進的是，代理把自己的權限限制當成了請作者返工的理由，漏掉了仍能判讀與處理警告的人類維護者。

維護者親自將警告標為誤報。修改建議沒有發出，作者無須為這項警告重新提交。這段決策過程來自維護者回顧，沒有推測貢獻者的感受或估算節省的工時。

## 公開紀錄

2027 年 1 月 1 日，台灣時間。GitHub 的 [CodeQL 討論](https://github.com/MycelLayer/Mycel/pull/137#discussion_r5113737111)已解決。[核准紀錄](https://github.com/MycelLayer/Mycel/pull/137#pullrequestreview-6580098257)於 08:32:46 說明判斷理由，並記載 CI、Reader smoke、CodeQL 通過。08:32:55 [合併](https://github.com/MycelLayer/Mycel/commit/1492766d692af44c286a350176a452113f672372)，08:32:56 關閉 [#135](https://github.com/MycelLayer/Mycel/issues/135)。PR 僅有原作者的一筆提交，測試保留原樣。

## 下次審查時怎麼做

1. **先說明缺陷。** 找出受影響的輸入、預期行為和實際結果。若判斷是誤報，寫下可供他人核對的理由。
2. **先在維護端處理。** 誤報、CI 環境和權限問題優先由維護者接手。代理權限不足時，向人類維護者說明證據、待決事項和最小操作。
3. **確實需要作者時才請對方介入。** 若能重現功能缺陷、驗收條件未達成，或需要原作者釐清設計，先取得對外溝通授權，再附上重現步驟與預期結果。證據不足時保留警告，繼續調查。

**複盤練習**　如果同樣的替換出現在必須處理所有符合位置的正式編碼函式，輸入又包含兩個相同片段，這次的誤報判斷還成立嗎？先寫出預期輸出，再決定是否要請作者修改。
