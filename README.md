# oa-page-template

行銷 landing page 模板。複製此 repo → 改文案 → push → 自動上架到 `orangeapple.co/campaigns/<你的 slug>`。

## 一頁式快速上手

### 1. 複製本模板建立新 repo
GitHub 點右上「Use this template」→ Create a new repository  
Repo 名稱規則：`oa-page-<你的 slug>`（例：`oa-page-summer-2026`）  
**Visibility 選 Private。**

### 2. 改 `oa.config.json`
把 `REPLACE_ME` 改成你的 slug：
```json
{
  "slug": "summer-2026",
  "title": "暑期招生 2026",
  "owner": "you@orangeapple.co",
  "path": "/campaigns/summer-2026"
}
```

### 3. 改 `index.html`
標好 `<!-- 改這裡 -->` 註解的地方依序改：頁面標題、OG 卡片、Hero 文案、特色、表單欄位。

### 4. Push 上 GitHub
```bash
git add -A && git commit -m "first content" && git push
```

### 5. 等 Cloudflare Pages 自動部署
30 秒～1 分鐘後，會在 GitHub commit 旁看到一個 ✅ + Preview URL  
點開檢查沒問題 → 完成，`orangeapple.co/campaigns/<slug>` 已上線

## 出問題了怎麼辦

去 `oa-admin.orangeapple.co`（登入後）→ 找到你的子站 → 點「Rollback」按鈕。30 秒內回到上一版。

## 不要做的事

- ❌ 不要動 `_headers` 檔
- ❌ 不要加 `<header>` / `<footer>` HTML（會由 Worker 自動注入）
- ❌ 不要把 asset 路徑寫成絕對路徑（用 `./assets/...`，不要用 `/assets/...`）
- ❌ 不要加 `<script>` 引外部 JS（GA / pixel 由共用 header 處理）

## 想加新東西不會做？

打開 Claude Code / Cursor，貼這段給它：
> 我要在 index.html 加一個「常見問題」區塊，5 個 Q&A，請幫我改完。
> 改完幫我檢查 RWD 沒爛、按鈕對比度夠不夠。
