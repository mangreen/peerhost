# peerhost

給回合制網頁遊戲用的房主權威 P2P 多人連線函式庫。

**目前狀態：程式還在 [survive-the-island](https://github.com/mangreen/survive-the-island) 的 `packages/peerhost`，穩定後才抽到這個 repo；這裡目前只有文件，還不能直接安裝使用。**

設計決策見 [`docs/adr/`](docs/adr/README.md)。部署與維護中繼伺服器見 [`docs/relay-operations.md`](docs/relay-operations.md)。

## 目標

讓遊戲只要 import 就有多人連線，不必各自重寫。

peerhost 預定負責：

- 連線：WebSocket 中繼優先，背景升級 WebRTC，失敗就留在中繼；不架 TURN
- 中繼伺服器與房號
- 房主權威、訊息重送、斷線接回、房主轉移
- 大廳座位、聊天通道、測試工具

遊戲只需要提供規則介面：開局、套用動作、依玩家過濾畫面、驗證動作、電腦出招。

## 限制

房主持有全部遊戲狀態，包含隱藏資訊。適合朋友之間遊玩，不適合公開競技。

## 時程

介面定義與程式移植會跟著第一個使用者
[survive-the-island](https://github.com/mangreen/survive-the-island) 的里程碑進行。

## 授權

[MIT](LICENSE)
