# 採用指南：把 peerhost 接進一款遊戲

給**要採用 peerhost 的遊戲**看（例如 king-of-tokyo、之後的新遊戲）。設計理由在 [`adr/`](adr/README.md)。
目前的程式還在 [survive-the-island](https://github.com/mangreen/survive-the-island) 的 `packages/peerhost`（穩定後才抽到這個 repo），所以下面的路徑以那邊為準。

## 先判斷你的遊戲屬於哪一種

| 你的遊戲 | 用哪一層 |
| --- | --- |
| 回合制，房間 = 規則引擎、每步推畫面 | 輪替制套件（`createHost`／`createGuest`，開箱即用） |
| 有自己的協定與房間邏輯（例如 king-of-tokyo） | 只用連線層，訊息當不透明的 JSON，自己的 schema 不用改 |
| 即時、同時行動（射擊、賽車、搜打撤） | 目前不適合；路線見 ADR-0002 |

## 採用的步驟

1. **確認遊戲碼不被 peerhost 規定長相**：peerhost 不 import 任何遊戲的程式；遊戲只透過介面接進去（ADR-0001）。
2. **連線層接法**：把 Gateway 的握手、憑證、重連、限流、中繼客戶端的 import 換成 peerhost 的連線層；你的 `ToHost`／`ToClient` 訊息照舊，當作不透明內容傳。
3. **版本**：連線時比對協定版本，版本不合會有明確的拒絕原因；你的遊戲協定改版時記得升版本。peerhost 自己的發行版本與釘版本的寫法見 [ADR-0007](adr/0007-versioning-and-distribution.md)（搬出 repo 之前不打 tag）。
4. **選用功能**：心跳與閒置偵測、玩家自我介紹（暱稱）都是選用，不給就沒有。
5. **中繼**：`apps/relay`，用 `GAME`＋`ORIGINS` 設定你的遊戲代號與網頁來源；部署與授權見 [ADR-0003](adr/0003-relay-hosting-and-authorization.md)。
6. **驗證**：跑你自己的測試；peerhost 內的玩具遊戲測試示範了只用連線層的做法。

## king-of-tokyo 的接入評估

以下只讀了它的公開介面與規模，**沒有實際跑過或接上**，所以「最少改動」目前是評估，不是保證。

- 它的 `GameHost` 一整包：Gateway（握手、工作階段憑證、限流、閒置踢除）、RoomManager（房號、大廳、聊天）、Room（遊戲、計時、離線代打）、Publisher（推送快照與更新）。同一份程式可跑在 Node 或瀏覽器 Worker。訊息用它自己的 zod 協定，推送的是快照與更新，不是「每步完整畫面」。
- **可以共用的是連線層**：中繼、WebRTC 直連、房主轉移、Gateway 的握手／憑證／限流。**遊戲層**（Room、大廳、卡牌、聊天、計時）是它自己的，peerhost 不該規定長相。
- 預期改動集中在 import 路徑與組裝，Room 本身不動。要用它的真實程式做一次接入試驗（spike）才算驗證；試驗放在它的分支，不動它的 main。
- 已知風險：房主瀏覽器分頁在背景會被節流（桌面 Chrome 對只走 WebSocket 的分頁強力節流，手機更不可靠）；對策是 Wake Lock 與計畫性交接，**要真機實測**。信任等級是朋友之間：房主持有完整狀態。

## 試驗結果（2026-12-09）

讀過 king-of-tokyo 的真實程式後，**上面「預期改動集中在 import 路徑」不成立**：它的連線層（WebRTC 直連、停泊、後備接手與計畫性交接、複本同步，M5–M10）比 peerhost 目前的連線層完整，現在換上會讓功能倒退。完整對照在 king-of-tokyo 的 [ADR-0008](https://github.com/mangreen/king-of-tokyo/blob/docs/peerhost-adoption-eval/docs/adr/0008-peerhost-adoption-evaluation.md)（合併進 main 前在該分支）。

決定（使用者）：先寫評估，**peerhost 補齊 WebRTC、停泊、後備接手後再換**；最終所有部署在 GitHub Pages 的遊戲連向同一個中繼（見 [ADR-0003](adr/0003-relay-hosting-and-authorization.md) 的「共用一個、各遊戲獨立設定」）。

## 試驗要留下的紀錄

接入試驗請把結果寫在 king-of-tokyo 的 `docs/adr/`（它採用 peerhost 的決定與改動範圍），並在這裡的 README 或 ADR 加一行連結，讓兩邊的對話與人都找得到。
