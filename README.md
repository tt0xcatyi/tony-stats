# Tony梭哈小号 交易績效報告

幣安公開帶單員「Tony梭哈小号」（`leadPortfolioId` = `5298756035999092224`）的跟單績效統計站。

- 網站：https://tt0xcatyi.github.io/tony-stats/
- 資料：`scripts/fetch_data.py` 抓幣安公開 Copy Trading API（無需金鑰，僅用 Python 標準庫），輸出 `data.json` / `data.js`。
- 歷史專案：以 `history: true` 抓取已關閉的舊專案平倉紀錄，並永久歸檔於 `data/historical_archive.json`（只增不刪，避免幣安 ~120 天保留期到期後消失）。網站預設統計「全部（含歷史專案）」，可切換「僅目前專案」。
- 持倉：帶單員開啟「隱藏倉位」時，公開介面讀不到未平倉明細，網站顯示「持倉已隱藏（僅跟單可見）」，不會當成空倉。
- 自動更新：`.github/workflows/update-data.yml` 每 2 小時執行一次，資料有變才 commit（含 `data/historical_archive.json`）。抓取失敗或明細為空時以非零結束，不覆寫舊資料。

本地預覽：`python3 scripts/fetch_data.py && python3 -m http.server`

> 僅為歷史績效統計，不構成投資建議。
