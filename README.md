# 我是誰？猜人名（中文多人連線版）

一個猜人名的派對遊戲。每個人用自己的手機或電腦，輸入同一個房間代碼一起玩：

- 大家依序幫下一位出題（A → B → C → D → A），房主可以調整順序。
- 每個人都看得到別人的名字，只有自己的看不到。
- 輪到的人發問，其他人按「是／否／不可考」回答。按「我要猜」時，改成判斷猜對或猜錯。
- 依猜中的順序排名，最後公布所有人的名字。

不用帳號，也不用架伺服器。玩家之間透過公開的 MQTT 伺服器（shiftr.io、EMQX、HiveMQ，走 WebSocket）交換資料，一般網路都能連。

## 放上 GitHub Pages

1. 在 GitHub 建一個新的 repository，例如 `whoami-game`，設成 Public。
2. 把 `index.html`、`local.html`、`README.md` 上傳到 repository 的根目錄（網頁上按 **Add file → Upload files** 就行）。
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等一到兩分鐘，網址會是 `https://<你的帳號>.github.io/whoami-game/`。把這個網址傳給朋友就能玩。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 多人連線版（每人一台裝置） |
| `local.html` | 單機版（大家傳同一支手機） |

## 連線說明

- 同時連三台公開伺服器（public.cloud.shiftr.io 走 443 連接埠，broker.emqx.io、broker.hivemq.com 走 8084／8884），只要有一台連得上就能玩。
- 房主（管遊戲流程的人）如果離開，其他人的畫面會出現「由我接手當房主」，按下去就能從目前的進度繼續。
- 重新整理頁面會自動回到原本的房間。
- 公司網路如果擋掉這些伺服器，可以改用手機行動網路。
- 名字會經過公開伺服器，知道房間代碼又懂技術的人看得到，懂技術的人打開開發者工具還是看得到，所以只適合朋友之間玩。
