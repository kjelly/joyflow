# 實作路線圖、驗收與測試規格

所有階段都以可執行測試、平台支援狀態、實機紀錄作為完成證據。不以開發時間估計代替驗收。P0-P5 為依賴階段；P0 通過前不展開完整 GUI 或全面移植。

| 階段 | 工作包 | 前置 | 驗收 |
|---|---|---|---|
| P0-A | Cargo workspace、Windows/Linux CI、mock backend | 無 | fmt/clippy/test 雙平台通過，無 OS 依賴 core |
| P0-B | JoyGlide 行為 inventory、traceability、golden fixtures | 無 | legacy 功能/設定/test inventory，未支援項有理由 |
| P0-C | Windows SDL3/XInput + SendInput | A | Ally 與外接手把、背景輸入、注入、UIPI 診斷、無重複 |
| P0-D | Linux evdev/SDL3 + uinput | A | Deck Desktop 與 Ubuntu，X11/Wayland 鍵鼠、權限、熱插拔 |
| P0-E | Steam Input ownership、Gaming Mode spike | D | Steam 開關/布局/裝置路由，具體 go/no-go 與 fallback |
| P0-F | GUI/Overlay spike（egui、Win32、X11、KDE） | A | 小螢幕、焦點、輸入、layer-shell 可行性；無焦點 workaround 不宣稱支援 |
| P1-A | normalization、clock、FSM、config | A/B | replay 可重現，profile schema 驗證 |
| P1-B | buttons/layers/chords/gestures | P1-A | short/long boundary、release gate、chord precedence |
| P1-C | mouse/scroll/trigger/calibration | P1-A | golden 比對、frame-rate independence |
| P1-D | runtime/ledger/ownership/suspend | C/D/P1-A | disconnect、fault、reload、sleep 無殘留輸出 |
| P2-A | IPC、CLI、config reload/migration | P1-A/D | ACL、revision conflict、invalid config rollback |
| P2-B | GUI settings/nav/theme | P0-F/P2-A | 800x480/1280x800，純手把可完成所有設定 |
| P2-C | 快捷輪/字母輪/選單/拖曳鎖/自製鍵盤 | P1-B/P2-B | 不搶焦點或安全 fallback，overlay cancel/neutral |
| P3-A | Win32/X11 foreground、cursor、OSK | P1-D/P2-C | 多螢幕、DPI、應用映射、遊戲 passthrough |
| P3-B | KDE Wayland capability/KWin/overlay | P0-F/P2-C | 不支援能力明示、profile fallback |
| P4-A | gyro/haptics/battery/device extensions | P1-C/D | Deck/Ally/Switch Pro 支援紀錄 |
| P4-B | Windows/SteamOS/Linux packaging、autostart | P2-A/P3 | 非 root 安裝、可移除、更新不破壞設定 |
| P5-A | Xbox fullscreen/Game Bar | P0-C/P3-A | 系統導航原生、白名單程式恢復映射 |
| P5-B | Gaming Mode/Decky optional | P0-E/P3-B | Steam UI/原生遊戲可用、無雙重事件；未通過則明確 experimental |
| P5-C | release hardening | 所有當期必需工作 | 24h soak、benchmark、SBOM、rollback、文件矩陣 |

P0-A/B 可平行；C/D/F 在 A 後平行；E 依 D；P1-B/C 可平行但共用 event schema 先凍結；P2 GUI 與 platform adapter 透過 IPC contract 分工；P3-A/B 可平行；硬體擴充依 device trait contract 分工。避免不同 agent 同時改 core event model、config schema、workspace manifest；指定 owner，先合併 contract PR。每工作包獨立 PR、需求 ID、測試證據及已知限制。

## 1. 最小可用版本

MVP：Windows 與 Steam Deck Desktop/X11/KDE 的一般鍵鼠映射、手動啟停、基本 profile、Layer 2、平滑捲動、熱插拔、休眠恢復、CLI、設定檔與診斷。P0 未驗證的進階能力不阻塞 MVP，但必須明示。Beta 加上掌機設定 GUI、快捷輪、字母輪、應用映射與 overlay。v1 GA 必須達到 Windows 與 Linux Desktop 已承諾功能及安全閘門；Gaming Mode 可維持 experimental，不把不支援功能標記為完整。舊 JoyGlide repo 不修改；使用者可並存安裝但不可同時控制同一手把，提供 migration/rollback 文件。

## 2. 自動測試

- Unit：deadzone 邊界、曲線 monotonic、浮點餘數、觸發閾值 hysteresis、debounce、calibration、scroll dt、profile inheritance、gesture timeout、文字/按鍵解析。
- Golden：將舊版合法可用測試轉為中立 JSON（input event + relative time + config + expected effects），每個 F-ID 對應 fixture；差異列入 intentional-change ADR。不得以新 engine 輸出自行覆寫 expected 逃避 regression。
- Property/fuzz：任意輸入序列後 reset 無持有 key；重複 release idempotent；無 NaN/infinity；輸出有界；配置 parser、IPC framing、gesture state、時間跳躍不 panic。
- Integration：fake clock、mock backend、partial delivery、queue saturation、multi-device same key、focus churn、hotplug generation、reload during held chord、IPC disconnect、GUI crash。
- Linux integration：可選實際 uinput/evdev fixture（CI 沒權限時明確 skip，不標成通過），Xvfb 驗證部分 X11 行為；Wayland compositor harness 不能替代 KDE 實機。
- Windows integration：可測 SendInput 的隔離測試窗口，不在共享 runner 操作使用者桌面；UIPI/ROG/Xbox 特例實機。
- UI：焦點 traversal snapshot、gamepad-only 設定流程、縮放、多語、E-Ink 無動畫、cancel/back 不注入目標應用。

## 3. 實機驗收矩陣

至少 Windows 11 ROG Ally X（含 Xbox fullscreen）、一般 Windows x64 PC+外接 Xbox/Switch Pro、Steam Deck SteamOS Desktop、Steam Deck Gaming Mode（experimental）、Ubuntu X11、KDE Wayland。每平台記錄 OS/kernel/compositor/Steam 版本、controller firmware、backend、config hash、commit、通過/失敗/不適用。

| Case | 操作 | 預期 |
|---|---|---|
| H01 | 閒置 10min → 連續移動/滾動 5min | 無漂移、無重複、量測 CPU/wakeup |
| H02 | 按住 Ctrl/滑鼠左鍵時拔手把 50 次 | 無卡鍵，其他來源正常 |
| H03 | held chord 時 pause、切換 profile、reload | 正確 release，neutral 前不重觸發 |
| H04 | 休眠/恢復 20 次（含持有鍵） | 無 ghost input，可重新連線 |
| H05 | Steam Desktop Layout / Steam on/off | 單來源，無雙倍事件，模式說明正確 |
| H06 | 進入/離開遊戲與 Steam/Xbox UI | 原生導航正常，離開後恢復映射 |
| H07 | 800x480、1280x720/800、DPI 150% | 全部核心流程純手把可達 |
| H08 | overlay 開關、字母輪、快捷輪、IME | focus/cancel 安全；不支援明示 |
| H09 | 拒絕 uinput 或 elevated target | fault/degraded，無持續注入 |
| H10 | GUI/daemon 異常終止、重新啟動 | 單 owner，release/recovery 可見，無卡鍵或列為阻擋 |
| H11 | 兩個手把同時操作及重連 | 裝置 ID 正確，無 feedback loop |
| H12 | 24h soak、100 次 profile 切換 | 無 panic、無無界記憶體增長、無卡鍵 |

## 4. 效能驗收方法

記錄 monotonic input receive、engine start/end、output completion；分別報 p50/p95/p99/max、sample count、queue drops，至少 10k active events。硬體到畫面 latency 需外部高速攝影/測量，不能用軟體時間戳冒充。daemon 與 GUI 分開量 RSS/CPU；整機 CPU 分母明示；Deck 同亮度、電源模式、背景程式、電池狀態做至少三組 idle A/B 功耗對照。效能目標見 SPECIFICATION，未達標有 issue、基準和改善計畫；安全 release/ownership 失敗為 release blocker。

## 5. CI/CD 與發布

PR：cargo fmt --all -- --check、cargo clippy --workspace --all-targets -- -D warnings、cargo test --workspace；依 target 使用 feature matrix（不得盲目 all-features 使互斥 OS features 同時啟用）。Windows MSVC 與 Linux GNU 原生 runner；選定 SteamOS 相容 glibc 基線，實機驗證動態庫依賴；cargo audit/deny、schema/golden validation、docs link 檢查。Release 產出 windows-x86_64 zip/installer、linux-x86_64 tarball、SHA256、SBOM、changelog、已知限制；workflow least privilege、固定 action SHA、tag/release 需明確授權。不要要求 repository secrets 才能完成基本 CI。版本 SemVer，schema migration 可逆備份；更新失敗可回復上一版本，預設無自動背景下載執行。

## 6. Definition of Done

每 PR：需求 ID、scope、設計決策、測試命令及真實結果、failure path、platform capability 更新、文件、review；不能執行的硬體測試標 pending，不捏造。每 release：所有必需 H cases、SLO 實測、install/uninstall、舊配置匯入、故障退出、rollback、供應鏈檢查。新增技術相依或偏離本規格須 ADR（context、alternatives、decision、consequences、validation）。
