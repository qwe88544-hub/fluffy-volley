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

## 連線 1v1（兩個人在不同電腦對戰）
1. 兩人各開遊戲網址，都進「開始比賽」→ 選角 → 組隊畫面，按「🌐 連線 1v1」。
2. 主機按「我是主機」，複製「邀請碼」傳給朋友（LINE、Discord 都可以）。
3. 朋友按「我要加入」，貼上邀請碼，按「產生回覆碼」，把回覆碼傳回給主機。
4. 主機貼上回覆碼，按「連線並開始」，雙方自動開打。主機選的場地與時間會套用到雙方。
- 這是點對點連線，不需要伺服器，只用 Google 公用 STUN；某些公司或行動網路可能連不上，換同一個 Wi‑Fi 或家用網路通常可以。
- 訪客的操作會有網路延遲的感覺。

## 已知限制
- 角色是程式生成的 3D 模型，尚未使用帶骨架的 GLB 角色檔。
