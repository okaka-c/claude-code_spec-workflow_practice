# 機能設計書

## 1. システム構成図

```mermaid
graph TB
    subgraph "フロントエンド（Next.js App Router）"
        App[App Router]
        Features[Features]
        Components[UI Components]
        Hooks[Custom Hooks]
        ReactQuery[TanStack Query]
    end

    subgraph "バックエンド（Laravel）"
        API[Laravel API]
        Controllers[Controllers]
        Services[Services]
        Models[Eloquent Models]
        DB[(MySQL/PostgreSQL)]
    end

    App --> Features
    Features --> Components
    Features --> Hooks
    Hooks --> ReactQuery
    ReactQuery -->|HTTP Request| API
    API --> Controllers
    Controllers --> Services
    Services --> Models
    Models --> DB
    DB --> Models
    Models --> Services
    Services --> Controllers
    Controllers -->|JSON Response| ReactQuery
    ReactQuery --> Hooks
```

## 2. データモデル定義

### ER図

```mermaid
erDiagram
    TASKS ||--o{ LEARNING_NOTES : has
    TASKS ||--o{ TASK_TAGS : has
    TAGS ||--o{ TASK_TAGS : belongs_to

    TASKS {
        bigint id PK
        string title
        text description
        enum task_type "implementation, learning"
        enum status "todo, in_progress, completed"
        enum priority "low, medium, high"
        date due_date
        bigint parent_task_id FK "nullable, 実装タスクから生成された学習タスクの場合"
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }

    LEARNING_NOTES {
        bigint id PK
        bigint task_id FK
        text questions "わからなかったこと（Markdown）"
        text research "調べたこと（Markdown）"
        text learned "理解できたこと（Markdown）"
        text pending_learning "まだ理解できていないこと（Markdown）"
        timestamp created_at
        timestamp updated_at
    }

    TAGS {
        bigint id PK
        string name "React, Next.js, Laravel, TypeScript, CSS, etc."
        string color "タグの色"
        timestamp created_at
        timestamp updated_at
    }

    TASK_TAGS {
        bigint id PK
        bigint task_id FK
        bigint tag_id FK
        timestamp created_at
    }
```

### テーブル定義詳細

#### tasks テーブル
| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| id | bigint | NO | auto | 主キー |
| title | varchar(255) | NO | - | タスクタイトル |
| description | text | YES | NULL | タスク説明 |
| task_type | enum | NO | 'implementation' | タスクタイプ（implementation, learning） |
| status | enum | NO | 'todo' | ステータス（todo, in_progress, completed） |
| priority | enum | YES | NULL | 優先度（low, medium, high） |
| due_date | date | YES | NULL | 期限 |
| parent_task_id | bigint | YES | NULL | 親タスクID（学習タスク生成元） |
| completed_at | timestamp | YES | NULL | 完了日時 |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | 作成日時 |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | 更新日時 |

#### learning_notes テーブル
| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| id | bigint | NO | auto | 主キー |
| task_id | bigint | NO | - | タスクID（外部キー） |
| questions | text | YES | NULL | わからなかったこと |
| research | text | YES | NULL | 調べたこと |
| learned | text | YES | NULL | 理解できたこと |
| pending_learning | text | YES | NULL | まだ理解できていないこと |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | 作成日時 |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | 更新日時 |

#### tags テーブル
| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| id | bigint | NO | auto | 主キー |
| name | varchar(50) | NO | - | タグ名（ユニーク） |
| color | varchar(7) | YES | '#3B82F6' | タグ色（HEX） |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | 作成日時 |
| updated_at | timestamp | NO | CURRENT_TIMESTAMP | 更新日時 |

#### task_tags テーブル
| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| id | bigint | NO | auto | 主キー |
| task_id | bigint | NO | - | タスクID（外部キー） |
| tag_id | bigint | NO | - | タグID（外部キー） |
| created_at | timestamp | NO | CURRENT_TIMESTAMP | 作成日時 |

## 3. ユースケース図

```mermaid
graph LR
    User((開発者))

    User --> UC01[タスク作成]
    User --> UC02[タスク一覧表示]
    User --> UC03[タスク詳細表示]
    User --> UC04[タスク編集]
    User --> UC05[タスク削除]
    User --> UC06[タスク完了]
    User --> UC07[学習メモ記録]
    User --> UC08[学習タスク生成]
    User --> UC09[タスク検索・フィルタ]
    User --> UC10[学習履歴確認]
    User --> UC11[タグ管理]

    UC06 --> UC07
    UC07 --> UC08
```

## 4. 画面遷移図

```mermaid
graph TD
    A[タスク一覧画面] -->|タスク作成ボタン| B[タスク作成画面]
    A -->|タスククリック| C[タスク詳細画面]
    A -->|フィルタ・検索| A

    B -->|保存| A
    B -->|キャンセル| A

    C -->|編集ボタン| D[タスク編集画面]
    C -->|削除ボタン| A
    C -->|完了ボタン| E[学習メモ入力画面]
    C -->|戻る| A

    D -->|保存| C
    D -->|キャンセル| C

    E -->|保存| C
    E -->|学習タスク生成| F[学習タスク作成確認]
    E -->|スキップ| C

    F -->|生成| A
    F -->|キャンセル| E

    A -->|学習履歴タブ| G[学習履歴画面]
    G -->|タスククリック| C
    G -->|戻る| A
```

## 5. 画面設計（ワイヤフレーム）

### 5.1 タスク一覧画面

```
┌─────────────────────────────────────────────────┐
│ DevTaskLog                    [+ 新規タスク]     │
├─────────────────────────────────────────────────┤
│ [タスク一覧] [学習履歴]                          │
├─────────────────────────────────────────────────┤
│ フィルタ: [すべて▼] [タグ▼] [ステータス▼]       │
│ 検索: [                                    ]🔍   │
├─────────────────────────────────────────────────┤
│                                                 │
│ ┌───────────────────────────────────────────┐   │
│ │ 📌 ユーザー認証機能の実装                  │   │
│ │ 実装タスク │ 進行中 │ 期限: 2025/01/20    │   │
│ │ [React] [Next.js] [TypeScript]            │   │
│ └───────────────────────────────────────────┘   │
│                                                 │
│ ┌───────────────────────────────────────────┐   │
│ │ 📚 React Hooks の深掘り学習                │   │
│ │ 学習タスク │ TODO │ 期限: なし            │   │
│ │ [React] [Hooks]                           │   │
│ └───────────────────────────────────────────┘   │
│                                                 │
│ ┌───────────────────────────────────────────┐   │
│ │ ✅ APIエンドポイント設計                   │   │
│ │ 実装タスク │ 完了 │ 完了日: 2025/01/10   │   │
│ │ [Laravel] [API]                           │   │
│ └───────────────────────────────────────────┘   │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 5.2 タスク詳細画面

```
┌─────────────────────────────────────────────────┐
│ ← 戻る          [編集] [削除] [完了]             │
├─────────────────────────────────────────────────┤
│                                                 │
│ ユーザー認証機能の実装                          │
│                                                 │
│ タスクタイプ: 📌 実装タスク                     │
│ ステータス: 🟡 進行中                           │
│ 優先度: ⚠️ 高                                  │
│ 期限: 2025/01/20                                │
│ タグ: [React] [Next.js] [TypeScript]            │
│                                                 │
│ ─────────────────────────────────────────────   │
│ 説明                                            │
│ ─────────────────────────────────────────────   │
│ JWTを使用したユーザー認証機能を実装する。       │
│ - ログイン画面                                  │
│ - 新規登録画面                                  │
│ - 認証ミドルウェア                              │
│                                                 │
│ ─────────────────────────────────────────────   │
│ 学習メモ                                        │
│ ─────────────────────────────────────────────   │
│ （タスク完了後に表示）                          │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 5.3 学習メモ入力画面

```
┌─────────────────────────────────────────────────┐
│ 学習メモの記録                                  │
├─────────────────────────────────────────────────┤
│                                                 │
│ タスク: ユーザー認証機能の実装                  │
│                                                 │
│ ─────────────────────────────────────────────   │
│ ❓ わからなかったこと                           │
│ ─────────────────────────────────────────────   │
│ [Markdown編集エリア]                            │
│                                                 │
│ ─────────────────────────────────────────────   │
│ 🔍 調べたこと                                   │
│ ─────────────────────────────────────────────   │
│ [Markdown編集エリア]                            │
│                                                 │
│ ─────────────────────────────────────────────   │
│ ✅ 理解できたこと                               │
│ ─────────────────────────────────────────────   │
│ [Markdown編集エリア]                            │
│                                                 │
│ ─────────────────────────────────────────────   │
│ 📝 まだ理解できていないこと                     │
│ ─────────────────────────────────────────────   │
│ [Markdown編集エリア]                            │
│                                                 │
│                                                 │
│ ☑️ 「まだ理解できていないこと」から             │
│    学習タスクを自動生成する                     │
│                                                 │
│        [スキップ]          [保存して完了]       │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 5.4 学習履歴画面

```
┌─────────────────────────────────────────────────┐
│ DevTaskLog                                      │
├─────────────────────────────────────────────────┤
│ [タスク一覧] [学習履歴]                          │
├─────────────────────────────────────────────────┤
│ フィルタ: [技術スタック▼] [期間▼]               │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│ ┌───────────────────────────────────────────┐   │
│ │ ✅ ユーザー認証機能の実装                  │   │
│ │ 完了日: 2025/01/15                        │   │
│ │ [React] [Next.js] [TypeScript]            │   │
│ │                                           │   │
│ │ 📝 学習メモあり                            │   │
│ │ ・JWTの仕組みについて理解できた            │   │
│ │ ・Next.js App Routerの認証パターン...     │   │
│ └───────────────────────────────────────────┘   │
│                                                 │
│ ┌───────────────────────────────────────────┐   │
│ │ ✅ APIエンドポイント設計                   │   │
│ │ 完了日: 2025/01/10                        │   │
│ │ [Laravel] [API]                           │   │
│ │                                           │   │
│ │ 📝 学習メモあり                            │   │
│ │ ・RESTful APIの設計原則について...        │   │
│ └───────────────────────────────────────────┘   │
│                                                 │
└─────────────────────────────────────────────────┘
```

## 6. コンポーネント設計

### 6.1 フロントエンド（Next.js App Router）コンポーネント構成

**アーキテクチャパターン**: bulletproof-react の Feature-Based Architecture を採用

```
src/
├── app/                            # Next.js App Router
│   ├── (dashboard)/                # ルートグループ（レイアウト共有）
│   │   ├── layout.tsx              # ダッシュボードレイアウト
│   │   ├── page.tsx                # タスク一覧画面（/）
│   │   ├── tasks/
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx        # タスク詳細画面
│   │   │   │   └── edit/
│   │   │   │       └── page.tsx    # タスク編集画面
│   │   │   └── new/
│   │   │       └── page.tsx        # タスク作成画面
│   │   └── learning-history/
│   │       └── page.tsx            # 学習履歴画面
│   ├── layout.tsx                  # ルートレイアウト
│   └── globals.css                 # グローバルスタイル
│
├── features/                       # 機能ベースのモジュール
│   ├── tasks/
│   │   ├── components/
│   │   │   ├── TaskList.tsx        # タスク一覧
│   │   │   ├── TaskCard.tsx        # タスクカード
│   │   │   ├── TaskForm.tsx        # タスクフォーム
│   │   │   ├── TaskDetail.tsx      # タスク詳細
│   │   │   ├── TaskFilter.tsx      # フィルタ
│   │   │   └── TaskSearch.tsx      # 検索
│   │   ├── api/
│   │   │   ├── getTasks.ts         # タスク一覧取得
│   │   │   ├── getTask.ts          # タスク詳細取得
│   │   │   ├── createTask.ts       # タスク作成
│   │   │   ├── updateTask.ts       # タスク更新
│   │   │   ├── deleteTask.ts       # タスク削除
│   │   │   └── completeTask.ts     # タスク完了
│   │   ├── hooks/
│   │   │   ├── useTasks.ts         # タスク一覧フック
│   │   │   ├── useTask.ts          # タスク詳細フック
│   │   │   ├── useCreateTask.ts    # タスク作成フック
│   │   │   ├── useUpdateTask.ts    # タスク更新フック
│   │   │   ├── useDeleteTask.ts    # タスク削除フック
│   │   │   └── useCompleteTask.ts  # タスク完了フック
│   │   ├── types/
│   │   │   └── index.ts            # タスク型定義
│   │   └── utils/
│   │       ├── taskHelpers.ts      # タスク関連ヘルパー
│   │       └── taskValidation.ts   # タスクバリデーション
│   │
│   ├── learning-notes/
│   │   ├── components/
│   │   │   ├── LearningNoteForm.tsx      # 学習メモフォーム
│   │   │   ├── LearningNoteDisplay.tsx   # 学習メモ表示
│   │   │   ├── LearningNoteSection.tsx   # セクションコンポーネント
│   │   │   └── MarkdownEditor.tsx        # Markdownエディタ
│   │   ├── api/
│   │   │   ├── getLearningNote.ts        # 学習メモ取得
│   │   │   ├── createLearningNote.ts     # 学習メモ作成
│   │   │   └── updateLearningNote.ts     # 学習メモ更新
│   │   ├── hooks/
│   │   │   ├── useLearningNote.ts        # 学習メモ取得フック
│   │   │   ├── useCreateLearningNote.ts  # 学習メモ作成フック
│   │   │   └── useUpdateLearningNote.ts  # 学習メモ更新フック
│   │   ├── types/
│   │   │   └── index.ts                  # 学習メモ型定義
│   │   └── utils/
│   │       └── learningNoteHelpers.ts    # 学習メモヘルパー
│   │
│   ├── tags/
│   │   ├── components/
│   │   │   ├── TagSelector.tsx     # タグ選択
│   │   │   ├── TagBadge.tsx        # タグバッジ
│   │   │   ├── TagList.tsx         # タグ一覧
│   │   │   └── TagManager.tsx      # タグ管理
│   │   ├── api/
│   │   │   ├── getTags.ts          # タグ一覧取得
│   │   │   ├── createTag.ts        # タグ作成
│   │   │   ├── updateTag.ts        # タグ更新
│   │   │   └── deleteTag.ts        # タグ削除
│   │   ├── hooks/
│   │   │   ├── useTags.ts          # タグ一覧フック
│   │   │   ├── useCreateTag.ts     # タグ作成フック
│   │   │   ├── useUpdateTag.ts     # タグ更新フック
│   │   │   └── useDeleteTag.ts     # タグ削除フック
│   │   ├── types/
│   │   │   └── index.ts            # タグ型定義
│   │   └── utils/
│   │       └── tagHelpers.ts       # タグヘルパー
│   │
│   └── learning-history/
│       ├── components/
│       │   ├── LearningHistoryList.tsx   # 学習履歴一覧
│       │   ├── LearningHistoryCard.tsx   # 学習履歴カード
│       │   └── LearningHistoryFilter.tsx # 学習履歴フィルタ
│       ├── api/
│       │   └── getLearningHistory.ts     # 学習履歴取得
│       ├── hooks/
│       │   └── useLearningHistory.ts     # 学習履歴フック
│       └── types/
│           └── index.ts                  # 学習履歴型定義
│
├── components/                     # 共通UIコンポーネント
│   ├── ui/
│   │   ├── button/
│   │   │   ├── Button.tsx
│   │   │   └── index.ts
│   │   ├── input/
│   │   │   ├── Input.tsx
│   │   │   └── index.ts
│   │   ├── select/
│   │   │   ├── Select.tsx
│   │   │   └── index.ts
│   │   ├── modal/
│   │   │   ├── Modal.tsx
│   │   │   └── index.ts
│   │   ├── card/
│   │   │   ├── Card.tsx
│   │   │   └── index.ts
│   │   ├── badge/
│   │   │   ├── Badge.tsx
│   │   │   └── index.ts
│   │   └── index.ts                # UIコンポーネントのエクスポート
│   │
│   └── layout/
│       ├── Header.tsx              # ヘッダー
│       ├── Navigation.tsx          # ナビゲーション
│       ├── Sidebar.tsx             # サイドバー
│       └── index.ts
│
├── lib/                            # 共通ライブラリ・ユーティリティ
│   ├── api-client.ts               # APIクライアント設定
│   ├── query-client.ts             # React Query設定
│   ├── utils/
│   │   ├── cn.ts                   # クラス名結合ユーティリティ
│   │   ├── format.ts               # フォーマットユーティリティ
│   │   └── date.ts                 # 日付ユーティリティ
│   └── validations/
│       └── common.ts               # 共通バリデーション
│
├── types/                          # 共通型定義
│   ├── api.ts                      # API型定義
│   └── index.ts
│
├── config/                         # 設定ファイル
│   ├── env.ts                      # 環境変数
│   └── constants.ts                # 定数定義
│
└── providers/                      # Providerコンポーネント
    ├── QueryProvider.tsx           # React Query Provider
    └── index.ts
```

### 6.2 Feature-Based Architecture の設計原則

**各featureフォルダの構成：**
- `components/` - その機能に特化したコンポーネント
- `api/` - その機能のAPI通信ロジック
- `hooks/` - その機能のカスタムフック
- `types/` - その機能の型定義
- `utils/` - その機能のヘルパー関数

**利点：**
- 機能ごとに凝集度が高い
- コードの検索・保守が容易
- 機能単位でのテストが簡単
- 機能の追加・削除が影響範囲を限定的にできる

### 6.3 主要コンポーネントの責務

#### features/tasks

**TaskList** (`features/tasks/components/TaskList.tsx`)
- タスクの一覧表示
- フィルタ・検索結果の反映
- ページネーション
- 空状態の表示

**TaskCard** (`features/tasks/components/TaskCard.tsx`)
- 単一タスクの表示
- ステータス表示（TODO/進行中/完了）
- タグ表示
- 優先度表示
- クリックイベントハンドリング

**TaskForm** (`features/tasks/components/TaskForm.tsx`)
- タスク作成・編集フォーム
- react-hook-form + zod によるバリデーション
- タグ選択
- 日付ピッカー統合
- エラーハンドリング

**TaskDetail** (`features/tasks/components/TaskDetail.tsx`)
- タスク詳細情報の表示
- 学習メモの表示（ある場合）
- アクション（編集/削除/完了）ボタン

**TaskFilter** (`features/tasks/components/TaskFilter.tsx`)
- タスクタイプフィルタ
- ステータスフィルタ
- タグフィルタ
- フィルタのリセット

**TaskSearch** (`features/tasks/components/TaskSearch.tsx`)
- テキスト検索入力
- デバウンス処理
- 検索結果のクリア

#### features/learning-notes

**LearningNoteForm** (`features/learning-notes/components/LearningNoteForm.tsx`)
- 学習メモの入力フォーム
- 4つのセクション（わからなかったこと、調べたこと、理解できたこと、まだ理解できていないこと）
- Markdownエディタ統合
- プレビュー機能
- 学習タスク自動生成オプション
- バリデーション

**LearningNoteDisplay** (`features/learning-notes/components/LearningNoteDisplay.tsx`)
- 学習メモの表示
- Markdownレンダリング
- セクション別の表示
- 編集モード切替

**MarkdownEditor** (`features/learning-notes/components/MarkdownEditor.tsx`)
- Markdown記法対応エディタ
- リアルタイムプレビュー表示
- シンタックスハイライト
- ツールバー（太字、リンク、コードブロックなど）

**LearningNoteSection** (`features/learning-notes/components/LearningNoteSection.tsx`)
- 学習メモの各セクション表示
- 折りたたみ機能
- アイコン表示

#### features/tags

**TagSelector** (`features/tags/components/TagSelector.tsx`)
- タグの複数選択
- 新規タグの作成
- タグの検索・フィルタ

**TagBadge** (`features/tags/components/TagBadge.tsx`)
- タグの視覚的表示
- カラーカスタマイズ
- クリック可能/読み取り専用モード

**TagManager** (`features/tags/components/TagManager.tsx`)
- タグの管理画面
- CRUD操作
- カラーピッカー

#### features/learning-history

**LearningHistoryList** (`features/learning-history/components/LearningHistoryList.tsx`)
- 完了タスクの一覧表示
- 学習メモのサマリー表示
- 技術スタック別のフィルタリング

**LearningHistoryCard** (`features/learning-history/components/LearningHistoryCard.tsx`)
- 完了タスクのカード表示
- 学習メモのスニペット
- 完了日時表示

**LearningHistoryFilter** (`features/learning-history/components/LearningHistoryFilter.tsx`)
- 技術スタックフィルタ
- 期間フィルタ
- ソート機能

#### components/ui（共通UIコンポーネント）

**再利用可能な UI プリミティブ：**
- `Button` - 汎用ボタン
- `Input` - 入力フィールド
- `Select` - セレクトボックス
- `Modal` - モーダルダイアログ
- `Card` - カードコンテナ
- `Badge` - バッジ

**設計原則：**
- 単一責任の原則
- プロパティによるカスタマイズ
- アクセシビリティ対応
- Tailwind CSS での一貫したスタイリング

### 6.4 カスタムフックの設計

**React Query を使用したデータフェッチング：**

```typescript
// features/tasks/hooks/useTasks.ts
export const useTasks = (filters?: TaskFilters) => {
  return useQuery({
    queryKey: ['tasks', filters],
    queryFn: () => getTasks(filters),
  });
};

// features/tasks/hooks/useCreateTask.ts
export const useCreateTask = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createTask,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['tasks'] });
    },
  });
};
```

**命名規則：**
- データ取得：`use[Resource]` (例: `useTasks`, `useTask`)
- 作成：`useCreate[Resource]` (例: `useCreateTask`)
- 更新：`useUpdate[Resource]` (例: `useUpdateTask`)
- 削除：`useDelete[Resource]` (例: `useDeleteTask`)

## 7. API設計

### 7.1 エンドポイント一覧

#### タスク関連

| メソッド | エンドポイント | 説明 |
|---------|---------------|------|
| GET | `/api/tasks` | タスク一覧取得 |
| GET | `/api/tasks/{id}` | タスク詳細取得 |
| POST | `/api/tasks` | タスク作成 |
| PUT | `/api/tasks/{id}` | タスク更新 |
| DELETE | `/api/tasks/{id}` | タスク削除 |
| PATCH | `/api/tasks/{id}/complete` | タスク完了 |

#### 学習メモ関連

| メソッド | エンドポイント | 説明 |
|---------|---------------|------|
| GET | `/api/tasks/{id}/learning-note` | 学習メモ取得 |
| POST | `/api/tasks/{id}/learning-note` | 学習メモ作成 |
| PUT | `/api/learning-notes/{id}` | 学習メモ更新 |

#### タグ関連

| メソッド | エンドポイント | 説明 |
|---------|---------------|------|
| GET | `/api/tags` | タグ一覧取得 |
| POST | `/api/tags` | タグ作成 |
| PUT | `/api/tags/{id}` | タグ更新 |
| DELETE | `/api/tags/{id}` | タグ削除 |

### 7.2 リクエスト/レスポンス例

#### GET /api/tasks

**リクエストパラメータ（クエリ）**
```json
{
  "task_type": "implementation|learning",
  "status": "todo|in_progress|completed",
  "tag_ids": [1, 2, 3],
  "search": "検索キーワード",
  "page": 1,
  "per_page": 20
}
```

**レスポンス**
```json
{
  "data": [
    {
      "id": 1,
      "title": "ユーザー認証機能の実装",
      "description": "JWTを使用したユーザー認証機能を実装する",
      "task_type": "implementation",
      "status": "in_progress",
      "priority": "high",
      "due_date": "2025-01-20",
      "parent_task_id": null,
      "completed_at": null,
      "tags": [
        {
          "id": 1,
          "name": "React",
          "color": "#61DAFB"
        },
        {
          "id": 2,
          "name": "Next.js",
          "color": "#000000"
        }
      ],
      "has_learning_note": false,
      "created_at": "2025-01-10T10:00:00Z",
      "updated_at": "2025-01-15T14:30:00Z"
    }
  ],
  "meta": {
    "current_page": 1,
    "per_page": 20,
    "total": 50,
    "last_page": 3
  }
}
```

#### POST /api/tasks

**リクエストボディ**
```json
{
  "title": "ユーザー認証機能の実装",
  "description": "JWTを使用したユーザー認証機能を実装する",
  "task_type": "implementation",
  "status": "todo",
  "priority": "high",
  "due_date": "2025-01-20",
  "tag_ids": [1, 2, 3]
}
```

**レスポンス**
```json
{
  "data": {
    "id": 1,
    "title": "ユーザー認証機能の実装",
    "description": "JWTを使用したユーザー認証機能を実装する",
    "task_type": "implementation",
    "status": "todo",
    "priority": "high",
    "due_date": "2025-01-20",
    "parent_task_id": null,
    "completed_at": null,
    "tags": [
      {
        "id": 1,
        "name": "React",
        "color": "#61DAFB"
      }
    ],
    "has_learning_note": false,
    "created_at": "2025-01-10T10:00:00Z",
    "updated_at": "2025-01-10T10:00:00Z"
  }
}
```

#### POST /api/tasks/{id}/learning-note

**リクエストボディ**
```json
{
  "questions": "## わからなかったこと\n- JWTのトークンリフレッシュの仕組み\n- セキュアなトークン保存方法",
  "research": "## 調べたこと\n- [JWT公式ドキュメント](https://jwt.io/)\n- Next.jsでのトークン管理ベストプラクティス",
  "learned": "## 理解できたこと\n- JWTの構造（Header, Payload, Signature）\n- httpOnlyクッキーでの保存が推奨",
  "pending_learning": "## まだ理解できていないこと\n- リフレッシュトークンのローテーション戦略\n- OAuth2.0との違い",
  "create_learning_task": true
}
```

**レスポンス**
```json
{
  "data": {
    "id": 1,
    "task_id": 1,
    "questions": "## わからなかったこと\n- JWTのトークンリフレッシュの仕組み...",
    "research": "## 調べたこと\n- [JWT公式ドキュメント](https://jwt.io/)...",
    "learned": "## 理解できたこと\n- JWTの構造（Header, Payload, Signature）...",
    "pending_learning": "## まだ理解できていないこと\n- リフレッシュトークンのローテーション戦略...",
    "created_at": "2025-01-15T15:00:00Z",
    "updated_at": "2025-01-15T15:00:00Z"
  },
  "learning_task": {
    "id": 2,
    "title": "JWT認証の深掘り学習",
    "task_type": "learning",
    "parent_task_id": 1
  }
}
```

## 8. 機能フロー

### 8.1 タスク完了と学習メモ記録フロー

```mermaid
sequenceDiagram
    actor User as 開発者
    participant UI as フロントエンド
    participant API as バックエンドAPI
    participant DB as データベース

    User->>UI: タスク詳細画面で「完了」ボタンをクリック
    UI->>UI: 学習メモ入力画面を表示
    User->>UI: 学習メモを入力（Markdown）
    User->>UI: 「学習タスク生成」をチェック
    User->>UI: 「保存して完了」ボタンをクリック

    UI->>API: PATCH /api/tasks/{id}/complete
    API->>DB: tasksテーブル更新（status=completed, completed_at=now）
    DB-->>API: 更新成功

    UI->>API: POST /api/tasks/{id}/learning-note
    API->>DB: learning_notesテーブルにレコード作成
    DB-->>API: 作成成功

    alt 学習タスク生成が選択された場合
        API->>DB: tasksテーブルに新規学習タスク作成
        DB-->>API: 作成成功
        API-->>UI: 学習タスク情報を含むレスポンス
        UI->>User: 「学習タスクを作成しました」通知
    end

    API-->>UI: 成功レスポンス
    UI->>User: タスク詳細画面に戻る（完了状態）
```

### 8.2 タスクフィルタリングフロー

```mermaid
sequenceDiagram
    actor User as 開発者
    participant UI as フロントエンド
    participant API as バックエンドAPI
    participant DB as データベース

    User->>UI: タスク一覧画面を表示
    UI->>API: GET /api/tasks
    API->>DB: タスク一覧を取得
    DB-->>API: タスクデータ
    API-->>UI: タスク一覧レスポンス
    UI->>User: タスク一覧を表示

    User->>UI: フィルタを選択（例：タグ「React」）
    UI->>API: GET /api/tasks?tag_ids=[1]
    API->>DB: タグでフィルタしたタスクを取得
    DB-->>API: フィルタされたタスクデータ
    API-->>UI: フィルタ結果
    UI->>User: フィルタされたタスク一覧を表示
```

## 9. 技術的考慮事項

### 9.1 Markdownレンダリング
- ライブラリ：`react-markdown` または `marked`
- サニタイズ：XSS対策のため `dompurify` を使用
- シンタックスハイライト：`prism.js` または `highlight.js`

### 9.2 状態管理
- サーバーステート：`TanStack Query (React Query)` でキャッシュ管理
- クライアントステート：必要に応じて `Zustand` または React Context

### 9.3 フォームバリデーション
- フロントエンド：`react-hook-form` + `zod`
- バックエンド：Laravel FormRequest

### 9.4 レスポンシブデザイン
- Tailwind CSSのブレークポイント活用
- モバイルファースト設計

## 10. 今後の拡張性

### Phase 2 以降の検討事項
- **Git統合**：コミット、ブランチ、PRとの紐付け
- **CLI対応**：コマンドラインからのタスク操作
- **統計・分析**：学習時間、技術スタック別の進捗グラフ
- **チーム機能**：タスク共有、コメント機能
- **通知機能**：期限前のリマインダー
- **エクスポート機能**：学習メモのMarkdownエクスポート
