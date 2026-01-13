# 初回実装の設計

## 0. リポジトリ管理

### 0.1 リポジトリ構成

このプロジェクトは、フロントエンドとバックエンドを**別々のGitHubリポジトリ**として管理します。

**リポジトリ：**
- `devtasklog-backend` - Laravelバックエンド + ドキュメント
- `devtasklog-frontend` - Next.jsフロントエンド

### 0.2 ドキュメント管理

**バックエンドリポジトリ（devtasklog-backend）で管理：**
- `docs/` - 永続的ドキュメント（6ファイル）
  - product-requirements.md
  - functional-design.md
  - architecture.md
  - repository-structure.md
  - development-guidelines.md
  - glossary.md
- `.steering/` - 作業単位のステアリングファイル
  - `.steering/20250114-initial-implementation/`
    - requirements.md
    - design.md
    - tasklist.md
- `CLAUDE.md` - プロジェクトメモリ

**理由：**
- バックエンドがプロジェクト全体の中心
- API仕様やデータモデルの定義がバックエンド側にある
- ドキュメントを一元管理することで、フロントエンド・バックエンド間の整合性を保つ

**フロントエンドリポジトリ（devtasklog-frontend）：**
- アプリケーションコードのみ
- `README.md` でバックエンドリポジトリへの参照を記載

### 0.3 Git管理方針

**ブランチ戦略：**
- `main` ブランチのみ（初期段階）
- Phase 2以降で feature ブランチ戦略を導入

**コミットメッセージ：**
- Conventional Commits準拠
- 例: `feat: タスクCRUD API実装`, `fix: バリデーションエラー修正`

**初回プッシュのタイミング：**
- 環境構築完了後、Docker環境が正常に動作することを確認してからプッシュ

## 1. 実装アプローチ

### 1.1 開発の進め方

**ボトムアップアプローチ：**
1. データベース設計・マイグレーション
2. バックエンドAPI実装
3. フロントエンドUI実装
4. 統合・動作確認

**理由：**
- データモデルが明確に定義されている
- APIが完成してからフロントエンドを実装する方が効率的
- モックデータを使わずに実装できる

### 1.2 Feature単位での実装

以下の順序で実装：

1. **Tasksフィーチャー** （最優先）
   - バックエンド: Task CRUD API
   - フロントエンド: タスク一覧、詳細、作成、編集

2. **Tagsフィーチャー**
   - バックエンド: Tag CRUD API
   - フロントエンド: タグ管理、タグセレクター

3. **Learning Notesフィーチャー**
   - バックエンド: LearningNote CRUD API
   - フロントエンド: 学習メモフォーム、表示

4. **Learning Historyフィーチャー**
   - バックエンド: 完了タスク取得API（既存のTasksで対応）
   - フロントエンド: 学習履歴画面

5. **統合・UX改善**
   - フィルタリング・検索
   - エラーハンドリング
   - レスポンシブ対応

## 2. フロントエンド設計

### 2.1 新規作成するディレクトリ構成

```
devtasklog-frontend/
├── docker/
│   └── nginx/
│       └── default.conf
├── public/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx                    # タスク一覧
│   │   │   ├── tasks/
│   │   │   │   ├── [id]/
│   │   │   │   │   ├── page.tsx            # タスク詳細
│   │   │   │   │   └── edit/
│   │   │   │   │       └── page.tsx        # タスク編集
│   │   │   │   └── new/
│   │   │   │       └── page.tsx            # タスク作成
│   │   │   └── learning-history/
│   │   │       └── page.tsx                # 学習履歴
│   │   ├── layout.tsx
│   │   └── globals.css
│   │
│   ├── features/
│   │   ├── tasks/
│   │   │   ├── components/
│   │   │   │   ├── TaskList.tsx
│   │   │   │   ├── TaskCard.tsx
│   │   │   │   ├── TaskForm.tsx
│   │   │   │   ├── TaskDetail.tsx
│   │   │   │   ├── TaskFilter.tsx
│   │   │   │   ├── TaskSearch.tsx
│   │   │   │   └── index.ts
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
│   │   │   └── utils/
│   │   │       ├── taskHelpers.ts
│   │   │       └── index.ts
│   │   │
│   │   ├── learning-notes/
│   │   │   ├── components/
│   │   │   │   ├── LearningNoteForm.tsx
│   │   │   │   ├── LearningNoteDisplay.tsx
│   │   │   │   ├── MarkdownEditor.tsx
│   │   │   │   └── index.ts
│   │   │   ├── api/
│   │   │   │   ├── getLearningNote.ts
│   │   │   │   ├── createLearningNote.ts
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   ├── useLearningNote.ts
│   │   │   │   ├── useCreateLearningNote.ts
│   │   │   │   └── index.ts
│   │   │   ├── types/
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── tags/
│   │   │   ├── components/
│   │   │   │   ├── TagSelector.tsx
│   │   │   │   ├── TagBadge.tsx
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
│   │   │   │   └── index.ts
│   │   │   ├── types/
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   │
│   │   └── learning-history/
│   │       ├── components/
│   │       │   ├── LearningHistoryList.tsx
│   │       │   ├── LearningHistoryCard.tsx
│   │       │   └── index.ts
│   │       ├── hooks/
│   │       │   └── useLearningHistory.ts
│   │       └── index.ts
│   │
│   ├── components/
│   │   ├── ui/
│   │   │   ├── button/
│   │   │   │   ├── Button.tsx
│   │   │   │   └── index.ts
│   │   │   ├── input/
│   │   │   │   ├── Input.tsx
│   │   │   │   └── index.ts
│   │   │   ├── select/
│   │   │   │   ├── Select.tsx
│   │   │   │   └── index.ts
│   │   │   ├── textarea/
│   │   │   │   ├── Textarea.tsx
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
│   │       └── index.ts
│   │
│   ├── lib/
│   │   ├── api-client.ts
│   │   ├── query-client.ts
│   │   └── utils/
│   │       ├── cn.ts
│   │       ├── format.ts
│   │       └── index.ts
│   │
│   ├── types/
│   │   ├── api.ts
│   │   └── index.ts
│   │
│   ├── config/
│   │   ├── env.ts
│   │   └── constants.ts
│   │
│   └── providers/
│       ├── QueryProvider.tsx
│       └── index.ts
│
├── .dockerignore
├── .env.docker.example
├── .env.local
├── .eslintrc.json
├── .prettierrc
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

### 2.2 主要コンポーネントの設計

#### TaskList.tsx
```typescript
interface TaskListProps {
  filters?: TaskFilters;
  searchQuery?: string;
}

// useTasks フックでデータ取得
// TaskCard をマップして表示
// 空状態の表示
```

#### TaskCard.tsx
```typescript
interface TaskCardProps {
  task: Task;
  onClick: () => void;
}

// タイトル、タスクタイプ、ステータス、期限、タグを表示
// クリックでタスク詳細へ遷移
```

#### TaskForm.tsx
```typescript
interface TaskFormProps {
  task?: Task; // 編集時のみ
  onSubmit: (data: TaskFormData) => void;
  onCancel: () => void;
}

// react-hook-form + zod でバリデーション
// タグセレクター統合
// 日付ピッカー
```

#### LearningNoteForm.tsx
```typescript
interface LearningNoteFormProps {
  taskId: number;
  onSubmit: (data: LearningNoteFormData) => void;
  onCancel: () => void;
}

// 4つのMarkdownエディタセクション
// プレビュー機能
// 学習タスク生成チェックボックス
```

#### MarkdownEditor.tsx
```typescript
interface MarkdownEditorProps {
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
}

// Textarea コンポーネント
// リアルタイムプレビュー（react-markdown）
// タブでエディタ/プレビュー切り替え
```

### 2.3 状態管理（TanStack Query）

#### Query Keys
```typescript
// tasks
['tasks']                          // 一覧
['tasks', filters]                 // フィルタ付き一覧
['tasks', id]                      // 詳細
['tasks', id, 'learning-note']     // 学習メモ

// tags
['tags']                           // 一覧

// learning-history
['learning-history', filters]      // 学習履歴
```

#### Mutation
```typescript
// タスク作成
useCreateTask() → invalidateQueries(['tasks'])

// タスク更新
useUpdateTask() → invalidateQueries(['tasks', id])

// タスク完了
useCompleteTask() → invalidateQueries(['tasks', id])

// 学習メモ作成
useCreateLearningNote() → invalidateQueries(['tasks', id, 'learning-note'])
```

### 2.4 ルーティング

| パス | コンポーネント | 説明 |
|------|--------------|------|
| `/` | `app/(dashboard)/page.tsx` | タスク一覧 |
| `/tasks/new` | `app/(dashboard)/tasks/new/page.tsx` | タスク作成 |
| `/tasks/[id]` | `app/(dashboard)/tasks/[id]/page.tsx` | タスク詳細 |
| `/tasks/[id]/edit` | `app/(dashboard)/tasks/[id]/edit/page.tsx` | タスク編集 |
| `/learning-history` | `app/(dashboard)/learning-history/page.tsx` | 学習履歴 |

## 3. バックエンド設計

### 3.1 新規作成するディレクトリ構成

```
devtasklog-backend/
├── docker/
│   ├── php/
│   │   └── Dockerfile
│   └── nginx/
│       └── default.conf
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── Api/
│   │   │       ├── TaskController.php
│   │   │       ├── LearningNoteController.php
│   │   │       └── TagController.php
│   │   ├── Requests/
│   │   │   ├── Task/
│   │   │   │   ├── CreateTaskRequest.php
│   │   │   │   ├── UpdateTaskRequest.php
│   │   │   │   └── CompleteTaskRequest.php
│   │   │   ├── LearningNote/
│   │   │   │   └── CreateLearningNoteRequest.php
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
│   └── Services/
│       ├── TaskService.php
│       └── LearningNoteService.php
│
├── database/
│   ├── migrations/
│   │   ├── 2024_01_01_000001_create_tasks_table.php
│   │   ├── 2024_01_01_000002_create_tags_table.php
│   │   ├── 2024_01_01_000003_create_task_tags_table.php
│   │   └── 2024_01_01_000004_create_learning_notes_table.php
│   ├── seeders/
│   │   ├── DatabaseSeeder.php
│   │   └── TagSeeder.php
│   └── factories/
│       ├── TaskFactory.php
│       └── TagFactory.php
│
├── routes/
│   └── api.php
│
├── .dockerignore
├── .env
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── composer.json
└── README.md
```

### 3.2 データベース設計

#### tasksテーブル
```php
Schema::create('tasks', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('description')->nullable();
    $table->enum('task_type', ['implementation', 'learning']);
    $table->enum('status', ['todo', 'in_progress', 'completed'])->default('todo');
    $table->enum('priority', ['low', 'medium', 'high'])->nullable();
    $table->date('due_date')->nullable();
    $table->foreignId('parent_task_id')->nullable()->constrained('tasks')->onDelete('set null');
    $table->timestamp('completed_at')->nullable();
    $table->timestamps();

    // インデックス
    $table->index('task_type');
    $table->index('status');
    $table->index('created_at');
});
```

#### tagsテーブル
```php
Schema::create('tags', function (Blueprint $table) {
    $table->id();
    $table->string('name', 50)->unique();
    $table->string('color', 7)->default('#3B82F6');
    $table->timestamps();
});
```

#### task_tagsテーブル（中間テーブル）
```php
Schema::create('task_tags', function (Blueprint $table) {
    $table->id();
    $table->foreignId('task_id')->constrained()->onDelete('cascade');
    $table->foreignId('tag_id')->constrained()->onDelete('cascade');
    $table->timestamps();

    // 複合ユニークインデックス
    $table->unique(['task_id', 'tag_id']);
});
```

#### learning_notesテーブル
```php
Schema::create('learning_notes', function (Blueprint $table) {
    $table->id();
    $table->foreignId('task_id')->constrained()->onDelete('cascade');
    $table->text('questions')->nullable();
    $table->text('research')->nullable();
    $table->text('learned')->nullable();
    $table->text('pending_learning')->nullable();
    $table->timestamps();

    // task_idにユニークインデックス（1対1）
    $table->unique('task_id');
});
```

### 3.3 API設計

#### TaskController
```php
class TaskController extends Controller
{
    public function __construct(private TaskService $taskService) {}

    // GET /api/tasks
    public function index(Request $request): JsonResponse

    // GET /api/tasks/{id}
    public function show(Task $task): JsonResponse

    // POST /api/tasks
    public function store(CreateTaskRequest $request): JsonResponse

    // PUT /api/tasks/{id}
    public function update(UpdateTaskRequest $request, Task $task): JsonResponse

    // DELETE /api/tasks/{id}
    public function destroy(Task $task): JsonResponse

    // PATCH /api/tasks/{id}/complete
    public function complete(CompleteTaskRequest $request, Task $task): JsonResponse
}
```

#### LearningNoteController
```php
class LearningNoteController extends Controller
{
    public function __construct(private LearningNoteService $learningNoteService) {}

    // GET /api/tasks/{task}/learning-note
    public function show(Task $task): JsonResponse

    // POST /api/tasks/{task}/learning-note
    public function store(CreateLearningNoteRequest $request, Task $task): JsonResponse
}
```

#### TagController
```php
class TagController extends Controller
{
    // GET /api/tags
    public function index(): JsonResponse

    // POST /api/tags
    public function store(CreateTagRequest $request): JsonResponse

    // PUT /api/tags/{id}
    public function update(UpdateTagRequest $request, Tag $tag): JsonResponse

    // DELETE /api/tags/{id}
    public function destroy(Tag $tag): JsonResponse
}
```

### 3.4 サービスクラス

#### TaskService
```php
class TaskService
{
    // タスク一覧取得（フィルタリング対応）
    public function getTasks(array $filters): LengthAwarePaginator

    // タスク作成
    public function createTask(array $data): Task

    // タスク更新
    public function updateTask(Task $task, array $data): Task

    // タスク完了
    public function completeTask(Task $task): Task

    // タスク削除
    public function deleteTask(Task $task): bool
}
```

#### LearningNoteService
```php
class LearningNoteService
{
    // 学習メモ作成（学習タスク自動生成含む）
    public function createLearningNote(Task $task, array $data): LearningNote

    // 学習タスク生成ロジック
    private function generateLearningTask(Task $parentTask, string $pendingLearning): Task
}
```

## 4. データフロー

### 4.1 タスク作成フロー

```mermaid
sequenceDiagram
    participant User
    participant TaskForm
    participant useCreateTask
    participant API
    participant TaskService
    participant DB

    User->>TaskForm: フォーム入力
    User->>TaskForm: 送信ボタンクリック
    TaskForm->>useCreateTask: mutate(taskData)
    useCreateTask->>API: POST /api/tasks
    API->>TaskService: createTask(data)
    TaskService->>DB: Task::create()
    TaskService->>DB: $task->tags()->attach()
    DB-->>TaskService: Task
    TaskService-->>API: Task
    API-->>useCreateTask: TaskResource
    useCreateTask->>useCreateTask: invalidateQueries(['tasks'])
    useCreateTask-->>TaskForm: success
    TaskForm->>User: タスク一覧へリダイレクト
```

### 4.2 タスク完了 + 学習メモ記録フロー

```mermaid
sequenceDiagram
    participant User
    participant TaskDetail
    participant LearningNoteForm
    participant useCompleteTask
    participant useCreateLearningNote
    participant API
    participant Service
    participant DB

    User->>TaskDetail: 完了ボタンクリック
    TaskDetail->>LearningNoteForm: モーダル表示
    User->>LearningNoteForm: 学習メモ入力
    User->>LearningNoteForm: 保存ボタンクリック

    LearningNoteForm->>useCompleteTask: mutate(taskId)
    useCompleteTask->>API: PATCH /api/tasks/{id}/complete
    API->>Service: completeTask(task)
    Service->>DB: $task->update(status, completed_at)
    DB-->>Service: Task
    Service-->>API: Task
    API-->>useCompleteTask: TaskResource

    LearningNoteForm->>useCreateLearningNote: mutate(learningNoteData)
    useCreateLearningNote->>API: POST /api/tasks/{id}/learning-note
    API->>Service: createLearningNote(task, data)
    Service->>DB: LearningNote::create()

    alt 学習タスク生成がチェックされている場合
        Service->>Service: generateLearningTask()
        Service->>DB: Task::create(type=learning, parent_task_id)
        DB-->>Service: LearningTask
    end

    DB-->>Service: LearningNote
    Service-->>API: LearningNote + LearningTask
    API-->>useCreateLearningNote: LearningNoteResource
    useCreateLearningNote->>useCreateLearningNote: invalidateQueries
    LearningNoteForm->>User: タスク詳細へ戻る
```

## 5. 技術的な課題と解決策

### 5.1 Markdownサニタイズ

**課題:** ユーザー入力のMarkdownにXSS攻撃のリスク

**解決策:**
```typescript
// LearningNoteDisplay.tsx
import DOMPurify from 'dompurify';
import ReactMarkdown from 'react-markdown';

const sanitizedContent = DOMPurify.sanitize(markdown);

<ReactMarkdown>{sanitizedContent}</ReactMarkdown>
```

### 5.2 学習タスク自動生成のタイトル

**課題:** 「まだ理解できていないこと」から適切なタスクタイトルを生成

**解決策:**
```php
// LearningNoteService.php
private function generateLearningTask(Task $parentTask, string $pendingLearning): Task
{
    // pending_learningの最初の行をタイトルにする
    $lines = explode("\n", trim($pendingLearning));
    $title = trim($lines[0], "# -•*");

    if (strlen($title) > 255) {
        $title = substr($title, 0, 252) . '...';
    }

    return Task::create([
        'title' => $title ?: '学習タスク',
        'description' => $pendingLearning,
        'task_type' => 'learning',
        'status' => 'todo',
        'parent_task_id' => $parentTask->id,
    ]);
}
```

### 5.3 フィルタリングのクエリ最適化

**課題:** 複数条件でのフィルタリングのN+1問題

**解決策:**
```php
// TaskService.php
public function getTasks(array $filters): LengthAwarePaginator
{
    $query = Task::with(['tags', 'learningNote']);

    if (isset($filters['task_type'])) {
        $query->where('task_type', $filters['task_type']);
    }

    if (isset($filters['status'])) {
        $query->where('status', $filters['status']);
    }

    if (isset($filters['tag_ids']) && !empty($filters['tag_ids'])) {
        $query->whereHas('tags', function ($q) use ($filters) {
            $q->whereIn('tags.id', $filters['tag_ids']);
        });
    }

    if (isset($filters['search'])) {
        $query->where(function ($q) use ($filters) {
            $q->where('title', 'like', "%{$filters['search']}%")
              ->orWhere('description', 'like', "%{$filters['search']}%");
        });
    }

    return $query->orderBy('created_at', 'desc')->paginate(20);
}
```

### 5.4 CORS設定

**課題:** フロントエンド（localhost:3000）からバックエンド（localhost:8000）へのアクセス

**解決策:**
```php
// config/cors.php
return [
    'paths' => ['api/*'],
    'allowed_methods' => ['*'],
    'allowed_origins' => [env('FRONTEND_URL', 'http://localhost:3000')],
    'allowed_headers' => ['*'],
    'supports_credentials' => false,
];
```

## 6. 影響範囲

### 6.1 新規作成

**フロントエンド:**
- すべてのfeatureモジュール
- すべてのページコンポーネント
- 共通UIコンポーネント
- 設定ファイル

**バックエンド:**
- すべてのコントローラー、モデル、サービス
- すべてのマイグレーション
- API設定

**インフラ:**
- Docker環境構築ファイル

### 6.2 既存への影響

初回実装のため、既存コードへの影響はなし。

## 7. テスト戦略

### 7.1 バックエンド

**APIテスト（Feature Test）:**
- タスクCRUD
- 学習メモ作成
- タグ管理
- フィルタリング

**単体テスト（Unit Test）:**
- TaskService::generateLearningTask()
- バリデーションルール

### 7.2 フロントエンド

**コンポーネントテスト（最小限）:**
- TaskCard
- TaskForm（バリデーション）
- LearningNoteForm

**E2Eテスト（主要フローのみ）:**
- タスク作成→完了→学習メモ記録のフロー

## 8. マイルストーン

### Milestone 1: 環境構築
- Docker環境構築
- Next.js初期設定
- Laravel初期設定
- データベース接続確認

### Milestone 2: Tasks CRUD
- マイグレーション実装
- バックエンドAPI実装
- フロントエンドUI実装
- 動作確認

### Milestone 3: Tags管理
- タグCRUD実装
- タグセレクター実装

### Milestone 4: Learning Notes
- 学習メモAPI実装
- 学習メモフォーム実装
- Markdownエディタ実装

### Milestone 5: 統合・仕上げ
- フィルタリング実装
- 学習履歴画面実装
- エラーハンドリング
- レスポンシブ対応
- リファクタリング

## 9. README.mdテンプレート

### 9.1 バックエンドREADME.md

```markdown
# DevTaskLog Backend

開発者向けタスク管理ツール「DevTaskLog」のバックエンドAPI（Laravel）

## 📚 ドキュメント

このリポジトリには、プロジェクト全体のドキュメントが含まれています：

- `docs/` - 永続的ドキュメント
  - [product-requirements.md](docs/product-requirements.md) - プロダクト要求定義書
  - [functional-design.md](docs/functional-design.md) - 機能設計書
  - [architecture.md](docs/architecture.md) - 技術仕様書
  - [repository-structure.md](docs/repository-structure.md) - リポジトリ構造定義書
  - [development-guidelines.md](docs/development-guidelines.md) - 開発ガイドライン
  - [glossary.md](docs/glossary.md) - ユビキタス言語定義
- `.steering/` - 作業単位のステアリングファイル
- [CLAUDE.md](CLAUDE.md) - プロジェクトメモリ

## 🛠 技術スタック

- Laravel 10+
- PHP 8.2+
- MySQL 8.0+
- Docker + Docker Compose

## 🚀 セットアップ

### 前提条件

- Docker Desktop
- Composer 2.x

### 1. リポジトリクローン

\`\`\`bash
git clone https://github.com/yourusername/devtasklog-backend.git
cd devtasklog-backend
\`\`\`

### 2. 環境変数設定

\`\`\`bash
cp .env.example .env
\`\`\`

`.env` を編集してデータベース接続情報を設定

### 3. Dockerネットワーク作成

\`\`\`bash
docker network create devtasklog-network
\`\`\`

### 4. Docker起動

\`\`\`bash
docker-compose up -d
\`\`\`

### 5. 依存関係インストール

\`\`\`bash
docker-compose exec app composer install
\`\`\`

### 6. アプリケーションキー生成

\`\`\`bash
docker-compose exec app php artisan key:generate
\`\`\`

### 7. マイグレーション実行

\`\`\`bash
docker-compose exec app php artisan migrate
\`\`\`

### 8. シーダー実行（オプション）

\`\`\`bash
docker-compose exec app php artisan db:seed
\`\`\`

### 9. 動作確認

http://localhost:8000 にアクセス

## 📡 API エンドポイント

詳細は [functional-design.md](docs/functional-design.md) を参照

- `GET /api/tasks` - タスク一覧
- `POST /api/tasks` - タスク作成
- `GET /api/tasks/{id}` - タスク詳細
- `PUT /api/tasks/{id}` - タスク更新
- `DELETE /api/tasks/{id}` - タスク削除
- `PATCH /api/tasks/{id}/complete` - タスク完了
- `GET /api/tags` - タグ一覧
- `POST /api/tags` - タグ作成

## 🧪 テスト

\`\`\`bash
docker-compose exec app php artisan test
\`\`\`

## 📝 開発ガイドライン

[development-guidelines.md](docs/development-guidelines.md) を参照

## 🔗 関連リポジトリ

- [DevTaskLog Frontend](https://github.com/yourusername/devtasklog-frontend)

## 📄 ライセンス

MIT
\`\`\`

### 9.2 フロントエンドREADME.md

\`\`\`markdown
# DevTaskLog Frontend

開発者向けタスク管理ツール「DevTaskLog」のフロントエンド（Next.js）

## 📚 ドキュメント

プロジェクト全体のドキュメントは、バックエンドリポジトリで管理されています：
https://github.com/yourusername/devtasklog-backend

## 🛠 技術スタック

- Next.js 14+ (App Router)
- React 18+
- TypeScript 5+
- TailwindCSS 3+
- TanStack Query 5+
- react-hook-form + zod
- react-markdown + dompurify

## 🚀 セットアップ

### 前提条件

- Node.js 20.x LTS
- pnpm 8.x
- Docker Desktop

### 1. リポジトリクローン

\`\`\`bash
git clone https://github.com/yourusername/devtasklog-frontend.git
cd devtasklog-frontend
\`\`\`

### 2. 依存関係インストール

\`\`\`bash
pnpm install
\`\`\`

### 3. 環境変数設定

\`\`\`bash
cp .env.docker.example .env.local
\`\`\`

`.env.local` を編集してAPIのURLを設定

### 4. Dockerネットワーク作成（バックエンドと共有）

\`\`\`bash
docker network create devtasklog-network
\`\`\`

### 5. Docker起動

\`\`\`bash
docker-compose up -d
\`\`\`

または、ローカルで開発サーバー起動：

\`\`\`bash
pnpm dev
\`\`\`

### 6. 動作確認

http://localhost:3000 にアクセス

## 🏗 アーキテクチャ

Feature-Based Architecture（bulletproof-react準拠）

\`\`\`
src/
├── app/              # Next.js App Router
├── features/         # 機能ベースのモジュール
│   ├── tasks/
│   ├── learning-notes/
│   ├── tags/
│   └── learning-history/
├── components/       # 共通UIコンポーネント
├── lib/              # ユーティリティ
└── types/            # 共通型定義
\`\`\`

## 🧪 テスト

\`\`\`bash
pnpm test
\`\`\`

## 🔧 ビルド

\`\`\`bash
pnpm build
\`\`\`

## 📝 開発ガイドライン

詳細はバックエンドリポジトリの [development-guidelines.md](https://github.com/yourusername/devtasklog-backend/blob/main/docs/development-guidelines.md) を参照

## 🔗 関連リポジトリ

- [DevTaskLog Backend](https://github.com/yourusername/devtasklog-backend)

## 📄 ライセンス

MIT
\`\`\`

## 10. 次のステップ

このdesign.mdの承認後、以下を作成します：
- `tasklist.md` - 具体的な実装タスクリスト（チェックリスト形式）
