<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor icon">
</p>

<h1 align="center">Governor</h1>

<p align="center">
A menu bar tool that automatically switches macOS power modes based on user idle time and the average CPU usage over the last 15 seconds.
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> The v0.2.3 packages built by `script/package_test_release.sh` are marked `UNNOTARIZED`. Verify the source and SHA-256 of each download before installing it manually. These builds use ad hoc signatures and lack both Developer ID signing and Apple notarization. Gatekeeper blocks the first launch. Apple requires notarization for apps with an `SMAppService` LaunchDaemon, so these builds cannot register a persistent root Helper. Build 7 requests administrator authorization the first time you enable automatic switching in each Governor process. Authorization expires when you quit, and no entry appears in Login Items.

## Features

- Automatically selects available modes between Low Power, Automatic, and High Power.
- Uses the average CPU usage over the last 15 seconds as the load basis, without using instantaneous values.
- Enters Low Power when the user has been inactive for a long time and the load is low; re-evaluates immediately after resuming operations.
- Automatically falls back to Automatic when High Power is unavailable, without guessing capabilities based on model name.
- You can choose to save the built-in screen brightness before entering Low Power, and it will resume after exiting after a set waiting period.
- Active and idle states use separate detection intervals, with seconds as the default unit; for active states, you can select milliseconds, seconds, or minutes, while for idle states, you can select milliseconds or seconds.
- In the settings window, you can choose `English` or `中文`. English is the default on first launch; if the system's preferred language is detected as Chinese, Chinese is the default on first launch. This setting is saved after manual selection and will not be overwritten by subsequent system language changes.
- In the settings window, you can instantly restore the default values of rules and options without changing the current automation switch state.
- When the system detects that the user manually changes the mode in system settings or other software, you can select in the settings whether to pause automatic control.
- When automation is disabled or you exit normally, the mode before takeover is restored once the security conditions are met.
- The free manual installation version requests administrator authorization once for each Governor process when automatic switching is enabled for the first time; after successful authorization, password input is not required for automatic switching during this run, and it becomes invalid after disabling the Governor.
- The notarized release registers the built-in root Helper via `SMAppService` on first enablement; after the administrator approves it once in "Login Items," the screen lock/unlock, application restart upon exit, and subsequent enablements will no longer require administrator password input.

## Default switching rules

| Scene | Result |
|---|---|
| CPU > 60% | High Power; use Automatic when the current environment does not support it |
| CPU ≤ 60%, reach the set idle time | Low Power |
| CPU ≤ 60%, user is still operating | Automatic |
| User manually changes system mode | Default: continue automation; when "Pause automation after manual switch" is enabled, pause and wait for the user to click "Resume automation" |
| Permission, read or switch failed | Stop further writing and display the reason in the menu bar |

The default continuous inactivity timeout is 5 minutes. When active, detection is performed by default every 5 seconds; when idle, detection is performed by default every 1 second; the detection interval range is 100 milliseconds to 3600 seconds. Brightness recovery is enabled by default, and the waiting time is 0 milliseconds by default; you can enter a value of 0–1000 milliseconds.

## System Requirements

- macOS 13 or later
- Macs that support the `pmset` power mode interface (availability of High Power is detected in real time by the system)
- Swift 6.2 or later (when built from source)
- The free manual installation version requires a local administrator account to enable automatic switching; authorization is required again each time Governor is reopened
- To enable persistent root Helper, an app must be signed with Developer ID and notarized by Apple; the administrator only needs to approve it once in "Sign-in Items" during initial registration

## Build from Source Code

Governor is a SwiftUI menu bar application managed by the Swift Package Manager. Running the unified script will stop the old process, build, generate `dist/Governor.app`, apply ad-hoc development signatures, and start it; this local application package is not suitable for uploading or distribution:

```bash
./script/build_and_run.sh
```

Only build and validate local development application packages:

```bash
./script/build_and_run.sh --bundle-only
```

Build, start, and verify process and signature:

```bash
./script/build_and_run.sh --verify
```

Debug and Log Mode:

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

To ensure that users of older versions' preferences and application containers are retained upon upgrade, the bundle ID for the generated package continues to use `com.ella.MacPower`; all visible application names, binary names, and release asset names are Governor.

When upgrading from MacPower, first quit the old application and move `/Applications/MacPower.app` to the Trash, then install `Governor.app`; do not allow both applications to remain retained or run simultaneously. Governor will continue to read the existing preferences.

## Test

```bash
./script/run_tests.sh
```

Test coverage of decision boundaries, a 15-second CPU window, optional pauses after manual modification, failure termination, mode and brightness recovery, concurrent switching protection, language persistence, the `SMAppService` initial registration state machine, and all `pmset` permission tables for the root Helper. System dependencies are replaced by test doubles during testing; tests do not request real administrator authorization, put the local machine to sleep, restart, shut down, log out, or disconnect from the network, nor register or launch the real root Helper. The release script verifies the daemon's signed bundle layout, DMG/ZIP decompression and mounting, signatures, and SHA-256.

## Free Manual Installation Package (UNNOTARIZED)

When there is no Apple Developer Program membership, a drag-and-install DMG and backup ZIP can be generated with a clearly marked `UNNOTARIZED`:

```bash
./script/package_test_release.sh
```

The script builds in Release mode and applies ad hoc signatures, confirming that Gatekeeper will not mistakenly treat it as a trusted distribution; the DMG contains `Governor.app`, a drag-and-drop installation shortcut pointing to `/Applications`, and security instructions. When automatic switching is first enabled, macOS will request administrator authorization; the authorization is retained only within the current Governor process and must be re-authorized after exiting. Example output on a current Apple Silicon machine is:

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

First verify the SHA-256, then open DMG and drag `Governor.app` to `Applications`. The first opening will be blocked by macOS; only when you confirm that the download source and verification value are trustworthy can you select "Still Open" in "System Settings → Privacy & Security". This manual approval only adds an exception to the current Mac, and cannot replace Developer ID signature or Apple certification.

Place DMG, ZIP, and the corresponding `.sha256` file in the same directory and run:

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256 is only used to detect transmission corruption or file changes and cannot verify the identity of the publisher. The `UNNOTARIZED` manual installation package must not be described as a "signed," "notarized," "Developer ID trusted," "trusted by Gatekeeper," or "registered privilege Helper" official release. This session authorization bridge relies on Apple's deprecated API, which may be removed in future macOS versions; do not remove the quarantine attribute via Terminal or globally disable Gatekeeper—only after verifying the source and SHA-256, set the system to create an "still open" exception for this app.

## Signing and notarizing a Helper release

`script/package_release.sh` is a mandatory step for the v0.2.3 persistent Helper, not an optional cosmetic procedure. Only after all steps—Developer ID signature, Apple certification, binding, and Gatekeeper verification—are completed can `SMAppService` register the root daemon; the application can still be distributed for free, but the maintainer must possess these Apple credentials. It is not a statement of trust in the `UNNOTARIZED` GitHub asset.

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

This optional process will build, verify the Team ID, submit notarization, bind documents, and run the Gatekeeper assessment, and subsequently generate:

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

The SHA-256 file is only used for transmission integrity checks and cannot prove the publisher's identity. For the detailed maintainer process, see [RELEASING.md](RELEASING.md).

## Permissions and Security Boundaries

The Governor app-side only performs fixed read-only `pmset -g` queries. The free manual installation version, after the user explicitly enables automatic switching, uses session-level administrator authorization bridging to execute the enumeration permission table for the fixed path `/usr/bin/pmset`; it does not accept shells, executable paths, environments, arbitrary commands, or parameters, and terminates the authorization upon process exit. This compatible path uses Apple's deprecated API and can only be used as a clearly marked manual installation solution.

In the Developer ID–signed and notarized release, only the following component can change power settings: a root Helper registered through `SMAppService`. The Helper exposes only one XPC method, whose input is three integer enums representing power source, mode, and control style; it generates its own fixed license table, clears the sub-process environment, has no shell, paths, environment, commands, or any parameter entry; requests and responses use the `NSSecureCoding` allowlist.

When brightness restoration is enabled, this feature applies only to the built-in display within the system and dynamically parses macOS's `DisplayServices` brightness interface within the local process; it does not require administrator privileges. When the interface is unavailable or the display does not support it, it safely skips the operation, without affecting power mode switching.

For the official app and Helper, bidirectional use of XPC requires code signing: the daemon accepts connections only to the specified app identifier and Team ID, and the app connects only to the Mach service of the specified Helper identifier and Team ID. When explicitly enabled for the first time and if the daemon is not registered, the app calls `SMAppService.register()` only once; when approval is required, automation is stopped and "Open login settings" is provided—the administrator password will never be requested again during timer, failure retry, screen lock/unlock, or app restart.

## Known Limitations

- Only supports macOS 13 and later versions.
- `dist/Governor.app` built from source code, and free manual installation of DMG and ZIP files are ad-hoc packages that are not Apple-verified and require the user's manual permission for the first open; they cannot register the `SMAppService` root Helper, but can request administrator authorization when automatic switching is enabled for the first time in each process.
- High Power is optional only when the system actually reports support.
- Brightness recovery currently only covers built-in screens; DDC/CI brightness for external displays is not covered in the initial release.
- The initial release lacks battery percentage rules, app-by-app rules, scheduled plans, notifications, learning features, or an advanced diagnostic interface.
- Menu bar applications use the `.accessory` activation policy, do not display Dock icons or the main window.

## Project Structure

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

## Version

- Current version: `0.2.3` (build `7`)
- Release tag: `v0.2.3`
- Version name: **Settings hover help fix**

## Open Source License

This project is open source under the [MIT License](LICENSE).
