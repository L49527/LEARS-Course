# LEARS-Course

五天 AI 實作課程＋Antigravity 進階加課，以醫事放射師國考複習為情境，從找出學習弱點開始，練習使用 AI 整理資料、查證詳解、製作網頁與簡報。

課程採講師示範、學生同步操作的方式。AI 產出的內容先視為草稿，需回到考選部官方答案與學習資料核對後再使用。

## 課程安排

| 天數 | 主題 | 課堂成果 |
| --- | --- | --- |
| 第 1 天 | AI 的差距 × LEARS 篩檢 × 提問練習 | 一次 LEARS 模擬考成績、弱點主題與蘇格拉底提問讀書計畫 |
| 第 2 天 | Gemini Notebook：讓 AI 只根據你的上課資料回答 | 附出處的重點表、學習卡或測驗，並完成 OpenCode 連線測試 |
| 第 3 天 | LEARS × OpenCode：產生並核對 AI 詳解 | 核對原文後的 AI 詳解與一輪 FSRS 間隔複習 |
| 第 4 天 | OpenCode × PPT Master｜從論文到學術簡報 | 依 BMJ 論文做出 5 頁可編輯的 PPTX 學術簡報並核對數據 |
| 第 5 天 | Vibe Coding｜把課本角度變成 3D 空間感（AI 協作打造 3D 頭顱教具） | 使用 [skull-lab-starter.zip](https://github.com/L49527/LEARS-Course/blob/main/assets/skull-lab-starter.zip) 打造可旋轉 3D 頭骨、PA／側位固定原片對照、Bucky 與射束空間教具及 `skull-lab-v1` 備份 |
| 進階加課 | Antigravity 高效實戰：開工設定與避坑 × 6 大場景 × 旅遊網頁 PK | 完成 Plus／Turbo 兩大避坑設定、5 大斜槓指令演練與京都旅遊網頁 PK（含 5 張情境漫畫、13 張圖卡標註與 3 支導讀影片） |

## 使用工具

- **LEARS**：模擬測驗、錯題整理與間隔複習。[下載 LEARS](https://github.com/L49527/LEARS-Releases/releases/latest)
- **Gemini Notebook（NotebookLM）**：根據上傳的學習資料整理重點、學習卡與測驗。[開啟 NotebookLM](https://notebooklm.google.com/)
- **OpenCode Desktop**：協助產生詳解、建立與修改檔案。[下載 OpenCode](https://opencode.ai/download)
- **第 5 天開工素材包（`skull-lab-starter.zip`）**：內含已校準 15 塊 BodyParts3D 頭骨 `skull.glb`、PA／側位固定參考片、`reference.md`、`sources.md` 與離線 Three.js r160。[查看／下載素材包](https://github.com/L49527/LEARS-Course/blob/main/assets/skull-lab-starter.zip)
- **Three.js & 課後延伸 3D／影像資源**：課後想換其他部位可至 [NIH 3D](https://3d.nih.gov/) 或 [Sketchfab](https://sketchfab.com/3d-models?features=downloadable&sort_by=-likeCount) 下載免費 `.glb`，公開教學 X 光片可參考 [Radiopaedia](https://radiopaedia.org/) 與 [Wikimedia Commons](https://commons.wikimedia.org/)。
- **Google Antigravity**：進階加課主工具，涵蓋 Default 審批護欄、`/grill-me`、`/plan`、`/swarm`、`/compact`、`/schedule`、手機遠控、對話分支 Fork 與個人 Gemini API Key。
- **Grill Me**：透過提問釐清網頁需求。
- **PPT Master**：協助建立可編輯的簡報。[PPT Master 專案](https://github.com/hugohe3/ppt-master)

## 課前準備

準備 Windows 或 macOS 電腦、網路連線、可使用的瀏覽器，以及自己有權使用的課堂資料。工具版本、免費模型與使用條件可能變動，請以上課當天的官方資訊為準。使用 PPT Master 前，依其安裝文件確認 Python 與其他必要套件；簡報檢視與編輯需有適用軟體。

## 查證與資料使用

- 國考試題、答案及更正資訊，以[考選部考畢試題查詢平臺](https://wwwq.moex.gov.tw/exam/wFrmExamQandASearch.aspx)為準。
- AI 生成的重點、詳解與簡報可能出錯，請核對原文與引用來源。
- 上傳資料前，確認有使用權限；不要上傳病歷、個人資料或其他不適合公開的內容。

## 網站狀態

- 課程網站：[開啟 LEARS-Course](https://l49527.github.io/LEARS-Course/)
- 目前版本：`v11.14`（更新日期：`2026-12-30`）
- 單檔自包含設計：根目錄 `index.html` 內嵌所有圖解與漫畫（WebP Base64），支援離線閱讀、逐頁／捲動雙模式、桌機固定章節側欄（Option C）與行動版折疊目錄。
- 全站配色統一採用 Ocean Teal 主色系（`#00475A` / `#DEF4FF`）。

## 更新紀錄（Changelog）

### v11.14（2026-12-30）
- 依 [assets/skull-lab-starter.zip](https://github.com/L49527/LEARS-Course/blob/main/assets/skull-lab-starter.zip) 內的 `reference.md` 重繪修正第 5 天三主角空間示意圖（`DAY5_DIAGRAM_XRAY_BUCKY`）：修正 `Caldwell（PA 15°）` 為額鼻貼 `+Z` 板方向，並完整對齊四組基準（`PA 0°`、`Lateral 0°`、`Caldwell PA 15°`、`Towne AP 30°`）。
- 將第 5 天 Step 2 下載按鈕改為完整 GitHub 直接載點（`raw/main/assets/skull-lab-starter.zip`），並補登於「資料來源」，確保本機與線上皆可直接下載真正素材包。

### v11.13（2026-12-29～2026-12-30）
- 第 5 天升級為 180 分鐘 AI 協作實作課綱（`AGENTS.md` → Grill Me／Plan 火鍋對比 → 離線 Three.js 載入 `skull-lab-starter.zip` → 備份 `skull-lab-v1` → 三主角空間關係 → 4 要素抓蟲測試）。

### v11.5（2026-12-25）
- 第 5 天改版為「**Vibe Coding 把課本角度變成 3D 空間感**」，引導學生自行上網找免費 `.glb` 頭骨與公開教學 X 光片（Radiopaedia／Wikimedia），用 Grill Me 決定互動玩法、內建防 CORS 與朝向校正提示詞，並對照國際標準角度（`Towne's`、`Caldwell's`、`Waters'`）抓錯驗收。
- 新增 2 張與原漫畫風格統一的 WebP Base64 內嵌配圖：**從 2D 背口訣，升級 3D 空間體感！**（三格漫畫）與 **一圖看懂三主角：X-ray 球管 × 頭骨 × Bucky**（含角度對照卡）。

### v11.4（2026-12-25）
- 全站統一對齊 Stitch `DESIGN.md` Ocean Teal 主色系（`#00475A`、`#DEF4FF`、`#003544`）。
- 第 1～5 天課程頁（`w1`～`w5`）同步升級為 Option C 章節側欄版型（桌機固定目錄、行動版折疊目錄與快速切換課程），並擴充 `IntersectionObserver` Scroll Spy 支援 `bonus` 與 `w1`～`w5`。

### v11.3（2026-12-25）
- 進階加課頁導入 Stitch Option C（Docs + Sticky Sidebar）版型，新增兩大避坑高亮卡（Plus × Turbo）、5 大斜槓指令標籤列與左右分割影片播放器。

### v11.2（2026-12-25）
- 進階加課整併〈Google Antigravity 零基礎保姆級教程：避開 Plus 與 Turbo 兩大坑〉（`D-7EKmATKDk`），影片切換區升級為 3 支原地切換。
- 補齊 `Default` 請求審批、避開低性價比 `Plus` 方案、無改包繁中 Rules、`/grill-me`、免費 `/swarm`、`/compact` 與 2 題新 FAQ。
- 新增 3 張 WebP Base64 內嵌配圖：風格統一的 **漫畫 0**（避開 Plus 與 Turbo 兩大冤枉坑）、**圖 3-B**（開工雙防呆對照圖）與 **5 大斜槓指令速查卡**。

## 相關專案

- [LEARS Releases](https://github.com/L49527/LEARS-Releases)
- [LEARS](https://github.com/L49527/LEARS)
