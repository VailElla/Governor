<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <strong>한국어</strong><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor 아이콘">
</p>

<h1 align="center">Governor</h1>

<p align="center">
사용자의 비활동 시간과 최근 15초 평균 CPU 사용률에 따라 macOS 전원 모드를 자동으로 전환하는 메뉴 표시줄 도구.
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> `script/package_test_release.sh`로 생성된 v0.2.3 자산은 `UNNOTARIZED`로 명시적으로 표시되어 있으며, 출처와 SHA-256을 하나씩 확인한 후 수동으로 설치할 수 있습니다. 이 자산들은 ad-hoc 서명을 사용하고 Apple 공증을 거치지 않았으며, Developer ID 서명이나 신뢰받는 배포 패키지가 아니므로 macOS에서 처음 직접 열 때 Gatekeeper에 의해 차단됩니다. Apple은 `SMAppService` LaunchDaemon을 포함하는 앱이 반드시 공증을 거쳐야 한다고 요구하므로, 이러한 수동 설치된 자산은 지속적인 root Helper를 등록할 수 없습니다. build 7은 각 Governor 프로세스가 처음 자동 전환을 활성화할 때 요청하는 관리자 권한 승인을 보류합니다. 앱을 종료하면 권한 승인이 만료되며, "로그인 항목"에도 나타나지 않습니다.

## 기능

- Low Power, Automatic 및 High Power 중에서 사용 가능한 모드를 자동으로 선택합니다.
- 최근 15초 평균 CPU 사용률을 부하 기준으로 하며,瞬时값은 사용하지 않습니다.
- 사용자가 장시간 조작하지 않고 부하가 낮을 때 Low Power 모드로 진입하며, 조작을 재개한 직후 즉시 재평가합니다.
- High Power가 사용 불가능한 경우 자동으로 Automatic 모드로 복귀하며, 모델명에 따른 능력 추측은 하지 않습니다.
- Low Power 모드로 진입하기 전에 내장 화면 밝기를 저장할 수 있으며, 종료 후 설정된 대기 시간이 지나면 복원됩니다.
- 활성 및 비활성 상태는 별도의 감지 간격을 사용하며, 기본 단위는 모두 초입니다; 활성 상태에서는 밀리초, 초 또는 분을 선택할 수 있고, 비활성 상태에서는 밀리초 또는 초를 선택할 수 있습니다.
- 설정 창에서는 `English` 또는 `中文`을 선택할 수 있습니다. 처음 실행 시 기본적으로 영어이며, 시스템에서 우선 언어가 중국어로 감지되면 처음부터 기본적으로 중국어로 설정됩니다. 사용자가 수동으로 선택하면 저장되며, 이후 시스템 언어가 변경되어도 덮어쓰이지 않습니다.
- 설정 창에서 규칙 및 옵션의 기본값을 한 번의 조작으로 복원할 수 있으며, 현재 자동화 스위치 상태는 변경되지 않습니다.
- 사용자가 시스템 설정 또는 다른 소프트웨어에서 수동으로 모드를 변경하는 것을 감지하면, 설정에서 자동 제어를 중단할지 선택할 수 있습니다.
- 자동화를 끄거나 정상적으로 종료할 때, 보안 조건이 충족된 후 인수 전 모드로 복원됩니다.
- 무료 수동 설치 버전은 각 Governor 프로세스가 처음으로 자동 전환을 활성화할 때 관리자 권한을 한 번 요청하며, 성공 후 이번 실행 중의 자동 전환은 비밀번호를 반복 입력할 필요가 없으며, Governor를 끄면 해제됩니다.
- 정식 공증 버전은 처음 활성화될 때 `SMAppService`를 통해 내장 root Helper를 등록하며, 관리자가 "로그인 항목"에서 한 번 승인하면 잠금 화면 해제, 종료 후 앱 재실행 및 이후 활성화 시 모두 다시 관리자 비밀번호를 요청하지 않습니다.

## 최초 규칙

| 시나리오 | 결과 |
|---|---|
| CPU 60% 초과 | 고전력; 현재 환경에서 지원되지 않을 때 자동 모드 사용 |
| CPU 60% 미만이며 설정된 비활동 시간 도달 | 저전력 |
| CPU 60% 미만이면서 사용자가 여전히 조작 중 | 자동 모드 |
| 사용자가 시스템 모드를 수동으로 변경 | 기본적으로 자동화 계속; "수동 전환 후 자동화 일시 중지"를 활성화하면 일시 중지하고 사용자가 "자동화 복원"을 클릭할 때까지 대기 |
| 권한, 읽기 또는 전환 실패 | 쓰기 계속을 중지하고 메뉴 표시줄에 원인을 표시 |

기본 연속 작업 없음 시간은 5분입니다. 활성 상태일 때는 기본적으로 5초마다 감지되며, 비활성 상태일 때는 기본적으로 1초마다 감지됩니다. 감지 간격 범위는 100밀리초에서 3600초입니다. 밝기 복원은 기본적으로 활성화되어 있으며, 대기 시간은 기본적으로 0밀리초이고, 0–1000밀리초를 입력할 수 있습니다.

## 시스템 요구 사항

- macOS 13 이상
- 시스템의 `pmset` 전력 모드 인터페이스를 지원하는 Mac (High Power의 사용 가능 여부는 시스템이 실시간으로 감지)
- Swift 6.2 이상 (소스 코드로 빌드 시)
- 무료 수동 설치 버전은 자동 전환을 활성화할 때 로컬 관리자 계정이 필요하며, Governor를 다시 열 때마다 다시 권한을 부여해야 함
- 지속적인 root Helper를 활성화하려면 Developer ID 서명을 받고 Apple에 공증된 앱을 사용해야 하며, 관리자는 처음 등록 시 "로그인 항목"에서 한 번만 승인하면 됨

## 소스 코드로 빌드하기

Governor는 Swift Package Manager가 관리하는 SwiftUI 메뉴줄 애플리케이션입니다. 통합 스크립트를 실행하면 기존 프로세스와 빌드를 중지하고 `dist/Governor.app`을 생성하며 ad-hoc 개발 서명을 적용하고 시작합니다; 이 로컬 애플리케이션 패키지는 업로드하거나 배포하기에 적합하지 않습니다:

```bash
./script/build_and_run.sh
```

로컬 개발 애플리케이션 패키지만 구축하고 검증:

```bash
./script/build_and_run.sh --bundle-only
```

구축 후 시작하고 프로세스 및 서명을 확인하세요:

```bash
./script/build_and_run.sh --verify
```

디버그 및 로그 모드:

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

이전 버전 사용자의 선호 사항과 애플리케이션 컨테이너가 업그레이드 후에도 유지되도록 하기 위해, 패키지 생성 시 bundle ID는 계속 `com.ella.MacPower`를 사용합니다. 모든 표시되는 애플리케이션 이름, 바이너리 이름 및 릴리스 자산 이름은 모두 Governor입니다.

MacPower로 업그레이드할 때는 먼저 기존 애플리케이션을 종료하고 `/Applications/MacPower.app`을 휴지통으로 이동한 뒤 `Governor.app`을 설치하세요. 두 애플리케이션이 동시에 유지되거나 실행되지 않도록 하세요. Governor는 기존 설정을 계속 읽어갈 것입니다.

## 테스트

```bash
./script/run_tests.sh
```

테스트는 의사결정 경계, 15초 CPU 창, 수동 수정된 선택적 일시 중지, 실패 중지, 모드 및 밝기 복원, 동시 전환 보호, 언어 로컬라이제이션, `SMAppService`의 첫 등록 상태 머신, 그리고 root Helper의 모든 `pmset` 허가 테이블을 커버합니다. 시스템은 테스트에서 test doubles로 대체되는 것을 의존합니다; 테스트는 실제 관리자의 권한 요청, 본체의 수면, 재부팅, 종료, 로그아웃 또는 네트워크 단절을 요청하지 않았으며, 실제 root Helper를 등록하거나 시작하지도 않았습니다. 릴리스 스크립트는 daemon의 서명된 bundle 레이아웃, DMG/ZIP 압축 해제 및 마운트, 서명 및 SHA-256을 검증합니다.

## 무료 수동 설치 패키지 (UNNOTARIZED)

Apple Developer Program 회원 자격이 없을 때, `UNNOTARIZED`로 명시적으로 표시된 끌어서 설치 DMG와 백업 ZIP을 생성할 수 있습니다:

```bash
./script/package_test_release.sh
```

스크립트는 Release 설정으로 빌드되어 ad-hoc 서명을 적용하며, Gatekeeper가 이를 신뢰받는 배포판으로 잘못 간주하지 않도록 확인합니다. DMG에는 `Governor.app`, `/Applications`를 가리키는 끌어서 설치하기 빠른 시작 및 보안 안내가 포함되어 있습니다. 자동 전환을 처음 활성화할 때 macOS는 관리자 권한을 요청합니다. 권한은 현재 Governor 프로세스에만 유지되며, 종료 후에는 다시 권한을 부여해야 합니다. 현재 Apple Silicon 기기에서의 예시 출력은 다음과 같습니다:

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

다운로드하는 쪽은 먼저 SHA-256을 확인한 후 DMG를 열고 `Governor.app`을 `Applications`로 끌어다 놓아야 합니다. 처음 열면 macOS에 의해 차단될 수 있습니다. 다운로드 출처와 검증값이 신뢰할 수 있다는 것을 확인한 후에만 "시스템 설정 → 개인정보 및 보안"에서 "그래도 열기"를 선택할 수 있습니다. 이 수동 허용은 현재 Mac에서 예외를 추가하는 것에 불과하며, Developer ID 서명이나 Apple 공증을 대체할 수는 없습니다.

DMG, ZIP 및 해당 `.sha256` 파일을 같은 디렉터리에 두고 실행하세요:

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256은 전송 손상이나 파일 변경을 탐지하는 데만 사용되며, 발행자의 신원을 증명할 수는 없습니다. `UNNOTARIZED` 수동 설치 패키지는 "서명됨", "공증됨", "Developer ID 신뢰 가능", "Gatekeeper 신뢰", 또는 "등록 가능한 특권 Helper"인 공식 릴리스 버전으로 기술되어서는 안 됩니다. 이 세션 권한 브리징은 Apple이 폐기한 API에 의존하며, 향후 macOS 버전에서 이를 제거할 수 있습니다. 터미널을 사용해 quarantine 속성을 제거하거나 Gatekeeper를 전체적으로 비활성화하지 마십시오. 출처와 SHA-256을 확인한 후에만 시스템 설정으로 이 앱에 대해 "계속 열기" 예외를 생성하십시오.

## 공식 Helper의 유지보수자 서명 및 공증 절차

`script/package_release.sh`는 v0.2.3 지속형 Helper의 필수 절차이며, 선택적 미화 단계가 아닙니다. Developer ID 서명, Apple 공증, 제본 및 Gatekeeper 인증이 모두 통과된 후에만 `SMAppService`가 root daemon을 등록할 수 있습니다. 앱은 여전히 무료로 배포될 수 있지만, 유지보수자는 이러한 Apple 인증 정보를 반드시 보유해야 합니다. 이는 `UNNOTARIZED` GitHub 자산에 대한 신뢰 선언이 아닙니다.

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

이 선택 가능한 절차는 Team ID를 구축하고 확인하며, 공증을 제출하고, 서류를 묶고, Gatekeeper 평가를 실행한 뒤, 다음을 생성합니다:

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

SHA-256 파일은 전송 무결성 검사를 위해서만 사용되며, 배포자의 신원을 증명할 수는 없습니다. 세부적인 유지보수 절차는 [RELEASING.md](RELEASING.md)를 참조하십시오.

## 권한 및 보안 경계

Governor의 앱 측은 고정된 읽기 전용 `pmset -g` 조회만 수행합니다. 무료 수동 설치 버전은 사용자가 자동 전환을 명시적으로 활성화한 후, 세션 단위 관리자 권한 브리지가 고정 경로 `/usr/bin/pmset`의 엔트리 목록 허가 테이블을 실행하도록 허용하며, 이는 셸, 실행 가능 경로, 환경, 임의의 명령 또는 매개변수를 받아들이지 않고 프로세스 종료 시 권한을 소멸시킵니다. 이 호환 경로는 Apple이 폐기한 API를 사용하며, 명시적으로 표시된 수동 설치 방식으로만 사용될 수 있습니다.

개발자 ID 서명 및 공증된 정식 버전은 `SMAppService`에 등록된 root Helper에 의해서만 기록될 수 있습니다. Helper는 XPC 메서드 하나만 노출하며, 입력값은 전원 소스, 모드, 제어 스타일의 세 개 정수 엔트로피입니다. Helper는 자체적으로 고정 라이선스 테이블을 생성하고 하위 프로세스 환경을 초기화하며, 셸, 경로, 환경, 명령 또는 임의의 매개변수 입구가 없으며, 요청과 응답 모두 `NSSecureCoding` 화이트리스트를 사용합니다.

밝기 복원을 활성화하면 이 기능은 시스템 내장 화면에만 적용되며, 로컬 프로세스 내에서 macOS의 `DisplayServices` 밝기 인터페이스를 동적으로 해석합니다. 이 기능은 관리자 권한이 필요하지 않습니다. 해당 인터페이스가 사용할 수 없거나 디스플레이가 지원하지 않을 경우 안전하게 건너뛰며, 전원 모드 전환에는 영향을 주지 않습니다.

정식 버전 app과 Helper는 XPC에서 양방향으로 코드 서명 요구 사항을 사용합니다: daemon은 지정된 app identifier과 Team ID만 연결을 받으며, app은 지정된 Helper identifier과 Team ID의 Mach service만 연결합니다. 처음 명확히 활성화될 때 daemon이 등록되어 있지 않다면 app은 `SMAppService.register()`를 단 한 번만 호출합니다; 승인이 필요할 때는 자동화를 중단하고 "로그인 설정 열기"를 제공하며, 타이머, 실패 후 재시도, 잠금 해제, 앱 재시작 시에는 절대 다시 관리자 비밀번호를 요청하지 않습니다.

## 알려진 제한

- macOS 13 이상 버전만 지원됩니다.
- 소스 코드로 빌드한 `dist/Governor.app`, 무료로 수동으로 DMG 및 ZIP을 설치하는 것은 ad-hoc 패키지이며 Apple 공증을 거치지 않았고, 사용자가 처음 열 때 수동 허가를 받아야 합니다; 이 패키지는 `SMAppService` root Helper를 등록할 수 없지만, 각 프로세스가 처음 자동 전환을 활성화할 때 관리자 권한을 요청할 수는 있습니다.
- High Power는 시스템이 실제로 지원을 보고할 때만 선택 가능합니다.
- 밝기 복원은 현재 내장 화면에만 적용됩니다; 외장 디스플레이의 DDC/CI 밝기는 첫 버전 범위에 포함되지 않습니다.
- 첫 버전에는 배터리 비율 규칙, 앱별 규칙, 타이머 일정, 알림, 학습 기능 또는 고급 진단 인터페이스가 없습니다.
- 메뉴 표시줄 앱은 `.accessory` 활성화 전략을 사용하며, Dock 아이콘이나 메인 창을 표시하지 않습니다.

## 프로젝트 구조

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

## 버전

- 현재 버전：`0.2.3`（build `7`）
- 릴리스 태그：`v0.2.3`
- 버전 이름：**Settings hover help fix**

## 오픈소스 라이선스

이 프로젝트는 [MIT 라이선스](LICENSE)에 따라 오픈소스입니다.
