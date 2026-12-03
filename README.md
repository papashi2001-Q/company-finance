# company-finance
# 公司收支與案件管理系統

供「**生命禮儀公司**」與「**金城金香舖**」共用的收支記帳與案件管理系統。
手機優先設計，可加入主畫面當 App 使用；資料存放在 Google 試算表，不需要自建伺服器。

> 線上網址：`https://papashi2001-q.github.io/company-finance/`（需先完成下方「部署步驟」）

## 功能

- **登入**：輸入密碼與 GAS 網址，驗證後存在手機 `localStorage`，下次自動登入
- **首頁儀表板**
  - 可切換檢視：全部／生命禮儀／金城金香舖
  - 各資金帳戶即時餘額（期初餘額 ＋ 收入 − 支出 ＋ 轉入 − 轉出）
  - 「未收款（應收）」提醒，點擊可看哪些案件還有尾款
- **快速記帳**
  - 事業體、收支類型（收入／支出／代收代付）
  - 事業體連動：金香舖自動帶入 `SHOP-00` 並只顯示金香舖科目
  - 課稅別選「應稅 5%」時自動試算稅額與含稅總額（可手動微調）
  - 📷 **拍照／上傳憑證自動填入**（AI OCR）：辨識日期、未稅金額、稅額、含稅總額、發票號碼、統編、摘要品項，填入後由你確認再送出
- **案件與明細**：進行中案件的總收入、總成本、代墊款、預估毛利；最近收支明細
- **PWA**：可加入手機主畫面，全螢幕使用

## 系統架構

```mermaid
flowchart LR
  A["手機瀏覽器 / 主畫面 App<br/>index.html (GitHub Pages)"] -- "fetch GET / POST(text/plain)" --> B["Google Apps Script<br/>Code.gs (Web App)"]
  B --> C[("Google 試算表<br/>8 個分頁")]
  B -- "憑證圖片 (OCR)" --> D["Gemini API"]
```

| 層級 | 技術 |
| --- | --- |
| 前端 | 單一 `index.html`（Tailwind CSS CDN ＋ 原生 JavaScript）、PWA |
| 後端 | Google Apps Script Web App（`Code.gs`） |
| 資料庫 | Google 試算表 |
| AI 辨識 | Google Gemini API（預設 `gemini-2.5-flash`） |

## 檔案說明

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 前端網頁（HTML／CSS／JS 全在此檔） |
| `manifest.json` | PWA 設定（加入主畫面） |
| `sw.js` | Service Worker（讓 Android Chrome 判定可安裝） |
| `icon-192.png`、`icon-512.png`、`icon-maskable-512.png`、`apple-touch-icon.png` | App 圖示 |
| `Code.gs` | 後端程式（貼到 Apps Script，不會在 GitHub Pages 執行；放進 repo 僅作備份） |

## 試算表結構

共 8 個分頁：`Transactions`、`Projects`、`Accounts`、`Categories`、`Contacts`、`Invoices`、`Transfers`、`Expense_Claims`。

每個分頁：**第 1 列＝英文欄位代碼、第 2 列＝中文標題、第 3 列起＝資料**。
程式依第 1 列的欄位代碼對應資料，所以欄位順序可任意調整。

主要欄位（欄位代碼必須一致，不一致請修改 `index.html` 的 `CONFIG` 與 `Code.gs` 最上方設定）：

| 分頁 | 欄位代碼 |
| --- | --- |
| `Accounts` | `account_id`、`account_name`、`account_type`、`entity`、`initial_balance` |
| `Categories` | `category_id`、`category_name`、`type`、`entity` |
| `Projects` | `project_id`、`project_name`、`entity`、`status`、`customer_name`、`service_date`、`contract_amount` |
| `Contacts` | `contact_id`、`contact_name`、`tax_id` |
| `Transactions` | `transaction_id`、`date`、`entity`、`type`、`tx_kind`、`amount`、`net_amount`、`tax_type`、`tax_amount`、`account_id`、`project_id`、`category_id`、`contact_id`、`description`、`invoice_no`、`vendor_tax_id`、`created_at` |
| `Transfers` | `transfer_id`、`date`、`from_account_id`、`to_account_id`、`amount` |
| `Expense_Claims` | `claim_id`、`date`、`amount`、`status` |

重點說明：

- `Transactions.type`：`income`（收入）或 `expense`（支出）。
- 代收代付：以收入／支出記錄現金流向，並用 `tx_kind = 代收代付` 標記；不計入案件的總收入與總成本，單獨顯示為「代墊款」。
- `Transactions.amount` 為**含稅總額**（實際收付現金），帳戶餘額依此計算。
- ID 格式：`TX-YYYYMMDD-XXX`（交易）、`PJ-`（案件）、`TF-`（轉帳）、`EC-`（請款），XXX 為隨機 3 碼，寫入時自動檢查不重複。

## 部署步驟

### 1. 後端（Google Apps Script）

1. 開啟 Google 試算表 → **擴充功能 > Apps Script**。
2. 貼上 `Code.gs`，並把 `API_TOKEN = "請改成你的密碼"` 改成自訂密碼。
3. 執行一次 `debugHeaders` 檢查欄位代碼，並完成授權。
4. **部署 > 新增部署作業 > 網頁應用程式**：執行身分選「我」，誰可以存取選「所有人」。
5. 複製 `/exec` 結尾的網址。
6. 之後每次修改程式：**部署 > 管理部署作業 > 編輯 > 版本：新版本**。

### 2. AI 憑證辨識（選用）

1. 到 [Google AI Studio](https://aistudio.google.com/apikey) 建立 API 金鑰（免費層即可）。
2. Apps Script **專案設定（齒輪）> 指令碼屬性** 新增 `GEMINI_API_KEY`。
3. （選用）新增 `GEMINI_MODEL` 可覆寫模型名稱，預設為 `gemini-2.5-flash`。
4. 在編輯器執行一次 `testGemini`，完成「連線到外部服務」授權並驗證金鑰。
5. 重新部署新版本。

> 免費層的內容可能被 Google 用於改進產品；單據含統編、廠商與金額，若有顧慮請改用付費層。

### 3. 前端（GitHub Pages）

1. 把 `index.html`、`manifest.json`、`sw.js` 與 4 個圖示放在 repo 根目錄。
2. **Settings > Pages**：Source 選 `main` 分支、`/ (root)`。
3. 約 1 分鐘後開啟 `https://<帳號>.github.io/<repo 名稱>/`。
4. 第一次開啟輸入 **GAS 網址** 與 **密碼**。

### 4. 加入手機主畫面

- **Android（Chrome）**：右上角 ⋮ → 安裝應用程式／加到主畫面，或點 App 內 ⚙ 設定裡的「安裝到主畫面」。
- **iPhone（Safari）**：分享 → 加入主畫面。
- 在 LINE、Facebook 等 App 內建瀏覽器無法安裝，請改用預設瀏覽器開啟。

## API 說明

網址為 GAS Web App 的 `/exec`。所有請求都必須帶 Token，錯誤會回傳 `{ ok: false, error, code }`。

**讀取（GET）**

```
GET {GAS_URL}?token=...&action=getAll
```

回傳 `accounts`（含 `current_balance`、`total_in`、`total_out`）、`categories`、`projects`、`contacts`、最近 100 筆 `transactions`，以及全部交易 `all_transactions`（供案件統計）。

**寫入（POST）**

為避開 CORS 預檢，請以 `text/plain` 傳送 JSON 字串：

```javascript
fetch(GAS_URL, {
  method: "POST",
  headers: { "Content-Type": "text/plain;charset=utf-8" },
  body: JSON.stringify({ token, action: "addTransaction", data: { /* ... */ } })
});
```

| `action` | 說明 |
| --- | --- |
| `addTransaction` | 新增收支明細 |
| `addProject` | 新增禮儀案件 |
| `addTransfer` | 新增內部轉帳 |
| `addExpenseClaim` | 新增員工請款 |
| `ocrReceipt` | 憑證圖片辨識（`data: { mimeType, imageBase64 }`），回傳辨識結果，不寫入試算表 |

## 安全提醒

- 此 repo 若為**公開**，請**不要**把真實的 `API_TOKEN`、`GEMINI_API_KEY` 或 GAS 網址寫進任何檔案。`Code.gs` 放進 repo 時請保留預設佔位文字。
- 前端程式碼本身不含密碼；密碼與網址只存在使用者手機的 `localStorage`。
- GET 請求的 Token 會出現在網址中，請把它當作「簡易密碼」而非高強度機密，並定期更換。
- 更換密碼：修改 `Code.gs` 的 `API_TOKEN` → 重新部署新版本 → 各手機到 ⚙ 設定登出後重新登入。
- 辨識結果只是輔助，**金額與統編請務必人工核對後再送出**。

## 疑難排解

| 狀況 | 處理方式 |
| --- | --- |
| 登入時顯示「伺服器回應格式錯誤」 | 確認 GAS 部署的「誰可以存取」為「所有人」，網址以 `/exec` 結尾 |
| 修改 `Code.gs` 後沒有生效 | 需 **管理部署作業 > 編輯 > 新版本** 重新部署 |
| 案件統計數字偏低，出現黃色提醒 | 後端 `getAllData_()` 需回傳 `all_transactions`（目前版本已包含） |
| 儲存後提示「試算表缺少欄位」 | 在 `Transactions` 第 1 列新增對應欄位，或修改 `index.html` 的 `CONFIG.W` |
| AI 辨識失敗 | 檢查 `GEMINI_API_KEY`、重新執行 `testGemini`；模型停用時用 `GEMINI_MODEL` 改成新模型 |
| 顯示「免費額度已用完」 | 稍後再試，或改用付費層 |
| 手機沒有更新到新版 | 清除網站資料或重新整理兩次（Service Worker 快取） |
| Android 找不到加入主畫面 | 改用 Chrome 一般分頁開啟，並重新整理兩次後再試 |

## 更新流程

1. 修改檔案後 commit 到 `main`，GitHub Pages 會自動重新發布。
2. 若有改動 `Code.gs`，另需貼到 Apps Script 並重新部署新版本。
