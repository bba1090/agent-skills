---
name: reveal-presentation
description: 使用 Reveal.js 製作、修改、驗證可部署的 HTML 互動式簡報、企業教育訓練教材、人資制度宣導、操作教學、數據報告與互動測驗。當使用者明確要求 Reveal.js、網頁簡報、互動式教材或指定本技能時使用；不要自行將普通 PPTX 需求改成網頁。
---

# Reveal.js 互動式簡報製作技能 v1.1

## 0. 起始範本
- `assets/template.html`：單檔示範簡報（Reveal.js 6.0.2，CDN＋SRI、postMessage 加固、繁中字型設定），涵蓋左右頁、垂直子頁、Fragments、Markdown、程式碼標示、Auto-Animate、背景、燈箱留白框、講者備註。新案可複製後替換內容；仍須依第 3 節重新查核版本。
- 範本內容為通用示範文字，不含公司資料；圖片位置一律留空框，由使用者自行放圖。

## 1. 需求與適用範圍
- 先讀取專案 AGENTS.md、CLAUDE.md（如適用）、現有模板、使用者提供的資料及權限限制；優先沿用既有技術架構，不覆蓋無關檔案。
- 預設使用繁體中文（台灣用語）、16:9、可供電腦與手機瀏覽；專業術語視需要附英文。以使用者指定的語言、版面、品牌規範為準。
- 釐清對象、簡報目的、來源、機密等級、交付格式。可合理推定者直接處理並在交付時列明假設。
- HR 場景：制度宣導、管理報告、教育訓練、績效情境模擬、人力數據分析、系統操作手冊。示意資料必須明確標示，不得冒充公司正式政策。

## 2. 內容與版面
- 先規劃主線與章節，再生成投影片；水平頁面為主線，垂直頁面為延伸說明，依需要採用，不強制雙維結構。
- 每頁一個主題；標題清楚、文字精簡、具備一致留白與對比；不得以縮小字體解決所有溢出問題。
- 企業簡報使用經提供或核准的 CIS、Logo、字型；未取得時採中性專業版型，不自行捏造官方識別。
- 運用圖表、流程圖、表格、情境示例與講者備註；動畫僅在有助於理解時使用，並尊重 prefers-reduced-motion。
- 培訓教材依需求安排學習目標、案例、操作步驟、測驗及重點回顧。政策與法令資料須核對日期、來源，未確認者標示待確認。

## 3. 技術實作
- 官方來源：https://github.com/hakimel/reveal.js 與 https://revealjs.com/ 。先檢查專案現有版本；新案查核官方穩定版本、相容性與安全公告，鎖定確切版本，不使用浮動 latest。不要硬編未驗證的版本或 CDN 路徑。
- 優先採靜態 HTML/CSS/JavaScript；內容簡單時不引入後端。可依需求加入 Markdown、Notes、Fragments、Auto-Animate、Chart.js、ECharts 或 Mermaid，僅載入必要套件。
- 預設提供鍵盤、觸控、頁碼、進度與深層連結，依實際需求調整。互動元件不得攔截必要的表單鍵盤操作；圖表須在投影片顯示後正確調整尺寸。
- 互動測驗、試算及動態圖表依需求實作；不得把前端模擬當作正式評分或資料儲存。若需學習紀錄、認證、權限或資料串接，再設計後端。
- 優先使用本地鎖版資產；若使用外部 CDN，記錄來源、版本、網路依賴與必要的完整性/安全控制。需離線播放時，交付完整本地資產。
- 預設提供 PDF 列印樣式（Reveal.js 官方 print-pdf 流程），說明互動元件在 PDF 中只能呈現靜態結果；不宣稱原生支援 PPTX 匯出。

### 3.1 Reveal.js 6.x 實作要點（2026-12-04 查核，使用前仍須重查）
- 當時最新穩定版為 6.0.2（npm dist-tag latest）；6.0.2 修補 postMessage API 的跨來源 XSS，新案不得低於此版。
- 6.x 改用 Vite 建置，UMD 檔路徑與 5.x 不同：`dist/reveal.js`、`dist/reveal.css`、`dist/reset.css`、`dist/theme/*.css`、`dist/plugin/markdown.js`、`dist/plugin/highlight.js`、`dist/plugin/notes.js`、`dist/plugin/highlight/monokai.css`；全域名稱為 `Reveal`、`RevealMarkdown`、`RevealHighlight`、`RevealNotes`。
- 查版本：`npm view reveal.js version dist-tags`。
- SRI 雜湊自行計算，不抄網路上的值：`npm pack reveal.js@<版本>` → 解壓 → `openssl dgst -sha384 -binary <檔案> | openssl base64 -A`，加上 `sha384-` 前綴，搭配 `crossorigin="anonymous"`。CDN 用 `https://cdn.jsdelivr.net/npm/reveal.js@<確切版本>/dist/...`。
- 驗證 SRI：把 CDN 網址換成本機解壓路徑，用本機伺服器＋Playwright 開啟；integrity 不符時瀏覽器會擋檔並出現主控台錯誤。
- 中文字型：主題預設為英文字型，需覆寫 `--r-main-font`、`--r-heading-font`（例如 "Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui），並設 `--r-heading-text-transform:none`。
- 深色背景頁上的 `<kbd>` 等元件須另設文字色，避免繼承淺色字而看不見。
- 燈箱（5.2+）：在 `<img>` 或元素加 `data-preview-image`／`data-preview-video`／`data-preview-link`。

### 3.2 部署環境限制
- 講者畫面（按 S）以 `window.open` 開新視窗，並用 `?receiver` iframe 預覽；需以同一來源的網頁伺服器開啟（本機 `npx serve`、Cloudflare Pages 等）。`file://` 與沙箱化的預覽環境（如 claude.ai 私人網頁）通常無法使用，交付時須說明。
- claude.ai 私人網頁（artifact）只允許從 cdn.jsdelivr.net/npm、cdnjs、unpkg 等白名單載入腳本，圖片只能用 data: URI，彈出視窗與下載會被擋；Reveal 的 `#/1/2` hash 路由會與外層衝突，該環境設 `hash: false`。

## 4. 安全與隱私
- 遵守專案既有資安規範、最小權限、資料最小化。不得將員工個資、薪資明細、憑證、API key 或其他秘密寫入前端、公開資產或版本庫。
- 不使用真實敏感資料作範例；採虛構或核准去識別資料。不可把私人 GitHub 儲存庫等同網站存取保護。
- 使用安全 DOM API 或適當清理不可信 HTML，避免 eval、任意腳本與不必要外部 iframe；依部署架構設置適當 CSP、權限及安全標頭。
- 涉及機密內容，需伺服器端授權並保護所有相關資產，不以隱藏連結或前端密碼作為唯一防護。
- postMessage API 預設開啟且不檢查來源，會讓任何嵌入本簡報的網站操控翻頁。除非需求明確要用，只在講者畫面預覽框內開啟：
  ```js
  const isSpeakerPreview = (() => {
    if (!/receiver/i.test(location.search)) return false;
    if (window.self === window.top) return false;
    try { return window.parent.location.origin === location.origin; } catch (e) { return false; }
  })();
  Reveal.initialize({ postMessage: isSpeakerPreview, postMessageEvents: false, /* ... */ });
  ```
  驗收時以另一來源頁面用 iframe 嵌入，送出 `{"method":"slide","args":[5]}`，確認不會換頁。
- 檢查依賴套件、授權及已知漏洞；可用 npm audit 等工具時執行並報告結果，不宣稱絕對安全。
- 未經使用者授權不得發布、部署、修改外部服務設定、提交或推送程式碼；僅準備所需檔案與部署指引。

## 5. 驗收與交付
- 實際執行可用的建置、語法與瀏覽器測試；檢查桌面 16:9、手機直橫向、鍵盤觸控、所有投影片及垂直導航、互動計算、測驗回饋、圖表、失效連結、主控台錯誤與 PDF 列印。
- 有瀏覽器自動化時，使用 Playwright 或既有測試工具檢查溢出、關鍵互動及截圖；無環境時明列未測項目，不得虛稱通過。
- 交付 index.html、必要的 assets/CSS/JS、套件鎖定檔（如適用）、README（啟動、離線限制、部署、PDF 匯出及維護），以及變更摘要、實測結果與待確認事項。
- 檔名以清楚繁體中文呈現使用者可見的下載檔案；程式入口及技能路徑保留技術相容名稱。

## 官方參考
- https://revealjs.com/installation/
- https://revealjs.com/markdown/
- https://revealjs.com/auto-animate/
- https://revealjs.com/pdf-export/
- https://github.com/hakimel/reveal.js
