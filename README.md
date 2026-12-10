# Muse starter skills

A shareable starter guide for new Muse users. The site introduces reusable skills, a practical seven-day adoption plan, skill examples grouped by task, and a five-step method for reviewing imported skills safely. It is available in English and Traditional Chinese.

**Live site:** [https://lilikevin.github.io/muse-starter-skills/](https://lilikevin.github.io/muse-starter-skills/) · **Repository:** [github.com/lilikevin/muse-starter-skills](https://github.com/lilikevin/muse-starter-skills)

> GitHub Pages must be enabled for the repository before the live-site address serves the site. Choose **Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save**. GitHub Pages will publish the English homepage and the Traditional Chinese page under `/zh/`.

## What the guide covers

- A plain-language explanation of what a Muse skill does, and the difference between **Ready** and **Adapted** skills.
- A 16-item starter list, with `memory-curator` first.
- A seven-day plan that begins with `memory-curator` on Day 1.
- Grouped skill descriptions and a short example prompt for each skill, including five additions: `calendar-guardian`, `email-triage`, `pdf-pro`, `meal-plan-generator`, and `travel-day-planner`.
- The optional builder track for software and automation work.
- A five-step review process for importing skills, plus a starter checklist.
- A new-user invitation: code `DMGYCU`, one billion Muse tokens for each side, redeemed in Settings within 48 hours of joining.

The guide's content is based on the [Muse starter skills guide PDF](https://muse.ai/files/1480741998447147/1529537885766266/kg9fsxll5jwvzliwhpmu8ufc/muse-starter-skills-guide.pdf), with the updates described above. Public pages should contain no personal data, account numbers, or private details.

## Languages

- English: [`index.html`](index.html)
- 繁體中文: [`zh/index.html`](zh/index.html)

The language links in the page header connect the two versions. When changing a skill or plan, update both pages so that their content and order remain aligned. Keep skill identifiers, invite-code terms, and practical safety instructions consistent across languages.

## Repository layout

```text
.
├── index.html       # English, responsive single-page site
├── README.md        # Project guide in English and Traditional Chinese
└── zh/
    └── index.html   # Traditional Chinese version
```

The site is static HTML and CSS. It has no build step, external JavaScript dependency, server, or required image assets.

## Preview locally

Open `index.html` in a browser, or start a simple local web server from the repository root:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/` for English or `http://localhost:8000/zh/` for Traditional Chinese.

## Publish with GitHub Pages

The repository's default publishing source is the root of the `main` branch. To enable or check publishing:

1. Open the repository's **Settings** tab.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then save.
5. Wait for the Pages deployment to finish. GitHub displays the published address on the Pages settings screen.

For this repository, the expected address is `https://lilikevin.github.io/muse-starter-skills/`. The Chinese page is at `https://lilikevin.github.io/muse-starter-skills/zh/`.

## Update the guide

1. Edit the relevant HTML page or pages. Keep the layout responsive and retain semantic headings and links.
2. Keep starter-list numbering, Day 1, skill details, and translated content in sync.
3. Check that the invite code, reward, and 48-hour redemption window are stated correctly.
4. Preview both language routes on desktop and a narrow mobile viewport.
5. Commit the changes to `main`. GitHub Pages republishes from the configured branch.

Before publishing, scan the changed content for personal data, account numbers, and private details. Only publish material intended for a public guide.

---

# Muse 新手技能指南

這是一份供新 Muse 使用者分享的入門指南。網站介紹可重複使用的技能、實用的七日採用計畫、依任務分類的技能範例，以及安全檢查匯入技能的五步驟方法。網站提供英文和繁體中文版本。

**網站網址：**[https://lilikevin.github.io/muse-starter-skills/](https://lilikevin.github.io/muse-starter-skills/) · **Repository：**[github.com/lilikevin/muse-starter-skills](https://github.com/lilikevin/muse-starter-skills)

> 必須先為 repository 啟用 GitHub Pages，網站網址才會提供頁面。請到 **Settings → Pages → Deploy from a branch**，選擇 `main` 和 `/(root)`，再按 Save。GitHub Pages 會發布英文首頁及 `/zh/` 繁體中文版。

## 指南內容

- 用淺白文字說明 Muse skill 的作用，以及 **Ready** 和 **Adapted** 的差異。
- 16 項 Starter 技能清單，`memory-curator` 排第一。
- 七日入門計畫，Day 1 從 `memory-curator` 開始。
- 按用途分組的技能介紹和短範例提示詞，並加入五項技能：`calendar-guardian`、`email-triage`、`pdf-pro`、`meal-plan-generator` 和 `travel-day-planner`。
- 適合軟體及自動化建置工作的選讀 Builder track。
- 安全匯入技能的五步驟方法，以及新手檢查清單。
- 新使用者邀請資訊：邀請碼 `DMGYCU`；雙方各得 10 億 Muse tokens；加入後 48 小時內到 Settings 兌換。

指南以 [Muse starter skills guide PDF](https://muse.ai/files/1480741998447147/1529537885766266/kg9fsxll5jwvzliwhpmu8ufc/muse-starter-skills-guide.pdf) 為內容來源，並套用上述更新。公開頁面不得包含個人資料、帳號編號或私人細節。

## 語言版本

- 英文：[`index.html`](index.html)
- 繁體中文：[`zh/index.html`](zh/index.html)

頁面頂端的語言連結可切換版本。更新技能或計畫時，請同步修改兩個頁面，讓內容與排序保持一致。不同語言版本的技能識別名稱、邀請條件及安全指引也應相符。

## Repository 結構

```text
.
├── index.html       # 英文響應式單頁網站
├── README.md        # 中英雙語專案說明
└── zh/
    └── index.html   # 繁體中文版
```

網站使用靜態 HTML 和 CSS，沒有建置步驟、外部 JavaScript 相依套件、伺服器或必需圖片素材。

## 本機預覽

可直接用瀏覽器開啟 `index.html`，或在 repository 根目錄啟動簡易網頁伺服器：

```sh
python3 -m http.server 8000
```

接著瀏覽 `http://localhost:8000/` 查看英文版，或瀏覽 `http://localhost:8000/zh/` 查看繁體中文版。

## 使用 GitHub Pages 發布

repository 預設使用 `main` 分支根目錄作為發布來源。啟用或檢查網站發布設定：

1. 開啟 repository 的 **Settings**。
2. 在側欄選擇 **Pages**。
3. 在 **Build and deployment** 選擇 **Deploy from a branch**。
4. 選擇 `main` 分支及 `/(root)` 資料夾，然後儲存。
5. 等待 Pages 部署完成。GitHub 會在 Pages 設定頁顯示網站網址。

此 repository 預期的網址是 `https://lilikevin.github.io/muse-starter-skills/`。繁體中文版位於 `https://lilikevin.github.io/muse-starter-skills/zh/`。

## 更新指南

1. 編輯相關 HTML 頁面。保留響應式排版、語意化標題及連結。
2. 同步檢查 Starter 清單編號、Day 1、技能詳情和翻譯內容。
3. 確認邀請碼、獎勵及 48 小時兌換期限正確。
4. 在桌面及窄版手機畫面預覽兩種語言。
5. 將修改提交至 `main`。GitHub Pages 會從已設定的分支重新發布。

發布前請檢查更改內容，確認沒有個人資料、帳號編號或私人細節。只發布適合公開分享的資料。
