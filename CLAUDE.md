# CLAUDE.md

本檔案提供 Claude Code 在此專案工作時遵循的規則。

## 溝通與文件

- 回覆、文件（README、CHANGELOG、PR 說明）、commit message 與程式碼註解一律使用繁體中文（台灣用語）。
- 中文與英文或數字之間加半形空格，標點使用全形。
- 不使用 emoji。
- 使用者的開發環境是 Windows，說明指令時以 Windows 為準（例如 `start.bat`、`py -m http.server`）。

## 專案概要

Interior Studio：純前端靜態網頁的室內設計工具（2D 平面圖、即時 3D、AI 風格自動設計、寫實渲染、360° 環景）。

- 沒有建置流程，ES Module 直接由瀏覽器載入；`three` 透過 `index.html` 的 importmap 指向 `vendor/three/three.module.min.js`（r169）。
- 第三方函式庫全部放在 `vendor/`（Three.js 與其 addons（含 USDZExporter、fflate）、Anthropic SDK、three-gpu-pathtracer 打包檔），不使用 CDN。
- 部署：合併到 `main` 後，`.github/workflows/pages.yml` 自動發布到 GitHub Pages，並透過 Vercel Deploy Hook（Secret `VERCEL_DEPLOY_HOOK`）通知 Claude Flow 重新部署。
- Claude Flow（`chenyu0502/Claude_Flow`，https://claude-flow-chi.vercel.app）在 `/interior/` 提供本工具：建置時下載本 repo `main` 的 `index.html`、`ar.html`、`css/`、`js/`、`vendor/`、`LICENSE`，並在 `index.html` 的 `<head>` 插入 Claude Flow 的登入檢查。因此網站必須維持相對路徑、可放在子目錄運作；新增上述以外的執行期檔案或目錄時，要同步更新 Claude Flow 的 `scripts/fetch-interior.mjs`。唯讀分享連結（`#share=`、`?g=`）與 `ar.html` 在 Claude Flow 不要求登入。

主要檔案：

| 路徑 | 內容 |
| --- | --- |
| `js/main.js` | 介面控制、目錄、屬性面板、檔案、快捷鍵、渲染視窗、手機版面板 |
| `js/ui/thumbs.js` | 選單縮圖攝影棚（房間一角佈景、光線追蹤縮圖與瀏覽器快取） |
| `js/core/state.js` | 專案資料、選取、復原 / 重做、自動存檔 |
| `js/core/geometry.js`、`js/core/model.js` | 幾何計算、房間偵測、牆與門窗關係 |
| `js/editor/plan2d.js` | 2D 平面圖編輯器 |
| `js/editor/view3d.js` | 3D 檢視與漫遊（含陀螺儀、虛擬搖桿） |
| `js/editor/render.js`、`render-look.js` | 寫實渲染（光線追蹤、相容模式）、物理材質與天空 |
| `js/editor/live-trace.js` | 實景模式（停止操作後在 3D 畫面上以光線追蹤算成照片，預設關閉） |
| `js/core/gpu-pace.js` | 光線追蹤的顯示卡節流（`GpuPacer`：WebGL2 fence 確認上一批完成才送下一批）與離開頁面 / 切到背景時停止（`onPageHidden`）；實景、縮圖、寫實渲染共用 |
| `js/editor/pano-viewer.js` | 360° 環景檢視器與檢視網頁匯出 |
| `js/editor/vr.js` | VR 頭盔模式（WebXR、控制器移動與瞬間移動） |
| `js/editor/sun.js`、`js/ui/sun-panel.js` | 日照模擬（太陽位置、窗戶照入範圍、日照與西曬統計）與面板 |
| `js/editor/lighting.js`、`js/ui/light-panel.js` | 燈光情境（天色、色溫、每盞燈的開關與亮度，3D、實景、渲染共用）與面板 |
| `js/editor/fengshui.js`、`js/ui/fengshui-panel.js` | 風水檢查（門窗、床位、沙發、書桌等 14 項規則、化解建議）與面板、平面圖標示 |
| `js/editor/clearance.js`、`js/ui/clearance-panel.js`、`check-panel.js` | 動線與尺寸健檢（格子距離轉換找最窄通道、櫃前與床邊淨空、門片開啟範圍）與共用的檢查面板 |
| `js/core/variants.js` | 設計方案（同一專案保存多個方案、切換、暫時套用以算圖對照）；對照視窗在 `main.js` |
| `js/editor/quote.js` | 報價單（預算清單依房間或工程類別排版列印、營業稅、新台幣大寫金額、報價說明與簽章欄、公司與業主統一編號、業主電子郵件、公司地址與電話、LINE、WeChat、統編檢查碼、公司 Logo 存在 localStorage） |
| `js/editor/budget.js` | 預算與材料清單（地坪、牆面、天花板面積、門窗與家具數量、預設單價與價位等級、項目做與不做、自訂工程、依類別或房間分組、項目備註與照片（`project.budgetNotes`）、CSV 匯出） |
| `js/editor/tour.js`、`mp4-mux.js` | 導覽影片（依門的連通順序走訪房間、運鏡、字幕；`bakeTrack` 以 60 Hz 取樣整支鏡頭軌跡並分段置中高斯平滑）與 MP4 逐格封裝 |
| `ar.html`、`js/ar/ar-app.js`、`ar-link.js` | 手機 AR 擺放家具與整個房間（QR code 連結只含家具資料與房間地板輪廓；Android 用 WebXR hit-test、整個房間可點兩個牆角自動對齊，iPhone 轉 USDZ 以 AR 快速查看）；桌面端的勾選視窗在 `main.js` |
| `js/core/share.js`、`qrcode.js` | 分享連結（網址內壓縮資料、GitHub Gist 短網址、唯讀檢視）與 QR code 產生器 |
| `js/data/catalog.js` | 家具與門窗（2D 符號、3D 程序化模型、可調參數） |
| `js/data/materials.js`、`styles.js`、`samples.js` | 材質、風格模板、範例平面圖 |
| `js/ai/` | AI 自動設計、Claude 提案、一句話改設計（`assistant.js`，工具呼叫修改專案）、圖片辨識平面圖 |
| `js/version.js` | 版本號與版本紀錄（網站更新提示依此判斷） |

單位慣例：平面圖以公分為單位、y 軸向下；3D 以公尺為單位（`S = 0.01`），平面 x 對應 3D x、平面 y 對應 3D z。

## 開發流程

1. 從最新的 `main` 建立或重設開發分支 `claude/interior-design-web-app-wtcua0`（前一個 PR 已合併時，以 `git fetch origin main && git checkout -B claude/interior-design-web-app-wtcua0 origin/main` 重新開始）。
2. 修改程式，並在本機啟動伺服器（`npx http-server -p 8765 -c-1`）用 Playwright 實際操作測試；手機相關功能以觸控、手機尺寸模擬測試；VR 功能以 IWER（Immersive Web Emulation Runtime，`installRuntime({ forceInstall: true })`）模擬 Meta Quest 3 測試；AR 擺放以 IWER 搭配自訂的地板模擬環境（`installSEM`，射線與 y = 0 平面求交點）測試 hit-test 流程。
3. 每次發布新功能或修正都要更新版本：
   - `js/version.js` 的 `VERSION`，並在 `CHANGELOG` 最前面新增一筆。
   - 同步更新 `CHANGELOG.md` 與 `package.json` 的版本號。
   - 功能有變動時更新 `README.md`。
   - 版本號規則：新增功能升次版號，錯誤修正升修訂號。
4. commit 後推送到開發分支。

## 開發工具

- `.claude/skills/furniture/`：新增 / 修改家具的 skill（建模規則、目錄欄位、截圖檢查流程）；`shoot.mjs` 會從正面、斜角、打開狀態截圖並輸出選單縮圖。

## 自動合併 PR

使用者同意：修改完成且測試通過後，直接開 PR 並合併到 `main`，不需要再詢問。流程：

1. 推送開發分支後開 PR（說明包含變更內容與測試結果）。
2. 測試通過即合併（merge commit），並確認 GitHub Pages 部署已啟動。
3. 向使用者回報修改內容、測試結果、PR 連結與部署狀態。

以下情況不自動合併，先向使用者說明並等待確認：

- 測試沒有通過，或有錯誤尚未解決。
- 有測試環境無法驗證的風險，且可能影響既有功能（例如需要實體手機、顯示卡才能確認的行為改動）。
- 修改範圍超出使用者的要求，或會改變專案檔格式、刪除既有功能、造成舊專案無法開啟。
