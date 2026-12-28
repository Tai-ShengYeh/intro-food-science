# AGENTS.md：食品科學概論 學生網頁（公開 repo / GitHub Pages）

給在這個 repo 工作的 AI agent（Codex、Claude Code）。這個 repo **公開**，只放學生看的網頁，任何人都看得到。

## 開工與收工

1. 開工：`git pull`。這台筆電上有**兩份**本 repo 的 clone（Codex 一份、Claude Code 一份），不 pull 就會推出衝突。
2. 交接簿 `進度.md` 和詳細規則在**私人** repo `Tai-ShengYeh/intro-food-science-a2-src`（筆電路徑 `D:\course\Intro_Food_Science\Intro_Food_Science\A2_投影片工程\`）。開工先讀它的 `AGENTS.md` 與 `進度.md`，收工在 `進度.md` 加一筆。
3. 收工：commit、push。commit 訊息寫清楚改了哪幾週、哪一種頁面。

## 一定要遵守

- **`.gitignore` 是白名單**：只公開 `index.html`、`intl.html`、`general.html`、`teacher.html`（教師儀表板，資料要通關碼才讀得到，頁面本身不含資料）、三種週次頁（`*_投影片.html`、`*_互動教學.html`、`*_A2互動練習.html`），以及老師要求新增的 `handwrite/` 學生手寫動畫執行檔。前後測、題庫、教案、製作原始碼、成績解碼器**絕對不可加進來**，前後測公開會污染後測。
- **手寫動畫**：`handwrite/` 僅允許學生HTML、MP3、子集TTF／WOFF2字型、必要GSAP執行檔、授權和不含題目答案的章節清單。TTF僅放在各章assets/fonts中。lesson.json、來源快照、教師備註與製作／驗收腳本在私人來源庫 `codex_patches/handwrite_course/`；不要放公開站。現有週次頁只加標記區塊；移除標記後應與製作時來源雜湊相同。
- **手寫動畫 2026-12-29 起是「低於 A2」改版**：36 章的來源改為私人來源庫 `codex_patches/handwrite_a2x/chapters/<id>.json`，用該資料夾的 `lint.py` → `build.py` → `splice.py` 更新。**不要再跑 `handwrite_course` 的 `build_course.py`、`narrate_batches.py`、`integrate_handwrite.py`**：會把 36 章洗回舊版 7 幕，也會洗掉導覽列與版面修正。`intl.html` 上的章數／幕數／分鐘數是手改的，重產目錄後要核對。
- **不要從產生器重 build 第 2–18 週的頁面**。線上頁面除了產生器的內容，還有 Codex 事後直接改 HTML 加上的課堂活動、雙語案例、出處與中文主講動畫頁。重 build 會把這些洗掉。要改已發布頁面就直接改 HTML，並在 `進度.md` 記一筆。
- **國合班第 9 週是期中考**：`intl.html` 把教材第 9–17 週顯示成 W10–W18、第 18 週顯示「期末」。檔名與追蹤週次不改。改目錄請改 `build_site_index.py` 再執行。手寫動畫版維護於私人來源庫 `codex_patches/handwrite_course/build_site_index.py`，支援 `--intl-only`，以免改到一般班。
- **A2 互動練習頁 18 週都會送學習紀錄**（2026-10-28 起，事件帶 `cls:"a2"`）。直接改 HTML 時不要拿掉 `window.__LESSON__` 尾端的 `"track"` 設定。
- 頁面裡的 YouTube 影片：
  - 投影片封面後「先看動畫」：A2 教學動畫。
  - 「看影片」：《超級後廚》片段。
  - 「再看短片」：AI 生成短片，第 2–8 週已上線。

  換影片時三種都要保留原本的位置與格式。
