
# 環境変数ガイドライン

このプロジェクトでは、環境変数の管理に [@t3-oss/env-nextjs](https://www.npmjs.com/package/@t3-oss/env-nextjs) と [valibot](https://www.npmjs.com/package/valibot) を使用しています。環境変数を追加・編集する際は、以下のルールに従ってください。

## 1. ファイルの配置と管理

### 1.1. `env.ts` の配置

まず、環境変数の型定義と検証ロジックを記述する `env.ts` ファイルを作成し、プロジェクトのルートディレクトリに配置します。

```
/
|- .env
|- .env.example
|- env.ts
|- package.json
|- tsconfig.json
...
```

モノレポ構成など、特定のディレクトリ構造を持つプロジェクトの場合は、`apps/web/env.ts` のように、各アプリケーションのルートに配置することもあります。

### 1.2. `.env` ファイルの管理

実際の環境変数のキーと値は、プロジェクトルートに配置した `.env` ファイルに記述します。

**`.env` ファイルは、`.gitignore` に必ず追加し、Gitのバージョン管理下に置かないでください。** これには、APIキーやデータベースの認証情報などの機密情報が含まれるため、漏洩を防ぐことが極めて重要です。

### 1.3. `.env.example` の活用

チーム開発を円滑に進めるため、リポジトリには `.env.example` ファイルをコミットすることを強く推奨します。

-   **目的**: 新しい開発者がプロジェクトをセットアップする際に、どのような環境変数が必要になるかを知らせるため。
-   **記述内容**:
    -   プロジェクトで必要となる環境変数をすべてリストアップします。
    -   機密情報（シークレット）を含む変数の値は空にするか、ダミーの値を記述します。

**記述例 (`.env.example`):**
```
# データベース接続情報
DATABASE_URL="postgresql://user:password@host:port/db"

# フロントエンドから参照するAPIエンドポイント
NEXT_PUBLIC_API_ENDPOINT=

# STRIPE_SECRET_KEYはシークレットなので値は含めない
STRIPE_SECRET_KEY=
```

## 2. 基本構造

`env.ts` は、主に以下の3つの主要なセクションで構成されます。

1.  `server`: サーバーサイドでのみ使用可能な環境変数。
2.  `client`: クライアントサイド（ブラウザ）でも使用可能な環境変数。
3.  `runtimeEnv`: `process.env` から変数をマッピングする場所。

*構成例: [apps/web/env.ts](mdc:apps/web/env.ts)*

## 3. TypeScriptの設定

`import { env } from '~/env'` のようにどこからでも簡単に環境変数をインポートできるように、`tsconfig.json` の `compilerOptions.paths` にエイリアスを設定します。

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "~/env": ["./env.ts"],
      // ...
    }
  }
}
```

*モノレポ構成の場合の設定例: [apps/web/tsconfig.json](mdc:apps/web/tsconfig.json)*

## 4. 環境変数の定義

### 4.1. 基本的なスキーマ定義

-   **サーバーサイド変数**: `server` オブジェクトに `v.string()` などの `valibot` スキーマと共に追加します。
-   **クライアントサイド変数**: `client` オブジェクトに追加します。変数名の先頭には必ず `NEXT_PUBLIC_` を付けてください。

### 4.2. `runtimeEnv` へのマッピング

`server` と `client` で定義したすべての変数を、`runtimeEnv` オブジェクトで `process.env` からマッピングします。

```typescript
// in env.ts
export const env = createEnv({
  server: {
    DATABASE_URL: v.pipe(v.string(), v.url()),
  },
  client: {
    NEXT_PUBLIC_API_URL: v.pipe(v.string(), v.url()),
  },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL,
  },
});
```

### 4.3. デフォルト値と型変換 (Coercion)

環境変数が設定されていない場合にデフォルト値を適用したり、文字列から数値や真偽値へ型を変換したりすることも可能です。

```typescript
// in env.ts
import { createEnv } from "@t3-oss/env-nextjs";
import * as v from "valibot";

export const env = createEnv({
  server: {
    // デフォルト値を持つオプショナルな変数
    // .envに未設定の場合、デフォルト値の3600が数値として適用される
    CACHE_TTL_SECONDS: v.optional(
      v.pipe(v.string(), v.transform(Number)),
      3600
    ),
  },
  client: {
    // 'true'という文字列をbooleanに変換
    // .envに未設定の場合、デフォルト値の'false'が使われ、結果はbooleanのfalseになる
    NEXT_PUBLIC_FEATURE_FLAG_ENABLED: v.pipe(
      v.optional(v.string(), 'false'),
      v.transform((val) => val === 'true')
    ),
  },
  runtimeEnv: {
    CACHE_TTL_SECONDS: process.env.CACHE_TTL_SECONDS,
    NEXT_PUBLIC_FEATURE_FLAG_ENABLED: process.env.NEXT_PUBLIC_FEATURE_FLAG_ENABLED,
  },
});
```

## 5. アプリケーションでの環境変数の利用

`env.ts`で型安全な環境変数を定義した後は、アプリケーション内のどこからでも`import { env } from '~/env'`でインポートして利用します。

**`process.env`を直接参照することは避けてください。** `env`オブジェクトを通じてアクセスすることで、型安全性が保証され、環境変数の欠落や型の間違いをビルド時に検知できます。

**正しい使い方:**
```typescript
import { env } from '~/env';

const databaseUrl = env.DATABASE_URL; // 型はstring
const featureEnabled = env.NEXT_PUBLIC_FEATURE_FLAG_ENABLED; // 型はboolean
```

**誤った使い方:**
```typescript
// 型安全性がなく、サーバーサイドの変数をクライアントで参照するリスクがある
const databaseUrl = process.env.DATABASE_URL;
```

## 6. 設計方針

### 6.1. The Twelve-Factor App
[The Twelve-Factor App](https://12factor.net/ja/config) の原則に従い、環境変数の管理を行います。

- **環境による分岐を避ける**: `env.NODE_ENV === "production"` のような、環境名に基づいたコードの分岐は避けてください。
    - **理由**: 環境をグループ化するアプローチ（例: `development`, `staging`, `production`）は、プロジェクトの成長に伴いスケールしません。デプロイ先が増えるたびに新しい環境名が必要になり（例: `qa`, `user-testing`）、設定が組み合わせ的に爆発し、管理が非常に不安定になります。
- **機能フラグを使用する**: 特定の機能を有効/無効にする場合は、`IS_FOO_ENABLED` のような具体的な機能フラグを環境変数として定義し、それに基づいて処理を分岐させてください。
    - **理由**: このアプローチでは、各設定が互いに独立（直交）しているため、デプロイ環境ごとに柔軟に機能のON/OFFを切り替えることができます。これにより、アプリケーションが多くのデプロイ環境へと拡大していく過程で、スムーズにスケールアップすることが可能になります。

**アンチパターン:**
```typescript
if (process.env.NODE_ENV === 'production') { /* ... */ }
```

**推奨パターン:**
```typescript
if (env.IS_FOO_ENABLED) { /* ... */ }
```

### 6.2. 環境ごとの値の管理方法

「ローカル開発環境と本番環境でデータベースの接続先を変えたい」といった場合、`NODE_ENV`による分岐ではなく、**デプロイ環境自体で値の注入を管理**します。

-   **思想**: 環境ごとの値の差異は、コード内のロジックではなく、デプロイする環境自体が解決すべき問題です。
-   **具体的な方法**:
    -   Vercel, Netlify等のホスティングサービス: Webコンソールの環境変数設定画面で値を設定します。
    -   Docker: `docker-compose.yml`の`environment`セクションや、`.env`ファイルで値を注入します。
    -   CI/CD (GitHub Actions等): パイプラインのSecretsやVariables機能を使用します。

## 7. 注意点

### 7.1. バリデーションエラー発生時の挙動

この仕組みの大きな利点は、**アプリケーションの起動時（例: `next dev`や`next build`の実行時）にバリデーションが実行される**ことです。

もし`env.ts`で定義された必須の環境変数が`.env`に設定されていなかったり、型が違っていたりすると、**プロセスはクラッシュし、どの変数が問題なのかを具体的に示すエラーメッセージが表示されます。**

これにより、「環境変数の設定ミスに気づかず、デプロイ後に特定機能が動かない」といった発見の遅れを防ぎ、早期に問題を修正できます（フェイルファスト）。

### 7.2. 機密情報とプレフィックス

-   **機密情報**: `STRIPE_SECRET_KEY` のような機密情報は、絶対に `client` オブジェクトに含めないでください。これらは `server` オブジェクトでのみ定義する必要があります。
-   **プレフィックス**: クライアントサイドの変数は `NEXT_PUBLIC_` で始まっていないと、Next.jsがブラウザに公開せず、ビルド時や実行時にエラーが発生します。
