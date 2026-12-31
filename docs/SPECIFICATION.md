# JoyFlow — 產品與工程規格 v0.1

狀態：Proposed，2026-12-31。規範用語 MUST/SHOULD/MAY 分別表示必要/建議/選用。本文為實作契約，不代表已通過測試。平台差異見 [PLATFORMS](PLATFORMS.md)，交付閘門見 [ROADMAP](ROADMAP.md)。

## 1. 產品定位

以手把完成桌面工作、瀏覽器、終端機、文字編輯器、遠端桌面與遊戲切換；提供精準滑鼠、鍵盤、組合鍵、手勢、多層映射、文字輪與快捷選單。無須實體鍵盤滑鼠即可日常操作。Windows 11 x64（ROG Ally/Xbox Ally）、Steam Deck SteamOS Desktop、Ubuntu x64（X11、KDE Wayland）同等重視；Gaming Mode 分階段支援。ARM Linux 為後續目標。不實作核心驅動、反作弊繞過、遠端注入或雲端帳號。

## 2. 參考與相容策略

來源：[JoyGlide](https://github.com/kjelly/JoyGlide/tree/2ef0ff0ee1c950c4d1a9e66921646d15033d5844)（原始碼樹觀察基準）；[README](https://github.com/kjelly/JoyGlide/blob/2ef0ff0ee1c950c4d1a9e66921646d15033d5844/README.md)。既有 Logic、Config、Program.*、PInvoke、UI、Tests 是需求來源，並非直接翻譯目標。先 inventory 每個公開設定、動作、測試、預設配置和 Windows 特例；建立 traceability.csv（legacy symbol / requirement / test / platform / status / rationale）。未移植項不得默默遺漏。使用者可匯入舊 JSON；不自動覆寫舊版檔案。來源授權未經確認，不直接搬用受限制程式碼或第三方資產。採 clean implementation 與可合法使用的行為測試資料。

## 3. 架構

採 Rust stable、Cargo workspace、平台中立核心、單一 writer runtime。選型：SDL3（通用 gamepad）、hidapi（必要的裝置擴充）、windows-rs、evdev、x11rb、wayland-client、egui/eframe（GUI）、serde、tracing。選型須經 P0 spike 確認 crate 版本、授權、背景事件、執行緒限制與打包；鎖定 Cargo.lock 與 rust-toolchain.toml，不臆定最新版。若 SDL3 不滿足背景模式或裝置控制，使用 native backend；同一實體裝置只能有一個有效來源。

```mermaid
flowchart TD
  H[Physical controller] --> I[Input adapters]
  I --> N[Normalize and device registry]
  N --> E[Core engine: deterministic FSM]
  C[Config snapshot] --> E
  P[Foreground and session adapters] --> E
  E --> O[Output arbiter and pressed ledger]
  O --> W[Windows SendInput]
  O --> L[Linux uinput]
  E --> V[UI intent and telemetry]
  V --> U[egui settings and overlays]
  U --> R[Local IPC command queue]
  R --> E
```

目錄（依功能逐步建立，避免空殼 crate）：
- crates/joyflow-core：事件、映射、FSM、校準、曲線、profile resolution；不得依賴 OS API、GUI、磁碟、系統時間。
- joyflow-config：schema、驗證、migration、snapshot、原子寫入。
- joyflow-platform：trait、capabilities、device identity、錯誤類型。
- joyflow-runtime：event loop、scheduler、output ledger、watchdog、IPC。
- joyflow-sdl、joyflow-windows、joyflow-linux：輸入與輸出 adapters；Linux 下分 x11、wayland、steam、device 模組。
- joyflow-ui：共用視覺與 navigation FSM；原生視窗行為交由 platform adapter。
- apps/joyflowd、apps/joyflow、apps/joyflowctl：常駐程序、設定 GUI、CLI。
- profiles/、schemas/、tests/golden/、tests/replay/、packaging/、docs/。

依賴方向：apps → runtime/UI → platform/core/config；core 不依賴其他產品 crate，platform 不依賴具體 OS backend；OS backend 實作 platform trait。Windows/Linux CI 從第一階段同步存在。IPC 可選擇同程序 transport 用於開發，但正式 runtime 與設定 UI 故障隔離。SDL event pump 或 GUI 要求主執行緒時，各自使用合法執行緒，透過 bounded channel 傳遞。

## 4. Runtime 契約

事件包含 seq、monotonic timestamp、device_id、generation、kind。kind 包括 button down/up、axis、gyro、touch、connect/disconnect、focus/session change、timer、config update、suspend/resume、output fault。搖桿值正規化 [-1,1]、扳機 [0,1]、gyro rad/s、滑鼠相對移動保留浮點餘數。裝置 ID 由來源及實體拓撲/序號等可用資訊建立，不以 eventN 或 SDL index 作永久識別。識別不確定須提示使用者。熱插拔 generation 防止舊事件污染新連線。

核心 API 示意（非已編譯程式碼）：
```rust
pub trait Engine {
    fn step(&mut self, event: Event, now: MonoTime) -> Vec<Effect>;
}
pub trait InputBackend {
    fn capabilities(&self) -> InputCapabilities;
    fn start(&mut self, sink: EventSink) -> Result<(), BackendError>;
    fn stop(&mut self) -> Result<(), BackendError>;
}
pub trait OutputBackend {
    fn emit_batch(&mut self, batch: &[OutputEvent]) -> Result<Delivery, BackendError>;
    fn reset(&mut self) -> Result<(), BackendError>;
}
pub trait WindowBackend {
    fn foreground(&self) -> Result<Option<WindowInfo>, BackendError>;
    fn capabilities(&self) -> WindowCapabilities;
}
```
Engine 只回傳 effects，不直接執行 shell、I/O 或阻塞。事件時間由 runtime 注入，可 replay。單一序列化狀態 owner；按鍵邊緣、斷線、模式切換不得丟失；高頻 axis 可合併但不得跨越因果邊界。queue overflow 進入 fail-safe 並重置裝置。使用 monotonic deadlines；不以每次 tick 增加固定值造成飄移；休眠後取消過期動作。相對滑鼠在持續推桿時由 active timer 驅動，閒置無無限 busy polling。輸出 batch 需要回報 partial delivery；按鍵 ledger 只記錄已確認或不確定的注入狀態；不確定時停止映射、嘗試釋放並報錯。多來源共享同一 key 使用 owner reference counting。組合鍵依序按下、逆序放開。切換 profile、capture、device disconnect、suspend、退出和故障都要取消 timer、清除 state、release all；新模式需等待觸發鍵回到 neutral，避免穿透。不得宣稱 crash 後必然釋放：Linux device teardown 與 Windows watchdog/recovery 必須實測。

## 5. 功能需求

| ID | 功能與規則 | 優先 |
|---|---|---|
| F01 | 多手把列舉、啟用清單、熱插拔、活動裝置選擇；來源去重 | P0 |
| F02 | 左搖桿方向鍵（4/8 向、磁吸、遲滯、可調死區）；右搖桿精準滑鼠（曲線、加速、最大速度、浮點餘數） | P1 |
| F03 | 鍵盤按下/放開、tap、combo、滑鼠三鍵、垂直/水平滾輪、turbo/repeat（限頻） | P1 |
| F04 | LB 短按快捷選單、長按 Layer 2；長短按互斥、threshold 可調、釋放閘門 | P1 |
| F05 | Layer 2 按鍵、8 向十字鍵、搖桿序列手勢；timeout、cancel、衝突檢查 | P1 |
| F06 | LT/RT 獨立類比值、輕/重按、速度倍率、trigger hysteresis；不支援獨立軸則明確降級 | P1 |
| F07 | D-pad debounce（預設 30ms 可調）、搖桿漂移/行程校正；分裝置保存 learned data | P1 |
| F08 | Smooth scroll 含加速與餘數；應用程式 exclusion 可停用 | P1 |
| F09 | Mouse/Gamepad/Auto、手動暫停、GameModeMappings；模式互斥、安全退出 | P1 |
| F10 | QuickAction 巢狀選單、ShortcutWheel、LetterWheel；方向鍵/搖桿操作、A 確認、B 取消 | P2 |
| F11 | Drag lock、狀態 toast、有效映射一覽、Layer 2 提示、手勢即時提示 | P2 |
| F12 | 自製螢幕鍵盤、OSK 啟動、IME 切換、文字輸入；平台能力不足需回報 | P2/P3 |
| F13 | 游標視窗中央與螢幕九宮格跳躍、提示圈；多螢幕/DPI、能力受限時禁用 | P3 |
| F14 | Profile：全域、群組、app-specific、device override；前景切換與手動覆寫 | P3 |
| F15 | 陀螺儀滑鼠、啟用條件、校正、平滑、精度調整；Switch Pro/Ally/Deck 特例 | P4 |
| F16 | Haptic、電量、特殊按鍵、背鍵、觸控板、硬體模式 | P4 |
| F17 | Xbox fullscreen、Steam Gaming Mode、Game Bar/Steam UI passthrough 與快速啟動 | P5 |
| F18 | 設定 GUI、按鍵錄製、映射稽核、預覽/套用/還原、設定熱重載、診斷、系統匣、自動啟動 | P2-P4 |

動作模型：None、KeyPress、KeyTap、ComboPress、MouseButton、Scroll、DragLock、ShowQuickActions、ShowShortcutWheel、ShowLetterWheel、ShowKeyOverview、ShowOSK、ShowCustomKeyboard、TypeText、CursorJump、LaunchProcess、CalibrateStick、SwitchMode、Submenu。既有 JoyGlide Action 名稱由 migration table 轉換。按鍵語意須區分 physical key 與 logical text；不依賴 Windows VK 數字作 canonical representation。RunProcess 必須為 executable+argv，不以 shell 字串拼接；有需要時使用者顯式啟用 shell action。文字輸入不得偷偷覆寫 clipboard；clipboard fallback 需 opt-in，失敗明確提示，且避免回復時覆蓋其他程式新內容。

### 5.1 建議預設 Desktop Profile

保留 JoyGlide 慣用操作語意，最終映射由舊版預設設定 inventory 驗證，不能假定完全一致。右搖桿移動游標，RB 左鍵、RT 右鍵、A Enter、B Esc、X Backspace、Y Space；左搖桿方向鍵；D-pad 支援可配置平滑捲動或方向鍵；LB 短按快捷選單、長按 Layer 2；Start+Back 手動暫停須可修改；Tab/Shift+Tab、Ctrl、Alt、PgUp/PgDn 可由 Layer 2 或快捷輪觸發。遊戲模式預設不送出鍵鼠事件，僅執行明確設定的全域組合鍵。Steam/Xbox 系統 UI 預設 passthrough，使用者手動覆寫須受安全策略限制。

### 5.2 狀態機與優先序

Runtime states：Disabled、DesktopActive、OverlayCapture、GamePassthrough、Suspended、Faulted。Ownership：Cooperative、Exclusive（需顯式同意及 backend 支援）、Passthrough。優先序：故障/休眠/鎖屏 > emergency toggle > 系統 UI passthrough > overlay capture > 使用者明確模式 > app profile > default。按鍵/長按/手勢競爭由 FSM 決定：pending→claimed→released/cancelled；claimed gesture 不再發出 short tap。Overlay 只消費自身導覽事件；結束需 neutral gate；避免 synthetic output 再被視為輸入。GameModeMappings 是否允許在 overlay 或系統 UI 內觸發需明確配置，預設禁止。未知前景與不可信 session policy 在 Auto 預設停用映射並顯示原因；可手動切換 Desktop。

## 6. Config 與 Profile

JSON schema v1，UTF-8、版本化、嚴格驗證 enum/range/duplicate ID、循環 submenu、衝突 chord；未知欄位保留或拒絕需一致策略（v1 拒絕未知執行欄位，migration 可保留原始資料於備份）。分 config.json、learned.json、profiles/，config 中不存 secrets。Windows %APPDATA%/JoyFlow；Linux XDG_CONFIG_HOME/joyflow（預設 ~/.config/joyflow），state/logs 使用 XDG_STATE_HOME；遵守 XDG_RUNTIME_DIR。範例（示意，schema 與 default fixture 須同步交付）：

```json
{
  "schema_version": 1,
  "mode": "auto",
  "ownership": "cooperative",
  "theme": "system",
  "profiles": [
    {
      "id": "desktop",
      "match": {"default": true},
      "bindings": {
        "base": {"A": {"type": "key_press", "key": "Enter"}},
        "layer2": {"A": {"type": "combo_press", "keys": ["Ctrl", "Tab"]}}
      },
      "layer_trigger": {"button": "LB", "hold_ms": 300},
      "pointer": {"deadzone": 0.12, "curve": "power", "exponent": 1.7}
    }
  ]
}
```

配置 precedence：安全政策不可覆寫 > manual profile > device-specific app > app > group > default；相同層依 priority，tie 視為 validation error。binding merge 必須區分 inherit 與 explicit None；輸出完整 resolved profile 與每項來源。設定變更先解析/驗證/preview，再 atomic replace，runtime 在 event boundary 套用 immutable snapshot，失敗維持 last-known-good。變更與 learned calibration 分開持久化；單一 writer、temp file 同目錄、flush、rename、備份/rollback，Windows replace 行為須實測。舊版匯入提供 dry-run、VK 名稱轉換、unsupported action report，不能默默丟棄。設定編輯使用 revision CAS 防止多客戶覆寫。

## 7. UX 與 UI

掌機優先：1280x800、1280x720、800x480、桌面與高 DPI；縮放至 150–200% 仍能操作，所有核心流程只用方向鍵、Tab/Shift+Tab、Space、Backspace、Esc、Enter，原生手把 A/B/LB/RB 等另提供對應。明確焦點框、可預測焦點順序、上下左右 spatial navigation、列表可捲動、返回上一層恢復焦點；不用 hover-only、右鍵限定、拖曳限定或鍵盤輸入才能退出。單手可達常用控制；快速選單與輪盤同時支援搖桿、十字鍵、觸控/滑鼠。設定首頁提供 enable/pause、目前 profile、手把、輸入診斷、快捷鍵入口、警告與 capability。Overlay 顯示原因、可取消，不意外取得目標應用焦點；Wayland/Gaming Mode 無法保證時提供獨立視窗 fallback 或禁用。自製鍵盤需可輸入常用修飾鍵、符號與方向鍵；中文交給 IME，明確呈現輸入法功能支援程度。動態 System/Light/Dark/E-Ink 主題，不重啟 runtime；E-Ink 高對比、無動畫/透明漸層、減少重繪。支援繁中/英文，文字不寫死於 widget；多螢幕、DPI、旋轉、縮放需測試。

## 8. IPC / CLI / Observability

本機 Unix socket 或 Windows named pipe，僅同一使用者授權，協定 v1（length-prefixed JSON，最大 1 MiB，request id、timeout、error code、revision）。不得開 TCP listener。命令：status、devices、capabilities、pause/resume、set-mode、get-config、validate-config、apply-config(expected_revision)、reload、diagnose、calibrate、shutdown；訂閱事件為 bounded、可丟棄非關鍵 telemetry 並告知 dropped count，慢客戶不可阻塞 input。CLI joyflowctl 對應命令、--json、穩定 exit codes（0 success、2 usage、3 unavailable、4 permission、5 conflict、1 other）。diagnose 顯示來源/ownership/foreground/輸出狀態/配置錯誤，預設不記錄實際文字、按鍵內容、視窗標題或敏感路徑；verbose 有期限且明確同意。metrics：event count、queue depth/drop、engine/output latency histogram、wakeups、CPU/RSS、device reconnect、release errors。日誌輪替/容量限制，diagnostic bundle 可預覽及去識別化。

## 9. 非功能需求

初始 SLO（非實測）：核心 step P99 ≤1ms；事件到 OS 注入呼叫完成 P99 ≤5ms（不含控制器取樣與畫面延遲）；daemon RSS ≤30MiB（不含 GUI，先前 20MiB 為 stretch）；閒置 CPU ≤0.1% 整機、持續輸入 ≤1%（指定實機/取樣窗）；裝置重新可用後恢復 ≤1s、resume 後 ≤2s，排除 OS 尚未提供裝置時間；24h soak 無卡鍵/無無界記憶體增加；故障需可見且可恢復。所有目標須測量並附平台、硬體、版本、負載、取樣方法，未達標不偽造結果。GUI 關閉時 daemon 無持續 GPU render；對 Steam Deck 量測 idle power A/B。無網路依賴、預設無 telemetry 上傳。

## 10. 交付定義

每個 F-ID 需對應測試、文件、支援矩陣與限制；CI 通過不等於硬體相容。Windows/SteamOS/X11/KDE Wayland 各自實機紀錄，Gaming Mode 另列。所有未完成 capability 顯示 unavailable，禁止 UI 宣稱成功但無輸出。v1 發行以 [ROADMAP](ROADMAP.md) 閘門為準。
