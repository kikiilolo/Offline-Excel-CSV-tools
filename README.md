# Offline-Excel-CSV-tools
離線版Excel/CSV小工具集
這是一組專為 **100% 離線（Client-Side 純瀏覽器運算）** 設計的單頁式 HTML 小工具。所有檔案解析、比對、套表與去識別化皆在使用者本機電腦記憶體中完成，**不經過後端伺服器、不連網、資料絕不落地雲端**。
---
## 🛠️ 工具清單
| 檔案名稱 | 功能說明 | 所需離線函式庫 |
| :--- | :--- | :--- |
| **`離線版-銷售儀表板工具.html`** | 企業銷售明細視覺化、交叉樞紐分析與趨勢圖表 | `xlsx.full.min.js`（選用，無此檔仍可匯入 CSV） |
| **`離線版-Excel 自動比對工具.html`** | 兩份報表自動比對差異（新增／刪除／異動高亮） | `xlsx.full.min.js`（選用，無此檔仍可匯入 CSV） |
| **`離線版-Excel Merger工具.html`** | 多檔異質報表欄位對齊、清洗、合併與異常稽核 | `xlsx.full.min.js`（選用，無此檔仍可匯入 CSV） |
| **`離線版-固定格式出貨單套表匯出工具.html`** | 保留合併格與公式，批次套表並打包匯出 ZIP | `exceljs.min.js` + `jszip.min.js`（必要） |
| **`離線版-個資去識別化工具.html`** | 自動偵測敏感欄位，執行遮罩、假名化或抹除 | 無（純原生零依賴，開箱即用） |
---
## 📥 離線函式庫下載與放置教學
基於開源授權與版控考量，本專案不直接內嵌第三方 JavaScript 函式庫。若需使用 **Excel（`.xlsx` / `.xls`）解析、套表或 ZIP 打包功能**，請依照以下步驟自行從官方來源下載，並放進與 HTML 檔案 **同一個資料夾**。

### 1. 下載官方檔案
| 函式庫名稱 | 官方專案 / 下載頁 | 下載後請保留／重新命名為 |
| :--- | :--- | :--- |
| **SheetJS (XLSX)** | [SheetJS 官方 CDN 下載頁](https://cdn.sheetjs.com/)（點選最新版本的 `xlsx.full.min.js`） | `xlsx.full.min.js` |
| **ExcelJS** | [ExcelJS GitHub Releases](https://github.com/exceljs/exceljs/releases) 或 [jsDelivr ExcelJS](https://www.jsdelivr.com/package/npm/exceljs)（取 `dist/exceljs.min.js`） | `exceljs.min.js` |
| **JSZip** | [JSZip GitHub Releases](https://github.com/Stuk/jszip/releases) 或 [jsDelivr JSZip](https://www.jsdelivr.com/package/npm/jszip)（取 `dist/jszip.min.js`） | `jszip.min.js` |

### 2. 正確的資料夾結構
下載完成後，請確保資料夾結構如下（HTML 與 JS 檔必須位於**同一層目錄**）：
```text
📁 你的離線工具資料夾/
├── 離線版-銷售儀表板工具.html
├── 離線版-Excel 自動比對工具.html
├── 離線版-Excel Merger工具.html
├── 離線版-固定格式出貨單套表匯出工具.html
├── 離線版-個資去識別化工具.html
├── xlsx.full.min.js     <-- 放在這裡
├── exceljs.min.js       <-- 放在這裡
└── jszip.min.js         <-- 放在這裡
