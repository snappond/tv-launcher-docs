# システム設計書

- **作成日**：2026年12月14日
- **版数**：1.0
- **対象システム**：リモコン操作型 動画配信ランチャーシステム
- **親要件**：
  - [システム全体要件定義書](./01_system_requirements.md)
  - [ランチャーアプリ要件定義書](./02_launcher_requirements.md)
  - [キオスクホストセットアップ要件定義書](./03_kiosk_requirements.md)
- **詳細設計**：
  - [ランチャー詳細設計書](./05_launcher_design.md)
  - [キオスク詳細設計書](./06_kiosk_design.md)

---

## 1. 設計方針

本システムは、責務を次の2リポジトリに分離する。

| リポジトリ | 主責務 | 実行境界 |
| :--- | :--- | :--- |
| `tv-carousel-launcher` | アプリ一覧・API・管理画面・カルーセル・永続化・アイコン管理・GHCRリリース | GHCR公開イメージをDockerコンテナで実行 |
| `tv-kiosk-setup` | OS/セッション・Chrome・ディスプレイ・音声・リモコン・Docker起動補助 | Ubuntuホスト |

共通原則は以下のとおり。

1. 1ランチャーインスタンスにつきアプリ一覧は1つ。
2. LAN内利用を前提とし、Phase 1では認証を設けない。
3. キオスク端末は接続先を永続設定から参照し、画面上では変更しない。
4. ホストの再セットアップはChromeプロファイルを含むユーザーデータを保持する非破壊操作とする。
5. すべての登録経路はランチャー側で同一の検証・重複判定・UUID採番を通す。
6. ローカルランチャーをホストするキオスクでは、アクティブなWi-Fiまたはイーサネット接続の現在値をデフォルトとして読み込み、接続方式・インターフェース・接続名・IPv4を対話または引数で上書きして固定IPへ変換する。

---

## 2. システム構成

```mermaid
flowchart LR
    subgraph 操作端末
        PC["PCブラウザ"]
        Phone["スマートフォンブラウザ"]
    end

    subgraph LAN
        Launcher["tv-carousel-launcher"]
        Kiosk["tv-kiosk-setup"]
    end

    subgraph 外部サービス
        Apps["TVer / ABEMA / YouTube / 各配信・会議サービス"]
    end

    PC -->|"HTTP / 管理API"| Launcher
    Phone -->|"HTTP / 管理API"| Launcher
    Kiosk -->|"HTTP / launch・healthz"| Launcher
    Kiosk -->|"Chromiumブラウザ表示"| Apps
```

### 2.1 実行形態

| モード | ランチャー配置 | キオスク接続先 |
| :--- | :--- | :--- |
| 単独運用 | キオスク端末のDocker | `http://localhost:8080` |
| 1台ホスト共有 | 1台目キオスク端末のDocker | 1台目はlocalhost、他端末はホストIP |
| 専用サーバー | NASまたはDockerサーバー | サーバーIPまたはホスト名 |

ホスト停止時のフェイルオーバーは実装しない。

ランチャーイメージは `ghcr.io/snappond/tv-carousel-launcher` から配布する。初期リリース `v0.0.1`、クリック操作を修正した `v0.0.2`、離脱確認を廃止した `v0.0.3` を公開し、Composeでは利用バージョンを明示する。ホスト側でソースコードを取得・ビルドせずに起動できる。

---

## 3. コンポーネント設計

### 3.1 ランチャー

```text
tv-carousel-launcher/
├── cmd/launcher/main.go
├── internal/
│   ├── app/
│   ├── httpapi/
│   ├── store/
│   ├── icon/
│   └── preset/
├── web/
│   ├── launcher/
│   ├── admin/
│   └── shared/
├── presets/
│   └── presets.json
├── compose.yml
├── Dockerfile
└── README.md
```

主要コンポーネントは次のとおり。

| コンポーネント | 責務 |
| :--- | :--- |
| HTTPサーバー | 静的配信、REST API、ヘルスチェック |
| AppService | 登録検証、重複判定、UUID採番、並び替え |
| SQLiteStore | トランザクション、永続化、マイグレーション |
| IconService | favicon取得、検証済みアップロード、キャッシュ配信 |
| PresetService | 標準プリセット読込、重複状態付与 |
| ImportService | CSV文字コード判定、行検証、部分登録 |
| BackupService | バージョン付きJSON出力 |

### 3.2 キオスク

```text
tv-kiosk-setup/
├── setup.sh
├── kiosk_loop.sh
├── toggle_osk.sh
├── scripts/
├── config/
├── remotes/
├── compose.yml（ローカルランチャー用テンプレート）
└── README.md
```

主要処理は `setup.sh` による冪等セットアップと、Xセッション起動時の `kiosk_loop.sh` 実行で構成する。

---

## 4. データフロー

### 4.1 手動・プリセット・CSV登録共通フロー

```mermaid
sequenceDiagram
    participant Client as 操作端末
    participant API as HTTP API
    participant App as 登録サービス
    participant DB as SQLite
    participant Icon as アイコンサービス

    Client->>API: 登録リクエスト
    API->>App: 正規化・検証依頼
    App->>App: スキーム/ホスト検証
    App->>DB: URL完全一致で重複検索
    alt 重複
        App-->>API: 409 Conflict
    else 新規
        App->>App: UUIDv4採番
        App->>DB: apps追加
        App->>Icon: アイコン処理（非同期可能）
        App-->>API: 登録結果
    end
```

正規化項目は次のとおり。

| 項目 | 処理 |
| :--- | :--- |
| name | trim（半角・全角スペースを含む）後に保存 |
| url | trim後に `http://` または `https://`、ホスト部を検証 |
| enabled | デフォルトは `true`、CSV未指定時も有効 |
| sort_order | 登録時は既存有効・無効を問わず末尾 |

### 4.2 カルーセル起動フロー

```mermaid
sequenceDiagram
    participant UI as ランチャー画面
    participant Chrome as Google Chrome
    participant API as launcher API
    participant Service as 動画配信・会議

    UI->>API: GET /api/launcher
    API-->>UI: enabledアプリ一覧
    UI->>Chrome: window.open(url, "tv_player")
    Chrome->>Service: ページ表示
    UI->>Chrome: 2回目以降は同名タブへURL切替
```

### 4.3 キオスク起動フロー

```mermaid
sequenceDiagram
    participant OS as Ubuntu/LightDM
    participant Loop as kiosk_loop.sh
    participant Chrome as Google Chrome
    participant API as ランチャー

    OS->>Loop: Openbox autostartから起動
    Loop->>Loop: config.env読込
    loop 疎通待機
        Loop->>API: GET /healthz
    end
    Loop->>Chrome: start-fullscreen起動
    alt Chrome異常終了
        Loop->>Loop: 数秒待機
        Loop->>API: 再疎通確認
        Loop->>Chrome: 再起動
    end
```

---

## 5. 永続化境界

### 5.1 ランチャー永続化

Dockerボリュームをホストの `/data` にマウントし、以下を保持する。

| パス | 内容 |
| :--- | :--- |
| `/data/launcher.db` | appsテーブルとスキーマバージョン |
| `/data/icons/` | faviconキャッシュ・アップロードアイコン |
| `/data/custom_presets/` | 将来のカスタムプリセット領域（Phase 2） |

コンテナ再作成時はボリュームを再マウントする。

### 5.2 キオスク永続化

| パス | 内容 |
| :--- | :--- |
| `~/.config/tv-launcher/config.env` | 接続先・出力・音声・リモコン設定 |
| `~/.config/google-chrome-tv` | ChromeログインCookie・認証情報・ブラウザ設定 |
| `/etc/X11/xorg.conf.d/` | ヘッドレス表示設定 |
| `/etc/systemd/logind.conf.d/` | 蓋閉じサスペンド抑止設定 |

接続先変更時に削除してよい永続領域は `config.env` のみである。

---

## 6. 状態遷移

### 6.1 アプリ状態

```mermaid
stateDiagram-v2
    [*] --> Enabled: 登録
    Enabled --> Disabled: 無効化
    Disabled --> Enabled: 有効化
    Enabled --> Deleted: 削除
    Disabled --> Deleted: 削除
    Deleted --> [*]
```

### 6.2 並び替えモード

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Reorder: 長押し/長押しモード開始
    Reorder --> Normal: 確定
    Reorder --> Normal: Escape/キャンセル
```

---

## 7. エラー処理・レスポンス方針

共通エラー形式は次のとおり。

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "入力内容を確認してください",
    "fields": {
      "url": "有効なhttpまたはhttps URLを入力してください"
    }
  }
}
```

| HTTPステータス | 用途 |
| :--- | :--- |
| `400` | JSON/CSV/パラメータ検証エラー |
| `409` | URL重複 |
| `404` | 対象アプリ・アイコンが存在しない |
| `413` | アップロードサイズ超過 |
| `415` | 非許可MIMEまたは拡張子 |
| `500` | サーバー内部エラー |

エラー画面は外部サービスの障害と区別し、再試行可能な操作に対しては「再取得」「再読み込み」を提示する。

---

## 8. セキュリティ・入力検証

- APIに認証は設けない。
- LAN外へ公開する場合はリバースプロキシ等で別途制御する（アプリ機能外）。
- URLは `http`/`https` のみ。ホスト部なしを拒否する。
- 外部リダイレクト先のホスト制限は行わない。
- カスタムアイコンはマジックバイト・拡張子・サイズ・寸法を検証し、SVGを拒否する。
- アイコン配信はホワイトリストファイル名と `X-Content-Type-Options: nosniff` を使用する。
- SQLiteのパス文字列に基づくファイル参照は正規表現またはbasename検証で固定ディレクトリ外を拒否する。
- CSVはセル中の数式をテンプレート用途でのみ保持し、ブラウザ実行コンテキストへ挿入しない。表示時はテキストエスケープを行う。

---

## 9. 国際化・レスポンシブ

- 表示文言は `web/shared/i18n` の日本語・英語リソースへ分離する。
- 初期値は `navigator.language`、手動選択は `localStorage` に保存する。
- タイルは遠距離向けに拡大し、フォーカス枠を高コントラストで表示する。
- 管理画面はブレークポイントによりテーブル、カード、タッチ操作ボタンへ切り替える。

---

## 10. テスト設計

| レベル | 対象 | 主な検証 |
| :--- | :--- | :--- |
| Unit | trim、URL検証、UUID、CSV、並び替え、i18n | 境界値・重複・異常系 |
| API | ルーティング、ステータス、永続化 | すべてのRESTエンドポイント |
| Integration | Docker・SQLite・アイコン・バックアップ | 再作成後のデータ保持 |
| E2E | Chrome操作、リモコン操作、スマホ・PC管理 | 固定タブ、長押し、復旧 |
| Host | Ubuntu実機、ディスプレイ、音声、Lid | Xorg、LightDM、Onboard、自動復旧 |

受入テストは要件定義書の各検証観点に対応させる。

---

## 11. 要件トレーサビリティ

| 設計領域 | 主な要件 |
| :--- | :--- |
| 単一一覧・Docker運用 | `SYS-CONN-01`～`04`、`FR-L-01`～`03`、`NFR-04` |
| 登録・重複・API | `FR-L-13`～`16`、`FR-L-09`～`12` |
| カルーセル・並び替え | `FR-L-04`～`08` |
| CSV・バックアップ | `FR-L-20`～`23` |
| アイコン・セキュリティ | `FR-L-24`～`25`、`NFR-05` |
| i18n・レスポンシブ | `FR-L-26`、`NFR-06`～`07` |
| キオスク | `FR-K-01`～`18` |

