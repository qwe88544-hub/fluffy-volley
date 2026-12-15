# 熾焰街場 BLAZE COURT（網頁版）

3D 街頭籃球網頁遊戲，單一 `index.html` + `three.min.js`，不需要安裝或編譯。

## 在電腦上直接玩（本機）
1. 把這個資料夾的檔案放在同一個地方。
2. 在這個資料夾打開終端機，執行：`python3 -m http.server 8000`
3. 瀏覽器開 http://localhost:8000

（不要直接雙擊 index.html，部分瀏覽器會擋掉本機檔案。）

## 放到 GitHub Pages（讓任何人用網址玩）
1. 打開你的倉庫 https://github.com/qwe88544-hub/fluffy-volley
2. 按 **Add file → Upload files**，把 `index.html`、`three.min.js`、`.nojekyll`、`README.md` 拖進去，按 **Commit changes**。
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**。
4. 等 1～2 分鐘，網址是 https://qwe88544-hub.github.io/fluffy-volley/

## 操作
方向鍵移動、Shift 衝刺、S 傳球／抄截、D 灌籃／投籃／蓋帽、F 大招、Esc 暫停。

## 已知限制
- 「連線 1v1」目前依賴 claude.ai 作品的即時房間功能，放到 GitHub Pages 上不能用；單人 1v1、3v3 都正常。
- 角色是程式生成的 3D 模型，尚未使用帶骨架的 GLB 角色檔。
