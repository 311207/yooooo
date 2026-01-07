# yooooo

這是一個簡單的「踩地雷」遊戲網頁範例。已新增 `index.html`，並透過 GitHub Actions 自動部署到 GitHub Pages（部署工作流程：`.github/workflows/deploy-pages.yml`）。

預期 Pages 網址（部署完成後）:

  https://311207.github.io/yooooo

如何在本地測試：

- 直接在檔案總管打開 `index.html`（大部分瀏覽器可直接開啟）。
- 或在專案根目錄啟動簡單伺服器：

  ```bash
  python -m http.server 8000
  # 然後開啟 http://localhost:8000/index.html
  ```

如果你希望我幫你：

- 把變更 push 到遠端（我可以嘗試，但需要有 push 權限），或
- 設定自訂網域（CNAME）並加入到 workflow，或
- 加上更完整的 CI 測試與視覺優化。

請告訴我你想要我接下來做哪一步。