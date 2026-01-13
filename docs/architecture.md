# 技術仕様書

## 1. テクノロジースタック

### 1.1 フロントエンド

| 技術 | バージョン | 用途 |
|------|-----------|------|
| **Next.js** | 14.x 以上 | Reactフレームワーク（App Router） |
| **React** | 18.x 以上 | UIライブラリ |
| **TypeScript** | 5.x 以上 | 型安全性 |
| **TailwindCSS** | 3.x 以上 | スタイリング |
| **TanStack Query** | 5.x 以上 | サーバーステート管理 |
| **react-hook-form** | 7.x 以上 | フォーム管理 |
| **zod** | 3.x 以上 | スキーマバリデーション |
| **react-markdown** | 9.x 以上 | Markdownレンダリング |
| **dompurify** | 3.x 以上 | XSS対策（HTMLサニタイズ） |
| **rehype-highlight** | 7.x 以上 | コードシンタックスハイライト |
| **date-fns** | 3.x 以上 | 日付操作 |
| **clsx** | 2.x 以上 | クラス名結合 |

### 1.2 バックエンド

| 技術 | バージョン | 用途 |
|------|-----------|------|
| **Laravel** | 10.x 以上 | PHPフレームワーク |
| **PHP** | 8.2 以上 | プログラミング言語 |
| **MySQL** | 8.0 以上 | データベース（推奨） |
| **PostgreSQL** | 14.x 以上 | データベース（代替） |
| **Laravel Sanctum** | 3.x 以上 | API認証（将来的に使用） |

### 1.3 開発ツール

| 技術 | バージョン | 用途 |
|------|-----------|------|
| **Node.js** | 20.x LTS | JavaScript実行環境 |
| **pnpm** | 8.x 以上 | パッケージマネージャー（推奨） |
| **Composer** | 2.x 以上 | PHPパッケージマネージャー |
| **ESLint** | 8.x 以上 | JavaScript/TypeScriptリンター |
| **Prettier** | 3.x 以上 | コードフォーマッター |
| **PHP-CS-Fixer** | 3.x 以上 | PHPコードフォーマッター |
| **PHPStan** | 1.x 以上 | PHP静的解析 |

### 1.4 テスト

| 技術 | バージョン | 用途 |
|------|-----------|------|
| **Vitest** | 1.x 以上 | フロントエンドユニットテスト |
| **Testing Library** | 14.x 以上 | Reactコンポーネントテスト |
| **Playwright** | 1.x 以上 | E2Eテスト |
| **PHPUnit** | 10.x 以上 | バックエンドユニットテスト |
| **Pest** | 2.x 以上 | PHPテストフレームワーク（代替） |

## 2. アーキテクチャパターン

### 2.1 フロントエンド

**Feature-Based Architecture（bulletproof-react準拠）**

```
特徴：
- 機能ごとにフォルダを分離
- 各機能は独立したモジュールとして構成
- 共通コンポーネントとの明確な分離
- 高い凝集度と低い結合度
```

**レイヤー構成：**

```mermaid
graph TD
    A[App Router Layer] --> B[Feature Layer]
    B --> C[Components Layer]
    C --> D[UI Primitives Layer]

    B --> E[API Layer]
    E --> F[HTTP Client Layer]

    B --> G[Hooks Layer]
    G --> H[TanStack Query Layer]
```

### 2.2 バックエンド

**レイヤードアーキテクチャ**

```
Route → Controller → Service → Repository → Model → Database
```

**各レイヤーの責務：**

- **Route**: HTTPルーティング
- **Controller**: リクエスト受付、レスポンス返却
- **Service**: ビジネスロジック
- **Repository**: データアクセス抽象化（オプション）
- **Model**: データモデル（Eloquent）
- **Database**: データ永続化

### 2.3 データフロー

```mermaid
sequenceDiagram
    participant User
    participant NextJS as Next.js (UI)
    participant ReactQuery as TanStack Query
    participant Laravel as Laravel API
    participant DB as Database

    User->>NextJS: アクション実行
    NextJS->>ReactQuery: mutate/query実行
    ReactQuery->>Laravel: HTTP Request
    Laravel->>DB: クエリ実行
    DB-->>Laravel: データ返却
    Laravel-->>ReactQuery: JSON Response
    ReactQuery-->>NextJS: データ更新
    NextJS-->>User: UI更新
```

## 3. ディレクトリ構成

### 3.1 フロントエンド（Next.js）

```
frontend/
├── src/
│   ├── app/                    # Next.js App Router
│   ├── features/               # 機能モジュール
│   ├── components/             # 共通UIコンポーネント
│   ├── lib/                    # ライブラリ・ユーティリティ
│   ├── types/                  # 共通型定義
│   ├── config/                 # 設定ファイル
│   └── providers/              # Providerコンポーネント
├── public/                     # 静的ファイル
├── tests/                      # テストファイル
├── .env.local                  # 環境変数
├── next.config.js              # Next.js設定
├── tailwind.config.ts          # TailwindCSS設定
├── tsconfig.json               # TypeScript設定
├── eslint.config.js            # ESLint設定
└── package.json
```

### 3.2 バックエンド（Laravel）

```
backend/
├── app/
│   ├── Http/
│   │   ├── Controllers/        # コントローラー
│   │   ├── Requests/           # フォームリクエスト
│   │   └── Resources/          # APIリソース
│   ├── Models/                 # Eloquentモデル
│   ├── Services/               # サービスクラス
│   └── Repositories/           # リポジトリ（オプション）
├── database/
│   ├── migrations/             # マイグレーション
│   ├── seeders/                # シーダー
│   └── factories/              # ファクトリー
├── routes/
│   └── api.php                 # APIルート
├── tests/
│   ├── Feature/                # 機能テスト
│   └── Unit/                   # ユニットテスト
├── .env                        # 環境変数
├── composer.json
└── phpunit.xml
```

## 4. API設計方針

### 4.1 RESTful API

**エンドポイント命名規則：**
- リソースは複数形（`/api/tasks`, `/api/tags`）
- ネストは2階層まで（`/api/tasks/{id}/learning-note`）
- 動詞の使用は最小限（`/api/tasks/{id}/complete`）

**HTTPメソッド：**
- `GET`: リソース取得
- `POST`: リソース作成
- `PUT`: リソース全体更新
- `PATCH`: リソース部分更新
- `DELETE`: リソース削除

### 4.2 レスポンス形式

**成功レスポンス：**
```json
{
  "data": {
    "id": 1,
    "title": "タスク名",
    ...
  }
}
```

**一覧レスポンス（ペジネーション）：**
```json
{
  "data": [...],
  "meta": {
    "current_page": 1,
    "per_page": 20,
    "total": 50,
    "last_page": 3
  }
}
```

**エラーレスポンス：**
```json
{
  "message": "エラーメッセージ",
  "errors": {
    "field": ["バリデーションエラー"]
  }
}
```

### 4.3 ステータスコード

| コード | 意味 | 使用例 |
|--------|------|--------|
| 200 | OK | GET, PUT成功 |
| 201 | Created | POST成功 |
| 204 | No Content | DELETE成功 |
| 400 | Bad Request | バリデーションエラー |
| 401 | Unauthorized | 認証エラー（将来的に使用） |
| 403 | Forbidden | 権限エラー（将来的に使用） |
| 404 | Not Found | リソースが存在しない |
| 422 | Unprocessable Entity | バリデーションエラー |
| 500 | Internal Server Error | サーバーエラー |

## 5. データベース設計

### 5.1 データベース選定

**推奨: MySQL 8.0+**
- 理由: Laravelとの相性、広く使われている、ホスティングサービスでのサポート

**代替: PostgreSQL 14.x+**
- 理由: より強力なJSON機能、厳密なデータ整合性

### 5.2 マイグレーション戦略

- すべてのテーブル定義はマイグレーションファイルで管理
- 外部キー制約の設定
- インデックスの適切な設定

### 5.3 インデックス設計

```sql
-- tasksテーブル
tasks.task_type (検索・フィルタで使用)
tasks.status (検索・フィルタで使用)
tasks.created_at (ソートで使用)
tasks.parent_task_id (外部キー)

-- task_tagsテーブル
task_tags(task_id, tag_id) (複合インデックス)

-- learning_notesテーブル
learning_notes.task_id (外部キー、1対1関係)
```

## 6. 状態管理

### 6.1 TanStack Query（React Query）

**サーバーステート管理：**
- データフェッチング
- キャッシング
- 自動再フェッチ
- オプティミスティックアップデート

**キャッシュ戦略：**
```typescript
// デフォルト設定
{
  staleTime: 1000 * 60 * 5,     // 5分間は fresh
  cacheTime: 1000 * 60 * 30,    // 30分間キャッシュ保持
  refetchOnWindowFocus: false,  // ウィンドウフォーカス時の再取得無効
}
```

**Query Key 命名規則：**
```typescript
['tasks']                          // 一覧
['tasks', filters]                 // フィルタ付き一覧
['tasks', id]                      // 詳細
['tasks', id, 'learning-note']     // 関連リソース
```

### 6.2 クライアントステート

**軽量な状態管理のみ：**
- フォームの状態: `react-hook-form`
- モーダルの開閉: `useState`
- グローバル設定: React Context（必要に応じて）

## 7. フォームとバリデーション

### 7.1 フロントエンド

**react-hook-form + zod:**
```typescript
// タスクフォームのスキーマ例
const taskSchema = z.object({
  title: z.string().min(1, '必須項目です').max(255),
  description: z.string().optional(),
  task_type: z.enum(['implementation', 'learning']),
  status: z.enum(['todo', 'in_progress', 'completed']),
  priority: z.enum(['low', 'medium', 'high']).optional(),
  due_date: z.string().optional(),
  tag_ids: z.array(z.number()).optional(),
});
```

### 7.2 バックエンド

**Laravel FormRequest:**
```php
// CreateTaskRequest.php
public function rules(): array
{
    return [
        'title' => 'required|string|max:255',
        'description' => 'nullable|string',
        'task_type' => 'required|in:implementation,learning',
        'status' => 'required|in:todo,in_progress,completed',
        'priority' => 'nullable|in:low,medium,high',
        'due_date' => 'nullable|date',
        'tag_ids' => 'nullable|array',
        'tag_ids.*' => 'exists:tags,id',
    ];
}
```

**ダブルバリデーションの理由：**
- フロントエンド: UX向上、即座のフィードバック
- バックエンド: セキュリティ、データ整合性の保証

## 8. セキュリティ

### 8.1 XSS対策

**Markdownレンダリング時のサニタイズ：**
```typescript
import DOMPurify from 'dompurify';

const sanitizedHtml = DOMPurify.sanitize(markdownToHtml);
```

**react-markdownの安全な使用：**
```typescript
<ReactMarkdown
  components={{
    // 危険なタグを無効化
    script: () => null,
    iframe: () => null,
  }}
>
  {content}
</ReactMarkdown>
```

### 8.2 CSRF対策

- Laravel標準のCSRF保護を使用
- APIの場合は Laravel Sanctum（将来的に使用）

### 8.3 入力バリデーション

- すべてのユーザー入力をバリデーション
- ホワイトリスト方式での検証
- 型の厳密なチェック

### 8.4 SQLインジェクション対策

- Eloquent ORMの使用（プリペアドステートメント）
- 生のSQLクエリは最小限に

## 9. パフォーマンス要件

### 9.1 目標値

| 指標 | 目標 |
|------|------|
| 初回ページロード | 3秒以内 |
| ページ遷移 | 1秒以内 |
| API レスポンス | 500ms以内 |
| タスク作成・更新 | 1秒以内 |

### 9.2 最適化手法

**フロントエンド：**
- Next.js App Routerのストリーミング機能活用
- 画像最適化（next/image）
- コード分割（dynamic import）
- TanStack Queryによるキャッシング
- Tailwind CSSのPurge機能

**バックエンド：**
- Eloquent Eagerロード（N+1問題回避）
- データベースインデックス
- レスポンスキャッシュ（必要に応じて）
- ペジネーション

## 10. 開発環境

### 10.1 必須要件

- **Node.js**: 20.x LTS
- **PHP**: 8.2以上
- **MySQL**: 8.0以上 または PostgreSQL 14.x以上
- **Composer**: 2.x以上
- **pnpm**: 8.x以上（推奨）

### 10.2 環境変数

**フロントエンド（.env.local）：**
```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

**バックエンド（.env）：**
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
```

## 11. デプロイメント（将来的な検討）

### 11.1 フロントエンド

**推奨プラットフォーム：**
- Vercel（Next.js最適化）
- Netlify
- Cloudflare Pages

### 11.2 バックエンド

**推奨プラットフォーム：**
- Laravel Forge + VPS
- Heroku
- AWS (EC2 + RDS)

### 11.3 データベース

**推奨サービス：**
- PlanetScale (MySQL互換)
- AWS RDS
- Supabase (PostgreSQL)

## 12. 監視とロギング

### 12.1 フロントエンド

- エラートラッキング: Sentry（将来的に検討）
- アナリティクス: Google Analytics（将来的に検討）

### 12.2 バックエンド

- Laravel標準ログ機能
- エラーログの適切な記録
- パフォーマンスモニタリング（将来的に検討）

## 13. ブラウザサポート

**対応ブラウザ：**
- Chrome/Edge: 最新版および1つ前のバージョン
- Firefox: 最新版および1つ前のバージョン
- Safari: 最新版および1つ前のバージョン

**モバイル：**
- iOS Safari: iOS 15以上
- Chrome for Android: 最新版

## 14. アクセシビリティ

**準拠レベル：**
- WCAG 2.1 Level AA を目標

**実装方針：**
- セマンティックHTML
- 適切なARIA属性
- キーボードナビゲーション対応
- 十分なカラーコントラスト

## 15. 国際化（将来的な検討）

- 現時点では日本語のみ
- 将来的に多言語対応を検討（next-intl等）
