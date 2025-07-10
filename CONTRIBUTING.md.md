# 開発ガイド

## 開発環境のセットアップ

### 前提条件

- Node.js 22以上
- pnpm 10以上
- Docker (ローカルSupabase用)

### 初期セットアップ

```bash
# 依存関係のインストール
pnpm install

# 環境変数の設定
cp .env.example .env.local

# ローカルSupabaseの起動
pnpm supabase:start

# Prismaクライアントの生成
pnpm prisma:generate

# データベースマイグレーションの実行
pnpm prisma:migrate:dev
```

## 開発コマンド

### 基本開発

```bash
# 開発サーバー起動 (Next.js turbopack使用)
pnpm dev

# アプリケーションのビルド
pnpm build

# リント実行
pnpm lint
pnpm lint:fix

# コード整形
pnpm format

# テスト実行
pnpm test
```

### データベース操作

```bash
# Prismaクライアント生成
pnpm prisma:generate

# データベースマイグレーション実行 (開発環境)
pnpm prisma:migrate:dev

# マイグレーションのデプロイ (本番環境)
pnpm prisma:migrate:deploy

# Prisma Studio起動
pnpm prisma:studio

# データベーススキーマのプル
pnpm prisma:db:pull
```

### Supabase操作

```bash
# ローカルSupabase起動
pnpm supabase:start

# ローカルSupabase停止
pnpm supabase:stop

# Supabaseステータス確認
pnpm supabase:status

# データベースリセット
pnpm supabase:reset

# スキーマ変更のプッシュ
pnpm supabase:push

# Supabase Studio起動
pnpm supabase:studio

# TypeScript型生成
pnpm supabase:types:generate
```

### データ移行・同期

```bash
# FirebaseからSupabaseへの移行
pnpm migrate:firebase-to-supabase

# Clerkユーザー同期
pnpm sync:clerk-users
```

## 環境設定

### 必要な環境変数

```bash
# 認証
CLERK_SECRET_KEY=
CLERK_WEBHOOK_SIGNING_SECRET=

# データベース
DATABASE_URL=           # プール接続 (pgbouncer)
DIRECT_URL=            # 直接接続 (マイグレーション用)

# AI統合
GEMINI_API_KEY=

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# セキュリティ
CRON_SECRET=
```

## テスト戦略

- Vitestによるユニットテスト
- テストコンテナを使用したデータベーステスト
- React Testing Libraryによるコンポーネントテスト

## デプロイメント

- Vercelホスティング 自動デプロイ機能付き
- Vercel CLIによる環境変数管理
- データベースヘルスチェックエンドポイント: `/api/health/db`
- `prisma:migrate:deploy`による本番データベースマイグレーション

## コーディング規約

- TypeScriptの厳格な型付け
- ESLintとPrettierによるコード品質管理
- コンポーネントの単一責任原則
- カスタムフックによるロジックの再利用

## プルリクエストのガイドライン

1. 機能ブランチからdevelopブランチへのPRを作成
2. すべてのテストが通過していることを確認
3. リントエラーがないことを確認
4. 変更内容を明確に記述
5. レビュアーを指定

## 参考ドキュメント

- [Next.js 15 Documentation](https://nextjs.org/docs)
- [Turborepo Documentation](https://turbo.build/repo/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [Clerk Documentation](https://clerk.com/docs)
