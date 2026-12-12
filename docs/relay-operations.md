# 中繼伺服器（relay）部署與維護

peerhost 的中繼伺服器（只轉送訊息、不看遊戲內容）目前**程式碼還在 [`mangreen/survive-the-island`](https://github.com/mangreen/survive-the-island) 的 `apps/relay`**，穩定後會連同 `packages/peerhost` 搬到這個 repo。搬家之前，部署與維護文件以那邊為準：

- **[部署與維護手冊 `docs/relay-operations.md`](https://github.com/mangreen/survive-the-island/blob/main/docs/relay-operations.md)**：全部環境變數（預設值、範圍、何時調整）、`GAMES` 多款遊戲格式、在 Render 設定與重新部署的步驟、部署後怎麼確認、常見問題。
- [`apps/relay/README.md`](https://github.com/mangreen/survive-the-island/blob/main/apps/relay/README.md)：協定事件與防護機制。
- 設計理由：[ADR-0003 託管與授權](adr/0003-relay-hosting-and-authorization.md)、[ADR-0005 房主換人](adr/README.md)（鑰匙託管、`ESCROW`）。

> 上面的連結指向 survive-the-island 的 `main`；手冊在 M5 里程碑合併進 main 之前，先在分支 `m5-host-migration`。程式搬到 peerhost 時，這個檔案改成完整手冊（手冊有測試保證「中繼讀的每個環境變數都有寫」，搬家時一起搬）。

## 最少要知道的

- 中繼**沒有機密**：不需要金鑰、資料庫、磁碟；房間與託管鑰匙只在記憶體，重啟就消失。
- 正式環境至少要設：遊戲代號與允許的網頁來源（`GAME`＋`ORIGINS`，或 `GAMES`）。在 Render、Railway 這類有反向代理的平台，`TRUST_PROXY=1`（設成 0 會讓所有玩家被當成同一個 IP）。
- 房主換人（ADR-0005）要設 `ESCROW=1`，預設關閉；沒開時遊戲自動退回「等房主接回」。
- 不要在正式環境開 `ALLOW_INSECURE_ORIGINS`。
