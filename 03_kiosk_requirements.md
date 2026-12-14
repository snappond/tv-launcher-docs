# キオスクホストセットアップ要件定義書（`tv-kiosk-setup`）

* **作成日**：2026年12月14日
* **版数**：1.0
* **対象リポジトリ**：`tv-kiosk-setup`（Ubuntu / Openbox / Chrome / ディスプレイ・リモコン制御側）
* **親ドキュメント**：[システム全体要件定義書](./01_system_requirements.md)

---

## 1. 概要・対象環境要件

### 1.1 位置づけ
x86_64 PC・ノートPC上の Ubuntu Server 24.04 LTS以降で、テレビ視聴専用キオスク環境（自動ログイン、X11/Openbox、公式 Google Chrome 全画面起動＆自動復旧、HDMI映像・音声出力、蓋閉じ運用、スクリーンキーボード、リモコンキーバインド、必要に応じたローカル Docker ランチャー構築）を冪等かつ非破壊でセットアップ・運用するスクリプト群。

### 1.2 プラットフォーム・ベース構成要件

| 項目 | 要件 | 採用理由・補足 |
| :--- | :--- | :--- |
| **対象ハードウェア** | **x86_64 PC / ノートPC のみ** | ARM64（Raspberry Pi等）は対象外 |
| **ベースOS** | **Ubuntu Server 24.04 LTS以降**（X11環境） | 軽量・長期サポート環境をベースにスクリプト構築 |
| **ディスプレイマネージャ / WM** | **LightDM（自動ログイン）＋ Openbox** | `startx` 単体ではなく LightDM 経由とすることで、`systemd --user`・D-Bus・PipeWire・`xdg-desktop-portal-gtk` を正常起動させ、Chrome上のファイル選択ダイアログとHDMI音声制御を安定動作させる |
| **ブラウザ** | **Google Chrome 安定版（公式APTパッケージ）** | Widevine DRM 再生互換性を確保するため Chromium ではなく公式版を使用 |
| **オーディオ基盤** | PipeWire / `pipewire-pulse` / WirePlumber | Ubuntu Server 24.04以降の標準音声基盤でのHDMI出力制御 |

---

## 2. 機能要件一覧

### 2.1 ホストOS・ブラウザ起動要件
* **FR-K-01（自動ログイン・Openboxセッション）**：OS起動時に指定ユーザーでLightDM自動ログインし、軽量な `openbox-session` を起動すること。
* **FR-K-02（全画面Chrome起動とログイン維持）**：
  * 公式 `google-chrome-stable` を `--start-fullscreen`（`F11` 全画面相当）で起動すること（`--kiosk` モードは `tv_player` タブ操作や `Ctrl+Tab` / `Ctrl+W` / `F11` / ファイルダイアログを制限する場合があるため採用しない）。
  * 通常プロファイルディレクトリ（例：`~/.config/google-chrome-tv`）と `--password-store=basic` 等を適用し、自動ログイン環境でも各動画サービスの認証情報・Cookieを維持すること。
  * Openbox起動環境で管理画面の `<input type="file">`（CSVおよびアイコン画像アップロード）のファイル選択ダイアログが正常に開くこと。
  * スクリーンセーバーおよびDPMS省電力画面消灯を無効化（`xset s off -dpms s noblank`）し、視聴中の暗転を防ぐこと。

### 2.2 ディスプレイ未接続維持・ノートPC蓋閉じ・外部出力設定
* **FR-K-03（ディスプレイ未接続時の稼働維持）**：テレビ・外部ディスプレイが未接続または電源OFFの状態で起動しても、OSおよびXorg/LightDM/Openboxセッションが起動失敗ループに陥らず稼働し続けられること（`/etc/X11/xorg.conf.d/` でのヘッドレス許容設定等）。
* **FR-K-04（ノートPC蓋閉じサスペンド抑止）**：ノートPCをテレビ台等に収納して利用できるよう、蓋を閉じた際（`HandleLidSwitch` / `HandleLidSwitchExternalPower` / `HandleLidSwitchDocked`）にサスペンドへ入らず稼働維持する設定（`logind.conf.d` およびスリープターゲットマスク制御）を `setup.sh` で選択・適用できること。
* **FR-K-05（外部ディスプレイプライマリ設定・内蔵画面制御）**：
  * `xrandr` を用い、HDMI や DisplayPort 等の外部出力ポートをプライマリ（`--primary --auto`）に設定できること。
  * ノートPC利用時に内蔵ディスプレイ（`eDP-1` 等）を無効化（`--off`）する設定を選択・適用できること。
  * `setup.sh` の再実行により出力ポートや内蔵画面制御を変更できること。

### 2.3 接続先管理・`setup.sh` 冪等＆非破壊再実行要件
* **FR-K-06（1端末1接続先固定と設定外部化）**：
  * `setup.sh` 実行時に、接続先ランチャーを以下の2択から **1つのみ** 選択・設定し、`~/.config/tv-launcher/config.env` に保存すること。
    1. **ローカル運用（端末内ランチャー）**：`http://localhost:<PORT>`（同端末にDocker＋`tv-carousel-launcher`を構築・起動）
    2. **リモート運用（別PC/NAS/専用Dockerサーバー）**：`http://<IPまたはホスト名>:<PORT>`
  * テレビ画面上から接続先を変更する機能は設けない。
* **FR-K-07（対話／非対話実行と非破壊再設定）**：
  * `setup.sh` は対話式（既存 `config.env` がある場合は現在値をデフォルト提示）およびCLI引数／環境変数による非対話実行の両方に対応すること。
  * 接続先やディスプレイ出力・リモコンプロファイル変更のためSSH等から `setup.sh` を再実行した際、**既存のChromeプロファイル（`~/.config/google-chrome-tv`）を削除・初期化せず**、動画配信サービスのログイン状態を維持したまま `config.env` のみ更新して反映できること。
* **FR-K-08（Dockerセットアップ同梱・安全性）**：
  * `setup.sh` 内に Docker Engine / Docker Compose Plugin の導入、対象ユーザーの `docker` グループ追加、Dockerサービス有効化、およびローカル運用時の `tv-carousel-launcher` コンテナ起動を含めること。
  * 既にDockerが導入・稼働済みの場合は安全にスキップし、リモート接続専用端末ではDocker導入をスキップ選択できること。
* **FR-K-09（HDMI音声出力先設定）**：PipeWire / PulseAudio（`wpctl` / `pactl`）から利用可能な出力シンク一覧を検出し、`setup.sh` で選択したHDMI音声出力シンクを `config.env`（`AUDIO_SINK`）へ保存し、Openbox起動時にデフォルト出力先として自動適用すること。
* **FR-K-10（ファイアウォール確認・案内）**：ローカルランチャー公開時（他PC・スマホ等からの管理画面アクセスや他テレビ端末共有を想定）に `ufw` が有効であれば、対象ポート（例：`8080/tcp`）の許可設定確認またはコマンド案内を行うこと。
* **FR-K-18（アプリホスト時の固定IP化）**：
  * キオスクをローカル運用（アプリホスト）としてセットアップする場合、現在アクティブなネットワーク接続を読み込み、Wi-Fi接続またはイーサネット接続のいずれかを固定IPへ変換できること。
  * 対象インターフェース、接続名、現在のIPv4アドレス／プレフィックス、デフォルトゲートウェイ、DNSは現在のNetworkManager設定または起動中の接続情報から取得し、固定IP設定へ引き継ぐこと。
  * 固定IP化では、ユーザーが選択したネットワーク接続のSSID・パスワード・イーサネット接続情報を保持し、Wi-Fi認証が失われないこと。
  * 固定IP化の適用前に、インターフェース・現在IP・ゲートウェイ・DNS・変更後の接続先を対話画面または非対話実行用引数で確認できること。
  * 固定IPの適用後は現在の接続を再接続し、LAN内からの疎通およびローカルランチャーの `/healthz` 応答を確認すること。
  * セットアップ再実行時は既存の固定IP設定をデフォルト値として提示し、未指定項目を破壊せず、インターフェースまたは接続先変更時のみ必要な設定を更新すること。
  * 固定IP化を適用できない場合（NetworkManager未対応、アクティブ接続なし、重複アドレス等）はセットアップ全体を強制的に失敗させず、エラー理由と代替案をログおよび画面へ表示すること。

### 2.4 起動待機＆自動復旧ループ（`kiosk_loop.sh`）
* **FR-K-11（接続先疎通待機）**：`config.env` の `LAUNCHER_URL`（`/healthz` またはベースURL）に対しHTTP疎通が確認できるまで待機してから Google Chrome を起動すること（ローカルDocker起動待ち・LAN内ホスト起動待ち対応）。
* **FR-K-12（クラッシュ復元バブル抑止）**：前回の異常終了時に「ページを復元しますか？」等のバブルが表示されて操作を妨げないよう、起動前にフラグ補正および `--disable-session-crashed-bubble` 等を適用すること（ログインCookieは変更しない）。
* **FR-K-13（自動復旧ループ）**：Chromeの全ウィンドウが閉じられてプロセスが終了した場合や異常終了した場合でも、数秒後に再度疎通確認から自動起動し、全画面ランチャーへ自動復旧すること。Chromeはバックグラウンドアプリによって終了を妨げられない起動設定とする。

### 2.5 スクリーンキーボード要件（`toggle_osk.sh`）
* **FR-K-14（オンデマンド起動／終了トグル）**：常駐によるメモリ消費を避けるため、リモコンボタン押下ごとにスクリーンキーボードを起動（未起動時）または終了（起動中時・メモリ解放）でトグルする方式を採用すること。第一候補は **`Onboard`**（代替候補として軽量な `matchbox-keyboard` も検討可）。
* **FR-K-15（最前面表示と入力フォーカス維持）**：
  * 全画面Google Chromeの背後に隠れないよう、`wmctrl`（`above,sticky` 指定）およびOpenbox `rc.xml` 設定によりZオーダーを最前面に維持すること。
  * `Onboard` 表示時にChromeのテキスト入力欄からフォーカスが奪われて文字入力できなくなるのを防ぐため、Openboxウィンドウルールで `<focus>no</focus>` 等を設定すること。

### 2.6 リモコン操作・`remotes/` プロファイル分離要件
* **FR-K-16（必須／任意リモコンアクション）**：エアマウス基本操作（移動・クリック・長押し）に加え、`xbindkeys`＋`xdotool`／スクリプト展開により以下の操作をリモコンボタンへ割り当て可能とすること。

| 種別 | アクションID | 実行動作 | 目的 |
| :--- | :--- | :--- | :--- |
| **必須** | `ACTION_LAUNCHER_HOME` | `Ctrl+1` 送出 | 1タブ目（ランチャー）へ復帰 |
| **必須** | `ACTION_TAB_NEXT` | `Ctrl+Tab` 送出 | ランチャー⇔視聴タブ切替 |
| **必須** | `ACTION_TAB_CLOSE` | `Ctrl+W` 送出 | 視聴タブを閉じる。最後のウィンドウが閉じられた場合は自動復旧ループがランチャーを再起動 |
| **必須** | `ACTION_FULLSCREEN` | `F11` 送出 | 全画面表示切替 |
| **必須** | `ACTION_TOGGLE_OSK` | `toggle_osk.sh` 実行 | スクリーンキーボード表示／非表示トグル |
| **任意** | `ACTION_BROWSER_BACK` | `Alt+Left` 送出 | 視聴サイト内での戻る操作 |
| **任意** | `ACTION_VOLUME_UP` / `DOWN` / `MUTE` | `pactl` 音量操作 | OS側音量／ミュート制御（未設定時はハード／OS標準動作） |

* **FR-K-17（`remotes/` プロファイル分離とOSS PR受入体制）**：
  * リモコン設定を `remotes/` 配下に機種・プロファイル単位（`remotes/default.conf`、`remotes/<model>.conf`）のシンプルな `ACTION=KEYSYM` 形式で分離すること。
  * コミュニティが他機種リモコン設定を追加・PRしやすいよう、`remotes/README.md` に `xev` を使ったキーコード確認手順、プロファイル作成方法、PR前確認事項を整備すること。
  * 修飾キーを含むボタン押下時に `xdotool` がキーリリース競合で不発にならないよう、送信タイミング制御（短いウェイトや `--clearmodifiers` 等）を考慮すること。

---

## 3. 設定ファイル・ディレクトリ構成要件

### 3.1 外部設定ファイル（`~/.config/tv-launcher/config.env`）

| 変数名 | 値例 | 説明 |
| :--- | :--- | :--- |
| `LAUNCHER_MODE` | `local` / `remote` | ランチャー配置モード |
| `LAUNCHER_URL` | `http://localhost:8080` | 固定接続先URL（1端末1接続先） |
| `LAUNCHER_IMAGE` | `ghcr.io/snappond/tv-carousel-launcher:v0.0.5` | ローカルモードで使用する公開コンテナイメージ |
| `PRIMARY_OUTPUT` | `HDMI-1` | `xrandr` プライマリ出力ポート |
| `DISABLE_INTERNAL_DISPLAY` | `true` / `false` | ノートPC内蔵画面無効化フラグ |
| `INTERNAL_OUTPUT` | `eDP-1` | 内蔵画面ポート名 |
| `AUDIO_SINK` | `alsa_output...hdmi-stereo` | HDMI音声出力シンク名（空欄時は変更なし） |
| `INHIBIT_LID_SUSPEND` | `true` / `false` | 蓋閉じサスペンド抑止フラグ |
| `REMOTE_PROFILE` | `default` | 適用する `remotes/<name>.conf` |
| `CHROME_USER_DATA_DIR` | `$HOME/.config/google-chrome-tv` | 非破壊維持されるChromeプロファイル先 |
| `NETWORK_STATIC_ENABLED` | `true` / `false` | アプリホスト時の固定IP適用フラグ |
| `NETWORK_TYPE` | `wifi` / `ethernet` / `auto` | 固定IP対象の接続方式（未指定時は現在のアクティブ接続） |
| `NETWORK_INTERFACE` | `eth0` / `wlan0` | 固定IP化対象のWi-Fiまたはイーサネットインターフェース |
| `NETWORK_CONNECTION` | `Wired connection 1` / SSID | 固定IP化対象のNetworkManager接続名 |
| `NETWORK_ADDRESS_CIDR` | `192.168.1.50/24` | 固定IPv4アドレスとプレフィックス長 |
| `NETWORK_GATEWAY` | `192.168.1.1` | デフォルトゲートウェイ |
| `NETWORK_DNS` | `192.168.1.1,1.1.1.1` | DNSサーバー一覧（カンマ区切り） |

固定IP化スクリプトは次の引数を受け付ける。

| 引数 | 値例 | 説明 |
| :--- | :--- | :--- |
| `--network-type` | `wifi` / `ethernet` / `auto` | 固定IP対象の接続方式 |
| `--interface` | `wlan0` / `eth0` | 対象インターフェースを明示 |
| `--connection` | `My-WiFi` / `Wired connection 1` | 対象NetworkManager接続名 |
| `--address` | `192.168.1.50/24` | 固定IPv4アドレスとプレフィックス |
| `--gateway` | `192.168.1.1` | デフォルトゲートウェイ |
| `--dns` | `192.168.1.1,1.1.1.1` | DNSサーバー一覧 |
| `--no-static-ip` | （値なし） | 対象接続の固定IP設定を解除し、NetworkManagerの自動取得（DHCP）へ戻す |
| `--yes` | （値なし） | 確認プロンプトを省略する非対話モード |

### 3.2 リポジトリ構成要素
* `README.md`（セットアップ手順・対応環境・ライセンス明記）
* `setup.sh`（メインセットアップ＆非破壊再設定スクリプト）
* `kiosk_loop.sh`（疎通待機・Chrome全画面起動・自動復旧ループ）
* `toggle_osk.sh`（`Onboard` オンデマンド起動／終了＋最前面制御）
* `scripts/`（ディスプレイ適用、オーディオシンク選択、リモコン設定展開ヘルパー）
* `config/`（Xorgヘッドレス設定、LightDM自動ログイン設定、Openbox `autostart` / `rc.xml` テンプレート、logind蓋閉じ抑止設定）
* `remotes/`（`README.md`、`default.conf`、サンプル・機種別プロファイル）
* `scripts/network_static.sh`（アクティブ接続検出・固定IP設定・疎通確認ヘルパー）

---

## 4. 検証・受入観点

1. **非破壊再実行検証**：`setup.sh` で `local` 接続から `remote` 接続（または出力ポート・リモコン設定変更）へ再実行変更した際、`~/.config/google-chrome-tv` 内の動画サービスログイン状態・Cookieが消失せず保持されること。
2. **ヘッドレス＆外部出力検証**：HDMI未接続状態での起動時にXorg/LightDM/Openboxが停止せず稼働継続でき、HDMI接続時は指定ポートが `--primary`（オプションで内蔵画面 `--off`）になること。
3. **蓋閉じサスペンド抑止検証**：ノートPCの蓋を閉じた状態で映像・音声出力、SSH接続、およびローカルDockerコンテナが停止しないこと。
4. **ファイル選択ダイアログ検証**：Openbox環境の Google Chrome から管理画面のCSVアップロード・カスタムアイコンアップロードのファイル選択ダイアログが正常に開き選択できること。
5. **`Onboard` 制御検証**：全画面Chrome上で `toggle_osk.sh` を実行すると `Onboard` が最前面に表示されてChromeのテキスト欄へ入力でき、再実行でプロセスが終了すること。
6. **自動復旧検証**：Chromeのタブをすべて閉じてプロセスを終了させた場合、`kiosk_loop.sh` が数秒以内に再起動し全画面ランチャーへ復帰すること。
7. **リモコン動作検証**：`remotes/default.conf` の設定により必須5操作（ランチャー復帰・タブ切替・タブ閉じ・全画面切替・OSKトグル）が意図通り動作すること。
8. **固定IP検証**：ローカルアプリホストをWi-Fi／イーサネットのいずれでもセットアップした場合、現在の接続情報を引き継ぎ固定IPv4へ切り替わり、再接続後もLAN内で `/healthz` に到達できること。再実行時にSSID・認証情報・Chromeプロファイルを破壊しないこと。
