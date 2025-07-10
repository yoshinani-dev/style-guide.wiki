# アーキテクチャ概要

## システム概要

**AIオンボDiv** は、AIメンターによる自動オンボーディングをサポートするマルチテナント型SaaSアプリケーションです。新入社員（Trainee）が組織固有のオンボーディングプランに従って、タスクをこなしながら効率的に組織に適応できるよう支援します。

### 実装状況

#### ✅ 実装済み機能

- **認証・認可システム**: Clerk統合による完全な認証機能
- **組織管理**: マルチテナント対応の組織作成・管理
- **ユーザー管理**: プロフィール管理、招待機能
- **ロールベースアクセス制御**: Owner/Admin/Traineeの階層的権限管理

#### 🚧 未実装機能（スキーマ定義済み）

- オンボーディングプラン作成・管理
- タスクとコンテンツ管理
- 新入社員の進捗トラッキング
- AIメンター機能
- クイズとアセスメント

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
- **ロールベースアクセス制御** (Admin/Trainee)
- **Row Level Security (RLS)** をデータベースレベルで実装
- ミドルウェアによる自動組織ルーティング

### ロールシステム

- **Owner** (`org:owner`): 組織の最高権限者、全機能へのアクセス
- **Admin** (`org:admin`): 組織管理、ユーザー管理、プラン作成への完全アクセス
- **Trainee** (`org:trainee`): オンボーディングプランの実行者、限定的なアクセス

### 主要ロールユーティリティ (`lib/role-utils.ts`)

- `getUserRole()` - ユーザーのロールを取得
- `requireOwner()` - Owner専用ページアクセス制御
- `requireAdmin()` - Admin以上（Owner/Admin）アクセス制御
- `requireManager()` - Manager権限（Owner/Admin）アクセス制御
- `checkDashboardAccess()` - ロールベースダッシュボードルーティング

## データベースアーキテクチャ

- **メイン**: Prisma ORMを使用したSupabase経由のPostgreSQL
- **デュアルスキーマ管理**: PrismaとSupabaseの両方のマイグレーション
- **主要エンティティ**:
  - **Users**: Clerkと同期されるユーザー情報
  - **Organizations**: 顧客企業の組織情報
  - **OrganizationMemberships**: ユーザーと組織の関係（ロール管理）
  - **OnboardingPlans**: 組織固有のオンボーディングプラン
  - **Sections/Contents**: プランを構成する章とタスク
  - **Quizzes**: 理解度確認のためのクイズ
  - **TraineeAssignments**: 新入社員へのプラン割り当て
  - **TraineeProgress**: タスクの進捗管理
  - **Messages**: AIメンターからのメッセージ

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
- **ロール**: Owner, Admin, Trainee
- **主要機能**: メンバーシップ管理、権限チェック
- **ユティリティ**: isAdmin(), isTrainee(), getDisplayRole()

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

### 実装済みページ

#### 公開ページ

- `/` - ルートページ（認証状態により自動リダイレクト）
- `/sign-in/[[...sign-in]]` - サインインページ
- `/sign-up/[[...sign-up]]` - サインアップページ
- `/org-selection` - 組織選択ページ

#### 組織スコープページ (`/[slug]/...`)

- `/[slug]` - 組織ダッシュボード（ロールベースアクセス）
- `/[slug]/users` - ユーザー管理（Admin専用）
- `/[slug]/settings` - 組織設定ページ

### 未実装ページ（予定）

- `/[slug]/plans` - オンボーディングプラン管理
- `/[slug]/trainees` - 新入社員管理
- `/[slug]/onboarding` - Trainee用オンボーディング画面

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

## 主要実装ノート

### 組織管理

- Clerkとの自動同期
- 組織スラッグによるルーティング
- メンバー招待とロール管理

### ユーザー管理

- Clerk認証との統合
- プロフィール管理
- 組織間の移動とアクセス制御

### オンボーディング管理

- カスタマイズ可能なプランテンプレート
- セクションとコンテンツの階層構造
- 多様なコンテンツタイプ（動画、ドキュメント、クイズ等）
- AIによる次タスクの動的提示

### 進捗トラッキング

- リアルタイムな進捗状況の可視化
- タスク完了の自動記録
- Manager向けダッシュボード

## データベース設計（ER図）

```mermaid
erDiagram
    User ||--o{ OrganizationMembership : "has many"
    Organization ||--o{ OrganizationMembership : "has many"
    Organization ||--o{ OnboardingPlan : "owns"
    User ||--o{ OnboardingPlan : "creates as Manager"
    OnboardingPlan ||--o{ Section : "contains"
    Section ||--o{ Content : "contains"
    Content ||--o| Quiz : "may have"
    Quiz ||--o{ QuizOption : "has options"
    User ||--o{ TraineeAssignment : "assigned to"
    OnboardingPlan ||--o{ TraineeAssignment : "assigned to trainees"
    User ||--o{ TraineeProgress : "tracks progress"
    Content ||--o{ TraineeProgress : "completed by"
    User ||--o{ TraineeAnswer : "submits"
    Quiz ||--o{ TraineeAnswer : "answered by"
    User ||--o{ Message : "receives"

    User {
        string id PK "Clerk User ID"
        string email UK
        string first_name
        string last_name
        string image_url
        datetime created_at
        datetime updated_at
    }

    Organization {
        string id PK "Clerk Org ID"
        string name
        string slug UK
        string image_url
        datetime created_at
        datetime updated_at
    }

    OrganizationMembership {
        string id PK "UUID"
        enum role "OWNER | ADMIN | TRAINEE"
        string organization_id FK
        string user_id FK
        datetime joined_at
        boolean is_active
    }

    OnboardingPlan {
        string id PK
        string title
        string description
        boolean is_template
        string organization_id FK
        string created_by_id FK
        datetime created_at
        datetime updated_at
    }

    Section {
        string id PK
        string title
        int order
        string plan_id FK
    }

    Content {
        string id PK
        string title
        string description
        int order
        enum type
        string video_url
        string document_url
        string next_content_id
        string section_id FK
    }

    Quiz {
        string id PK
        enum quiz_type
        string question
        string content_id FK UK
    }

    QuizOption {
        string id PK
        string text
        boolean is_correct
        string quiz_id FK
    }

    TraineeAssignment {
        string id PK
        enum status
        datetime assigned_at
        string current_content_id
        datetime last_activity_at
        string trainee_id FK
        string plan_id FK
    }

    TraineeProgress {
        string id PK
        datetime completed_at
        string trainee_id FK
        string content_id FK
    }

    TraineeAnswer {
        string id PK
        datetime submitted_at
        string text_answer
        string selected_option_id
        string video_url
        json ai_analysis_result
        string admin_feedback
        int score
        string trainee_id FK
        string quiz_id FK
    }

    Message {
        string id PK
        string content
        enum type
        boolean is_read
        datetime created_at
        string trainee_id FK
    }
```

## システムフロー

### オンボーディングフロー

1. **プラン作成**: Admin/Managerが組織用のオンボーディングプランを作成
2. **新入社員登録**: Traineeロールでユーザーを組織に招待
3. **プラン割り当て**: TraineeにOnboardingPlanを割り当て
4. **タスク実行**: AIメンターの指示に従ってタスクを進行
5. **進捗管理**: Managerがダッシュボードで進捗を確認
6. **フィードバック**: クイズ結果やタスク完了状況をレビュー

### AI メンターの役割（未実装）

- タスクの指示と説明
- 進捗に応じた励ましメッセージ
- リマインダーの送信
- クイズ結果の初期評価
- 次のタスクへの動的ナビゲーション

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

## APIエンドポイント

### 実装済みAPI

#### 認証関連

- `POST /api/auth/ensure-user` - ユーザー確認と作成
- `GET /api/check-role` - ロールチェック

#### システム管理

- `GET /api/health/db` - データベース接続ヘルスチェック
- `POST /api/webhooks/clerk` - Clerk webhook処理

### 未実装API（予定）

- `/api/plans/*` - オンボーディングプラン管理
- `/api/trainees/*` - 新入社員進捗管理
- `/api/ai/*` - AIメンター機能
- `/api/contents/*` - コンテンツ管理
- `/api/assessments/*` - クイズとアセスメント
