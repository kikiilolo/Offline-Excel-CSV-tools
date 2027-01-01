```markdown
# 離線版 Excel / CSV 資料處理與資安合規小工具集

這是一組專為 **100% 離線（Client-Side 純瀏覽器運算）** 設計的無後端單頁式 HTML 小工具。所有檔案解析、比對、合併、套表與去識別化皆在使用者本機瀏覽器記憶體中完成，**不經過後端伺服器、不連網、資料絕不落地雲端**[cite: 6, 7]。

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

基於開源授權與版控考量，本專案不直接內嵌第三方 JavaScript 函式庫。若需使用 **Excel（`.xlsx` / `.xls`）解析、套表或 ZIP 打包功能**，請自行從以下官方來源下載，並放進與 HTML 檔案 **同一個資料夾**。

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

```

---

## 💻 離線使用說明

### 一般工具（直接雙擊開啟）

* `銷售儀表板`、`Excel 自動比對`、`Excel Merger` 與 `個資去識別化` 工具，在放妥對應 JS 檔後，**直接雙擊 `.html` 檔案**用 Chrome / Edge 等現代瀏覽器開啟即可離線使用。
* 若未放置 `xlsx.full.min.js`，上述工具仍可直接拖曳 `.csv` 檔案進行純原生零依賴運算。

### 固定格式出貨單套表工具（`file://` 安全性限制解決方案）

部分瀏覽器在直接以 `file://` 協定開啟本地 HTML 時，可能會基於安全性限制阻擋載入本地端的 `exceljs.min.js` 與 `jszip.min.js`。若畫面出現「本機離線依賴未完全就緒」警示，請改用以下任一方式啟動：

* **方法 A（推薦，需安裝 Python）：**
1. 在工具資料夾開啟終端機（CMD 或 PowerShell）。
2. 輸入指令並按 Enter：
```bash
python -m http.server 8000

```


3. 打開瀏覽器，前往 `http://localhost:8000/離線版-固定格式出貨單套表匯出工具.html` 即可正常運作。


* **方法 B（使用 VS Code）：**
安裝 **Live Server** 擴充套件，對著 HTML 檔案按右鍵選擇 `Open with Live Server`。

---

## 🔒 資料安全與免責聲明

1. **零外傳與隱私保護（Client-Side 架構）**
本專案所有工具均不含任何外部 CDN 請求、追蹤碼或後端 API。使用者匯入的報表與個資皆僅在瀏覽器本機記憶體內即時運算，**關閉網頁分頁後資料即自動清除**，可安心於斷網環境或企業內部使用。


2. **範例資料聲明**
部分工具內建的「一鍵載入範例資料」或模擬測試集（包含姓名、電話、身分證字號、Email、地址與訂單金額等），**均為程式生成的合成假資料**，不涉及任何真實個人或企業機敏資訊。


3. **免責聲明**
本工具集係供學習、研究與輔助提升作業效率之用，按「現狀（AS IS）」提供，不附帶任何明示或默示之擔保。在將運算、比對或去識別化結果用於正式商業對帳、財務申報或法規遵循用途前，**請使用者務必自行複核與驗證資料正確性**。作者不對因使用本工具所導致之任何直接或間接資料遺失、計算誤差或衍生損害承擔責任。

```

```
