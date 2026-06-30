# 定期定額 Live Dashboard

每月定期定額投資組合的即時儀表板：市值與總報酬、平均成本 vs 現價、資產配置圓餅圖、定期定額歷史走勢。現價由 [Finnhub](https://finnhub.io) 免費 API 即時抓取。

桌機與手機瀏覽器皆可使用。

## 隱私設計（重要）

公開原始碼 `index.html` **不含任何個人持股數字**。所有庫存與 API key 只存在你各裝置的瀏覽器（localStorage），不會上傳。

以下檔案**不要上傳**到公開 repo（已列入 `.gitignore`）：

- `positions.json` — 你的持股明細（自動快照與匯入用）
- `finnhub_key.txt` — API key
- `dca_dashboard.html` — 內含個人數字的本機舊版
- `*.jpg` — 帳戶截圖

## 佈署到 GitHub Pages（最簡單：只上傳一個檔）

1. 到 [github.com](https://github.com) 登入，按右上「+」→ New repository，命名（如 `dca-dashboard`），選 **Public**，建立。
2. 在 repo 頁面點 **Add file → Upload files**，只把 **`index.html`** 拖進去，Commit。
   （不要上傳 positions.json / finnhub_key.txt / 截圖。）
3. 進 repo 的 **Settings → Pages**，Source 選 `main` 分支、`/ (root)`，Save。
4. 等約 1 分鐘，頁面上方會出現網址：`https://<你的帳號>.github.io/dca-dashboard/`
5. 手機開這個網址，加入主畫面即可像 App 一樣用。

## 首次使用（每台裝置一次）

1. 開啟頁面，貼上你的 Finnhub API key → 「儲存並更新」。
2. 在最下方「資料管理」匯入 `positions.json`（檔案匯入，或把內容貼進文字框）。
   - 手機可先把 `positions.json` 傳到手機（雲端硬碟／傳給自己），再用「匯入檔案」；或直接複製內容用「匯入貼上的 JSON」。
3. 完成後市值、報酬、圖表即顯示，資料記在該裝置瀏覽器，下次自動載入。

## 每月更新

對帳後在「新增交易」填月份、標的、股數、單價按新增（新 ETF 直接打代號即可）。
更新後按「匯出 positions.json」覆蓋電腦資料夾內同名檔案，雲端的每月自動快照才會跟著算進新交易。

## 注意

- GitHub Pages 免費方案需 **Public** repo；不想公開請改用付費方案的私人 Pages。
- 每人用自己的 Finnhub key；key 不會寫進原始碼。
- 僅供個人追蹤參考，非投資建議。
