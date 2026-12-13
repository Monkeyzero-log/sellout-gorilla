# Sellout Gorilla

Broke Gorilla Art. The only purpose is to make money.

**網站：<https://monkeyzero-log.github.io/sellout-gorilla/>**

日常上傳交給機器人，規則在 [BOT.md](BOT.md)。

## 自己用電腦上傳

1. 圖片放進 `images/`（建議先縮到約 1600px 寬的 WebP）
2. 在 `works.js` 的 `[ ]` 裡加一筆，格式寫在檔案開頭：

   ```js
   { type: "Q版單人", img: "q-single-01.webp", tags: "女 · 成人 · 日常服" },
   ```

3. 新的類型加在 `types.js`；題材舒適表和服飾加在 `comfort.js`
4. 上傳：

   ```powershell
   git add .
   git commit -m "加了一幅 Q版單人"
   git pull --no-rebase --no-edit
   git push
   ```

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 頁面、樣式和程式 |
| `types.js` | 類型：編號、名字、等級 |
| `works.js` | 每一幅：成稿、過程圖、題材、備註 |
| `comfort.js` | 題材舒適表和服飾 |
| `images/` | 圖片 |

等級：3 ◎ 舒適圈、2 ○ 已開發、1 △ 開發中、0 ✕ 還不行。
