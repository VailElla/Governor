<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor アイコン">
</p>

<h1 align="center">Governor</h1>

<p align="center">
ユーザーの空き時間と直近15秒の平均CPU利用率に基づき、macOSの電源モードを自動切り替えるメニューバーのツール。
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> `script/package_test_release.sh` によって生成された v0.2.3 資産は明確に `UNNOTARIZED` とマークされており、ソースと SHA-256 を個別に確認した後、手動でインストールできます。これらの資産は ad-hoc 署名を使用し、Apple による公証を受けておらず、Developer ID 署名や信頼済みパッケージでもありません。macOS で初めて直接開くと、Gatekeeper によってブロックされます。Apple は、`SMAppService` LaunchDaemon を含むアプリは公証を受ける必要があると要求しています。したがって、これらの手動インストールされた資産は、持続的な root Helper を登録することはできません。build 7 は、各 Governor プロセスが初めて自動切り替えを有効化する際に管理者権限を要求する際に、一度権限を取得するためのブリッジ機能を保持しています。アプリを閉じると権限は失われ、また「ログイン項目」にも表示されません。

## 機能

- Low Power、Automatic、High Power の間で利用可能なモードを自動的に選択する。
- 直近15秒のCPU使用率平均値を負荷の基準とし、瞬間値は使用しない。
- ユーザーが長時間操作していない状態で負荷が低い場合はLow Powerに移行する。操作を再開した直後に再評価を行う。
- High Powerが利用できない場合はAutomaticに自動的に戻り、機種名に基づいて能力を推測しない。
- Low Powerに移行する前に内蔵画面の明るさを保存でき、退出後は設定した待機時間を経て復旧する。
- アクティブ状態と非アクティブ状態では独立した検出間隔を使用し、デフォルト単位は秒である。アクティブ時はミリ秒、秒、分のいずれかを選択でき、非アクティブ時はミリ秒または秒を選択できる。
- 設定ウィンドウでは`English`または`中文`を選択できる。初回起動時はデフォルトで英語となる。システムの優先言語が中文であることが検出された場合、初回は中文がデフォルトとなる。ユーザーが手動で選択すると保存され、その後のシステム言語の変更によって上書きされることはない。
- 設定ウィンドウから、ルールとオプションのデフォルト値をワンクリックで復元でき、現在の自動化スイッチの状態は変更しない。
- ユーザーがシステム設定やその他のソフトウェアで手動でモードを変更したことが検出された場合、設定で自動制御を一時停止するかどうかを選択できる。
- 自動化をオフにした場合や通常で退出する場合、安全条件が満たされた後に、引き継ぎ前のモードに復旧する。
- 無料の手動インストール版は、各Governorプロセスが初めて自動切り替えを有効化する際に管理者権限を一度要求する。成功後は、この実行中の自動切り替えではパスワードの入力を繰り返す必要がなく、Governorを終了すると無効になる。
- 正式公証版は初回有効化時に`SMAppService`を通じて内蔵root Helperを登録する。管理者が「ログイン項目」で一度承認すると、画面ロック解除、退出後にアプリを再起動する場合、およびその後の有効化では管理者パスワードを再度要求されない。

## 初版ルール

| シーン | 結果 |
|---|---|
| CPU 60% 以上 | 高電力；現在の環境ではサポートされていない場合は Automatic |
| CPU 60% 未満、設定されたアイドル時間に達した | 低電力 |
| CPU 60% 未満、ユーザーが操作中 | Automatic |
| ユーザーが手動でシステムモードを変更 | デフォルトでは自動化を継続；「手動切替後自動化を一時停止」を有効にすると、一時停止し、ユーザーが「自動化を復帰」をクリックするのを待機 |
| 権限、読み取りまたは切替えに失敗 | 書き込みを継続するのを停止し、メニューバーに理由を表示 |

デフォルトの連続操作なし時間は5分です。アクティブ時はデフォルトで5秒ごとに検出し、非アクティブ時はデフォルトで1秒ごとに検出します。検出間隔の範囲は100ミリ秒から3600秒です。輝度の回復はデフォルトで有効、待機時間はデフォルトで0ミリ秒で、0～1000ミリ秒を入力できます。

## システム要件

- macOS 13 以上
- `pmset` 電源モードインターフェースをサポートする Mac（High Power の利用可能性はシステムがリアルタイムで検出する）
- Swift 6.2 以上（ソースコードからビルド時）
- 無料の手動インストール版で自動切り替えを有効にするには、ローカル管理者アカウントが必要；Governor を再起動するたびに再度認証が必要
- 持続的な root Helper を有効にするには、Developer ID 署名を受け、Apple による認証済みのアプリを使用する必要がある；管理者は初回登録時に「ログイン項目」で一度承認するだけでよい

## ソースコードからビルド

GovernorはSwift Package Managerによって管理されるSwiftUIメニューバーアプリケーションです。統一スクリプトを実行すると、古いプロセスを停止し、ビルドし、`dist/Governor.app`を生成し、ad-hoc開発署名を適用して起動します。このローカルアプリケーンパッケージはアップロードや配布には適していません：

```bash
./script/build_and_run.sh
```

ローカル開発アプリケーションパッケージのみを構築し検証する：

```bash
./script/build_and_run.sh --bundle-only
```

構築後起動し、プロセスと署名を確認する：

```bash
./script/build_and_run.sh --verify
```

デバッグおよびログモード：

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

旧バージョンのユーザー設定とアプリケーションコンテナがアップグレード後も保持されるようにするため、パッケージ生成時に bundle ID として `com.ella.MacPower` を引き続き使用する。すべての表示可能なアプリ名、バイナリ名、リリース資産名はすべて Governor である。

MacPowerからアップグレードする際は、まず古いアプリを終了し、`/Applications/MacPower.app`をごみ箱に移し、`Governor.app`をインストールしてください。両アプリを同時に保持または実行させないでください。Governorは、元の設定を引き続き読み取ることになります。

## テスト

```bash
./script/run_tests.sh
```

決定境界のテストカバレッジ、15秒CPUウィンドウ、手動修正されたオプションの一時停止、失敗停止、モードおよび輝度の復元、並行切り替え保護、言語永続化、`SMAppService`の初回登録状態機、およびroot Helperの全`pmset`許可表。システムはテスト中にtest doublesによって置き換えられる依存関係を持つ；テストでは実際の管理者権限の要求、本機のスリープ、再起動、シャットダウン、ログアウト、ネットワーク切断は行われず、実際のroot Helperの登録や起動も行われない。リリーススクリプトはdaemonの署名済みbundleレイアウト、DMG/ZIPの解圧およびマウント、署名およびSHA-256を検証する。

## 無料手動インストールパッケージ（未公証）

Apple Developer Program 会員資格がない場合、明確に `UNNOTARIZED` とマークされたドラッグイン DMG および代替 ZIP を生成できます：

```bash
./script/package_test_release.sh
```

スクリプトは Release 設定でビルドされ、ad-hoc 署名が適用される。Gatekeeper がこれを信頼済みディストリビューションと誤認しないことを確認する。DMG には `Governor.app`、`/Applications` へのドラッグインストール用ショートカット、およびセキュリティヒントが含まれる。自動切り替えを初めて有効化すると、macOS は管理者の承認を求める。承認は現在の Governor プロセス内にのみ保持され、終了後は再度承認する必要がある。現在の Apple Silicon マシン上の例出力は以下の通りである：

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

ダウンロードする側はまず SHA-256 を確認し、次に DMG を開いて `Governor.app` を `Applications` にドラッグしてください。初回起動時は macOS によってブロックされます。ダウンロード元とチェック値が信頼できることを確認した後で、『システム設定 → プライバシーとセキュリティ』から「それでも開く」を選択できます。この手動許可は現在の Mac 上での例外追加にすぎず、Developer ID 署名や Apple 公証に代わるものではありません。

DMG、ZIP、およびそれに対応する`.sha256`ファイルを同じディレクトリに置いた後、実行する：

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256は、転送の破損やファイルの変更を検出するためだけに使用され、発行者の身元を証明することはできない。`UNNOTARIZED` 手動インストールパッケージは、「署名済み」「公証済み」「Developer ID 信頼できる」「Gatekeeper の信頼対象」「登録可能な特権 Helper」といった正式版として記述してはならない。このセッションの認証ブリッジは Apple が廃止した API に依存しており、今後の macOS バージョンでは削除される可能性がある。ターミナルを使って quarantine 属性を削除したり、Gatekeeper をグローバルに無効にしたりしないこと。ソースと SHA-256 を確認した後、システム設定でこのアプリに対して「引き続き開く」例外を作成するだけにする。

## 正式 Helper の発行におけるメンテナ署名および公証手続き

`script/package_release.sh` は v0.2.3 持続型 Helper の必須手順であり、任意の装飾的なステップではない。Developer ID 署名、Apple 公証、製本、Gatekeeper 検証がすべて通過した後でなければ、`SMAppService` は root daemon を登録できない。アプリは依然として無料配布可能だが、メンテナーはこれらの Apple 証明書を保有している必要がある。これは `UNNOTARIZED` GitHub 資産への信頼表明ではない。

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

このオプション手順では、Team IDの構築・確認、公証の提出、書類の綴じ、Gatekeeper評価の実行を行い、その後、以下を生成する：

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

SHA-256ファイルは伝送整合性チェックのためにのみ使用され、発行者の身元を証明することはできません。詳細なメンテナー手順は [RELEASING.md](RELEASING.md) を参照してください。

## 権限とセキュリティ境界

Governorのアプリ側は、固定の読み取り専用`pmset -g`クエリのみを行う。無料の手動インストール版は、ユーザーが自動切り替えを明示的に有効にした後、セッションレベルの管理者認証ブリッジを使用して、固定パス`/usr/bin/pmset`の一覧許可表を実行する。これはshell、実行可能パス、環境、任意のコマンドやパラメータを受け入れず、プロセス終了時に認証を破棄する。この互換パスはAppleが廃止したAPIを使用しており、明確にマークされた手動インストール方式としてのみ利用可能である。

開発者ID署名かつ公証された正式版は、`SMAppService` で登録された root Helper によってのみ書き込むことができる。Helper は XPC メソッドを 1 つだけ公開しており、入力は電源ソース、モード、制御スタイルの 3 つの整数列挙値である。Helper は独自に固定ライセンステーブルを生成し、子プロセスの環境をクリアし、shell、パス、環境、コマンド、任意のパラメータの入力を持たない。リクエストとレスポンスはいずれも `NSSecureCoding` のホワイトリストを使用する。

輝度回復を有効にした場合、この機能はシステム内蔵画面にのみ適用され、本機プロセス内で macOS の `DisplayServices` 輝度インターフェースを動的に解析する。管理者権限は不要である。このインターフェースが利用できない、またはディスプレイがサポートしていない場合は安全にスキップされ、電源モードの切り替えには影響しない。

正式版アプリとHelperは、XPCにおける双方向のコード署名要件を満たす必要がある：daemonは指定されたapp identifierとTeam IDのみの接続を受け入れ、appは指定されたHelper identifierとTeam IDのMach serviceのみに接続する。初めて明確に有効化された際、daemonが登録されていない場合、appは`SMAppService.register()`を一度のみ呼び出す。承認が必要な場合は自動化を停止し、「ログイン設定を開く」を提供する。タイマー、失敗時の再試行、画面ロック解除、アプリの再起動時には、管理者パスワードを再度要求することは決してない。

## 既知の制限

- macOS 13以降のみ対応。
- -ソースコードからビルドされた `dist/Governor.app`、無料で手動インストールするDMGおよびZIPはいずれもad-hocパッケージであり、Appleの認証を受けておらず、ユーザーの手動許可が必要で、初回起動時にのみ有効となる。これらは`SMAppService` root Helperを登録することはできないが、各プロセスで自動切り替えが初めて有効化される際に管理者権限の要求を行うことはできる。
- High Powerは、システムが実際にサポートを報告する場合にのみ選択可能。
- -輝度復元は現在、内蔵画面のみを対象としている。外付けディスプレイのDDC/CI輝度は初版の対象外である。
- -初版にはバッテリーパーセンテージのルール、アプリ別ルール、タイマープラン、通知、学習機能、高度な診断インターフェースは含まれていない。
- -メニューバーのアプリは`.accessory`による有効化戦略を使用し、Dockアイコンやメインウィンドウは表示されない。

## プロジェクト構造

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

## バージョン

- 現在のバージョン：`0.2.3`（build `7`）
- リリースタグ：`v0.2.3`
- バージョン名：**Settings hover help fix**

## オープンソースライセンス

このプロジェクトは [MIT License](LICENSE) に従ってオープンソースです。
