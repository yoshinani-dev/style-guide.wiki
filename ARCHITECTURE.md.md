# アーキテクチャ概要

## モノレポ構造

このプロジェクトは **Turborepo** と pnpm workspaces を使用したモノレポ構造を採用しています。

### パッケージ構成

```
ai-onbo/
├── apps/
│   └── web/                        # Next.js 15 アプリケーション
│       ├── app/                    # App Router
│       │   ├── (auth)/            # 認証関連ページ
│       │   ├── [slug]/            # 組織スコープページ
│       │   └── api/               # APIルート
│       └── lib/                   # ユーティリティ
├── packages/
│   ├── features/                  # ドメインロジック（DDD）
│   │   ├── org/                   # 組織ドメイン
│   │   ├── user/                  # ユーザードメイン
│   │   └── organization-membership/ # メンバーシップドメイン
│   ├── schema/                    # Prismaスキーマとクライアント
│   └── ui/                        # 共有UIコンポーネント
└── scripts/                       # ユーティリティスクリプト
```

## 認証・認可

### 認証システム

- **Clerk** による認証と組織管理
- **ロールベースアクセス制御** (Admin/Member)
- **Row Level Security (RLS)** をデータベースレベルで実装
- ミドルウェアによる自動組織ルーティング

### ロールシステム

- **Admin** (`org:admin`): 組織管理、ユーザー管理、プラン作成への完全アクセス
- **Member** (`org:Member`): オンボーディングプランの実行者、限定的なアクセス

### 主要ロールユーティリティ (`lib/role-utils.ts`)

- `getUserRole()` - ユーザーのロールを取得
- `requireAdmin()` - Admin以上（Owner/Admin）アクセス制御
- `requireMember()` - Member権限（Owner/Admin）アクセス制御
- `checkDashboardAccess()` - ロールベースダッシュボードルーティング

## ドメイン駆動設計

`packages/features` は明確な分離によるドメイン駆動設計に従います：

### 実装済みドメイン

#### **Organization** (`org/`)

- **エンティティ**: Organization (id, name, slug, imageUrl)
- **主要機能**: 組織のCRUD操作、Clerk同期
- **ユースケース**: 組織作成、更新、取得

#### **User** (`user/`)

- **エンティティ**: User (id, email, names, displayName, imageUrl)
- **主要機能**: ユーザー管理、Clerk同期
- **ユティリティ**: getFullName(), getUserInitials()

#### **OrganizationMembership** (`organization-membership/`)

- **エンティティ**: Membership (userId, organizationId, role)
- **ロール**: Admin, Member
- **主要機能**: メンバーシップ管理、権限チェック
- **ユティリティ**: isAdmin(), isMember(), getDisplayRole()

### 未実装ドメイン（予定）

- **OnboardingPlan**: オンボーディングプラン管理
- **TraineeManagement**: 新入社員の進捗管理
- **Content**: タスクとコンテンツ管理
- **Assessment**: クイズと評価管理

### アーキテクチャパターン

各ドメインは以下のパターンに従います：

- `domain.ts` - 純粋ビジネスロジック、型、ドメインルール
- `repo.ts` - データアクセス層とデータベース操作
- `usecase.ts` - アプリケーションロジックとユースケース

## フロントエンドアーキテクチャ

- **Next.js 15** with App Router
- **サーバーサイドロール検証** を各ページで実施
- **ロールベースルーティング** 自動リダイレクト付き
- **レスポンシブデザイン** Tailwind CSS使用

## セキュリティ実装

### 認証・認可

- **Clerk統合**: エンタープライズグレードの認証
- **ミドルウェア保護**: 全ルートで認証チェック
- **ロールベースアクセス制御**: 細かい権限管理

### データ保護

- **マルチテナント分離**: 組織ごとのデータ分離
- **型安全性**: TypeScriptによる厳格な型チェック
- **エラーハンドリング**: 統一されたAPIエラー処理

### インフラセキュリティ

- **環境変数管理**: 機密情報の安全な管理
- **Webhook検証**: Svixによる署名検証
- **データベース接続**: 接続プール管理

## 開発ガイドライン

### コーディング規約

#### TypeScript厳格ルール

- `as any`の使用禁止
- 全ての変数・関数に明示的な型定義
- 適切な型ガードの使用

#### ドメイン駆動設計

- domain.ts: 純粋なビジネスロジック
- repo.ts: データアクセス層
- usecase.ts: アプリケーションロジック
- 各層の責任を明確に分離

#### 命名規則

- コンポーネント: スネークケース（例: user-list.tsx）
- エンティティ: 単数形（例: User, Organization）
- リポジトリ: [Entity]Repository
- ユースケース: 動詞で開始（例: CreateUser）

### エラーハンドリング

- 統一されたAPIエラーハンドラー使用
- ユーザーフレンドリーなエラーメッセージ
- 適切なHTTPステータスコード
- エラーログの記録

## 技術スタック

### フロントエンド

- **Framework**: Next.js 15 (App Router)
- **UI Library**: React 19
- **Styling**: Tailwind CSS v4
- **Components**: Shadcn/UI
- **State Management**: Server Components + React hooks
- **Validation**: Valibot

### バックエンド

- **Runtime**: Node.js
- **API**: Next.js API Routes
- **ORM**: Prisma 6
- **Database**: PostgreSQL (Supabase)
- **Authentication**: Clerk

### インフラ・ツール

- **Hosting**: Vercel
- **Monorepo**: Turborepo
- **Package Manager**: pnpm
- **Linting**: ESLint + Prettier
- **Testing**: Vitest
