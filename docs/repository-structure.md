# リポジトリ構造定義書

## 1. プロジェクト全体の構成

このプロジェクトはモノレポ構成ではなく、フロントエンドとバックエンドを**別々のリポジトリ**として管理します。

```
devtasklog/
├── devtasklog-frontend/        # Next.jsフロントエンド（別リポジトリ）
└── devtasklog-backend/         # Laravelバックエンド（別リポジトリ）
```

**理由：**
- フロントエンドとバックエンドの独立したデプロイ
- チーム分割の可能性を考慮
- 技術スタックが完全に分離している

## 2. フロントエンド（Next.js）構造

### 2.1 完全なディレクトリ構成

```
devtasklog-frontend/
├── .husky/                         # Git hooks
│   ├── pre-commit
│   └── pre-push
├── .vscode/                        # VSCode設定
│   ├── settings.json
│   └── extensions.json
├── docker/                         # Docker関連ファイル
│   └── nginx/
│       └── default.conf            # Nginx設定（本番用）
├── public/                         # 静的ファイル
│   ├── favicon.ico
│   └── images/
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── (dashboard)/            # ルートグループ
│   │   │   ├── layout.tsx          # ダッシュボードレイアウト
│   │   │   ├── page.tsx            # タスク一覧画面（/）
│   │   │   ├── tasks/
│   │   │   │   ├── [id]/
│   │   │   │   │   ├── page.tsx    # タスク詳細（/tasks/[id]）
│   │   │   │   │   └── edit/
│   │   │   │   │       └── page.tsx # タスク編集（/tasks/[id]/edit）
│   │   │   │   └── new/
│   │   │   │       └── page.tsx    # タスク作成（/tasks/new）
│   │   │   └── learning-history/
│   │   │       └── page.tsx        # 学習履歴（/learning-history）
│   │   ├── layout.tsx              # ルートレイアウト
│   │   ├── globals.css             # グローバルCSS
│   │   ├── loading.tsx             # グローバルローディング
│   │   ├── error.tsx               # グローバルエラー
│   │   └── not-found.tsx           # 404ページ
│   │
│   ├── features/                   # 機能ベースのモジュール
│   │   ├── tasks/
│   │   │   ├── components/
│   │   │   │   ├── TaskList.tsx
│   │   │   │   ├── TaskCard.tsx
│   │   │   │   ├── TaskForm.tsx
│   │   │   │   ├── TaskDetail.tsx
│   │   │   │   ├── TaskFilter.tsx
│   │   │   │   ├── TaskSearch.tsx
│   │   │   │   └── index.ts        # エクスポート
│   │   │   ├── api/
│   │   │   │   ├── getTasks.ts
│   │   │   │   ├── getTask.ts
│   │   │   │   ├── createTask.ts
│   │   │   │   ├── updateTask.ts
│   │   │   │   ├── deleteTask.ts
│   │   │   │   ├── completeTask.ts
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   ├── useTasks.ts
│   │   │   │   ├── useTask.ts
│   │   │   │   ├── useCreateTask.ts
│   │   │   │   ├── useUpdateTask.ts
│   │   │   │   ├── useDeleteTask.ts
│   │   │   │   ├── useCompleteTask.ts
│   │   │   │   └── index.ts
│   │   │   ├── types/
│   │   │   │   └── index.ts
│   │   │   ├── utils/
│   │   │   │   ├── taskHelpers.ts
│   │   │   │   ├── taskValidation.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts            # feature全体のエクスポート
│   │   │
│   │   ├── learning-notes/
│   │   │   ├── components/
│   │   │   │   ├── LearningNoteForm.tsx
│   │   │   │   ├── LearningNoteDisplay.tsx
│   │   │   │   ├── LearningNoteSection.tsx
│   │   │   │   ├── MarkdownEditor.tsx
│   │   │   │   └── index.ts
│   │   │   ├── api/
│   │   │   │   ├── getLearningNote.ts
│   │   │   │   ├── createLearningNote.ts
│   │   │   │   ├── updateLearningNote.ts
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   ├── useLearningNote.ts
│   │   │   │   ├── useCreateLearningNote.ts
│   │   │   │   ├── useUpdateLearningNote.ts
│   │   │   │   └── index.ts
│   │   │   ├── types/
│   │   │   │   └── index.ts
│   │   │   ├── utils/
│   │   │   │   ├── learningNoteHelpers.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── tags/
│   │   │   ├── components/
│   │   │   │   ├── TagSelector.tsx
│   │   │   │   ├── TagBadge.tsx
│   │   │   │   ├── TagList.tsx
│   │   │   │   ├── TagManager.tsx
│   │   │   │   └── index.ts
│   │   │   ├── api/
│   │   │   │   ├── getTags.ts
│   │   │   │   ├── createTag.ts
│   │   │   │   ├── updateTag.ts
│   │   │   │   ├── deleteTag.ts
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   ├── useTags.ts
│   │   │   │   ├── useCreateTag.ts
│   │   │   │   ├── useUpdateTag.ts
│   │   │   │   ├── useDeleteTag.ts
│   │   │   │   └── index.ts
│   │   │   ├── types/
│   │   │   │   └── index.ts
│   │   │   ├── utils/
│   │   │   │   ├── tagHelpers.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   │
│   │   └── learning-history/
│   │       ├── components/
│   │       │   ├── LearningHistoryList.tsx
│   │       │   ├── LearningHistoryCard.tsx
│   │       │   ├── LearningHistoryFilter.tsx
│   │       │   └── index.ts
│   │       ├── api/
│   │       │   ├── getLearningHistory.ts
│   │       │   └── index.ts
│   │       ├── hooks/
│   │       │   ├── useLearningHistory.ts
│   │       │   └── index.ts
│   │       ├── types/
│   │       │   └── index.ts
│   │       └── index.ts
│   │
│   ├── components/                 # 共通UIコンポーネント
│   │   ├── ui/
│   │   │   ├── button/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Button.test.tsx
│   │   │   │   └── index.ts
│   │   │   ├── input/
│   │   │   │   ├── Input.tsx
│   │   │   │   ├── Input.test.tsx
│   │   │   │   └── index.ts
│   │   │   ├── select/
│   │   │   │   ├── Select.tsx
│   │   │   │   └── index.ts
│   │   │   ├── modal/
│   │   │   │   ├── Modal.tsx
│   │   │   │   └── index.ts
│   │   │   ├── card/
│   │   │   │   ├── Card.tsx
│   │   │   │   └── index.ts
│   │   │   ├── badge/
│   │   │   │   ├── Badge.tsx
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   └── layout/
│   │       ├── Header.tsx
│   │       ├── Navigation.tsx
│   │       ├── Sidebar.tsx
│   │       └── index.ts
│   │
│   ├── lib/                        # ライブラリ・ユーティリティ
│   │   ├── api-client.ts           # APIクライアント設定（axios/fetch）
│   │   ├── query-client.ts         # TanStack Query設定
│   │   ├── utils/
│   │   │   ├── cn.ts               # clsx + tailwind-merge
│   │   │   ├── format.ts           # フォーマット関数
│   │   │   ├── date.ts             # date-fnsラッパー
│   │   │   └── index.ts
│   │   └── validations/
│   │       ├── common.ts           # 共通バリデーション
│   │       └── index.ts
│   │
│   ├── types/                      # 共通型定義
│   │   ├── api.ts                  # API型（レスポンス、リクエスト）
│   │   ├── index.ts
│   │   └── global.d.ts             # グローバル型拡張
│   │
│   ├── config/                     # 設定ファイル
│   │   ├── env.ts                  # 環境変数の型安全アクセス
│   │   ├── constants.ts            # アプリケーション定数
│   │   └── index.ts
│   │
│   └── providers/                  # Providerコンポーネント
│       ├── QueryProvider.tsx       # TanStack Query Provider
│       ├── index.ts
│       └── Providers.tsx           # 全Providerの統合
│
├── tests/                          # テストファイル
│   ├── e2e/                        # E2Eテスト（Playwright）
│   │   ├── tasks.spec.ts
│   │   └── learning-notes.spec.ts
│   └── setup.ts                    # テストセットアップ
│
├── .env.local                      # ローカル環境変数（gitignore）
├── .env.example                    # 環境変数テンプレート
├── .env.docker                     # Docker環境変数（gitignore）
├── .env.docker.example             # Docker環境変数テンプレート
├── .dockerignore                   # Docker無視ファイル
├── .eslintrc.json                  # ESLint設定
├── .prettierrc                     # Prettier設定
├── .gitignore
├── Dockerfile                      # Dockerイメージ定義
├── docker-compose.yml              # Docker Compose設定
├── next.config.js                  # Next.js設定
├── tailwind.config.ts              # TailwindCSS設定
├── tsconfig.json                   # TypeScript設定
├── vitest.config.ts                # Vitest設定
├── playwright.config.ts            # Playwright設定
├── package.json
├── pnpm-lock.yaml
└── README.md
```

### 2.2 主要ディレクトリの役割

#### `src/app/`
- Next.js App Routerのルーティング定義
- ページコンポーネントとレイアウト
- ルートグループ `(dashboard)` でレイアウトを共有

#### `src/features/`
- 機能ごとに独立したモジュール
- 各機能は `components/`, `api/`, `hooks/`, `types/`, `utils/` を含む
- 高い凝集度、低い結合度を実現

#### `src/components/`
- 再利用可能な共通UIコンポーネント
- 機能に依存しないプリミティブなコンポーネント
- `ui/` と `layout/` に分類

#### `src/lib/`
- アプリケーション全体で使用するユーティリティ
- APIクライアント、Query設定など

#### `src/types/`
- アプリケーション全体で共有する型定義
- 各featureの型は各feature内に配置

#### `src/config/`
- 環境変数、定数などの設定

#### `src/providers/`
- React Context Providerのラッパー

### 2.3 ファイル配置ルール

**コンポーネントファイル：**
- コンポーネント名とファイル名は一致させる（PascalCase）
- 例: `TaskCard.tsx` → `export const TaskCard`

**index.ts の使用：**
- 各フォルダに `index.ts` を配置し、エクスポートを集約
- インポート時のパスを簡潔にする
```typescript
// Good
import { TaskCard, TaskList } from '@/features/tasks/components';

// Bad
import { TaskCard } from '@/features/tasks/components/TaskCard';
import { TaskList } from '@/features/tasks/components/TaskList';
```

**テストファイル：**
- コンポーネントと同じディレクトリに配置
- 命名: `ComponentName.test.tsx`

**型定義ファイル：**
- 各featureの型は `features/[feature]/types/index.ts`
- 共通型は `src/types/`

## 3. バックエンド（Laravel）構造

### 3.1 完全なディレクトリ構成

```
devtasklog-backend/
├── docker/                         # Docker関連ファイル
│   ├── php/
│   │   └── Dockerfile              # PHP-FPM用Dockerfile
│   └── nginx/
│       └── default.conf            # Nginx設定
├── app/
│   ├── Console/
│   │   └── Kernel.php
│   ├── Exceptions/
│   │   └── Handler.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/
│   │   │   │   ├── TaskController.php
│   │   │   │   ├── LearningNoteController.php
│   │   │   │   └── TagController.php
│   │   │   └── Controller.php
│   │   ├── Middleware/
│   │   │   ├── TrustProxies.php
│   │   │   └── VerifyCsrfToken.php
│   │   ├── Requests/
│   │   │   ├── Task/
│   │   │   │   ├── CreateTaskRequest.php
│   │   │   │   ├── UpdateTaskRequest.php
│   │   │   │   └── CompleteTaskRequest.php
│   │   │   ├── LearningNote/
│   │   │   │   ├── CreateLearningNoteRequest.php
│   │   │   │   └── UpdateLearningNoteRequest.php
│   │   │   └── Tag/
│   │   │       ├── CreateTagRequest.php
│   │   │       └── UpdateTagRequest.php
│   │   └── Resources/
│   │       ├── TaskResource.php
│   │       ├── TaskCollection.php
│   │       ├── LearningNoteResource.php
│   │       └── TagResource.php
│   ├── Models/
│   │   ├── Task.php
│   │   ├── LearningNote.php
│   │   └── Tag.php
│   ├── Services/
│   │   ├── TaskService.php
│   │   ├── LearningNoteService.php
│   │   └── TagService.php
│   └── Providers/
│       ├── AppServiceProvider.php
│       └── RouteServiceProvider.php
│
├── bootstrap/
│   ├── app.php
│   └── cache/
│
├── config/
│   ├── app.php
│   ├── database.php
│   ├── cors.php
│   └── logging.php
│
├── database/
│   ├── factories/
│   │   ├── TaskFactory.php
│   │   ├── LearningNoteFactory.php
│   │   └── TagFactory.php
│   ├── migrations/
│   │   ├── 2024_01_01_000001_create_tasks_table.php
│   │   ├── 2024_01_01_000002_create_tags_table.php
│   │   ├── 2024_01_01_000003_create_task_tags_table.php
│   │   └── 2024_01_01_000004_create_learning_notes_table.php
│   └── seeders/
│       ├── DatabaseSeeder.php
│       └── TagSeeder.php
│
├── routes/
│   ├── api.php
│   └── web.php
│
├── storage/
│   ├── app/
│   ├── framework/
│   └── logs/
│
├── tests/
│   ├── Feature/
│   │   ├── TaskTest.php
│   │   ├── LearningNoteTest.php
│   │   └── TagTest.php
│   ├── Unit/
│   │   ├── TaskServiceTest.php
│   │   └── LearningNoteServiceTest.php
│   └── TestCase.php
│
├── .dockerignore                   # Docker無視ファイル
├── .env
├── .env.example
├── .gitignore
├── Dockerfile                      # PHPアプリケーション用Dockerfile
├── docker-compose.yml              # Docker Compose設定
├── artisan
├── composer.json
├── composer.lock
├── phpunit.xml
└── README.md
```

### 3.2 主要ディレクトリの役割

#### `app/Http/Controllers/Api/`
- RESTful APIのコントローラー
- リクエストの受け付けとレスポンスの返却
- ビジネスロジックはServiceに委譲

#### `app/Http/Requests/`
- フォームリクエストクラス
- バリデーションルールの定義
- リソースごとにフォルダ分け

#### `app/Http/Resources/`
- APIレスポンスの整形
- JSONフォーマットの統一

#### `app/Models/`
- Eloquent モデル
- リレーションシップの定義
- アクセサ・ミューテータ

#### `app/Services/`
- ビジネスロジック層
- 複雑な処理やトランザクション管理
- コントローラーから呼び出される

#### `database/migrations/`
- データベーススキーマ定義
- テーブル作成・変更の履歴

#### `database/seeders/`
- 初期データ投入
- 開発・テスト用データ

#### `tests/`
- `Feature/`: 統合テスト（APIエンドポイントのテスト）
- `Unit/`: 単体テスト（Service、Model単体のテスト）

### 3.3 ファイル配置ルール

**コントローラー：**
- リソース名 + `Controller.php`
- 例: `TaskController.php`, `TagController.php`

**モデル：**
- 単数形、PascalCase
- 例: `Task.php`, `LearningNote.php`

**サービス：**
- リソース名 + `Service.php`
- 例: `TaskService.php`

**リクエスト：**
- アクション名 + リソース名 + `Request.php`
- 例: `CreateTaskRequest.php`, `UpdateTaskRequest.php`

**マイグレーション：**
- タイムスタンプ + アクション名
- 例: `2024_01_01_000001_create_tasks_table.php`

## 4. パスエイリアス

### 4.1 フロントエンド（Next.js）

`tsconfig.json` で定義：

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/features/*": ["./src/features/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/types/*": ["./src/types/*"],
      "@/config/*": ["./src/config/*"]
    }
  }
}
```

**使用例：**
```typescript
import { Button } from '@/components/ui/button';
import { TaskCard } from '@/features/tasks/components';
import { apiClient } from '@/lib/api-client';
```

### 4.2 バックエンド（Laravel）

Laravel標準の名前空間を使用：

```php
use App\Models\Task;
use App\Services\TaskService;
use App\Http\Resources\TaskResource;
```

## 5. 命名規則サマリー

### 5.1 フロントエンド

| 種類 | 規則 | 例 |
|------|------|-----|
| コンポーネント | PascalCase | `TaskCard.tsx` |
| フック | camelCase, use始まり | `useTasks.ts` |
| ユーティリティ | camelCase | `formatDate.ts` |
| 型定義 | PascalCase | `Task`, `TaskFilters` |
| 定数 | UPPER_SNAKE_CASE | `API_BASE_URL` |

### 5.2 バックエンド

| 種類 | 規則 | 例 |
|------|------|-----|
| コントローラー | PascalCase + Controller | `TaskController.php` |
| モデル | PascalCase（単数形） | `Task.php` |
| サービス | PascalCase + Service | `TaskService.php` |
| リクエスト | PascalCase + Request | `CreateTaskRequest.php` |
| リソース | PascalCase + Resource | `TaskResource.php` |

## 6. 環境変数管理

### 6.1 フロントエンド（`.env.local`）

```env
# API設定
NEXT_PUBLIC_API_URL=http://localhost:8000/api

# 環境
NEXT_PUBLIC_ENV=development
```

**ルール：**
- ブラウザに公開する変数は `NEXT_PUBLIC_` プレフィックス
- `.env.local` は gitignore
- `.env.example` でテンプレート提供

### 6.2 バックエンド（`.env`）

```env
APP_NAME=DevTaskLog
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=devtasklog
DB_USERNAME=root
DB_PASSWORD=

# CORS設定
FRONTEND_URL=http://localhost:3000
```

**ルール：**
- `.env` は gitignore
- `.env.example` でテンプレート提供

## 7. Git管理

### 7.1 .gitignore（フロントエンド）

```
# dependencies
node_modules/
.pnp
.pnp.js

# testing
coverage/

# next.js
.next/
out/
build/

# misc
.DS_Store
*.pem

# debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# local env files
.env*.local
.env
.env.docker

# typescript
*.tsbuildinfo
next-env.d.ts

# Docker
docker-compose.override.yml
```

### 7.2 .gitignore（バックエンド）

```
# Laravel
/node_modules
/public/hot
/public/storage
/storage/*.key
/vendor

# Environment
.env
.env.backup
.env.production

# IDE
.idea
.vscode

# OS
.DS_Store
Thumbs.db

# Docker
docker-compose.override.yml
```

## 8. Docker環境構築

### 8.1 フロントエンド（Next.js）Docker構成

#### Dockerfile

```dockerfile
# devtasklog-frontend/Dockerfile

# ベースイメージ
FROM node:20-alpine AS base

# 依存関係インストール用ステージ
FROM base AS deps
RUN corepack enable pnpm
WORKDIR /app

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

# ビルドステージ
FROM base AS builder
RUN corepack enable pnpm
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# 環境変数（ビルド時）
ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}

RUN pnpm build

# 実行ステージ（本番用）
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

#### docker-compose.yml（開発環境）

```yaml
# devtasklog-frontend/docker-compose.yml

version: '3.8'

services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile
      target: base  # 開発環境はベースステージを使用
    container_name: devtasklog-frontend
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
      - /app/.next
    environment:
      - NODE_ENV=development
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL:-http://localhost:8000/api}
    command: sh -c "corepack enable pnpm && pnpm install && pnpm dev"
    networks:
      - devtasklog-network

networks:
  devtasklog-network:
    external: true  # バックエンドと共有
```

#### .dockerignore

```
# devtasklog-frontend/.dockerignore

node_modules
.next
.git
.gitignore
.env*.local
.env.docker
README.md
.vscode
.husky
coverage
dist
build
*.log
.DS_Store
```

#### .env.docker.example

```env
# devtasklog-frontend/.env.docker.example

# API URL（Dockerネットワーク内）
NEXT_PUBLIC_API_URL=http://backend:8000/api

# 環境
NEXT_PUBLIC_ENV=development
```

### 8.2 バックエンド（Laravel）Docker構成

#### Dockerfile

```dockerfile
# devtasklog-backend/Dockerfile

FROM php:8.2-fpm-alpine

# 必要なパッケージをインストール
RUN apk add --no-cache \
    curl \
    git \
    zip \
    unzip \
    libpng-dev \
    libjpeg-turbo-dev \
    libwebp-dev \
    freetype-dev \
    libzip-dev \
    oniguruma-dev \
    mysql-client \
    postgresql-dev

# PHP拡張機能をインストール
RUN docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j$(nproc) \
    pdo \
    pdo_mysql \
    pdo_pgsql \
    mbstring \
    zip \
    exif \
    pcntl \
    bcmath \
    gd

# Composerインストール
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# 作業ディレクトリ
WORKDIR /var/www/html

# ユーザー設定
RUN addgroup -g 1000 www && adduser -D -u 1000 -G www www

# アプリケーションファイルをコピー
COPY --chown=www:www . .

# 依存関係インストール
RUN composer install --optimize-autoloader --no-dev

# パーミッション設定
RUN chown -R www:www /var/www/html/storage /var/www/html/bootstrap/cache
RUN chmod -R 775 /var/www/html/storage /var/www/html/bootstrap/cache

USER www

EXPOSE 9000

CMD ["php-fpm"]
```

#### docker/nginx/default.conf

```nginx
# devtasklog-backend/docker/nginx/default.conf

server {
    listen 80;
    server_name localhost;
    root /var/www/html/public;

    index index.php index.html;

    charset utf-8;

    # ログ設定
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    # クライアントボディサイズ
    client_max_body_size 20M;

    # CORS設定
    add_header 'Access-Control-Allow-Origin' '*' always;
    add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, PATCH, DELETE, OPTIONS' always;
    add_header 'Access-Control-Allow-Headers' 'Content-Type, Authorization, X-Requested-With' always;

    # OPTIONSリクエストの処理
    if ($request_method = 'OPTIONS') {
        return 204;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### docker-compose.yml

```yaml
# devtasklog-backend/docker-compose.yml

version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: devtasklog-backend-app
    restart: unless-stopped
    working_dir: /var/www/html
    volumes:
      - .:/var/www/html
      - ./docker/php/local.ini:/usr/local/etc/php/conf.d/local.ini
    networks:
      - devtasklog-network
    depends_on:
      - db

  nginx:
    image: nginx:alpine
    container_name: devtasklog-backend-nginx
    restart: unless-stopped
    ports:
      - "8000:80"
    volumes:
      - .:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    networks:
      - devtasklog-network
    depends_on:
      - app

  db:
    image: mysql:8.0
    container_name: devtasklog-backend-db
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${DB_DATABASE:-devtasklog}
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD:-secret}
      MYSQL_PASSWORD: ${DB_PASSWORD:-secret}
      MYSQL_USER: ${DB_USERNAME:-devtasklog}
    volumes:
      - db_data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - devtasklog-network

  # PostgreSQLを使用する場合（MySQLと選択）
  # db:
  #   image: postgres:14-alpine
  #   container_name: devtasklog-backend-db
  #   restart: unless-stopped
  #   environment:
  #     POSTGRES_DB: ${DB_DATABASE:-devtasklog}
  #     POSTGRES_USER: ${DB_USERNAME:-devtasklog}
  #     POSTGRES_PASSWORD: ${DB_PASSWORD:-secret}
  #   volumes:
  #     - db_data:/var/lib/postgresql/data
  #   ports:
  #     - "5432:5432"
  #   networks:
  #     - devtasklog-network

volumes:
  db_data:
    driver: local

networks:
  devtasklog-network:
    driver: bridge
```

#### .dockerignore

```
# devtasklog-backend/.dockerignore

/node_modules
/public/hot
/public/storage
/storage/*.key
/vendor
.env
.env.backup
.phpunit.result.cache
Homestead.json
Homestead.yaml
npm-debug.log
yarn-error.log
.git
.gitignore
.gitattributes
README.md
.vscode
.idea
tests/
*.log
```

#### docker/php/local.ini

```ini
# devtasklog-backend/docker/php/local.ini

upload_max_filesize=20M
post_max_size=20M
memory_limit=256M
max_execution_time=300
```

### 8.3 開発環境起動手順

#### 初回セットアップ

**1. Dockerネットワーク作成（共通ネットワーク）**

```bash
docker network create devtasklog-network
```

**2. バックエンド起動**

```bash
cd devtasklog-backend

# 環境変数ファイル作成
cp .env.example .env

# Docker起動
docker-compose up -d

# Composerインストール（初回のみ）
docker-compose exec app composer install

# アプリケーションキー生成（初回のみ）
docker-compose exec app php artisan key:generate

# マイグレーション実行
docker-compose exec app php artisan migrate

# シーダー実行（オプション）
docker-compose exec app php artisan db:seed
```

**3. フロントエンド起動**

```bash
cd devtasklog-frontend

# 環境変数ファイル作成
cp .env.docker.example .env.docker

# Docker起動
docker-compose up -d
```

**4. 動作確認**

- フロントエンド: http://localhost:3000
- バックエンド API: http://localhost:8000/api
- データベース: localhost:3306 (MySQL) または localhost:5432 (PostgreSQL)

#### 日常的な開発

**起動**
```bash
# バックエンド
cd devtasklog-backend
docker-compose up -d

# フロントエンド
cd devtasklog-frontend
docker-compose up -d
```

**停止**
```bash
# 各リポジトリで
docker-compose down
```

**ログ確認**
```bash
# バックエンド
docker-compose logs -f app
docker-compose logs -f nginx

# フロントエンド
docker-compose logs -f frontend
```

**コンテナ内でコマンド実行**
```bash
# バックエンド
docker-compose exec app php artisan migrate
docker-compose exec app php artisan test

# フロントエンド
docker-compose exec frontend pnpm test
```

#### トラブルシューティング

**ポート競合エラー**
```bash
# 使用中のポートを確認
lsof -i :3000  # フロントエンド
lsof -i :8000  # バックエンド
lsof -i :3306  # MySQL
```

**ボリュームのリセット**
```bash
# すべてのコンテナとボリュームを削除
docker-compose down -v

# 再構築
docker-compose up -d --build
```

**パーミッションエラー（Laravel）**
```bash
docker-compose exec app chown -R www:www /var/www/html/storage
docker-compose exec app chmod -R 775 /var/www/html/storage
```

### 8.4 本番環境向けDocker構成（参考）

本番環境では以下の調整が推奨されます：

**フロントエンド:**
- マルチステージビルドの `runner` ステージを使用
- 環境変数は実行時ではなくビルド時に埋め込み
- Next.js の standalone モード有効化

**バックエンド:**
- `composer install --no-dev --optimize-autoloader`
- OPcache 有効化
- ログローテーション設定
- HTTPS/SSL 設定

## 9. ドキュメント管理（このプロジェクト）

現在作業中のプロジェクト構造：

```
claude-code_spec-workflow_practice/
├── docs/                           # 永続的ドキュメント
│   ├── product-requirements.md     # プロダクト要求定義書
│   ├── functional-design.md        # 機能設計書
│   ├── architecture.md             # 技術仕様書
│   ├── repository-structure.md     # リポジトリ構造定義書（本ドキュメント）
│   ├── development-guidelines.md   # 開発ガイドライン（次に作成）
│   └── glossary.md                 # ユビキタス言語定義（次に作成）
│
├── .steering/                      # 作業単位のドキュメント
│   └── [YYYYMMDD]-[開発タイトル]/
│       ├── requirements.md
│       ├── design.md
│       └── tasklist.md
│
├── CLAUDE.md                       # プロジェクトメモリ
└── README.md
```

## 10. まとめ

### 10.1 フロントエンドの設計原則
- Feature-Based Architecture採用
- 機能ごとに高い凝集度
- 共通コンポーネントとの明確な分離
- パスエイリアスで可読性向上

### 10.2 バックエンドの設計原則
- レイヤードアーキテクチャ
- リソースごとのフォルダ分け
- Laravel標準に準拠
- テスタビリティの確保

### 10.3 リポジトリ管理の原則
- フロントエンドとバックエンドは別リポジトリ
- 環境変数は `.env.example` でテンプレート提供
- 適切な `.gitignore` 設定
- ドキュメントの体系的管理

### 10.4 Docker環境構築の原則
- フロントエンドとバックエンドは独立したコンテナとして起動
- 共通Dockerネットワークで連携
- 開発環境はボリュームマウントでホットリロード対応
- マルチステージビルドで本番環境の最適化
- 環境変数による柔軟な設定管理
