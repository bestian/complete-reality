# 流水全真 — 以佛煉心、以儒應世、以道護體

**Liushui · Complete Reality**  
*Refine the Heart with Buddhism, Engage the World with Confucianism,*  
*Nurture the Body with Taoism*

## 專案簡介

本專案以 Cloudflare Workers 為執行環境，
採用 Hono 建立伺服端路由與 API，並用 Vue 3 提供頁面渲染。

渲染策略同時支援：

- Vue Prerender（預渲染靜態頁）
- Vue SSR（伺服端動態渲染）

這種組合可兼顧：

- 首屏與回應速度
- SEO 與社群分享預覽（Social Preview）
- 邊緣節點部署效率

## 技術堆疊

- Runtime：Cloudflare Workers
- Server Framework：Hono
- View Layer：Vue 3
- Rendering：Prerender + SSR
- Language：TypeScript
- Tooling：Vite + Wrangler

## 開發指令

本機開發使用 Node.js **24.22.1 以上**；`.nvmrc` 固定使用 24.22.1，
`package.json` 的 `engines.node` 宣告最低版本。

若使用 nvm，先在專案目錄安裝並切換版本：

```bash
nvm install
nvm use
```

### 安裝套件

```bash
npm install
```

### 啟動本機開發

```bash
npm run dev
```

### 預渲染靜態頁面

```bash
npm run prerender
```

預渲染會先將 `public/` 遞迴合併至 `www/`，再產生文章與分類頁面。
文章圖片放在 `public/images/`，音檔放在 `public/audio/`，
內文分別以 `/images/<檔名>`、`/audio/<檔名>` 嵌入；建置後保留對應的 `www/` 資產與預渲染頁面。
列印文章時隱藏音訊播放器，螢幕閱讀時仍可正常播放。
〈吟詩〉收錄於「隨筆雜感」，包含國語、河洛語吟詠音檔；音訊嵌入格式可參考 `www/articles_real/唱歌.md`，詩詞換行使用 Markdown 行尾兩個空白。
〈到彼岸，就是回家—如何離一切諸相〉收錄於「掛單文集」，作者為唐宗浩，日期為 2026.12.16，原文位於 `www/articles_real/到彼岸，就是回家—如何離一切諸相.md`。
〈去彼取此，回歸真全〉收錄於「掛單文集」，作者為唐宗浩，日期為 2026.12.24，原文位於 `www/articles_real/去彼取此，回歸真全.md`。

### 建置

```bash
npm run build
```

### 相依套件安全檢查

```bash
npm audit
```

Vite、Wrangler 與 Cloudflare Vite plugin 雖屬開發相依套件，
其漏洞仍可能影響開發機與 CI。更新後需執行完整建置並驗證開發服務，
同時保留 `www/` 下重新產生的預渲染檔案。

目前安全修補基準為 `@cloudflare/vite-plugin` 1.72.4 與 Wrangler 4.177.0，
由上游相依鏈帶入已修補的 `ws` 8.23.1 與 `semver` 7.8.6。
請保留 `package-lock.json`，以 `npm ci` 重現已驗證的版本；
不使用 `npm audit fix --force` 跨主要版本升級，以免影響既有建置與 UI。

### 部署到 Cloudflare

```bash
npm run deploy
```

## 專案原則

- 路由與 API 集中於 Hono App，保持 server 邏輯一致
- Vue 視圖與元件獨立管理，降低耦合
- 內容穩定且重視 SEO 的頁面優先 prerender
- 動態內容與個人化頁面使用 SSR 保留彈性

## 授權

本專案採取分層授權：

- 程式碼：以 Apache License 2.0 授權，詳見 `LICENSE`。
- 文件與網站內容：以 Creative Commons Attribution-ShareAlike 4.0 International（CC BY-SA 4.0）授權分享。
- 名稱、Logo 與整體視覺識別：除非另有書面許可，保留所有權利。

## License

This project uses layered licensing:

- Code: licensed under the Apache License 2.0. See `LICENSE`.
- Documentation and website content: licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
- Name, logo, and visual identity: all rights reserved unless separately permitted in writing.
