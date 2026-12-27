# 作品集網站 / Portfolio

這是可直接部署到 GitHub Pages 的純 HTML、CSS、JavaScript 網站，不需要 Node.js 或後端。

## 第一次公開
把此資料夾內的所有檔案上傳至 GitHub repository 根目錄，Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。完成後，使用 GitHub 顯示的 Pages 網址。

## 更新作品與履歷
1. 打開 GitHub Pages 網址，在網址最後加上 ?edit=1（例如 https://你的帳號.github.io/portfolio/?edit=1）。
2. 點選網頁底部「編輯本機預覽」。選擇多張作品圖檔、修改作品名稱／分類／說明、調整順序，並輸入履歷。
3. 儲存本機預覽只會影響這部瀏覽器，不會改變公開頁面。
4. 點「下載資料檔」，把新下載的 portfolio-data.js 上傳到同一個 GitHub repository，取代舊檔案並 commit。GitHub Pages 重新部署後，外部訪客才會看到更新。
5. 最後打開不帶 ?edit=1 的公開網址，確認正式內容。

作品圖片會縮放成最長邊 1800px 的 WebP 資料，以減少網站檔案大小；大量高解析度作品可視需要改為獨立圖片資產檔。公開網站及其 GitHub repository 不應放入身分證號、家庭地址、私人電話或其他不想公開的資訊。noindex 只是請搜尋引擎不索引，並非存取控制；Git commit 歷史也可能留存已刪除的資料。
