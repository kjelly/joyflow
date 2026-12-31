# 平台後端、部署與安全規格

狀態：Proposed。所有平台行為需 P0 實機驗證。

## 1. 支援矩陣

| 功能 | Windows 11 | Linux X11 | KDE Wayland | Steam Gaming Mode |
|---|---|---|---|---|
| 通用手把 | SDL3/XInput | SDL3/evdev | SDL3/evdev | Steam Input/實機驗證 |
| 鍵鼠輸出 | SendInput | uinput | uinput | uinput 路由驗證 |
| 背景輸入 | SDL3/native | SDL3/evdev | SDL3/evdev | 控制權驗證 |
| 前景辨識 | Win32 | EWMH | KWin integration | Steam session adapter |
| Overlay | Win32 | EWMH | layer-shell/一般視窗 | 非一般桌面，獨立 spike |
| 游標定位 | Win32 | X11 | 受限 | 受限 |
| OSK/IME | Windows adapter | desktop/IBus/Fcitx | desktop/portal 能力 | Steam keyboard 能力 |
| 陀螺儀/背鍵 | HID/SDL3 | HID/IIO/SDL3 | 同 X11 | 裝置/Steam policy |
| 遊戲 passthrough | 不注入 | 不注入/必要 relay | 同 X11 | Steam 原生優先 |

每一項狀態由 runtime Capabilities 表示 supported/degraded/unavailable，含 reason、backend、requires_permission。UI 依能力顯示，不得依 OS 名稱假定支援。GNOME Wayland 與其他 compositor 的前景及 overlay 進階功能不屬於首版保證範圍。

## 2. Windows

- SDL3 通用輸入優先；XInput/Raw Input/HID fallback 僅在已辨識必要時啟用，避免雙重讀取。保留舊版 DirectInput 非標準手把 mapping 的遷移能力。ROG Ally Xbox fullscreen 下 raw input 與 trigger 共用軸需診斷。
- windows-rs SendInput 批次鍵鼠事件、scan code/extended key、Unicode 文字、wheel/hwheel；檢查實際回傳數量。UIPI 不允許向更高 integrity target 任意注入；不提升整個程序、不繞過安全桌面/UAC。
- Win32 foreground HWND/PID、process executable、monitor bounds、DPI awareness；區分真正遊戲、全螢幕瀏覽器及系統 UI。視窗標題僅在本機匹配且預設不記錄。
- 原生 no-activate/topmost/click-through overlay 視需要切換；非互動提示不搶焦點，互動配置另開正常窗口。支持多螢幕、負座標、DPI scaling。
- 使用支援的 Windows API 偵測 Xbox Full Screen Experience；Xbox UI 預設 passthrough，Game Bar 可選擇 cursor-only，瀏覽器/終端機白名單恢復桌面映射。不得假設舊版 API 永遠有效。
- ASUS Library/Command Center、WMI/HID、G-Helper 狀態及硬體模式另作 adapter；短按保留原生行為、長按自訂需驗證不雙觸發。禁止未驗證的 raw HID write；預設不切換 firmware mode。
- 常駐程序為使用者 session app，非 Session 0 Windows service；登入啟動 opt-in。Named pipe ACL 限使用者 SID，單 instance mutex；安裝/解除安裝不破壞舊 JoyGlide 設定。

## 3. Linux

- 以 evdev 或 SDL3 接收控制器事件；udev monitor 熱插拔、sysfs parent identity 去重；SYN_DROPPED 需重新同步按鍵/軸狀態。只讀選定 gamepad 節點，不掃描一般鍵盤內容。
- uinput 建立 virtual keyboard/mouse，宣告最小 EV_KEY/EV_REL capabilities、SYN_REPORT batch。虛擬裝置有固定名稱/vendor marker，以 sysfs identity 排除 feedback loop。虛擬 gamepad 僅在 POC 證明需要 relay 時建立，不是預設。滾輪 high-resolution 支援須協調 legacy event，避免雙倍捲動。
- 優先使用 distro/logind/udev 合法 session ACL；若需額外 udev rule，安裝者顯式同意、限制設備類別及使用者群組，避免 chmod 666、全面 input group 或 root GUI。uinput 權限本質上可模擬全域鍵鼠，文件必須提示風險；必要時使用最小權限 helper、私有 socket、peer credential、白名單事件。禁止 sudo daemon 常態運作。無權限時提供診斷與正常降級。
- X11 EWMH _NET_ACTIVE_WINDOW、WM_CLASS、PID、monitor geometry；窗口識別不能只依賴標題；游標 jump 使用 X11 可用 API，與主 uinput output 區分。
- Wayland 不假設可讀全域視窗、絕對游標位置或任意置頂。KDE 使用有版本界線的 KWin integration / opt-in script；layer-shell 需 compositor 宣告支援，egui 繪製不等於自動具備 layer-shell surface，先驗證整合或選擇專用 native overlay host。其他 compositor fallback 為 manual profile、普通窗口或禁用。絕對游標 jump 不使用隱藏 hack。
- OSK 優先桌面正式入口，IME 依 Fcitx/IBus/桌面整合；無通用 Unicode 注入等價 API，TypeText capability 分別標示 ASCII、Unicode、clipboard fallback，需使用者同意。
- systemd --user 或 XDG Autostart 擇一，避免重複服務；登入 GUI session、session exit、lock、suspend/resume 事件及環境變數要正確處理。不得在鎖屏時注入。
- 打包採 native tarball + 安裝腳本（可 dry-run/uninstall），deb/Arch package 後續。SteamOS 優先家目錄 ~/.local/bin、~/.config/systemd/user，避免修改唯讀 rootfs；若 udev 規則需要系統變更，明示更新可能覆寫且提供檢測/修復步驟。Flatpak 不作 daemon 主部署，因設備權限與 sandbox 限制；GUI 可另評估。

## 4. Steam Deck / Gaming Mode

Steam Input 可能提供虛擬 Xbox 手把、消費實體 HID、改寫 Desktop Layout，不能假定所有背鍵/觸控板/gyro 都透過一般 evdev 暴露。POC 記錄 Steam 開/關、Desktop Layout、Gaming Mode、外接手把的 device topology、事件可達性、注入路徑、控制權。Cooperative 預設：使用一條有效來源，Steam Desktop Layout 配置避免同時產生重複鍵鼠；不得默默修改 Steam 設定。Exclusive 需 opt-in、明確告知影響；EVIOCGRAB 僅控制特定 evdev 節點，不代表能阻止 Steam hidraw access；不能保證 Steam 系統功能正常。必要時 relay virtual controller，必須驗證 release、hotplug、Steam duplicate devices、native navigation。Passthrough 立即停止一般注入、解除獨占，遊戲原生控制優先。

Gaming Mode 使用 Gamescope；一般置頂視窗不能視為可見 overlay。先驗證 Steam 原生 UI 啟動方式、input routing、焦點與 session lifecycle。Decky plugin 為選用 frontend，不是核心依賴；僅在可維護 API 與安全邊界經驗證後導入，不能要求第三方 root plugin 作基本桌面功能先決條件。失敗時保留 headless/manual toggle 或 Desktop Mode 支援並明示限制。

## 5. 安全與故障處理

| 威脅 | 控制 |
|---|---|
| 本機其他帳號使用 IPC 注入 | ACL/peer credential、socket mode 0600、拒絕外部連線 |
| 虛擬裝置回讀形成迴圈 | identity denylist、單來源 ownership |
| 設定內執行任意程式 | 本機信任設定、匯入審核、argv、禁止隱含 shell、提示高風險 action |
| 長按卡住或輸出失敗 | ledger、cancel scheduler、release、fault state、獨立 recovery 驗證 |
| UI/daemon crash | 分離程序、有限 queue、restart backoff、neutral gate；crash 後輸出釋放需實測 |
| 特權過大 | 最小 ACL、非 root、禁止全域鍵盤監聽預設、禁止 UIPI bypass |
| 供應鏈 | Cargo.lock、cargo audit/deny、SBOM、固定 Actions SHA、最小 workflow permissions、簽章/checksum |
| 資料外洩 | 無網路預設、日誌不記錄文字/按鍵/敏感視窗資訊、診斷可預覽 |

緊急停用：可設定且不與常用 chord 衝突；另提供 CLI pause、系統匣退出、停止 service；不可只有同一套映射才能操作。若 watchdog 發現 runtime 無進展，不得啟動第二個同時注入的 loop；隔離並結束舊 owner，重新取得 ownership 後才能輸出。

## 6. 技術參考（實作時核對版本）

- SDL3 gamepad: https://wiki.libsdl.org/SDL3/CategoryGamepad
- Linux uinput: https://docs.kernel.org/input/uinput.html
- SendInput: https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-sendinput
- Wayland protocols: https://wayland.app/protocols/
- KWin scripting: https://develop.kde.org/docs/plasma/kwin/
- Gamescope: https://github.com/ValveSoftware/gamescope
- Decky Loader: https://github.com/SteamDeckHomebrew/decky-loader
- egui: https://github.com/emilk/egui

以上為工程參考入口，尚未對各版本 API 逐項實機驗證。
