# 企業 AI 服務報價計算器

企業 AI 課程與顧問服務的報價工具，支援課程／顧問費用、折扣、稅額、內部成本與毛利試算，以及客戶版 PDF 列印、CSV 匯出、JSON 設定儲存與載入。

純 HTML、CSS、JavaScript，無須安裝套件或執行建置指令，可直接部署到 GitHub Pages。

## 檔案

```text
.
├── index.html                         # 網站首頁，包含樣式與計算程式
├── .nojekyll                          # 直接提供靜態檔案
├── .gitignore                         # 排除本機產物與報價匯出檔
├── .github/workflows/deploy-pages.yml  # GitHub Pages 自動部署
└── README.md                          # 使用與部署說明
```

原始的 `ai_service_quote_calculator.html` 已改名為 `index.html`，內容與功能保持一致。之後修改 `index.html` 即可更新網站。

## 部署到 GitHub Pages

1. 在 GitHub 建立空的儲存庫，例如 `ai-quote-calculator`，預設分支使用 `main`。若使用 GitHub Free，請選擇 Public；私人儲存庫的 Pages 支援取決於帳號方案。
2. 將上述所有檔案上傳到儲存庫根目錄，保留 `.github/workflows/deploy-pages.yml` 的目錄結構。請勿將整個「報價計算器」資料夾再包成一層上傳。
3. 到儲存庫 **Settings → Pages → Build and deployment → Source**，選擇 **GitHub Actions**。
4. 到 **Actions → Deploy calculator to GitHub Pages → Run workflow**，選擇 `main` 並執行。之後每次推送到 `main` 都會自動部署。
5. 等待工作流程成功後，從 **Settings → Pages** 或該次執行的部署結果開啟網址。一般專案網址為 `https://你的帳號.github.io/儲存庫名稱/`。

若初次上傳自動觸發的工作流程因尚未啟用 Pages 而失敗，完成第 3 步後重新執行即可。若看不到 Actions，請檢查儲存庫 **Settings → Actions → General** 是否允許 GitHub Actions。若使用不同的預設分支，請同步修改部署檔中的 `branches: [main]`。

macOS Finder 預設隱藏點開頭的檔案，可按 `Command + Shift + .` 顯示 `.github`、`.gitignore` 與 `.nojekyll`。使用網頁上傳時，請確認這些檔案也已上傳。

### 使用 Git 上傳

在此專案資料夾開啟終端機，將下方遠端網址換成自己的儲存庫網址後執行。以下指令適用於新建的空儲存庫：

```sh
git init -b main
git add index.html README.md .gitignore .nojekyll .github/workflows/deploy-pages.yml
git commit -m "Add quote calculator and GitHub Pages deployment"
git remote add origin https://github.com/YOUR_ACCOUNT/YOUR_REPOSITORY.git
git push -u origin main
```

上傳後仍需完成 **Settings → Pages → Source → GitHub Actions** 的設定。

部署流程只會發布 `index.html` 與 `.nojekyll`。未來若新增獨立的 CSS、JavaScript 或圖片，需同步修改部署檔中的 `cp` 指令，將那些資源複製到 `_site/`。

## 本機使用

直接用瀏覽器開啟 `index.html` 即可離線使用。也可以在此資料夾執行：

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

接著開啟 `http://127.0.0.1:8000`。按 `Ctrl+C` 停止伺服器。

## 資料與使用方式

- 輸入資料與計算均在瀏覽器中處理；目前程式不會將報價內容傳送到伺服器。
- 頁面重新整理或關閉後不會自動保留輸入，請使用「儲存試算設定至本機檔案」，下次再載入 JSON。
- 客戶版列印與 CSV 不包含內部成本、毛利。列印時可在瀏覽器列印視窗選擇「另存為 PDF」。
- 設定 JSON 包含內部成本，請保存在本機；`.gitignore` 已排除工具預設命名的匯出檔。
- 「隱藏內部成本」只切換畫面顯示，不提供權限控管。GitHub Pages 網頁及其程式碼可被訪客讀取，請勿將真實客戶資料、機密定價或憑證寫入網站原始碼。
- 預設價格為示範值，請依實際服務與交易條件調整。

## 官方部署文件

[GitHub Pages 自訂工作流程](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
