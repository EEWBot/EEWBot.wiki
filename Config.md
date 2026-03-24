# config.json 設定リファレンス

EEWBot の設定ファイルです。初回起動時に自動生成されます。

**ファイルの場所**: 環境変数 `CONFIG_DIRECTORY` で指定したディレクトリ、またはカレントディレクトリの `config.json`

---

## base - 基本設定

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `discordToken` | String | `""` | Discord Bot トークン（必須） |
| `defaultLanguage` | String | `"ja_JP"` | デフォルト言語。`ja_JP` / `en_US` / `zh_TW` から選択 |

```json
"base": {
  "discordToken": "YOUR_DISCORD_TOKEN",
  "defaultLanguage": "ja_JP"
}
```

> `discordToken` は環境変数 `TOKEN` でも指定できます。環境変数が優先されます。

---

## dmdata - DMData API 設定

地震データの主要な取得元です。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `apiKey` | String | `""` | DMData WebSocket API キー（必須） |
| `origin` | String | `""` | WebSocket 接続時の Origin ヘッダ。通常は空のままで問題ありません |
| `multiSocketConnect` | boolean | `false` | 複数の WebSocket 接続を同時に使用するか |

```json
"dmdata": {
  "apiKey": "YOUR_DMDATA_API_KEY",
  "origin": "",
  "multiSocketConnect": false
}
```

> `apiKey` は環境変数 `DMDATA_API_KEY` でも指定できます。環境変数が優先されます。

---

## database - データベース設定

チャンネル登録情報の保存先を設定します。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `type` | String | 自動検出 | `sqlite` / `postgresql` / `json` / `redis` |

`type` が未設定の場合、以下の順序で自動検出されます:
1. `redis.address` が設定されている → `redis`
2. `channels.json` が存在する → `json`
3. いずれでもない → `sqlite`（推奨）

### SQLite（デフォルト）

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `sqlite.path` | String | `"channels.db"` | データベースファイルのパス |

```json
"database": {
  "type": "sqlite",
  "sqlite": {
    "path": "channels.db"
  }
}
```

### PostgreSQL

分散デプロイ環境で推奨されます。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `postgresql.host` | String | `"localhost"` | ホスト名 |
| `postgresql.port` | int | `5432` | ポート番号 |
| `postgresql.database` | String | `"eewbot"` | データベース名 |
| `postgresql.username` | String | `""` | ユーザー名 |
| `postgresql.password` | String | `""` | パスワード |
| `postgresql.maxPoolSize` | int | `10` | コネクションプールの最大数 |
| `postgresql.minIdle` | int | `2` | コネクションプールの最小アイドル数 |

```json
"database": {
  "type": "postgresql",
  "postgresql": {
    "host": "localhost",
    "port": 5432,
    "database": "eewbot",
    "username": "eewbot",
    "password": "your_password",
    "maxPoolSize": 10,
    "minIdle": 2
  }
}
```

---

## renderer - 地震マップ描画サービス

地震情報の画像を生成する外部サービスの設定です。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `address` | String | `"https://i.eewbot.net/"` | レンダラーサービスの URL |
| `key` | String | `""` | API キー |

```json
"renderer": {
  "address": "https://i.eewbot.net/",
  "key": "YOUR_RENDERER_KEY"
}
```

---

## webhookSender - Webhook 送信サービス

Discord Webhook の送信を外部サービスに委譲する場合に設定します。通常は空のままで、内蔵の送信機能が使用されます。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `address` | String | `""` | 外部 Webhook 送信サービスのエンドポイント URL |
| `customHeader` | String | `""` | リクエストに付与するカスタムヘッダ値 |

```json
"webhookSender": {
  "address": "",
  "customHeader": ""
}
```

---

## externalWebhook - 外部 Webhook 配信

地震データを外部の Webhook エンドポイントに配信します。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `urls` | String[] | `[]` | 配信先の Webhook URL リスト |

```json
"externalWebhook": {
  "urls": [
    "https://your-server.com/webhook"
  ]
}
```

> 複数の URL を指定した場合、すべてに同じペイロードが並行して送信されます。

---

## advanced - HTTP クライアント詳細設定

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `poolingMax` | int | `20` | HTTP 接続プールの最大同時接続数 |
| `poolingMaxPerRoute` | int | `20` | ホストごとの最大同時接続数 |

```json
"advanced": {
  "poolingMax": 20,
  "poolingMaxPerRoute": 20
}
```

---

## legacy - レガシー設定（非推奨）

旧バージョンとの互換性のために残されています。新規利用では DMData の使用を推奨します。

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `enableKyoshin` | boolean | `false` | 強震モニタを有効にする |
| `kyoshinDelay` | int | `1` | 強震モニタの受信間隔（秒、最小 1） |
| `enableLegacyQuakeInfo` | boolean | `false` | レガシー地震情報ソースを有効にする |
| `legacyQuakeInfoDelay` | int | `15` | レガシー地震情報の受信間隔（秒、最小 10） |
| `ntpServer` | String | `"time.google.com"` | 時刻同期用 NTP サーバー |

```json
"legacy": {
  "enableKyoshin": false,
  "kyoshinDelay": 1,
  "enableLegacyQuakeInfo": false,
  "legacyQuakeInfoDelay": 15,
  "ntpServer": "time.google.com"
}
```

> DMData の API キーが設定されている場合、`enableKyoshin` は自動的に無効化されます。

---

## redis - Redis 設定（非推奨）

| フィールド | 型 | デフォルト | 説明 |
|---|---|---|---|
| `address` | String | `""` | Redis 接続先（例: `localhost:6379`） |

```json
"redis": {
  "address": ""
}
```

> レガシー機能です。SQLite または PostgreSQL の使用を推奨します。

---

## 起動に必要な設定

以下の条件をすべて満たす必要があります:

1. **Discord トークン**: `base.discordToken` または環境変数 `TOKEN` が設定されていること
2. **地震データソース**: `dmdata.apiKey`（または環境変数 `DMDATA_API_KEY`）が設定されていること。代替として `legacy.enableKyoshin` を `true` にすることも可能ですが非推奨です

---

## 環境変数

| 環境変数 | 説明 |
|---|---|
| `TOKEN` | `base.discordToken` を上書き |
| `DMDATA_API_KEY` | `dmdata.apiKey` を上書き |
| `CONFIG_DIRECTORY` | config.json の配置ディレクトリ（デフォルト: カレントディレクトリ） |
| `DATA_DIRECTORY` | データベースファイルの配置ディレクトリ（デフォルト: カレントディレクトリ） |
