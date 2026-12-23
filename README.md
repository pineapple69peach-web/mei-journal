# 莓海手帳

以單一 HTML 檔案製作的繁體中文個人手帳，包含日記、經期、隨手記、觀影紀錄、深色模式、備份匯入／匯出，以及選用的 Google Drive 同步。

## 使用與資料

- 日常紀錄保存在目前瀏覽器的 `localStorage`，不會自動傳到網站伺服器。清除瀏覽器資料或更換裝置前，請先匯出備份。
- Google Drive 同步為選用功能，需自行設定 Google OAuth Client ID；同步資料保存在登入者的 Google Drive `appDataFolder`。
- 網站原始碼為公開 repository；請勿在網站中輸入不希望他人看到的內容以外的機密資料。

## 發布

此 repository 使用 GitHub Actions 發布 GitHub Pages。將變更推送至 `main` 後會自動部署；首次發布需在 repository 的 **Settings → Pages** 啟用 GitHub Actions 作為建置來源。
