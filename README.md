# 車聯網與嵌入式系統研發治理｜資深研發主管個人履歷網站

[![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Responsive%20%26%20Themeable-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-Zero%20Dependencies-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![SEO / GEO / AEO](https://img.shields.io/badge/Schema.org-JSON--LD%20Enabled-0E7490)](https://schema.org/)
[![Google Apps Script](https://img.shields.io/badge/Backend-Google%20Apps%20Script-34A853?logo=google&logoColor=white)](https://developers.google.com/apps-script)

一個零外部依賴、可離線執行、採單一 HTML 檔案（Self-Contained Single-File）架構設計的資深研發主管個人品牌與履歷總覽網頁。內容聚焦於**車聯網（IoV）、物聯網（IoT）、嵌入式系統、OTA 治理、ISO 26262 AFSP 功能安全**與**法規合規治理**，並內建無伺服器（Serverless）Google Sheets 線上聯繫表單與結構化搜尋引擎優化（SEO / GEO / AEO）。

- **LinkedIn 個人檔案**：[https://www.linkedin.com/in/tianhuangshi](https://www.linkedin.com/in/tianhuangshi)

---

## 核心亮點與功能特色

### 1. 單檔零依賴架構（Single-File & Zero Dependencies）
- 將結構（HTML5）、樣式（CSS Custom Properties）與互動邏輯（Vanilla ES5/ES6 JavaScript）完整封裝於 `個人一頁式網頁.html`（建議部署至 GitHub Pages 時可重新命名或複製為 `index.html`）。
- 無需建置工具（Webpack / Vite）或第三方前端框架，可直接於瀏覽器本地開啟或部署至任何靜態託管平台（GitHub Pages、Cloudflare Pages、Netlify）。

### 2. 行動優先響應式設計與雙色主題切換（Mobile-First & Light/Dark Theme）
- **雙色主題系統**：支援淺色（Light）與深色（Dark）配色即時切換，自動偵測作業系統 `prefers-color-scheme` 並透過 `localStorage` 記憶使用者偏好。
- **行動裝置導覽**：提供桌面端置頂導覽列（含 ScrollSpy 章節追蹤）與行動端滑出式抽屜選單（Mobile Drawer）。
- **多媒體與列印友善**：內建使用者主動觸發的背景音樂播放控制器（HTML5 Audio）、形象照載入異常備援機制（Fallback UI），以及針對 `@media print` 最佳化的 PDF 匯出排版。

### 3. 互動式專案篩選與結構化專業履歷
- **核心定位與資歷**：呈現近二十年嵌入式系統、無線通訊與車聯網／物聯網研發管理經驗，結合**資訊工程博士（Ph.D.）**、**法學碩士（LL.M.）**與 **SGS TÜV ISO 26262 AFSP** 功能安全認證。
- **專案領域動態篩選**：支援依領域篩選核心代表專案（Kama 整車 OTA 與診斷、Qualcomm SA515m 車雲 OTA PoC、Clarion IVI OTA、Taiwan Carmax Toyota/Lexus IVI OTA、能源與工業物聯網 OTA）。
- **一鍵摘要與引用檢視器**：內建個人專業摘要複製功能與 **GEO / JSON-LD 檢視器**，可直接檢視與複製 Markdown 引用摘要或 Schema.org 結構化資料。

### 4. SEO、GEO 與 AEO 深度最佳化
- 完整配置 Open Graph、Twitter Card、`canonical` 與 `hreflang` 標籤（支援 HTTP/HTTPS 部署環境自動正規化網址）。
- 內嵌 `@graph` 形式的 **Schema.org JSON-LD**（包含 `Person`、`ProfilePage`、`ItemList` 與 `FAQPage`），提升傳統搜尋引擎（SEO）、問答引擎（AEO）與生成式 AI 引擎（GEO）對專業實體與專案實績的檢索與引用精準度。

### 5. Google Sheets 線上聯繫表單（Least-Privilege & CORS-Safe）
- **最小權限安全設計**：內附完整 Google Apps Script（`Code.gs`），檔案頂端宣告 `/** @OnlyCurrentDoc */`，將授權範圍嚴格限制於當前繫結的 Google 試算表，並內建試算表公式注入防護（CSV / Formula Injection Sanitization）。
- **無預檢跨域傳輸**：前端採用 `application/x-www-form-urlencoded` 搭配 `fetch(..., { mode: 'no-cors' })` 傳送至 GAS `/exec` 端點，避免瀏覽器觸發 `OPTIONS` 預檢（CORS Preflight）錯誤。

---

## 檔案結構

```text
.
├── 個人一頁式網頁.html   # 完整單檔網頁應用程式（含 HTML、CSS、JS 與內嵌 GAS Code.gs 範例）
└── README.md             # 專案說明與部署指南
