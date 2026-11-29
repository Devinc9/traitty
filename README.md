# traitty

透過 GitHub Pages 發佈的靜態頁面，站台根目錄為 https://devinc9.github.io/traitty/

## 頁面

| 檔案 | 網址 | 用途 |
|---|---|---|
| `index.html` | `/traitty/` | Traitty AI 產品介紹頁 |
| `traitty-keid.html` | `/traitty/traitty-keid.html` | 合作夥伴說明頁（目前對外分享的網址） |
| `partner.html` | `/traitty/partner.html` | 同上，較早的網址，內容保持同步 |
| `apply-guide.html` | `/traitty/apply-guide.html` | 製造業申請填表教學（含操作截圖，約 2.3MB）。受眾與合作夥伴頁不同，站內不互相連結，單獨提供網址 |
| `wepredict.html` | `/traitty/wepredict.html` | WePredict AI 人才通頁面（素材放在 `wepredict-assets/`，約 6.8MB，字型依需要載入） |
| `minibot/index.html` | `/traitty/minibot/` | MiniBot AI 客服小幫手銷售頁（素材與 React 都放在 `minibot/` 內，不依賴 CDN；字型來自 Google Fonts） |
| `wp_agent/index.html` | `/traitty/wp_agent/` | WePredict AI 企業助理銷售頁（含 6 支操作影片，素材與 React 都放在 `wp_agent/` 內；字型來自 Google Fonts） |
| `yodwp/index.html` | `/traitty/yodwp/` | YOD 宥定｜企業 AI 解決方案入口頁（三個產品入口；素材與 React 都放在 `yodwp/` 內；字型來自 Google Fonts） |
| `ida_ai/index.html` | `/traitty/ida_ai/` | 產業競爭力輔導團 AI人才通申請操作指引 v18（單檔，圖片已內嵌，約 1MB；內含製造業營業項目查詢，會呼叫 Google Apps Script） |
| `solutions/index.html` | `/traitty/solutions/` | YOD × WePredict 企業 AI 方案地圖 v2.6（單檔；LINE 預覽標題為「YOD AI解決方案和顧問支援服務」） |
| `clothing_demo/index.html` | `/traitty/clothing_demo/` | WePredict AI｜服飾業智慧營運方案（3 頁：簡介 `index.html`、功能導覽 `guide.html`、手機 DEMO `mobile.html`；截圖與 GIF 放在 `clothing_demo/assets/`，約 4.6MB；字型來自 Google Fonts）。畫面取自合作夥伴製作的服飾 ERP 操作示意，資料為範例；營運工作台的品牌字樣已遮蔽 |

`traitty-keid.html` 與 `partner.html` 內容完全相同，只有 `og:url` 指向各自的網址。修改時兩個檔案要一起更新。

## 注意：.nojekyll

根目錄的 `.nojekyll` 不能刪。GitHub Pages 預設用 Jekyll 建置，會略過底線開頭的資料夾（例如 `minibot/_ds/`、`wp_agent/_ds/`、`yodwp/_ds/` 裡的樣式與字型），沒有這個檔案頁面會變成沒有樣式。

## 部署

推送到 `main` 後由 GitHub Pages 自動建置（Settings → Pages，來源為 `main` / root）。

一次推送多個 ref（例如 `git push origin main some-branch`）不會觸發 Pages 建置，請單獨推送 main：

```
git push origin main
```

建置狀態可在 repository 的 Actions 分頁查看「pages build and deployment」。
