# AU Business Island
靜態 Three.js 招生網站原型。無需 npm 安裝或建置。

## Vercel 部署
1. 將本資料夾內所有檔案上傳至新的 GitHub repository 根目錄。
2. 登入 Vercel，Add New > Project，匯入該 repository。
3. Framework Preset 選 Other，Root Directory 為根目錄，Build Command 留空，Output Directory 使用根目錄（.），按 Deploy。
4. 使用 Vercel 提供的網址測試手機與電腦。

本機預覽：在此資料夾執行 python -m http.server 8000，再開啟 http://localhost:8000。

## 維護
main.js 的 areas 陣列可修改景點名稱、介紹、位置及顏色。index.html 可修改標題及官網連結。Three.js 由 jsDelivr 載入，需網路及 WebGL。建築為原創簡化模型，非校園精確重建。所有招生學程、官網網址與文案應由系辦核實後正式發布。探索進度僅在當次頁面有效。不蒐集個資。
