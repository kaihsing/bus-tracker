# 公車動態查詢系統 Bus Tracker

以交通部 TDX（運輸資料流通服務平臺）為資料來源的即時公車動態查詢網頁。以「站牌」為查詢起點：輸入站名或用 GPS 定位，選擇該站停靠的路線，即可看到全線各站的即時到站時間。

A real-time bus tracker powered by Taiwan MOTC TDX. Query by stop name or GPS location, pick a route, and view live ETA for every stop along the route.

前端為單一頁面 `Bus.html`（純 HTML + CSS + 原生 JavaScript），後端為輕量 `api.php`（僅負責 TDX OAuth token 的取得與快取），適合部署在 NAS 或共享虛擬主機。

## 功能 Features

- **站牌路線查詢**：輸入站牌名稱（例如「台北車站」），自動列出該站目前有到站資料的所有路線（**含跨市路線**——TDX 的跨市聯營路線只登記在單一城市，如 235 掛台北市、99 掛新北市，App 會合併三個縣市查詢並用正確的註冊縣市查詢路線），點選路線即查詢全線狀態。
- **GPS 定位最近站牌**：一鍵定位，跨台北市 / 新北市 / 基隆市搜尋最近的站牌，列出最近 5 站供切換；定位誤差過大時顯示警告。
- **固定站序時間軸**：依起站→終站順序列出全線各站，左側顯示預計到達時間（約 N 分 / 進站中 / 無資料），右側以 🚌 標示公車目前所在站與車號。
- **去程 / 返程切換**：雙向路線可用上方按鈕切換方向；某方向無資料時自動跳到有資料的一邊。
- **選中站醒目標示**：GPS 選取或手動輸入的站牌，在時間軸上以藍綠色底色、📍 標記與藍綠色到站分鐘數標示，並自動捲動到該站，立即看出還有幾分鐘到站。
- **降載與自行限流**：所有 TDX 資料請求先經過本機限流器（60 秒滾動視窗上限 4 次，低於官方 5 次/分/金鑰，額度跨分頁共用），超過時排隊等待而非直接被 429 拒絕；車號（RealTimeNearStop）改為背景補載——先渲染到站時間，車號稍後到齊再重繪，切換路線不必等車號。
- **自動重新整理**：選定路線後每 60 秒自動重查；頁面切到背景時暫停倒數以節省 TDX 配額，回到前景立即刷新。遇到 HTTP 429 時自動暫停 90 秒並顯示恢復倒數。
- **多層快取**：路線站序 / 終點站資訊存在前端記憶體；站牌座標存在 localStorage（7 天）；站牌路線建議查詢結果存在 localStorage（24 小時）；車牌資料（RealTimeNearStop）每 3 次查詢才更新一次；TDX access token 由後端檔案快取。降低請求頻率、避免踩限流（TDX 基礎會員限 5 次/分/金鑰）。

## 支援城市 Currently supported cities

- 台北市 Taipei（`Taipei`）
- 新北市 New Taipei（`NewTaipei`）
- 基隆市 Keelung（`Keelung`）

## 系統架構 Architecture

| 面向 Aspect | 說明 Description |
|---|---|
| 前端 Frontend | 單一 `Bus.html`，純 HTML + CSS + 原生 JavaScript，無框架。 |
| 後端 Backend | `api.php`，僅處理 `?action=token`：向 TDX 取得 OAuth token 並做檔案快取（`.tdx_token_cache.json`）。 |
| 資料來源 Data | MOTC TDX Bus APIs：`Stop`、`StopOfRoute`、`EstimatedTimeOfArrival`、`RealTimeNearStop`。 |
| 快取 Caching | 前端：路線站序記憶體快取、站牌座標 localStorage 快取（7 天）。後端：access token 檔案快取。 |
| 憑證 Credentials | `api.php` 從環境變數或同目錄 `.env` 讀取 `TDX_CLIENT_ID` / `TDX_CLIENT_SECRET`，前端不接觸金鑰。 |

## 前置需求 Prerequisites

- PHP 7+（需 `curl`、`openssl`）。
- 可提供 HTTP/HTTPS 的 NAS 或共享虛擬主機。
- 已註冊 TDX 帳號並建立 Application，取得 Client ID / Client Secret。

## 設定 TDX 憑證

`api.php` 依序從環境變數、同目錄的 `.env` 檔讀取憑證，缺少時回傳錯誤。

**多組憑證輪流**：第 1 組使用 `TDX_CLIENT_ID` / `TDX_CLIENT_SECRET`，第 2 組使用 `TDX_CLIENT_ID_2` / `TDX_CLIENT_SECRET_2`（最多 5 組）。有設定多組時，`api.php` 會以輪流方式回傳不同金鑰的 token，前端每個 TDX 資料請求落在不同金鑰上，分散頻率上限（TDX 基礎會員 5 次/分/金鑰）；只設定一組時行為與以往相同。

方式一：環境變數（NAS / 虛擬主機）

```bash
export TDX_CLIENT_ID="your_client_id_here"
export TDX_CLIENT_SECRET="your_client_secret_here"
# 選用：第 2 組憑證（輪流分散額度）
export TDX_CLIENT_ID_2="your_second_client_id_here"
export TDX_CLIENT_SECRET_2="your_second_client_secret_here"
```

Apache 可用 `.htaccess`：

```text
SetEnv TDX_CLIENT_ID your_client_id_here
SetEnv TDX_CLIENT_SECRET your_client_secret_here
```

方式二：`.env` 檔（放在與 `api.php` 同一目錄，記得排除於 git 之外）

```text
TDX_CLIENT_ID=your_client_id_here
TDX_CLIENT_SECRET=your_client_secret_here
TDX_CLIENT_ID_2=your_second_client_id_here
TDX_CLIENT_SECRET_2=your_second_client_secret_here
```

## 部署 Deployment

1. 將 `Bus.html` 與 `api.php` 放到同一個 Web 目錄（例如 Synology Web Station 的 `/volume1/web/bus-tracker/`，或虛擬主機的 `public_html/bus-tracker/`），並一併上傳 `.htaccess`（阻擋 `.env`、token 快取等點開頭檔案被公開下載）。
2. 確認該目錄可寫入（`api.php` 會自動建立 token 快取檔 `.tdx_token_cache.json`），或預先建立並給予 Web 伺服器帳號讀寫權限。
3. 設定 TDX 憑證（見上節）。
4. 前端 `API_URL` 使用相對路徑 `api.php?action=token`，與 `api.php` 同目錄部署時不需修改。
5. 瀏覽器開啟 `https://你的網域/bus-tracker/Bus.html`，輸入站名或按 📍 定位，點選路線查詢。

## 使用方式 Usage

1. 選擇縣市，輸入站牌名稱（例如「台北車站」），或按 📍 用 GPS 定位最近的站牌。
2. 從建議列表點選要查詢的路線。
3. 查看全線時間軸：你選擇的站以藍綠色 📍 標示並自動捲動到該位置，左側即為預計到達時間；🚌 顯示公車目前位置與車號。
4. 雙向路線可用「往 終點站」按鈕切換去程 / 返程。

## 注意事項 Notes

- 本專案使用 TDX 免費 API，請遵守 TDX 使用條款與流量限制。
- 出現「請求過於頻繁」代表 TDX 回傳 HTTP 429，前端會自動暫停更新 90 秒。
- GPS 定位在無 GPS 晶片的裝置（桌機）上使用 WiFi / IP 定位，誤差可達數公里，結果請自行確認。
- `.env`、`.tdx_token_cache.json` 含敏感資訊或僅為執行期產物，不應提交到版本庫。
