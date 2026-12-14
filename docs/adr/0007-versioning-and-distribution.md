# ADR-0007：peerhost 的版本管理與發行（只用 GitHub）

- 狀態：**已同意（2026-12-14）**。擁有者同意 1.0.0 的條件（見 §2.1），並同意**打 tag 交給 Claude**（見 §2.2）。（起因：擁有者 2026-12-13 21:42 問「peerhost 是否應該做版本管理？」，並說「應該的話就寫成 ADR」）。
- 日期：2026-12-14
- 相關：[ADR-0006](0006-evolution-and-compatibility.md)（相容原則：只加不改、能力旗標、`proto`、語意化版本、跨版本矩陣）。**本 ADR 不重複那些原則**，只補「版本怎麼發行、遊戲怎麼鎖、舊版怎麼維護、共用中繼怎麼跟上」。
- 前提：peerhost 不上 npm／pnpm registry，只在 GitHub；採用者目前都是擁有者自己的 repo（survive-the-island、king-of-tokyo，之後的遊戲）。

## 1. 要不要做：要

理由：

1. **各遊戲升級步調不同**：survive-the-island 已在用，king-of-tokyo 要等 peerhost 補齊才換，之後還有非回合制的遊戲。沒有版本，peerhost 一改，每個遊戲只能同時升或同時壞。
2. **中繼是共用的**（所有 GitHub Pages 遊戲連同一個 peerhost-relay），而遊戲端是各自釘住的舊版程式。能不能「舊遊戲照常玩」，取決於版本被明確標記，以及中繼被要求向下相容。
3. 目前程式還在 survive-the-island 的 `packages/peerhost`（單一 repo、workspace 連結），沒有這個問題；**一搬出去就會有**，所以要在搬出之前把規則定好。

## 2. 決定（建議）

### 2.1 版本號

- 語意化版本（延續 ADR-0006 §2.3）。
- **1.0.0 之前（0.x）**：次版本可以有不相容變更，但每次都要在 CHANGELOG 寫遷移說明；採用端**釘死到確切 tag**（`#v0.3.0`）。
- **1.0.0 的條件**：WebRTC、重連、房主換人齊備，**而且 king-of-tokyo 實際採用成功**。到那時才承諾 ADR-0006 的完整相容規則，採用端才改用範圍（`#semver:^1.0.0`）。
- 搬出時的第一個版本是 `v0.1.0`（等於搬出當下 survive-the-island 用的那一份）。**搬出之前不打 tag**。

### 2.2 發行

- 發行 = **annotated git tag `vX.Y.Z`** ＋ GitHub Release（內容貼 CHANGELOG 該版段落與遷移說明）。
- repo 根目錄維護 `CHANGELOG.md`（Keep a Changelog 格式；每個版本分「新增／變更／棄用／移除／修正」，不相容變更標在最前面）。
- **tag 不移動、不刪除**。發錯了就發下一個修正版（遊戲的 lockfile 已經可能指向它）。
- 發行前檢查：CI 全綠（含 ADR-0006 §2.4 的跨版本矩陣與公開介面快照）→ 更新 CHANGELOG → 打 tag → 建 Release。**打 tag 交給 Claude**（擁有者 2026-12-14 同意）：發行前檢查全部通過後，Claude 自行更新 CHANGELOG、打 tag、建 Release，並在回報中說明版本號與內容。限制：搬出程式之前不打 tag；**升主版本（x.0.0）或移除對舊 `proto` 的支援，仍要先得到擁有者同意**；遊戲端升級 PR 照各遊戲 repo 的合併規則處理。

### 2.3 遊戲怎麼用（pnpm 的 git 依賴）

```jsonc
// 0.x：釘死確切 tag
"@mangreen/peerhost": "github:mangreen/peerhost#v0.3.0"
// 1.0 之後：範圍
"@mangreen/peerhost": "github:mangreen/peerhost#semver:^1.0.0"
// 如果程式放在 repo 的子目錄
"@mangreen/peerhost": "github:mangreen/peerhost#v0.3.0&path:/packages/core"
```

- 語法依 [pnpm 文件](https://pnpm.io/package-sources)（tag、semver、子目錄都支援）。**我沒有在沙盒實際安裝過**，第一次搬出時要先在一個拋棄式分支驗證。
- **禁止指向 `#main` 或分支**：每次安裝可能拿到不同東西。lockfile 會鎖到 commit，CI 用 `--frozen-lockfile`。
- **出貨 TypeScript 原始碼**（和現在 `exports: ./src/index.ts` 一樣，由遊戲自己的 Vite／tsc 編譯），不在 git 依賴上跑建置。若之後需要預建的 `dist`，加 `prepare` 腳本並先驗證 pnpm 會在安裝時執行它。
- 每個遊戲 repo 在 `docs/` 或 `AGENTS.md` 記一行「目前採用的 peerhost 版本」；升級用單獨的小 PR（改 tag、跑測試、看 CHANGELOG 的遷移說明）。

### 2.4 舊版維護

- `main` 永遠是最新。**主版本升級時**，從舊版最後一個 tag 開 `release/1.x`（依此類推）維護分支，只收：安全問題、會讓舊版壞掉的錯誤、以及**讓舊版繼續連上最新中繼所需的相容修正**。不 backport 新功能。
- 同時維護的主版本最多兩個。哪個版本還在維護，列在 README 的「支援版本」表；**停止支援由擁有者宣告**，而且要等所有已採用的遊戲都升上來（朋友規模，不設固定年限）。

### 2.5 共用中繼：舊遊戲能不能繼續玩的關鍵

遊戲鎖在舊版程式，中繼卻是共用、永遠跑最新。所以：

1. **中繼只加不改**（ADR-0006 §2.2 已訂）：事件與欄位不刪不改義；新能力走 `caps`，不相容才升 `proto`。
2. **`proto` 升級時中繼至少同時接受前一版**（N-1）。中繼文件（`relay-operations.md`）列出「目前接受的 `proto` 範圍」，之後可以讓 `/healthz` 帶一個 `proto` 範圍（只有版本數字，沒有秘密）。
3. **部署順序**：先部署新中繼（向下相容），再讓遊戲升版。反過來會讓新遊戲連到舊中繼而失敗。
4. 移除對舊 `proto` 的支援 = 中繼的不相容變更：要在前一個發行版標示棄用、確認所有已採用遊戲都已升級、**擁有者同意**後才做。
5. CI 的跨版本矩陣要包含「上一個發行版的客戶端 × 新中繼」；搬出之前，這個角色由 survive-the-island 的 `packages/peerhost` 測試承擔。

### 2.6 現在不做

- **不發佈到 npm／GitHub Packages**：需要發佈金鑰與帳號管理（專案規則：金鑰要保守處理），而採用者只有擁有者自己的 repo。我印象中 GitHub Packages 的 npm 倉庫安裝即使是公開套件也要 token，這點未實測，重新評估時再確認。
- **重新評估的時機**：出現擁有者以外的採用者、需要預建的 `dist`、或 git 依賴的安裝速度／穩定度造成困擾時。

## 3. 對現況的影響

- survive-the-island：搬出之前完全不變；搬出時改成 git 依賴並釘 `v0.1.0`。
- king-of-tokyo：沿用「peerhost 補齊後才換」，換的時候用 `#semver` 或確切 tag，不用 workspace 連結。
- 中繼：不需改程式；文件要補「接受的 `proto` 範圍」（等第一次升 `proto` 時一起做）。

## 4. 取捨

- 好處：舊遊戲不會被 peerhost 的改動拖著走；回頭查「這款遊戲當時用哪一版」有確切答案；不需要任何發佈金鑰。
- 代價：多一份 CHANGELOG 與發行流程要維護；git 依賴比 registry 套件慢一點，且錯誤訊息較不友善；舊版維護分支會增加少量工作（用「最多兩個主版本」限制）。

## 5. 已決定的開放問題（2026-12-14）

1. 1.0.0 的條件（WebRTC、重連、房主換人齊備，**且 king-of-tokyo 實際採用成功**）：同意。
2. 打 tag：放手給 Claude（範圍與限制見 §2.2）。
