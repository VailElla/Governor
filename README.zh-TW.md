<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
  <img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor 图标">
</p>

<h1 align="center">Governor</h1>

<p align="center">
  根據使用者空閒時間與最近 15 秒平均 CPU 使用率，自動切換 macOS 電源模式的選單欄工具。
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> 由 `script/package_test_release.sh` 生成的 v0.2.3 資產明確標記為 `UNNOTARIZED`，可在逐個核驗來源與 SHA-256 後手動安裝。它們使用 ad-hoc 簽名、未經 Apple 公證，不是 Developer ID 簽名或受信任發行包，macOS 首次直接開啟時會被 Gatekeeper 阻止。Apple 要求含 `SMAppService` LaunchDaemon 的 app 必須經過公證；因此這些手動安裝資產不能註冊持久 root Helper。build 7 保留每個 Governor 程序首次啟用自動切換時請求一次管理員授權的橋接；關閉應用後授權失效，也不會出現在“登入項”。

## 功能

- 在 Low Power、Automatic 與 High Power 之間自動選擇可用模式。
- 以最近 15 秒平均 CPU 使用率作為負載依據，不使用瞬時值。
- 使用者長時間無操作且負載不高時進入 Low Power；恢復操作後立即重新評估。
- High Power 不可用時自動回退到 Automatic，不按機型名稱猜測能力。
- 可選擇在進入 Low Power 前儲存內建螢幕亮度，退出後按設定等待時間恢復。
- 活躍和空閒狀態使用獨立檢測間隔，預設單位均為秒；活躍時可選毫秒、秒或分鐘，空閒時可選毫秒或秒。
- 設定視窗可選擇 `English` 或 `中文`。首次啟動預設英文；檢測到系統首選語言為中文時，首次預設中文。使用者手動選擇後會儲存，不會因之後的系統語言變化而被覆蓋。
- 可在設定視窗一鍵恢復規則與選項的預設值，且不改變當前自動化開關狀態。
- 檢測到使用者在系統設定或其他軟體中手動更改模式時，可按設定選擇是否暫停自動控制。
- 關閉自動化或正常退出時，在安全條件滿足後恢復接管前模式。
- 免費手動安裝版在每個 Governor 程序首次啟用自動切換時請求一次管理員授權；成功後本次執行中的自動切換無需重複輸入密碼，關閉 Governor 後失效。
- 正式公證版首次啟用時透過 `SMAppService` 登記內建 root Helper；管理員在“登入項”中批准一次後，鎖屏解鎖、退出重開應用和後續啟用均不會再次索要管理員密碼。

## 首版規則

| 場景 | 結果 |
|---|---|
| CPU 大於 60% | High Power；當前環境不支援時使用 Automatic |
| CPU 不高於 60%，達到設定空閒時間 | Low Power |
| CPU 不高於 60%，使用者仍在操作 | Automatic |
| 使用者手動修改系統模式 | 預設繼續自動化；開啟“手動切換後暫停自動化”時暫停並等待使用者點選“恢復自動” |
| 許可權、讀取或切換失敗 | 停止繼續寫入並在選單欄顯示原因 |

預設連續無操作時間為 5 分鐘。活躍時預設每 5 秒檢測，空閒時預設每 1 秒檢測；檢測間隔範圍為 100 毫秒至 3600 秒。亮度恢復預設開啟、等待時間預設 0 毫秒，可輸入 0–1000 毫秒。

## 系統要求

- macOS 13 或更高版本
- 支援系統 `pmset` 電源模式介面的 Mac（High Power 是否可用由系統實時檢測）
- Swift 6.2 或更高版本（從原始碼構建時）
- 免費手動安裝版啟用自動切換時需要本機管理員賬號；每次重新開啟 Governor 後需再次授權
- 要啟用持久 root Helper，必須使用 Developer ID 簽名並經 Apple 公證的 app；管理員只需在首次登記時於“登入項”批准一次

## 從原始碼構建

Governor 是 Swift Package Manager 管理的 SwiftUI 選單欄應用。執行統一指令碼會停止舊程序、構建、生成 `dist/Governor.app`、應用 ad-hoc 開發簽名並啟動；該本地應用包不適合上傳或分發：

```bash
./script/build_and_run.sh
```

只構建並驗證本地開發應用包：

```bash
./script/build_and_run.sh --bundle-only
```

構建後啟動並確認程序與簽名：

```bash
./script/build_and_run.sh --verify
```

除錯與日誌模式：

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

為保證舊版本使用者的偏好與應用容器能隨升級保留，生成包的 bundle ID 繼續使用 `com.ella.MacPower`；所有可見應用名、二進位制名和釋出資產名稱均為 Governor。

從 MacPower 升級時，先退出舊應用並將 `/Applications/MacPower.app` 移到廢紙簍，再安裝 `Governor.app`；不要讓兩個應用同時保留或執行。Governor 會繼續讀取原有偏好。

## 測試

```bash
./script/run_tests.sh
```

測試覆蓋決策邊界、15 秒 CPU 視窗、手動修改後的可選暫停、失敗停止、模式與亮度恢復、併發切換保護、語言持久化、`SMAppService` 首次登記狀態機，以及 root Helper 的全部 `pmset` 許可表。系統依賴在測試中由 test doubles 替代；測試沒有請求真實管理員授權、讓本機睡眠、重啟、關機、登出或斷網，也沒有註冊或啟動真實 root Helper。發行指令碼會驗證 daemon 的受簽名 bundle 佈局、DMG/ZIP 解壓與掛載、簽名和 SHA-256。

## 免費手動安裝包（UNNOTARIZED）

沒有 Apple Developer Program 會員資格時，可生成明確標記為 `UNNOTARIZED` 的拖動安裝 DMG 和備用 ZIP：

```bash
./script/package_test_release.sh
```

指令碼以 Release 配置構建並應用 ad-hoc 簽名，確認 Gatekeeper 不會誤把它當作受信任發行版；DMG 內含 `Governor.app`、指向 `/Applications` 的拖動安裝快捷方式和安全提示。首次啟用自動切換時，macOS 會請求管理員授權；授權只在當前 Governor 程序中保留，退出後必須再次授權。當前 Apple Silicon 機器上的示例輸出為：

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

下載方應先核對 SHA-256，再開啟 DMG，把 `Governor.app` 拖到 `Applications`。首次開啟會被 macOS 阻止；只有確認下載來源和校驗值可信時，才可在“系統設定 → 隱私與安全性”中選擇“仍要開啟”。這項手動放行只是在當前 Mac 上增加例外，不能替代 Developer ID 簽名或 Apple 公證。

把 DMG、ZIP 和對應的 `.sha256` 檔案放在同一目錄後執行：

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256 只用於發現傳輸損壞或檔案變化，不能證明發布者身份。`UNNOTARIZED` 手動安裝包不得被描述為“已簽名”“已公證”“Developer ID 可信”“受 Gatekeeper 信任”或“可登記特權 Helper”的正式發行版。該會話授權橋接依賴 Apple 已棄用的 API，未來 macOS 版本可能移除它；不要用終端移除 quarantine 屬性或全域性關閉 Gatekeeper，只在已核對來源與 SHA-256 後，透過系統設定為這一個 app 建立“仍要開啟”例外。

## 正式 Helper 發行的維護者簽名與公證流程

`script/package_release.sh` 是 v0.2.3 持久 Helper 的必需流程，而不是可選的美化步驟。只有 Developer ID 簽名、Apple 公證、裝訂和 Gatekeeper 驗證全部透過後，`SMAppService` 才能登記 root daemon；應用仍可免費分發，但維護者必須具備這些 Apple 憑據。它不是對 `UNNOTARIZED` GitHub 資產的信任宣告。

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

該可選流程會構建、核對 Team ID、提交公證、裝訂票據並執行 Gatekeeper 評估，隨後生成：

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

SHA-256 檔案只用於傳輸完整性檢查，不能證明發布者身份。詳細的維護者流程見 [RELEASING.md](RELEASING.md)。

## 許可權與安全邊界

Governor 的 app 側只做固定的只讀 `pmset -g` 查詢。免費手動安裝版在使用者明確啟用自動切換後，使用會話級管理員授權橋接執行固定路徑 `/usr/bin/pmset` 的列舉許可表；它不接受 shell、可執行路徑、環境、任意命令或引數，且程序結束時銷燬授權。該相容路徑使用 Apple 已棄用的 API，只能作為明確標記的手動安裝方案。

Developer ID 簽名且已公證的正式版則只能經過 `SMAppService` 註冊的 root Helper 寫入。Helper 僅暴露一個 XPC 方法，輸入為電源來源、模式和控制樣式的三個整數列舉；它自行生成固定許可表、清空子程序環境、沒有 shell、路徑、環境、命令或任意引數入口；請求和回覆均使用 `NSSecureCoding` 白名單。

啟用亮度恢復時，該功能僅作用於系統內建螢幕，並在本機程序內動態解析 macOS 的 `DisplayServices` 亮度介面；它不需要管理員許可權。該介面不可用或顯示器不支援時會安全跳過，不影響電源模式切換。

正式版 app 與 Helper 在 XPC 雙向使用程式碼簽名要求：daemon 只接受指定 app identifier 與 Team ID 的連線，app 只連線指定 Helper identifier 與 Team ID 的 Mach service。首次明確啟用時若 daemon 未登記，app 只呼叫一次 `SMAppService.register()`；需要批准時停止自動化並提供“開啟登入項設定”，絕不會在計時器、失敗重試、鎖屏解鎖或應用重開時再次請求管理員密碼。

## 已知限制

- 僅支援 macOS 13 及以上版本。
- 從原始碼構建的 `dist/Governor.app`、免費手動安裝 DMG 和 ZIP 都是 ad-hoc 包，未經 Apple 公證，需要使用者手動允許首次開啟；它們不能登記 `SMAppService` root Helper，但可以在每個程序首次啟用自動切換時請求管理員授權。
- High Power 只在系統實際報告支援時可選。
- 亮度恢復目前只覆蓋內建螢幕；外接顯示器的 DDC/CI 亮度不在首版範圍內。
- 首版沒有電池百分比規則、按應用規則、定時計劃、通知、學習功能或高階診斷介面。
- 選單欄應用使用 `.accessory` 啟用策略，不顯示 Dock 圖示或主視窗。

## 專案結構

```text
Sources/Governor/       菜单栏应用、系统服务与界面
Sources/GovernorCore/   可测试的自动化决策与协调逻辑
Sources/GovernorHelperSupport/  XPC 合同与 root pmset 许可表
Sources/GovernorPowerHelper/    仅执行固定许可表的 root XPC daemon
Tests/                  核心与服务测试
Resources/              应用图标
script/                 构建、测试与发布打包脚本
VERSION                 版本、构建号和发布标签
RELEASING.md            手动安装包与可选公证流程
```

## 版本

- 當前版本：`0.2.3`（build `7`）
- 釋出標籤：`v0.2.3`
- 版本名稱：**Settings hover help fix**

## 開源許可

本專案按 [MIT License](LICENSE) 開源。
