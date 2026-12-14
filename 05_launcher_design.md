# ランチャー詳細設計書

- **作成日**：2026年12月14日
- **版数**：1.0
- **対象**：`tv-carousel-launcher`
- **親要件**：[ランチャーアプリ要件定義書](./02_launcher_requirements.md)
- **親設計**：[システム設計書](./04_system_design.md)

---

## 1. Goパッケージ構成

```text
cmd/launcher/
  main.go

internal/
  app/
    service.go
    model.go
  httpapi/
    router.go
    apps.go
    launcher.go
    presets.go
    csv.go
    backup.go
    icons.go
  store/
    sqlite.go
    migration.go
    apps.go
  icon/
    service.go
  preset/
    loader.go
  importcsv/
    parser.go

web/
  launcher/
  admin/
  shared/

presets/
  presets.json
```

依存方向は `httpapi -> app -> store/icon/preset/importcsv` とし、HTTPハンドラーがDBやファイルシステムへ直接触れない構造とする。

---

## 2. サーバー起動設計

`main.go` は次の順序で起動する。

1. `PORT`、`DATA_DIR`、`PRESETS_DIR`、タイムアウト、アップロード上限を環境変数から取得。
2. `/data` 配下のディレクトリを作成。
3. SQLite接続を開き、接続ごとの設定を行う。
4. マイグレーションを実行。
5. 標準プリセットを起動時に読み込む。
6. 静的アセットとHTTPルーターを登録。
7. `PORT`でリッスン。

デフォルト値は要件定義に従う。

| 環境変数 | デフォルト |
| :--- | :--- |
| `PORT` | `8080` |
| `DATA_DIR` | `/data` |
| `PRESETS_DIR` | `/app/presets` |
| `ICON_FETCH_TIMEOUT` | `5s` |
| `MAX_UPLOAD_SIZE_MB` | `5` |

---

## 3. SQLite設計

### 3.1 マイグレーション

`schema_migrations` で適用済みマイグレーションを管理する。

```sql
CREATE TABLE IF NOT EXISTS schema_migrations (
    version INTEGER PRIMARY KEY,
    applied_at TEXT NOT NULL
);
```

初期スキーマは要件の `apps` テーブルを実装する。

```sql
CREATE TABLE apps (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    url TEXT NOT NULL UNIQUE,
    icon_type TEXT NOT NULL,
    icon_source TEXT NOT NULL,
    icon_file TEXT NOT NULL,
    enabled INTEGER NOT NULL CHECK (enabled IN (0, 1)),
    sort_order INTEGER NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE INDEX idx_apps_enabled_sort_order ON apps(enabled, sort_order);
```

同時並び替えを考慮し、sort_orderはトランザクション内で再採番する。並び替え時の一時的なユニーク制約衝突を避けるため、更新前に負の一時値へ退避するか、ユニーク制約を設けない。

推奨はユニーク制約を設けず、アプリケーション側で連番を保証する。

### 3.2 Storeインターフェース

```go
type AppStore interface {
    ListAll(ctx context.Context) ([]App, error)
    ListEnabled(ctx context.Context) ([]App, error)
    GetByID(ctx context.Context, id string) (App, error)
    FindByURL(ctx context.Context, url string) (App, bool, error)
    Create(ctx context.Context, app App) error
    Update(ctx context.Context, app App) error
    Delete(ctx context.Context, id string) error
    Reorder(ctx context.Context, ids []string) error
}
```

並び替えは `UPDATE` をトランザクション内で実行し、アプリ数と指定ID数の一致を検証する。

---

## 4. ドメインモデル

```go
type App struct {
    ID        string
    Name      string
    URL       string
    IconType  string
    IconSource string
    IconFile  string
    Enabled   bool
    SortOrder int
    CreatedAt time.Time
    UpdatedAt time.Time
}
```

`icon_type` は `auto`、`url`、`upload`、`default` の列挙値のみ許可する。

### 4.1 登録検証

共通の `NormalizeAndValidate(input)` を使用する。

処理順序：

1. `name` と `url` の trim。
2. nameが空なら `400`。
3. URLが `net/url` で解析可能か確認。
4. schemeが `http`/`https`か確認。
5. Hostが空でないか確認。
6. URL完全一致で重複検索。
7. 重複時は `409`。
8. 新規UUIDv4を採番。

フラグメント、末尾スラッシュ、正規化されたドメイン等は自動除去しない。完全一致判定はトリム後の文字列に限定する。

---

## 5. REST API詳細

レスポンスには原則としてアプリオブジェクトを直接返すか、配列を返す。

### 5.1 launcher・管理一覧

`GET /api/launcher`

```json
[
  {
    "id": "uuid",
    "name": "TVer ライブ",
    "url": "https://tver.jp/live",
    "icon_url": "/api/icons/tver.png",
    "enabled": true,
    "sort_order": 0
  }
]
```

`GET /api/apps` は無効を含む全件を返す。

### 5.2 登録・編集・削除

`POST /api/apps`

```json
{
  "name": "TVer ライブ",
  "url": "https://tver.jp/live",
  "icon_type": "auto",
  "icon_source": ""
}
```

`PUT /api/apps/{id}`

```json
{
  "name": "更新名",
  "url": "https://example.com/",
  "icon_type": "url",
  "icon_source": "https://example.com/icon.png",
  "enabled": true
}
```

URL更新時も重複判定を行う。自分自身のIDは重複判定から除外する。

`DELETE`は物理削除とし、削除後に後続アプリの `sort_order` を連番へ再採番する。

### 5.3 並び替え

`PUT /api/apps/reorder`

```json
{"ids":["uuid-1","uuid-2","uuid-3"]}
```

- 重複ID、未知ID、件数不一致は `400`。
- 有効・無効を区別せず全件リストの並びとして扱う。
- `sort_order` を0始まりで再設定する。

### 5.4 プリセット

`GET /api/presets` はプリセットに以下の登録状態を付与する。

```json
[
  {
    "name": "TVer ライブ",
    "url": "https://tver.jp/live",
    "icon_url": "",
    "registered": false
  }
]
```

プリセットファイルには内部ID、sort_order、enabledを含めない。

`POST /api/apps/from-presets`

```json
{"urls":["https://tver.jp/live","https://abema.tv/"]}
```

選択済みURLに対して共通登録パイプラインを適用する。重複はスキップし、レスポンスに件数を含める。

---

## 6. CSV設計

### 6.1 テンプレート

ヘッダーは `name,url,icon_url,enabled` とする。

出力は UTF-8 BOM、CRLFとし、ヘッダーおよび入力例を含める。

```
name,url,icon_url,enabled
TVer ライブ,https://tver.jp/live,,true
```

### 6.2 インポートフロー

1. ファイルサイズを上限前後で検証。
2. BOMを検出。
3. UTF-8、UTF-8 BOM、CP932の順で文字コードを判定。
4. CSVヘッダーを正規化。
5. 必須ヘッダー `name,url` を確認。
6. 行ごとにtrim、検証、既存重複、CSV内重複を確認。
7. 有効行をトランザクションで一括登録。
8. 行番号付きの成功・重複・エラー件数を返す。

レスポンス例：

```json
{
  "added": 3,
  "duplicate": 2,
  "error": 1,
  "details": [
    {"row": 5, "code": "INVALID_URL", "message": "URLが不正です"}
  ]
}
```

---

## 7. バックアップ設計

`GET /api/backup` のJSONは次の形とする。

```json
{
  "schema_version": 1,
  "exported_at": "2026-12-14T10:15:39Z",
  "apps": [
    {
      "id": "uuid",
      "name": "TVer ライブ",
      "url": "https://tver.jp/live",
      "icon": {
        "type": "auto",
        "source": "",
        "file": ""
      },
      "enabled": true,
      "sort_order": 0,
      "created_at": "2026-12-14T10:15:39Z",
      "updated_at": "2026-12-14T10:15:39Z"
    }
  ]
}
```

faviconキャッシュの再取得可能な内容はバックアップ必須対象から外す。アップロード済みアイコンの `icon_file` は関連ファイル名を保持する。

---

## 8. アイコン設計

### 8.1 自動取得

アイコン種別 `auto` の場合、登録時または再取得時に次の順で取得する。

1. 登録URLを取得し、HTMLの `link[rel~="icon"]` を抽出。
2. 相対URLを絶対URLへ変換。
3. URLをサーバーから取得。
4. マジックバイトとContent-Typeを検証。
5. `/data/icons/`へ安全なランダムファイル名で保存。
6. 失敗時は `/api/icons/default.svg` 相当のフォールバックを返す。

外部HTML取得のタイムアウトは `ICON_FETCH_TIMEOUT` を使用する。

### 8.2 外部URL指定

`icon_type=url` の場合、ブラウザから直接取得させるかサーバー経由でプロキシするかは実装時に選択するが、初期実装ではサーバー側キャッシュを推奨する。

### 8.3 ファイルアップロード

- PNG、JPEG、WebP、GIF、ICOのみ許可。
- 最大5MB。
- 拡張子とマジックバイトの両方を検証。
- SVGは拒否。
- ファイル名はランダム生成し、アップロード元名を保存しない。
- 配信時は `X-Content-Type-Options: nosniff` を付与。

### 8.4 再取得

`POST /api/apps/{id}/refresh-icon`

- `auto`以外は適用可否を確認し、必要ならそのまま再取得またはエラーを返す。
- キャッシュが失敗した場合は既存キャッシュを残すか、フォールバックへ切り替える。

---

## 9. フロントエンド設計

### 9.1 画面構成

| 画面 | DOM構成 |
| :--- | :--- |
| ランチャー | ヘッダー、カルーセル、空状態、言語切替 |
| 管理画面 | ヘッダー、ツールバー、プリセット、アプリ一覧、モーダル、通知 |

フレームワークは使用せず、Vanilla JSでAPIを呼び出す。

### 9.2 カルーセル操作

- 左右キーでループ移動。
- Enter長押しを550msで判定。
- `keydown`の `repeat` を無視。
- contextmenuを抑止。
- ポインタ移動中は対象タイルへフォーカスを移動。
- フォーカス対象が表示領域の端に近い場合はカルーセルだけをスクロールし、拡大タイルを見切れさせない。
- 並び替え確定時は再取得ではなく `reorder` APIへ全IDを送信。
- Escapeまたはキャンセル時はフロントエンドの開始前配列へ戻す。

固定タブは `window.open(url, "tv_player")` を使用する。

### 9.3 離脱確認

`beforeunload` は設定しない。これにより、再読み込みや管理画面への遷移を確認ダイアログで妨げない。キオスク端末ではChrome終了時の復旧をホスト側の `kiosk_loop.sh` が担う。

---

## 10. コンテナ設計

```yaml
services:
  launcher:
    image: ghcr.io/snappond/tv-carousel-launcher:v0.0.5
    pull_policy: always
    ports:
      - "8080:8080"
    environment:
      PORT: "8080"
      DATA_DIR: "/data"
      PRESETS_DIR: "/app/presets"
    volumes:
      - launcher-data:/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "/launcher", "--healthcheck"]
      interval: 10s
      timeout: 3s
      retries: 10

volumes:
  launcher-data:
```

ヘルスチェックは内部で `GET /healthz` を実行するか、バイナリ内のヘルスモードを提供する。

DockerイメージはCGO無効、`distroless`または`alpine`、静的Web資産埋め込みを原則とする。

`v*`タグのpushを契機にGitHub Actionsが `linux/amd64` イメージをGHCRへ公開する。ホスト側ではソースビルドを行わず、公開済みイメージをpullして実行する。YouTubeの標準URLには`https://www.youtube.com/`を使用する。

