# Threadly

シンプルな掲示板アプリです。

Go によるクリーンアーキテクチャと Observability（OpenTelemetry を使った分散トレーシングなど）を実装し、どのような構成になるかを学ぶことを目的としています。

## できること

- ユーザー登録・ログイン（セッション Cookie 認証）
- 投稿の作成・閲覧・編集・削除
- コメントと1段階の返信

## 構成

```text
Threadly/
├── api/    # Go API（Gin / GORM / MySQL / Atlas）
└── front/  # フロントエンド（React / TypeScript / Vite / TanStack Query / Orval）
```

### API のレイヤー

```text
interface (Controller / DTO)
    ↓
usecase   (業務ルール・認可・Unit of Work)
    ↓
domain    (Model / Repository インターフェース)
    ↑
infra     (DB・認証・Middleware・Route・Repository 実装)
```

依存は内側（`domain`）へ向かい、DB や HTTP などの詳細は `infra` に閉じ込めています。

### Observability

```text
API ──OTLP──▶ OTel Collector ──▶ Tempo ──span metrics──▶ Prometheus
                                   └──────────┬─────────────┘
                                           Grafana
```

- HTTP → Handler → Usecase → Repository の Span を1つの Trace として送信します。
- Tempo の span metrics を Grafana の RED ダッシュボードで可視化し、exemplar から該当 Trace を開けます。
- k6 による資源上限付きの負荷試験環境を備えています。

## 起動

```sh
cd api
docker compose up -d db otel-collector tempo prometheus grafana
cp .env.sample .env   # 必要な環境変数を設定する
make tools
make migrate-apply
make dev              # http://localhost:8080
```

```sh
cd front
npm ci
npm run dev
```

- Swagger: http://localhost:8080/swagger/index.html
- Grafana: http://localhost:3000

## ドキュメント

- [api/README.md](api/README.md): API の起動・認証・Trace・テスト・Migration
- [api/loadtest/README.md](api/loadtest/README.md): 負荷試験
