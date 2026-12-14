# peerhost 的設計決策（ADR）

函式庫自己的設計決策放在這裡，跟著函式庫走。各遊戲「怎麼採用 peerhost」的決策留在各遊戲的 repo；採用方式見 [`../adopting.md`](../adopting.md)。

| 編號 | 標題 | 狀態 |
| ---- | ---- | ---- |
| [0001](0001-layers-and-kits.md) | 分兩層：連線層與玩法套件 | 已採用 |
| [0002](0002-other-genres.md) | 如何支援回合制以外的遊戲（含競速類） | 方向已決定，分批實作 |
| [0003](0003-relay-hosting-and-authorization.md) | 中繼的託管與授權（方案比較，不下結論） | 比較 |
| [0004](0004-reconnect-resume-webrtc-turn-clock.md) | 斷線重連、房主重整接回、WebRTC 升級與每步限時 | 已同意；重連、限時、接回已實作，WebRTC 待做 |
| [0005](0005-host-migration-sealed-backup.md) | 房主換人（封存備份、中繼保管鑰匙、先到先得接手）與「不做完整停泊」 | 已同意（2026-12-11）；通用化（不限回合制）與相容見 0006 |
| [0006](0006-evolution-and-compatibility.md) | peerhost 的擴充與相容原則（放對層、只加不改、能力旗標、用已採用遊戲當回歸測試） | 提議中，等擁有者確認 |
| [0007](0007-versioning-and-distribution.md) | 版本管理與發行（只用 GitHub：tag、釘版本、維護分支、中繼相容） | 已同意（2026-12-14） |
