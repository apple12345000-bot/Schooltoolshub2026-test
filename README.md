# 教育工具中央管理
fork date:2026/12/15

中央管理頁：`index.html`；各工具放在 `tools/<工具名稱>/` 子資料夾。

部分工具借用自公開課堂工具，並已改為本機資料模式：不連接原作者的 Firebase、Apps Script 或其他後端，學生輸入的紀錄只存在使用裝置的瀏覽器中。連線對戰工具使用 PeerJS 公開信令服務連接師生裝置，遊戲資料在裝置間傳輸。

## 已知差異

- `115Laniunn` 已移除匯出時注入的 Firebase/Gemini 設定程式碼，並因推送大小限制拆成 `tools/115Laniunn/parts/` 分段檔，由該工具的 `index.html` 載入組裝。
- `Hako` 排行榜改存瀏覽器 localStorage，不再寫入原作者資料庫；不同裝置的排行榜不會同步。
- `Reading` 改為本機閱讀紀錄：班級、座號、姓名、書名手動輸入，紀錄存 localStorage，查詢頁可匯出 CSV；不再連接原作者的 Apps Script。
- `Eki` 的遊戲紙 PDF 為二進位檔，未包含在此倉庫；詳見 `tools/Eki/SOURCE-NOTE.md`。
