<p align="center">
  <img src="assets/icon.svg" width="128" height="128" alt="GitHub Repo Landing Page Skill 圖示">
</p>

<h1 align="center">GitHub Repo Landing Page Skill</h1>

<p align="center">
  <b>給 AI 助理一個 GitHub 網址,拿回一個可以直接上線的登陸頁。</b><br>
  放進一份 <code>SKILL.md</code>,產出一個雙語(繁體中文 / English)的 <code>index.html</code>。不需建置流程,也不需 npm install。
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-7cc4ff?style=flat-square" alt="授權:MIT"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/format-SKILL.md-b79cff?style=flat-square" alt="格式:SKILL.md"></a>
  <img src="https://img.shields.io/badge/works_with-Claude_Code_%C2%B7_Grok_CLI-262c3a?style=flat-square" alt="支援 Claude Code 與 Grok CLI">
  <img src="https://img.shields.io/badge/output-single_HTML_file-262c3a?style=flat-square" alt="產出:單一 HTML 檔">
</p>

<p align="center">
  <a href="https://malilion.github.io/github-repo-landing-page-skill/"><img src="https://img.shields.io/badge/See_the_live_demos-7cc4ff?style=for-the-badge" alt="看線上示範"></a>
  <a href="#快速開始"><img src="https://img.shields.io/badge/Quick_start-b79cff?style=for-the-badge" alt="快速開始"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Read_SKILL.md-262c3a?style=for-the-badge" alt="閱讀 SKILL.md"></a>
</p>

<p align="center">
  <a href="README.md">English</a> | 繁體中文
</p>

<br>

<p align="center">
  <img src="assets/demo.gif" alt="示範:Claude Code 搭配本 skill 為 malilion/BlockUI 產生的 Block UI 登陸頁:語言切換、主題實驗室、畫面、元件篩選與安裝分頁" width="880">
</p>

<p align="center"><sub>由 Claude Code 搭配本 skill 為 <a href="https://github.com/malilion/BlockUI">malilion/BlockUI</a>(Apache-2.0)產生:繁體中文 / English 切換、可互動的主題實驗室、畫面分頁、元件篩選與安裝分頁。<a href="https://malilion.github.io/github-repo-landing-page-skill/demo/blockui/">開啟頁面</a>。</sub></p>

<br>

<table align="center">
  <tr>
    <td align="center" width="180"><h2>1</h2><sub>個 HTML 檔產出</sub></td>
    <td align="center" width="180"><h2>0</h2><sub>個建置步驟</sub></td>
    <td align="center" width="180"><h2>2</h2><sub>種語言即時切換</sub></td>
    <td align="center" width="180"><h2>5</h2><sub>個線上示範</sub></td>
  </tr>
</table>

## 為什麼用這個 skill

一個標準 `SKILL.md` 格式的 Agent Skill,任何支援 skill 的 AI 程式助理都能用(例如 Claude Code、Grok CLI)。它會把 GitHub 儲存庫網址或 `README.md` 轉換成可直接上線的登陸頁,原封不動就能部署到 GitHub Pages。

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>📄 單一檔案、只用 CDN</h3>
      所有內容都在一個 <code>index.html</code>。Tailwind CSS、Google Fonts(含 Noto TC 繁中字型)、Lucide Icons 皆走 CDN,固定版本並在可行處加 SRI。
    </td>
    <td width="33%" valign="top">
      <h3>🎨 依專案調整風格</h3>
      依專案性質選擇合適的視覺方向:CLI/DevOps、AI/SaaS、設計工具或消費/遊戲。
    </td>
    <td width="33%" valign="top">
      <h3>🌐 即時雙語切換</h3>
      以前端 <code>data-i18n</code> 字典切換 繁體中文 / English,無需重新載入。
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🖼️ 不會破圖</h3>
      repo 有真實截圖就優先使用,複製到頁面旁、不盜連上游網址,驗收前確認每張圖都已載入;沒有才用 Tailwind 擬真介面與 SVG。
    </td>
    <td width="33%" valign="top">
      <h3>🔍 不編造內容</h3>
      內容只取自 repo,優先使用本機檔案。不捏造 badge、數字或引言。
    </td>
    <td width="33%" valign="top">
      <h3>🧩 區塊一應俱全</h3>
      SEO/Open Graph meta、置頂導覽列、Hero、視覺展示、功能網格、含複製按鈕的多平台安裝分頁、FAQ 手風琴、頁尾。
    </td>
  </tr>
</table>

> [!TIP]
> **搭配設計 skill 使用。** SKILL.md §6 說明如何與通用的 landing page 設計 skill 搭配:衝突時的優先順序、以產品本身為主的 hero 視覺、不寫關於原始素材的後設文字、依圖片實際內容寫 alt。

## 用這個 skill 做出來的頁面

以下每個頁面都由真實的 GitHub 專案產生。完整列表請見[示範入口](https://malilion.github.io/github-repo-landing-page-skill/)。

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://malilion.github.io/github-repo-landing-page-skill/demo/"><img src="portal/thinkrail.webp" alt="ThinkRail 登陸頁"></a><br>
      <b><a href="https://malilion.github.io/github-repo-landing-page-skill/demo/">ThinkRail</a></b><br>
      <sub><a href="https://github.com/JetBrains/thinkrail">JetBrains/thinkrail</a> · Apache-2.0 · Grok CLI</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://malilion.github.io/github-repo-landing-page-skill/demo/magicui/"><img src="portal/magicui.webp" alt="Magic UI 登陸頁"></a><br>
      <b><a href="https://malilion.github.io/github-repo-landing-page-skill/demo/magicui/">Magic UI</a></b><br>
      <sub><a href="https://github.com/magicuidesign/magicui">magicuidesign/magicui</a> · MIT · Grok CLI</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://malilion.github.io/github-repo-landing-page-skill/demo/magicui-v2/"><img src="portal/magicui-v2.webp" alt="Magic UI v2 登陸頁"></a><br>
      <b><a href="https://malilion.github.io/github-repo-landing-page-skill/demo/magicui-v2/">Magic UI v2</a></b> <sub>對照組</sub><br>
      <sub>同一個 repo,以本 skill 搭配 <a href="https://github.com/elayadesign/ai-design-skills">ai-design-skills</a> 的 landing-page-design skill(MIT)產生</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://malilion.github.io/github-repo-landing-page-skill/demo/assistant-ui/"><img src="portal/assistant-ui.webp" alt="assistant-ui 登陸頁"></a><br>
      <b><a href="https://malilion.github.io/github-repo-landing-page-skill/demo/assistant-ui/">assistant-ui</a></b><br>
      <sub><a href="https://github.com/assistant-ui/assistant-ui">assistant-ui/assistant-ui</a> · MIT · Grok CLI</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://malilion.github.io/github-repo-landing-page-skill/demo/agenui/"><img src="portal/agenui.webp" alt="AGenUI 登陸頁"></a><br>
      <b><a href="https://malilion.github.io/github-repo-landing-page-skill/demo/agenui/">AGenUI</a></b><br>
      <sub><a href="https://github.com/AGenUI/AGenUI">AGenUI/AGenUI</a> · Apache-2.0 · Grok CLI</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://malilion.github.io/github-repo-landing-page-skill/demo/blockui/"><img src="portal/blockui.webp" alt="Block UI 登陸頁"></a><br>
      <b><a href="https://malilion.github.io/github-repo-landing-page-skill/demo/blockui/">Block UI</a></b><br>
      <sub><a href="https://github.com/malilion/BlockUI">malilion/BlockUI</a> · Apache-2.0 · Claude Code</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="middle" align="center">
      <h3>➕ 下一個換你</h3>
      <sub>用這個 skill 做出頁面了嗎?<br><a href="#加入你的示範">加入作品牆</a></sub>
    </td>
  </tr>
</table>

## 快速開始

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>① 安裝</h3>
      將本 repo(或只放 <code>SKILL.md</code>)放進你所用工具的 skill 資料夾,工具才能自動發現。
    </td>
    <td width="33%" valign="top">
      <h3>② 指定專案</h3>
      提供本機 clone、GitHub 網址(例如 <code>https://github.com/owner/repo</code>)或貼上其 README。
    </td>
    <td width="33%" valign="top">
      <h3>③ 上線</h3>
      它會輸出 <code>landing/index.html</code>(不會覆蓋既有的 <code>index.html</code>)並執行驗證清單。可直接開啟,或部署到 GitHub Pages。
    </td>
  </tr>
</table>

Claude Code 的 skill 資料夾:

```bash
git clone https://github.com/malilion/github-repo-landing-page-skill .claude/skills/github-repo-landing-page
```

Grok CLI 請改用 `.grok/skills/github-repo-landing-page/`。接著對 AI 助理說:

```text
幫 https://github.com/owner/repo 做一個登陸頁
```

<details>
<summary><b>用 Grok CLI 進行 headless 執行</b></summary>

<br>

建議設定(不開 shell 工具,寫入限制在 `landing/`):

```bash
grok --prompt-file prompt.md --cwd <repo> --trust --permission-mode dontAsk \
  --tools read_file,list_dir,grep,write,search_replace,todo_write \
  --allow 'Write(<repo>/landing/**)' --allow 'Edit(<repo>/landing/**)' \
  --deny 'Read(~/.grok/**)' --deny 'Write(~/**)' --deny 'Edit(~/**)' \
  --disable-web-search --max-turns 30
```

- `dontAsk` 模式下,任何未預先核准的工具呼叫都會取消整個 turn(`stopReason: cancelled`)。把 `--tools` 限縮為檔案類工具,並只允許寫入 `<repo>/landing/**`,就能順利跑完。
- `--permission-mode acceptEdits` 不允許 shell 指令(只會自動核准檔案編輯),所以無法解決這個問題。
- shell 白名單在實測中行不通:複合指令(`&&`、`;`、`||`、重導向)會逐段檢查,兩次執行都在數秒內被取消。
- Headless 需要加 `--trust`,`.grok/skills/` 裡的專案 skill 才會被發現。這是隱藏旗標,會寫入 `~/.grok/trusted_folders.toml`;若不想讓該資料夾持續受信任,請事後移除該筆。
- 沒有 shell 時,agent 無法自行跑瀏覽器檢查,請事後自行驗證(例如用 Playwright)。

</details>

## 實測:Grok CLI

2026-10-29 使用 Grok CLI 1.0.62,依上述 headless 設定對 [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail)(GitHub Trending 專案,Apache-2.0)實測一次:

<table>
  <tr>
    <td align="center" width="180"><h3><code>end_turn</code></h3><sub>結束原因</sub></td>
    <td align="center" width="180"><h3>約 29 分鐘</h3><sub>耗時</sub></td>
    <td align="center" width="180"><h3>18</h3><sub>回合數</sub></td>
    <td align="center" width="180"><h3>約 US$0.58</h3><sub>費用</sub></td>
  </tr>
</table>

以上僅為單次執行的數字,會因模型與 repo 而異。事後以 Playwright 驗證:

- ✅ 使用 repo 的真實截圖,沒有編造 badge。
- ✅ 無 console 錯誤。
- ✅ 390px 寬度下沒有橫向溢出。
- ✅ 繁體中文 / English 切換正常。

## 加入你的示範

[示範入口](https://malilion.github.io/github-repo-landing-page-skill/)為自動產生:只要在 `demo/<名稱>/index.html` 放入頁面並 push,GitHub Action 就會加入對應卡片。示範頁可選用的 `<meta>`:`portal-name`、`portal-order`、`upstream-repo`、`upstream-license`、`description:zh-TW`。縮圖可選:`portal/<名稱>.webp`。

<details>
<summary><b>檔案說明</b></summary>

<br>

| 檔案 | 說明 |
| --- | --- |
| `SKILL.md` | Skill 定義(規則、區塊清單、工作流程、HTML 範本) |
| `README.md` | 英文說明 |
| `README.zh-TW.md` | 繁體中文說明 |
| `assets/icon.svg` | 專案圖示 |
| `assets/demo.gif` | 上方的示範動畫(Block UI 示範頁) |
| `index.html` | 示範入口頁(所有示範頁的集中列表),作為 GitHub Pages 首頁 |
| `portal/*.webp` | 入口頁與本 README 使用的縮圖 |
| `portal/template.html` | 入口頁的 HTML 範本 |
| `scripts/build-portal.mjs` | 由 `demo/**/index.html` 產生 `index.html`(純 Node,無相依套件) |
| `.github/workflows/build-portal.yml` | 當 `demo/**`、`portal/**` 或腳本變動時,自動重新產生 `index.html` 的 GitHub Action |
| `demo/index.html` | JetBrains/thinkrail 的示範頁 |
| `demo/assistant-ui/index.html` | assistant-ui/assistant-ui 的示範頁 |
| `demo/magicui/index.html` | magicuidesign/magicui 的示範頁 |
| `demo/magicui-v2/` | magicuidesign/magicui 的對照示範(本 skill + ai-design-skills),含自架 `assets/` 與記錄假設與衝突取捨的 `NOTES.md` |
| `demo/agenui/index.html` | AGenUI/AGenUI 的示範頁 |
| `demo/blockui/` | malilion/BlockUI 的示範頁,含自架 `assets/` 與可互動的主題實驗室 |

</details>

---

<p align="center">
  <img src="assets/icon.svg" width="40" height="40" alt=""><br>
  <sub>MIT 授權 · 示範頁的內容皆來自各自的上游專案;授權標示以各專案為準。</sub>
</p>
