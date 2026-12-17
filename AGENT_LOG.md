# AGENT_LOG — 異動紀錄

每次改動這個 repo 的 agent，動工前先讀這裡最上面幾筆、了解目前狀態；完成後在最上面新增一筆，格式如下：

## YYYY-MM-DD — <Claude|Codex> — 一句話標題
- 做了什麼：
- 為什麼：
- 動到的檔案：
- Commit：<commit hash 或連結>

---

## 2026-12-17 — Claude — 新版主頁上線（原版風格精簡版取代 index.html）
- 做了什麼：index_v4.html 改名為 index.html 正式上線；舊主頁備份為 index_backup_20261217.html；AGENTS.md 新增「主頁內容怎麼改」說明，並規定 commit email 改用 GitHub 匿名信箱
- 為什麼：Sean 確認採用此版；commit email 改匿名信箱亦為 Sean 決定
- 動到的檔案：index.html、index_backup_20261217.html（新增）、index_v4.html（移除）、AGENTS.md、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-12-17 — Claude — index_v4.html：AI 投資決策中樞獨立置頂、課程一列五張
- 做了什麼：新增「AI 實驗室」區塊放在課程上方，AI 投資決策中樞改為單獨一張扁平寬卡（說明一行＋「進入作品集」按鈕）；課程區改為桌機一列 5 張（<1100px 3 張、手機 1 張）；原「工具、實驗室與遊戲」區改名「工具與遊戲」；導覽列加 AI 實驗室錨點
- 為什麼：Sean 表示 AI 決策中樞是目前重要開發項目，要放在課程上方且卡片不要太厚；課程要五張一列
- 動到的檔案：index_v4.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-12-17 — Claude — 新增原版風格精簡預覽 index_v4.html
- 做了什麼：以原 index.html 的視覺風格（Noto Serif TC、漸層 icon、accent bar）重做精簡版：拿掉大型個人 hero（名字移到導覽列）、早報改為導覽列下方跑馬燈、卡片縮小並以 4 欄密排（課程／工具實驗室遊戲／學群三區）、本學期與下學期標籤、企業實習卡顯示最近截止日、Ctrl+K 搜尋、深淺色。卡片由 sites.json 產生；sites.json 新增 accent 欄位（沿用原版各卡顏色）
- 為什麼：Sean 比較後偏好原版風格，但要早報變跑馬燈、版面更密、名字區塊不要佔半個版面
- 動到的檔案：index_v4.html（新增）、sites.json、AGENT_LOG.md；index.html 未動
- Commit：（見本次 commit）

## 2026-12-17 — Claude — 新增終端機風預覽版 index_v3.html；sites.json 移除行為財務學
- 做了什麼：新增 index_v3.html（金融終端機風：狀態列含台北時鐘與台股盤中/收盤、早報跑馬燈、指令列可輸入代碼或關鍵字、課程監看表含頁面類型組成、DETAIL 面板、MKT 指數表、下學期實習截止 D-day、其他站台目錄）。與 index_v2.html 共用 sites.json；sites.json 為每座島加上 code 欄位，並移除行為財務學
- 為什麼：Sean 想比較群島風與終端機風兩種主頁方案；行為財務學不再放在新主頁
- 動到的檔案：index_v3.html（新增）、sites.json、AGENT_LOG.md；index.html 未動
- Commit：（見本次 commit）

## 2026-12-17 — Claude — 主頁預覽版：海面改藍色、企業實習改為下學期
- 做了什麼：index_v2.html 海面/淺灘配色改為藍色系（深淺色皆是）；sites.json 企業實習 current→false、新增 next:true，前端支援「下學期」標籤（地圖、面板、目錄），本學期區塊的實習卡改名「實習申請截止」
- 為什麼：Sean 指出企業實習是下學期課程，並希望海面是藍色
- 動到的檔案：index_v2.html、sites.json、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-12-17 — Claude — 新主頁預覽版 index_v2.html（群島地圖風）＋ sites.json
- 做了什麼：新增 index_v2.html（SVG 群島地圖、島嶼資訊面板、頂部早報指數跑馬燈、「本學期」區塊與實習近期截止、完整目錄、Ctrl+K 全站講義搜尋、深淺色切換、手機版直式地圖）與 sites.json（所有島嶼、群組、座標與 76 個頁面的搜尋索引）。不使用 Tailwind CDN。
- 為什麼：Sean 覺得現行主頁太像清單、對象混雜、早報卡太佔位置；選定群島地圖風改版。現行 index.html 未動，確認後再切換。
- 之後維護：新增站台/講義只改 sites.json（pages 陣列）；本學期課程改 current；早報指數直接讀 report/morning-brief.html 的 .metric-card；實習截止日於前端讀 internship/index.html 的 INTERNSHIPS 陣列。
- 動到的檔案：index_v2.html、sites.json（新增）、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-12-15 — Claude — AI hub 卡片拿掉「需密碼」標籤
- 做了什麼：首頁 AI 實驗室卡片的標籤從「BETA · 需密碼」改為「BETA」
- 為什麼：Sean 指示；ai-hub 作品集首頁將不再設密碼，改由各作品各自設密碼
- 動到的檔案：index.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-12-15 — Claude — AI hub 卡片改為作品集介紹；ai-hub 交接給開發端
- 做了什麼：首頁 AI 實驗室卡片標題改為「AI 投資決策中樞 · 作品集」，標籤改為「BETA · 需密碼」，介紹文字改寫為兩件作品（AI 投資決策中樞、市場天文台），按鈕改為「進入作品集」；AGENTS.md 分工共識加入 ai-hub 條目
- 為什麼：ai-hub 已改成先輸入密碼再進入作品集（2026-12-11）；Sean 決定 ai-hub 全交給開發端，本 repo 只維護卡片
- 動到的檔案：index.html、AGENTS.md、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-19 — Claude — 財金系辦公室聖誕版、生動版更新
- 做了什麼：以本機最新 聖誕版／生動版 覆蓋 clusters/finance-dept-office_xmas.html、clusters/finance-dept-office.html
- 為什麼：Sean 改版
- 動到的檔案：上述兩檔、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-19 — Claude — 財金系辦公室聖誕版更新
- 做了什麼：以本機最新 財金系辦公室_E503_3D_聖誕版.html 覆蓋 clusters/finance-dept-office_xmas.html
- 為什麼：Sean 改版
- 動到的檔案：clusters/finance-dept-office_xmas.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-19 — Claude — 聖誕版改英文檔名、移除中文檔名生動版
- 做了什麼：clusters/財金系辦公室_E503_3D_聖誕版.html → clusters/finance-dept-office_xmas.html；刪除 clusters/財金系辦公室_E503_3D_生動版.html（與 finance-dept-office.html 內容相同）；首頁卡片改連 finance-dept-office_xmas.html
- 為什麼：Sean 希望網址用英文檔名
- 動到的檔案：上述檔案、index.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-19 — Claude — 新增財金系辦公室聖誕版、生動版中文檔名上傳
- 做了什麼：新增 clusters/財金系辦公室_E503_3D_聖誕版.html、clusters/財金系辦公室_E503_3D_生動版.html（保留中文原檔名、內容原封不動）；首頁「財金系辦公室」卡片改連聖誕版（頁內右上角下拉可切回原版）。clusters/finance-dept-office.html 保留不刪，舊連結仍可用
- 為什麼：Sean 要求
- 動到的檔案：上述兩檔、index.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-16 — Claude — 財金系辦公室生動版再更新
- 做了什麼：以本機最新 財金系辦公室_E503_3D_生動版.html 覆蓋 clusters/finance-dept-office.html
- 為什麼：Sean 改版
- 動到的檔案：clusters/finance-dept-office.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-16 — Claude — AI 投資決策中樞入口移到早報下方
- 做了什麼：把 AI LAB 區塊（ai-hub banner）從「教學資源」下方，移到「今日股市看盤重點」早報卡片正下方、「精選課程」上方。區塊內容不變
- 為什麼：Sean 指定的位置
- 動到的檔案：index.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-16 — Claude — 新增「AI 投資決策中樞」入口（ai-hub repo）
- 做了什麼：首頁在「教學資源」與「放鬆心情」之間新增 AI LAB 區塊，放一張連到 https://chadhsu226.github.io/ai-hub/ 的 banner（標示 BETA）
- 為什麼：Sean 新專案「AI 投資決策中樞」以獨立 repo chadhsu226/ai-hub 部署。GitHub Actions 盤中約每 10 分鐘自動 commit data/，所以不放進本站，避免主站一直重建。程式由開發端 agent 撰寫，GitHub agent 依 AI hub 資料夾的 DEPLOY.md / CHANGELOG.md 同步上線
- 動到的檔案：index.html、AGENT_LOG.md；新 repo chadhsu226/ai-hub
- Commit：（見本次 commit）

## 2026-11-15 — Claude — 財金系辦公室生動版再更新
- 做了什麼：以本機最新 財金系辦公室_E503_3D_生動版.html 覆蓋 clusters/finance-dept-office.html
- 為什麼：Sean 改版
- 動到的檔案：clusters/finance-dept-office.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-15 — Claude — 財金系辦公室頁面換成「生動版」
- 做了什麼：以本機 財經學群介紹/財金系辦公室_E503_3D_生動版.html 覆蓋 clusters/finance-dept-office.html（網址與首頁卡片不變）
- 為什麼：Sean 要換成最新版
- 動到的檔案：clusters/finance-dept-office.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-13 — Claude — 新增「企業實習」資訊站與首頁卡片
- 做了什麼：建立 internship repo（index.html 以 JS 陣列 INTERNSHIPS 管理實習卡片，過截止日自動標「已截止」、14 天內標「剩 N 天」；files/<id>/ 放廠商海報與 PDF；.nojekyll），啟用 GitHub Pages；首頁「精選課程」加入第 7 張卡片（AMC 10 之後）
- 為什麼：Sean 負責財金系企業實習課程，要把廠商或李修全主任轉寄的實習信件整理公開。規則：不放學生資料、不放廠商承辦人 email/分機（聯絡寫「請洽系辦」），發布前先經 Sean 確認。首則：中租 2027 企金業務實習（11/12 來信，截止 2026/12/31）
- 新增實習：在 internship/index.html 的 INTERNSHIPS 陣列加一筆物件（id、company、title、deadline=YYYY-MM-DD 等），附件放 files/<id>/
- 動到的檔案：index.html、AGENT_LOG.md；新 repo chadhsu226/internship
- Commit：（見本次 commit）

## 2026-11-11 — Claude — 校園導覽加入路易莎 logo、縮小全家 logo
- 做了什麼：clusters/mcu-campus-tour.html 在全家右下方、4 號電梯正上方加上路易莎咖啡 logo（SVG 內嵌）；全家 logo（地圖與圖例）縮小到與路易莎同尺寸；E 棟系所旗稍往右上移，避免擋住 logo
- 為什麼：Sean 要求（來源：本機 財經學群介紹/銘傳管理學院_校園導覽.html）
- 動到的檔案：clusters/mcu-campus-tour.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-11-10 — Claude — 學群介紹新增第 4 張小卡「財金系辦公室」
- 做了什麼：新增 clusters/finance-dept-office.html（來源：本機 財經學群介紹/財金系辦公室_E503_3D_室內視角.html）；首頁 section#clusters 加第 4 張卡，格線改 lg:grid-cols-4
- 為什麼：Sean 要求
- 動到的檔案：index.html、AGENT_LOG.md、clusters/finance-dept-office.html
- Commit：（見本次 commit）

## 2026-10-28 — Claude — 更新兩張群島動態地圖
- 做了什麼：以本機「財經學群介紹」資料夾最新版覆蓋 clusters/finance-management-islands.html、clusters/finance-islands.html（校園導覽無變動）
- 為什麼：Sean 更新了檔案內容
- 動到的檔案：上述兩檔、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-10-28 — Claude — 學群介紹改為獨立區塊（三張小卡）
- 做了什麼：把「精選課程」裡的學群介紹卡片移除，改在「放鬆心情」下方新增 section#clusters「學群介紹 / ACADEMIC CLUSTERS」，內含三張 course-card 小卡分別連到 clusters/ 三個頁面
- 為什麼：Sean 要的是與精選課程、教學資源、放鬆心情並列的大區塊
- 動到的檔案：index.html、AGENT_LOG.md
- Commit：（見本次 commit）

## 2026-10-28 — Claude — 首頁新增「學群介紹」卡片與三個財經學群互動頁
- 做了什麼：新增 clusters/finance-management-islands.html（財經暨管理群島_動態地圖）、clusters/finance-islands.html（財經群島_動態地圖）、clusters/mcu-campus-tour.html（銘傳管理學院_校園導覽）；首頁「精選課程」加入第 7 張卡片（div 卡片內含三個連結）
- 為什麼：Sean 的高中學群介紹素材（來源：本機「財經學群介紹」資料夾），檔名改為英文避免 URL 編碼
- 動到的檔案：index.html、AGENT_LOG.md、clusters/*.html
- Commit：（見本次 commit）

## 2026-10-21 — Claude — 新增「Math exercises for my son」（AMC 10 講義站）與首頁卡片
- 做了什麼：建立 amc10 repo（index、chapters/chapter_01–18.html、videos/ 第 1–8 章 32 支 MP4 與 VTT 字幕、robots.txt、.nojekyll），啟用 GitHub Pages；首頁「精選課程」加入第 6 張卡片
- 為什麼：Sean 為兒子準備 AMC 10。所有 HTML 以 StatiCrypt（AES，記住 30 天）加密，密碼不寫入 repo；影片暫放 repo（未加密），YouTube 不公開版傳完後改為嵌入並移除 MP4；歷屆真題 PDF 不上傳（版權）
- 重建：本機 AMC10/site_build/build.py 產生明文頁，再用 npx staticrypt@3 加密（salt 存於 site_build/staticrypt.json，需沿用同一 salt 才能跨頁記住密碼）
- 動到的檔案：index.html、AGENT_LOG.md；新 repo chadhsu226/amc10
- Commit：（見本次 commit）

## 2026-10-14 — Claude — 新增「Python 與金融資料分析」課程站與首頁卡片
- 做了什麼：建立 python-finance repo（課程首頁、單元 1–7 講義、data/*.csv、資料說明.md、.nojekyll），啟用 GitHub Pages；首頁「精選課程」加入第 5 張卡片，格線改為 lg:grid-cols-3
- 為什麼：Sean 新開 R與Python（Python 部分）課程；教材由另一個 Claude 專案撰寫於 R與Python_115 資料夾，本 repo 端負責同步，依該資料夾的「發布說明.md」決定發布哪些檔案（教師用檔案不公開）
- 動到的檔案：index.html、AGENT_LOG.md；新 repo chadhsu226/python-finance
- Commit：（見本次 commit）

---

## 2026-09-07 — Claude — 建立 Claude/Codex 共用協作機制
- 做了什麼：新增本檔案、AGENTS.md、CLAUDE.md（指向 AGENTS.md）
- 為什麼：Sean 要讓 Codex 加入這個 repo 的開發維護，兩個 agent 需要讀同一份規則、看得到對方的異動紀錄，避免衝突或狀態遺漏
- 動到的檔案：AGENTS.md, CLAUDE.md, AGENT_LOG.md（新增）
- Commit：（見本次 commit）
