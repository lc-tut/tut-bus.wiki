Hi!　(=^x^=)

ここに環境構築方法が載っているよ！


[環境構築はこちら](https://github.com/lc-tut/tut-bus/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)

## pnpm commands

| コマンド             | 説明                                                                 | その他注意事項                                              |
|----------------------|----------------------------------------------------------------------|-------------------------------------------------------------|
| `pnpm dev`           | フロントエンド（Next.js）の開発サーバーを起動                        | デフォルトで `apps/web` を起動                              |
| `pnpm dev:web`       | フロントエンドのみ開発サーバーを起動                                 | `pnpm dev` と同じ挙動                                       |
| `pnpm build`         | 全体のビルド（Turboで一括）                                          | `apps/*`, `packages/*` 全体を対象                           |
| `pnpm prod:build`    | 全てのサブパッケージで `build` スクリプトを実行                      | `pnpm recursive (-r)` を使用                                 |
| `pnpm build:web`     | フロントエンドの本番ビルド                                           | Next.js の `.next` ディレクトリを生成                        |
| `pnpm start:web`     | フロントエンドの本番サーバー起動                                     | `next start` を実行                                          |
| `pnpm dev:api`       | Go バックエンド（Echo）の開発サーバーを起動                          | `go run ./api/cmd/server/main.go`                            |
| `pnpm build:api`     | Go バックエンドのビルド                                              | `go build ./api/...` によりバイナリ作成                      |
| `pnpm lint`          | 全体のリントチェック（Prettier + Turbo lint）                        | 各ワークスペースで ESLint 設定が必要                         |
| `pnpm lint:ci`       | CI 用のリントチェック                                                | `turbo run lint` のみ                                        |
| `pnpm lint:web`      | フロントエンドのみリントチェック                                     | `apps/web` の ESLint を実行                                  |
| `pnpm fix`           | コード整形（Prettier + Turbo fix）                                   | 自動修正も含むためコミット前の確認推奨                      |
| `pnpm typecheck`     | TypeScript の型チェック（Turboで全体）                               | 型定義が必要なパッケージへの依存を考慮                       |
| `pnpm gen:spec`      | TypeSpec スキーマをコンパイル                                        | `packages/spec` 内で `tsp compile` を実行                    |
| `pnpm gen:ts`        | TypeSpec から TypeScript クライアントコードを生成                    | `@typespec/openapi`, `ts-to-zod` などの活用が前提            |
| `pnpm gen:go`        | TypeSpec から Go ハンドラコードを生成                                | `oapi-codegen` 等でのコード生成を想定                        |
| `pnpm gen:clients`   | TypeSpec から TS / Go の両方のコードを一括生成                       | `pnpm gen:ts && pnpm gen:go` のエイリアス                    |
| `pnpm test`          | テスト実行用スクリプト（現時点ではダミー）                            | `"No tests configured"` のメッセージを表示するのみ           |
