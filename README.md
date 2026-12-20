# 每日多益字根互動學習庫（GitHub Pages + GitHub Actions）

這是一套**完全免費、每日自動更新**的多益（TOEIC）字根互動學習網站模板：
- **免費網頁空間**：使用 GitHub Pages（發布 `/docs` 資料夾），手機與電腦點開網址即可直接互動。
- **依字根分類總表（`docs/index.html`）**：支援依語意分類、A–Z 字母、關鍵字搜尋與日期排序，自動顯示學習進度。
- **單字互動卡片（`docs/card.html`）**：點擊任一單字查看構詞積木拆解、多益高頻搭配詞、語音朗讀例句、2 題 TOEIC Part 5 即時批改考題，以及 10 題總測驗。
- **每日不重複自動生成（`.github/workflows/daily-root.yml`）**：每天台灣時間上午 8:00 自動呼叫 Gemini API 產生全新字根（已排除 `spec` 與 `tract`），更新總表並可選配 Gmail 每日寄信通知。

---

## 3 分鐘快速部署步驟

### 1. 建立 GitHub Repository 並推送檔案
1. 在 GitHub 建立一個新的 **Public** Repository（例如 `toeic-root-cards`）。
2. 解壓縮本專案後，在資料夾中執行：
   ```bash
   git init -b main
   git add .
   git commit -m "init: TOEIC daily root cards site"
   git remote add origin https://github.com/<你的帳號>/toeic-root-cards.git
   git push -u origin main
   ```

### 2. 開啟免費 GitHub Pages
1. 進入 Repository 的 **Settings → Pages**。
2. **Build and deployment → Source** 選 `Deploy from a branch`。
3. **Branch** 選 `main`，資料夾選 **`/docs`**，點 **Save**。
4. 約 1 分鐘後即可在 `https://<你的帳號>.github.io/toeic-root-cards/` 看到包含 `tract` 的第一版網站與總表！

### 3. 設定 Google AI Studio API Key（必填）
1. 前往 [Google AI Studio](https://aistudio.google.com/apikey) 取得免費 `GEMINI_API_KEY`。
2. 進入 Repository 的 **Settings → Secrets and variables → Actions → Secrets**，新增：
   - `GEMINI_API_KEY`：貼上你的 Gemini API 金鑰。
3. （選填）切換到 **Variables** 分頁，可新增：
   - `SITE_URL`：你的 GitHub Pages 網址（例如 `https://<你的帳號>.github.io/toeic-root-cards`，供每日通知信附上直連按鈕）。
   - `GEMINI_MODEL`：預設為 `gemini-2.5-flash`。

### 4. （選填）開啟每日 Gmail 寄信通知
如果你想在每天生成後同步收到 Gmail 通知信（含 10 字速覽表與網頁直連按鈕），請在 **Secrets** 新增：
- `GMAIL_USER`：你的 Gmail 帳號（例如 `peter831luck@gmail.com`）
- `GMAIL_APP_PASSWORD`：Google 帳號「應用程式密碼」（16 位數）
- `GMAIL_TO`：收件信箱（留空則預設寄給 `GMAIL_USER`）

### 5. 立即手動測試執行一次
進入 GitHub 的 **Actions → Daily TOEIC Root Card Generator → Run workflow**，可留空自動挑字根，或輸入如 `dict` 測試，約 30 秒後網站就會自動多出一張新字根卡片！
