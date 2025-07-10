# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) がこのリポジトリで作業する際のガイダンスを提供します。

## 📚 プロジェクト概要

**AIオンボDiv** は、AIメンターによる自動オンボーディングをサポートするマルチテナント型SaaSアプリケーションです。

### 現在の実装状況

- ✅ 認証システム（Clerk）
- ✅ 組織管理機能
- ✅ ユーザー管理機能
- ✅ ロールベースアクセス制御
- 🚧 オンボーディング機能（スキーマ定義済み）
- 🚧 AIメンター機能（未実装）

詳細は[README.md](./README.md)を参照してください。

## 📦 パッケージ構成

```
packages/
├── features/                  # ドメインロジック（DDD）
│   ├── org/                   # 組織ドメイン（実装済み）
│   ├── user/                  # ユーザードメイン（実装済み）
│   └── organization-membership/ # メンバーシップドメイン（実装済み）
├── schema/                    # Prismaスキーマとクライアント
└── ui/                        # 共有UIコンポーネント
```

## 🔨 開発ガイド

開発環境のセットアップやコマンドの詳細は[CONTRIBUTING.md](./CONTRIBUTING.md)を参照してください。

## 📝 コーディングルール

### TypeScript厳格ルール

**重要**: 以下のTypeScriptルールを厳守すること：

1. **`as any`の使用禁止**
   - `as any`は絶対に使用しない
   - 型が不明な場合は、適切な型定義を作成するか、`unknown`型を使用してから型ガードで絞り込む
   - JSONフィールドには適切な型定義を作成する
   - Prismaの型と異なる場合は、適切な型変換関数を作成する

2. **型安全性の確保**
   - すべての変数、パラメータ、戻り値に明示的な型を指定
   - `@typescript-eslint/no-explicit-any`ルールを遵守
   - 型アサーションは最小限に留め、使用する場合は具体的な型を指定

3. **例外的な対応**
   - どうしても型が不明な場合は`unknown`を使用し、型ガードで安全に処理
   - 外部ライブラリの型定義が不完全な場合は、型定義ファイル（`.d.ts`）を作成

### ドメイン駆動設計 (DDD) ルール

**重要**: ドメイン駆動設計の原則に従ってコードを構成すること：

1. **レイヤー分離の徹底**
   - **domain.ts**: 純粋なビジネスロジック、型定義、ドメインルール
   - **repo.ts**: データアクセス層、データベース操作
   - **usecase.ts**: アプリケーションロジック、ユースケースの実装
   - 各レイヤーは明確に分離し、依存関係は単一方向とする

2. **ドメインモデルの設計原則**
   - ドメインモデルは外部依存を持たない純粋な型とロジックで構成
   - エンティティとバリューオブジェクトを明確に区別
   - ビジネスルールはドメイン層に集約
   - 不変性を重視し、可能な限りイミュータブルなオブジェクトを使用

3. **リポジトリパターン**
   - データベースの詳細をドメインから隠蔽
   - リポジトリインターフェースはドメイン層で定義
   - 実装はインフラストラクチャ層（repo.ts）に配置
   - Prismaなどの技術詳細は絶対にドメイン層に漏れないようにする

4. **ユースケース実装**
   - 1つのユースケースは1つのビジネス処理に対応
   - ユースケースはドメインサービスとリポジトリを協調させる
   - トランザクション管理はユースケース層で行う
   - エラーハンドリングはビジネスエラーと技術的エラーを区別

5. **フォルダ構造**

   ```
   packages/features/
   ├── [ドメイン名]/
   │   ├── domain.ts      # 純粋なドメインロジック
   │   ├── repo.ts        # データアクセス実装
   │   └── usecase.ts     # ユースケース実装
   ```

6. **命名規則**
   - エンティティ: 単数形（例: User, Organization）
   - リポジトリ: `[Entity]Repository`（例: UserRepository）
   - ユースケース: 動詞で始まる（例: CreateUser, UpdateOrganization）
   - バリューオブジェクト: 意味のある名前（例: Email, OrganizationSlug）

7. **実装例**

   ```typescript
   // domain.ts - 純粋なドメインロジック
   export type UserId = string & { readonly brand: unique symbol }
   export type User = {
     id: UserId
     email: string
     displayName: string
   }

   // repo.ts - データアクセス層
   export async function getUserById(id: UserId): Promise<User | null> {
     const user = await prisma.user.findUnique({ where: { id } })
     return user ? toDomainUser(user) : null
   }

   // usecase.ts - アプリケーションロジック
   export async function createUser(input: CreateUserInput): Promise<User> {
     // ビジネスロジックの実行
     const user = await userRepo.createUser(input)
     // イベント発行など
     return user
   }
   ```

### UIコンポーネント厳格ルール

1. **コンポーネントライブラリ**
   - UIコンポーネント: Shadcn/UI
   - バリデーション: Valibot
   - スタイリング: Tailwind CSS v4

2. **命名規則**
   - コンポーネントファイル: スネークケース（例: sidebar.tsx, user-list.tsx）
   - コンポーネント名: PascalCase（例: UserList, OrganizationCard）
   - Props型: `[ComponentName]Props`（例: UserListProps）

3. **コンポーネント設計**
   - 単一責任の原則を守る
   - Propsは明示的に型定義
   - サーバーコンポーネントを優先

### Next.js 15 厳格規約

1. **App Routerの使用**
   - 全てのページをApp Routerで実装
   - サーバーコンポーネントをデフォルトとする
   - Client Componentは必要最小限に

2. **データ取得パターン**
   - Server Actionsを優先使用（actions.ts）
   - API Routeは外部連携やWebhookのみ
   - 型はfeatures/\*/domain.tsからインポート
   - DB操作はfeatures/\*/usecase.tsを使用

3. **ファイル構成**

   ```
   app/
   ├── [slug]/
   │   ├── page.tsx           # サーバーコンポーネント
   │   ├── actions.ts         # Server Actions
   │   └── components/        # ページ固有コンポーネント
   └── api/
       └── webhooks/          # Webhookエンドポイント
   ```

4. **エラーハンドリング**
   - error.tsxでページレベルのエラーハンドリング
   - global-error.tsxでルートレベルのエラーハンドリング
   - APIエラーはwithErrorHandlerを使用

### エラーハンドリングルール

1. **エラーメッセージ**
   - ユーザーフレンドリーな日本語メッセージ
   - 技術的詳細は開発環境のみ表示
   - 適切なHTTPステータスコード

2. **ログレベル**
   - Production: errorのみ
   - Development: error, warn
   - 機密情報は絶対にログに出さない

### セキュリティルール

1. **認証・認可**
   - 全てのページでロールチェックを実施
   - ミドルウェアで認証チェック
   - センシティブな操作は再度権限確認

2. **データアクセス**
   - 組織スコープのデータ分離徹底
   - SQLインジェクション対策（Prisma使用）
   - 機密情報のマスキング

## 🎯 アーキテクチャ概要

システムアーキテクチャの詳細は[ARCHITECTURE.md](./ARCHITECTURE.md)を参照してください。

## ✅ コードレビューチェックリスト

コードを書く際は以下を確認：

- [ ] TypeScriptの型が明示的に定義されているか
- [ ] `as any`を使用していないか
- [ ] DDDのレイヤー分離が守られているか
- [ ] エラーハンドリングが適切か
- [ ] セキュリティ要件を満たしているか
