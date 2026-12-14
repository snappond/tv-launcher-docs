# キオスク詳細設計書

- **作成日**：2026年12月14日
- **版数**：1.0
- **対象**：`tv-kiosk-setup`
- **親要件**：[キオスクホストセットアップ要件定義書](./03_kiosk_requirements.md)
- **親設計**：[システム設計書](./04_system_design.md)

---

## 1. セットアップ処理設計

`setup.sh` は対話モードと環境変数/引数による非対話モードを提供する。

推奨フロー：

1. OSとアーキテクチャを検証（Ubuntu 24.04以降、x86_64）。
2. sudo権限を確認。
3. 必要パッケージを導入。
4. Google Chrome公式リポジトリとパッケージを導入。
5. Dockerの導入またはスキップを選択。
6. 接続モードを選択。
7. ディスプレイ・内蔵画面・蓋閉じ設定を選択。
8. 音声シンクを選択。
9. リモコンプロファイルを選択。
10. ローカルアプリホストの場合はアクティブなWi-Fiまたはイーサネット接続を固定IPへ変換。
11. 設定ファイルと自動起動設定を書き込み。
12. 構成検証と再ログイン案内を表示。

再実行時は既存Chromeプロファイルとブラウザログイン情報を削除しない。

---

## 2. ディレクトリ・設定設計

### 2.1 設定ファイル

`~/.config/tv-launcher/config.env`

```bash
LAUNCHER_MODE=local
LAUNCHER_URL=http://localhost:8080
LAUNCHER_IMAGE=ghcr.io/snappond/tv-carousel-launcher:v0.0.5
PRIMARY_OUTPUT=HDMI-1
DISABLE_INTERNAL_DISPLAY=false
INTERNAL_OUTPUT=eDP-1
AUDIO_SINK=alsa_output.pci-0000_00_1f.3.hdmi-stereo
INHIBIT_LID_SUSPEND=true
REMOTE_PROFILE=default
CHROME_USER_DATA_DIR=$HOME/.config/google-chrome-tv
NETWORK_STATIC_ENABLED=true
NETWORK_TYPE=wifi
NETWORK_INTERFACE=wlan0
NETWORK_CONNECTION=My-WiFi
NETWORK_ADDRESS_CIDR=192.168.1.50/24
NETWORK_GATEWAY=192.168.1.1
NETWORK_DNS=192.168.1.1,1.1.1.1
```

環境変数展開は読み込み側で行い、設定ファイルへ秘密情報は保存しない。

### 2.2 config.env更新

- 属性キーごとに既存値を保持する。
- 引数や対話入力で指定されたキーのみ更新する。
- 不明なキーは保持する。
- 原子的に一時ファイルへ出力してリネームする。
- パーミッションはユーザーのみ読み書き可能とする。

固定IP設定を追加変更する場合は、既存の接続名・インターフェース・アドレス・ゲートウェイ・DNSをデフォルト値として提示する。各値はシェル設定として安全にクォートし、空欄はDNS変更なしとして扱う。

`setup.sh` から固定IP設定を呼び出す場合、次の引数を受け付けることを推奨する。

```bash
sudo ./setup.sh \
  --launcher-mode local \
  --network-type wifi \
  --interface wlan0 \
  --connection "My-WiFi" \
  --address 192.168.1.50/24 \
  --gateway 192.168.1.1 \
  --dns 192.168.1.1,1.1.1.1 \
  --yes
```

引数を省略して対話実行した場合は、現在のアクティブ接続と現在のIP、プレフィックス、ゲートウェイ、DNSを読み込み、各項目のデフォルト値として表示する。

---

## 3. OS構成設計

### 3.1 LightDM

自動ログイン設定をテンプレート化し、専用ユーザーへ適用する。

```ini
[Seat:*]
autologin-user=<user>
autologin-user-timeout=0
greeter-session=lightdm-gtk-greeter
```

既存設定との競合を避けるため、専用drop-inまたは設定セクション更新として冪等に適用する。

### 3.2 Openbox

Openboxの `autostart` に以下を登録する。

```bash
xset s off -dpms s noblank &
~/.local/bin/kiosk_loop.sh &
```

ディスプレイ設定と音声設定を先に適用してからChromeを起動する。

### 3.3 Xorgヘッドレス設定

ディスプレイ未接続でもXorgが失敗しない設定を、環境を確認して適用する。実機グラフィックスドライバーやGPU構成に影響を与えない範囲で、Virtual display設定を利用する。

---

## 4. ディスプレイ設計

### 4.1 起動時フロー

1. `xrandr --query`で利用可能出力を取得。
2. `PRIMARY_OUTPUT` が存在する場合は `--primary --auto` を適用。
3. `DISABLE_INTERNAL_DISPLAY=true`かつ`INTERNAL_OUTPUT`が存在する場合は`--off`。
4. 失敗時はログへ記録し、設定変更後の再実行を案内。

### 4.2 再実行

出力ポート変更時はアプリを再起動せず、現在セッションへ `xrandr` を適用する。永久設定は次回ログイン時にもOpenbox起動処理で適用する。

---

## 5. 蓋閉じ・電源設計

`INHIBIT_LID_SUSPEND=true`の場合、`/etc/systemd/logind.conf.d/`へ以下を設定する。

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

変更後は `systemctl restart systemd-logind`を実行する。対象ホストが共用環境の場合、影響範囲をsetupの案内へ明示する。

スリープターゲットは要件上の選択としてマスク可能にする。

---

## 6. ネットワーク固定IP設計

固定IP化は `LAUNCHER_MODE=local` の場合のみ有効とする。リモート接続専用キオスクやアプリホストではない端末は変更しない。

### 6.1 NetworkManagerによる接続検出

Ubuntu 24.04以降に`NetworkManager`と`network-manager` CLIが導入されていない場合は、セットアップ時に導入して選択したネットワーク接続を管理する。

次の情報を利用してアクティブ接続を検出する。

| 項目 | 取得元 |
| :--- | :--- |
| インターフェース | `ip -4 route show default`のデフォルト経路、または`nmcli device status` |
| 接続名 | `nmcli -g GENERAL.CONNECTION device show <interface>` |
| 接続種別 | `nmcli -g GENERAL.TYPE device show <interface>`（`ethernet` / `wifi`） |
| IPv4アドレス・プレフィックス | `nmcli -g IP4.ADDRESS device show <interface>` |
| デフォルトゲートウェイ | `nmcli -g IP4.GATEWAY device show <interface>` |
| DNS | `nmcli -g IP4.DNS device show <interface>` |

Wi-Fi接続では接続名、SSID、セキュリティ方式、認証情報を保持する。接続変更は`ipv4.method`、アドレス、ゲートウェイ、DNSのみとし、`802-11-wireless`セクションは変更しない。イーサネット接続では有線接続プロファイルのメタデータとケーブル種別を保持する。

複数のアクティブ接続がある場合は、デフォルト経路のインターフェースを候補として提示し、対話モードではユーザーに接続方式と対象インターフェースを選択させる。

選択可能な接続方式は次のとおり。

| `NETWORK_TYPE` | 動作 |
| :--- | :--- |
| `auto` | デフォルト経路の現在の接続方式を使用 |
| `wifi` | Wi-Fiインターフェースと接続プロファイルを対象とする |
| `ethernet` | イーサネットインターフェースと接続プロファイルを対象とする |

非対話モードでは、指定された`NETWORK_TYPE`に基づいて対象接続を決定する。接続方式を省略した場合は既存設定または現在のアクティブ接続をデフォルトとし、複数候補がある場合は対話モードへ切り替えるか、曖昧さをエラーとして報告する。Wi-Fi指定時はSSIDまたは接続名、イーサネット指定時はインターフェースまたは有線接続名を確認する。

### 6.2 固定IP変換フロー

1. 対話モードでは接続方式（現在値／Wi-Fi／イーサネット）を選択する。非対話モードでは`--network-type`または`NETWORK_TYPE`を使用する。
2. 対象インターフェースと接続名を特定する。
3. 現在のアドレス、プレフィックス、ゲートウェイ、DNSを読み込む。
4. 既存`config.env`がある場合は既存固定値を優先し、それがない項目は現在の接続値をデフォルトとして表示する。
5. ユーザーまたはスクリプト引数でIP、プレフィックス、ゲートウェイ、DNS、インターフェース、接続名を個別に上書きできる。
6. ユーザーが変更しない場合のみ、現在値を固定IPへ引き継ぐ。
7. アドレスが指定ネットワーク範囲内であること、ゲートウェイとDNSが有効なIPv4であることを検証する。
8. 固定IP候補がLAN上ですでに別ホストによって使用されていないか確認する。
9. 現在のNetworkManager接続プロファイル全体をバックアップする。
10. 対象接続へ次の設定を適用する。

```bash
nmcli connection modify "$NETWORK_CONNECTION" \
  ipv4.method manual \
  ipv4.addresses "$NETWORK_ADDRESS_CIDR" \
  ipv4.gateway "$NETWORK_GATEWAY" \
  ipv4.dns "$NETWORK_DNS"
nmcli connection up "$NETWORK_CONNECTION"
```

固定IPへの切替はルーター側のDHCP予約設定と併用することを推奨し、固定IP設定とルーターのDHCPプール範囲が衝突しないよう案内する。

### 6.3 適用後の検証

適用後に次を順番に確認する。

1. `NETWORK_INTERFACE`へ`NETWORK_ADDRESS_CIDR`が割り当てられている。
2. デフォルトゲートウェイへ疎通できる。
3. DNS設定が適用されている。
4. `127.0.0.1`またはホストIPの`/healthz`へHTTP応答がある。

検証に失敗した場合はバックアップしたNetworkManagerプロファイルへロールバックし、接続を再起動する。ロールバック後も失敗する場合はDHCPへ戻すか、ネットワーク接続を手動復旧する案内をログへ記録する。

### 6.4 再実行時の保持

- `NETWORK_INTERFACE`または`NETWORK_CONNECTION`が未指定の場合は既存固定IP設定を保持する。
- 同じ接続名・インターフェースの場合はアドレス・ゲートウェイ・DNSのみ必要に応じて更新する。
- 接続先からイーサネットへ切り替える場合はイーサネット側のアクティブプロファイルを検出し、Wi-Fi接続は無効化せずプロファイルを保持する。
- イーサネットからWi-Fiへ切り替える場合はWi-Fi接続のSSID・認証情報を保持し、イーサネット接続プロファイルは削除せず無効化する。
- Chromeプロファイル、Dockerボリューム、LAN内ホスト構成は固定IP変更時に変更しない。

固定IP適用を失敗してもセットアップ自体は継続し、`NETWORK_STATIC_ENABLED=false`として警告ログを残す。エラー内容はアクティブ接続なし、NetworkManager未対応、アドレス競合、ゲートウェイ到達不能等に分類する。

`--no-static-ip`が指定された場合は固定IPの適用ではなく、対象接続をDHCPへ戻す。

```bash
nmcli connection modify "$NETWORK_CONNECTION" \
  ipv4.method auto \
  ipv4.addresses "" \
  ipv4.gateway "" \
  ipv4.dns ""
nmcli connection up "$NETWORK_CONNECTION"
```

DHCPへ戻す場合も変更前の接続プロファイルをバックアップし、疎通確認に失敗した場合はバックアップへロールバックする。

---

## 7. Docker設計

### 7.1 ローカルモード

ローカルモードでは次を行う。

1. Docker EngineとCompose Pluginが未導入なら導入。
2. 対象ユーザーを`docker`グループへ追加。
3. Dockerサービスを有効化・起動。
4. 公開済みの `LAUNCHER_IMAGE` をpullする。
5. 同梱Compose設定でコンテナを起動する。
6. `/healthz`が応答するまで待機。

### 7.2 リモートモード

リモートモードではDocker導入を省略できる。既にDockerが導入済みでもランチャーコンテナへ変更を加えない。

---

## 8. Chrome起動設計

### 8.1 起動コマンド

```bash
google-chrome-stable \
  --start-fullscreen \
  --disable-session-crashed-bubble \
  --disable-background-mode \
  --password-store=basic \
  --user-data-dir="$CHROME_USER_DATA_DIR" \
  "$LAUNCHER_URL"
```

クラッシュフラグ補正はChromeのプロファイルを削除せず、履歴復元バブル抑止のみを目的とする。

### 8.2 プロセス監視

`kiosk_loop.sh` は無限ループでChromeを監視する。最後のウィンドウを閉じたときにChromeのバックグラウンド実行が残らないよう `--disable-background-mode` を指定する。

疑似処理：

```bash
while true; do
  wait_for_launcher
  google-chrome-stable ... &
  chrome_pid=$!
  wait "$chrome_pid"
  sleep 3
done
```

Chromeがバックグラウンドプロセス化して単一インスタンスへハンドオフする場合があるため、プロセス終了判定はPIDだけでなくブラウザプロセス群の有無を確認する。

全タブ閉鎖はプロセス終了とみなし、再起動する。

---

## 9. Chrome復旧設計

異常終了時は数秒のバックオフを設け、接続先疎通確認を再実行してから起動する。

`/healthz`応答に失敗する間はループで待機し、Chromeを起動しない。

---

## 10. 音声設計

起動時に利用可能な音声シンクを取得する。

```bash
pactl list short sinks
wpctl status
```

選択された`AUDIO_SINK`はOpenbox起動時に適用する。

```bash
pactl set-default-sink "$AUDIO_SINK"
```

エラー時はログへ記録し、システム既定シンクを維持する。

---

## 11. スクリーンキーボード設計

`toggle_osk.sh`はプロセス名またはPIDでOnboardの起動状態を判定する。

| 状態 | 処理 |
| :--- | :--- |
| 未起動 | Onboardを起動 |
| 起動中 | Onboardプロセスへ終了指示 |

起動時は以下を適用する。

- `wmctrl -r Onboard -b add,above,sticky`
- Openboxウィンドウルールでフォーカス奪取を抑止

終了時はプロセスとウィンドウを確実に終了し、Chromeへフォーカスを戻さずテキスト入力状態を維持する。

---

## 12. リモコン設計

### 12.1 プロファイル形式

`ACTION=KEYSYM`

例：

```text
ACTION_LAUNCHER_HOME=XF86HomePage
ACTION_TAB_NEXT=XF86AudioNext
ACTION_TAB_CLOSE=XF86AudioPlay
ACTION_FULLSCREEN=XF86Display
ACTION_TOGGLE_OSK=XF86Keyboard
ACTION_BROWSER_BACK=XF86Back
ACTION_VOLUME_UP=XF86AudioRaiseVolume
ACTION_VOLUME_DOWN=XF86AudioLowerVolume
ACTION_VOLUME_MUTE=XF86AudioMute
```

未知のACTIONは警告してスキップし、必須アクションの未設定はsetup検証で警告する。

### 12.2 実行方式

各アクションは `xbindkeys`からスクリプトへ渡し、スクリプトがアクションを実行する。

| アクション | 実行 |
| :--- | :--- |
| ランチャー復帰 | `xdotool key --clearmodifiers ctrl+1` |
| タブ切替 | `xdotool key --clearmodifiers ctrl+Tab` |
| タブ閉じ | `xdotool key --clearmodifiers ctrl+w` |
| 全画面切替 | `xdotool key --clearmodifiers F11` |
| OSKトグル | `toggle_osk.sh` |
| 戻る | `xdotool key --clearmodifiers alt+Left` |
| 音量 | `wpctl`または`pactl` |

キーリリース競合を避けるため、修飾キーの送信時は`--clearmodifiers`と短いウェイトを使用する。

---

## 13. ファイアウォール設計

ローカルランチャーをLANへ公開する場合、`ufw`が有効なら以下を案内または確認する。

```bash
sudo ufw allow 8080/tcp
```

リモートモードの端末ではランチャーを公開しないため、ポート開放を自動設定しない。

---

## 14. ログ設計

- セットアップログは `~/.local/share/tv-launcher/setup.log`
- Chromeループログは `~/.local/share/tv-launcher/kiosk.log`
- 重要なエラーは標準出力とログへ同時出力。

ログは接続先URLやシステム識別子を含めてもよいが、ブラウザCookieや認証情報を記録しない。

---

## 15. 冪等性チェック

`setup.sh` 再実行時に以下を保証する。

| 対象 | 再実行時の動作 |
| :--- | :--- |
| Chromeプロファイル | 削除・初期化しない |
| config.env | 指定項目のみ更新 |
| Docker | 導入済みならスキップ |
| ランチャーコンテナ | 必要時のみ再作成 |
| Openbox設定 | 再配置可能なテンプレートへ上書き |
| リモコン設定 | 選択プロファイルのみ再展開 |
| 蓋閉じ設定 | 同じ内容なら変更なし |
| 固定IP設定 | 接続名・インターフェースが既存の場合はアドレスを保持し、未指定項目を変更しない |

