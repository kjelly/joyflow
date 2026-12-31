# JoyFlow 開發代理規範

先閱讀 [產品規格](docs/SPECIFICATION.md)、[平台與安全](docs/PLATFORMS.md)、[路線圖與驗收](docs/ROADMAP.md)。本 repository 為獨立 Rust 專案；舊 JoyGlide 僅作行為參考，不修改其 repository。

- Windows/Linux 從第一個可編譯 commit 同時支援；平台 API 僅在 backend，core 為 pure Rust、可注入時間、deterministic replay。禁止用 Windows VK 或 Linux event code 作共用 domain model。
- 所有輸出經單一 runtime owner 與 ledger；模式切換、斷線、休眠、故障、config reload 必須有 release/cancel/neutral gate 測試。禁止兩個 runtime 同時注入、無界 queue、busy loop、在熱路徑做磁碟 I/O。
- SDL3、egui 與原生 adapter 需先 POC 驗證，不得宣稱跨平台 GUI 自動支援 compositor 特權。新增 capability 必須明確 supported/degraded/unavailable；不得透過不安全 hack 強制功能一致。
- 修改任何操作介面需考慮手機/掌機小螢幕（最低 800x480）、1280x720/800、DPI 與手把操作。核心流程須可僅用方向鍵、Tab/Shift+Tab、Space、Backspace、Esc、Enter 完成；原生手把 A/B 等映射另行支援。清楚焦點、可返回、無 hover-only/drag-only；動態深淺與 E-Ink 主題，不重啟。
- 最小權限、禁止 root GUI/daemon、禁止全域鍵盤內容記錄、禁止遠端注入、禁止默默修改 Steam/系統設定。設定匯入不可信，RunProcess 明確 argv，IPC 同使用者授權，無預設網路服務。
- 每功能先有需求與測試，優先小型獨立 PR；core event/config/IPC contract 變更先協調，避免平行分支互相覆寫。使用 fake clock、golden replay、fault injection；不刪除失敗測試來讓 CI 通過。
- 提交前執行 cargo fmt --all -- --check、cargo clippy --workspace --all-targets -- -D warnings、cargo test --workspace（專案尚未初始化時註明不適用）；平台專用 feature 依矩陣測試。不得捏造實機結果。PR 描述須列需求 ID、測試、未驗證平台、風險及 rollback。
- 依 ROADMAP 順序先完成 P0 spike，再開發功能；若方案不可行，提交 ADR 與替代方案而非私自擴張 scope。禁止未經要求發行、修改舊 repo、變更 repo visibility 或授權。
