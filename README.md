# J-Alert Web Receiver (for SDR++ plugin outputs)

## 起動

```bash
docker compose up -d
# http://localhost:8787
```

## 受信インターフェース

### 1) HTTP POST
- `POST /ingest/jalert`
- Header（任意）: `x-api-key: <INGEST_API_KEY>`
- Body: JSON

例:
```bash
curl -X POST http://localhost:8787/ingest/jalert \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp":"2026-08-31T12:34:56+09:00",
    "type":"jalert",
    "title":"国民保護情報",
    "message":"テスト配信",
    "level":"warning",
    "area":"東京都",
    "code":"XA-001"
  }'
```

### 2) UDP(JSON)
- Port: `50100/udp` (default)
- Payload: UTF-8 JSON 1パケット

## API

- `GET /healthz`
- `GET /api/alerts?limit=200&offset=0`

## SDR++ pluginとの接続

プラグインが出す実フィールド名に合わせて `server/src/normalizer.js` の `pick()` 対象を追加すればOKです。  
（例: `headline_ja`, `pref`, `event_no` など）

## 本番向けメモ

- `INGEST_API_KEY` を必ず設定
- 必要なら nginx リバースプロキシ + TLS
- 通知連携は `server/src/notifier.js` に実装
- 大量運用は PostgreSQL 移行を推奨

## GitHub Pages 公開について

このリポジトリでは、`docs/` 配下の静的UIをGitHub Pagesで公開できます。
ただし **Pagesは静的ホスティングのため、HTTP/UDP受信サーバー自体は動きません**。

- 公開UI: `https://<username>.github.io/j-alertweb/`
- 受信サーバー: Render / Fly.io / VPS 等で別途稼働
- UIから受信サーバーへ `fetch`/WebSocket 接続
