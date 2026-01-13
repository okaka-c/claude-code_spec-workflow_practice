# 開発ガイドライン

## 1. コーディング規約

### 1.1 フロントエンド（TypeScript/React）

#### 基本原則

- **単一責任の原則**: 1つのコンポーネント/関数は1つの責務のみを持つ
- **DRY原則**: コードの重複を避け、再利用可能な関数・コンポーネントを作成
- **明示的 > 暗黙的**: 型を明示し、コードの意図を明確にする
- **早期リターン**: ネストを減らし、可読性を向上

#### TypeScript設定

**厳格な型チェック:**
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true
  }
}
```

**型定義のベストプラクティス:**

```typescript
// ✅ Good: 型を明示
interface Task {
  id: number;
  title: string;
  description: string | null;
  task_type: 'implementation' | 'learning';
  status: 'todo' | 'in_progress' | 'completed';
}

// ✅ Good: ジェネリクスを活用
type ApiResponse<T> = {
  data: T;
  meta?: {
    current_page: number;
    per_page: number;
    total: number;
  };
};

// ❌ Bad: any を使用
const data: any = fetchData();

// ✅ Good: unknown を使用し、型ガードで絞り込む
const data: unknown = fetchData();
if (isTask(data)) {
  // data は Task 型として扱える
}
```

#### React コンポーネント

**関数コンポーネント:**
```typescript
// ✅ Good: アロー関数で定義、Propsを明示
interface TaskCardProps {
  task: Task;
  onEdit: (id: number) => void;
  onDelete: (id: number) => void;
}

export const TaskCard = ({ task, onEdit, onDelete }: TaskCardProps) => {
  return (
    <div>
      <h3>{task.title}</h3>
      <button onClick={() => onEdit(task.id)}>編集</button>
      <button onClick={() => onDelete(task.id)}>削除</button>
    </div>
  );
};

// ❌ Bad: function 宣言、型が不明確
export function TaskCard(props) {
  return <div>{props.task.title}</div>;
}
```

**Hooks使用規則:**
```typescript
// ✅ Good: カスタムフックで再利用性を高める
export const useTasks = (filters?: TaskFilters) => {
  return useQuery({
    queryKey: ['tasks', filters],
    queryFn: () => getTasks(filters),
  });
};

// ✅ Good: useEffect の依存配列を正確に
useEffect(() => {
  fetchData(id);
}, [id]); // id が変更された時のみ実行

// ❌ Bad: 依存配列を空にして警告を無視
useEffect(() => {
  fetchData(id);
}, []); // eslint-disable-line react-hooks/exhaustive-deps
```

**条件付きレンダリング:**
```typescript
// ✅ Good: 早期リターンでネストを減らす
export const TaskDetail = ({ taskId }: { taskId: number }) => {
  const { data: task, isLoading, error } = useTask(taskId);

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  if (!task) return <NotFound />;

  return <div>{task.title}</div>;
};

// ❌ Bad: ネストが深い
export const TaskDetail = ({ taskId }: { taskId: number }) => {
  const { data: task, isLoading, error } = useTask(taskId);

  return (
    <div>
      {isLoading ? (
        <LoadingSpinner />
      ) : error ? (
        <ErrorMessage error={error} />
      ) : task ? (
        <div>{task.title}</div>
      ) : (
        <NotFound />
      )}
    </div>
  );
};
```

#### インポート順序

```typescript
// 1. React関連
import { useState, useEffect } from 'react';

// 2. 外部ライブラリ
import { useQuery } from '@tanstack/react-query';
import clsx from 'clsx';

// 3. 内部モジュール（絶対パス）
import { Button } from '@/components/ui/button';
import { TaskCard } from '@/features/tasks/components';
import { useTask } from '@/features/tasks/hooks';

// 4. 型定義
import type { Task } from '@/features/tasks/types';

// 5. スタイル
import './styles.css';
```

#### エラーハンドリング

```typescript
// ✅ Good: 具体的なエラーメッセージ
try {
  await createTask(taskData);
} catch (error) {
  if (error instanceof ValidationError) {
    toast.error('入力内容を確認してください');
  } else if (error instanceof NetworkError) {
    toast.error('ネットワークエラーが発生しました');
  } else {
    toast.error('予期しないエラーが発生しました');
    console.error('Task creation failed:', error);
  }
}

// ❌ Bad: エラーを無視
try {
  await createTask(taskData);
} catch (error) {
  // 何もしない
}
```

### 1.2 バックエンド（PHP/Laravel）

#### 基本原則

- **PSR-12準拠**: PHPの標準コーディングスタイル
- **Eloquent優先**: 生のSQLクエリは最小限に
- **FormRequestでバリデーション**: コントローラーをシンプルに保つ
- **Serviceレイヤー**: 複雑なビジネスロジックはServiceクラスに

#### コントローラー

```php
// ✅ Good: 薄いコントローラー
class TaskController extends Controller
{
    public function __construct(
        private TaskService $taskService
    ) {}

    public function index(Request $request): JsonResponse
    {
        $tasks = $this->taskService->getTasks($request->all());

        return response()->json([
            'data' => TaskResource::collection($tasks),
        ]);
    }

    public function store(CreateTaskRequest $request): JsonResponse
    {
        $task = $this->taskService->createTask($request->validated());

        return response()->json([
            'data' => new TaskResource($task),
        ], 201);
    }
}

// ❌ Bad: 太いコントローラー
class TaskController extends Controller
{
    public function store(Request $request): JsonResponse
    {
        // バリデーションをコントローラーに記述
        $request->validate([
            'title' => 'required|string|max:255',
            // ...
        ]);

        // ビジネスロジックをコントローラーに記述
        $task = Task::create($request->all());
        $task->tags()->attach($request->tag_ids);

        // ...複雑な処理が続く

        return response()->json(['data' => $task]);
    }
}
```

#### Serviceクラス

```php
// ✅ Good: ビジネスロジックを集約
class TaskService
{
    public function createTask(array $data): Task
    {
        return DB::transaction(function () use ($data) {
            $task = Task::create([
                'title' => $data['title'],
                'description' => $data['description'] ?? null,
                'task_type' => $data['task_type'],
                'status' => $data['status'] ?? 'todo',
                'priority' => $data['priority'] ?? null,
                'due_date' => $data['due_date'] ?? null,
            ]);

            if (isset($data['tag_ids'])) {
                $task->tags()->attach($data['tag_ids']);
            }

            return $task->load('tags');
        });
    }

    public function completeTask(int $taskId): Task
    {
        $task = Task::findOrFail($taskId);

        $task->update([
            'status' => 'completed',
            'completed_at' => now(),
        ]);

        return $task;
    }
}
```

#### Eloquent モデル

```php
// ✅ Good: 適切なリレーション定義、アクセサ・ミューテータ
class Task extends Model
{
    protected $fillable = [
        'title',
        'description',
        'task_type',
        'status',
        'priority',
        'due_date',
        'parent_task_id',
        'completed_at',
    ];

    protected $casts = [
        'due_date' => 'date',
        'completed_at' => 'datetime',
    ];

    // リレーションシップ
    public function tags(): BelongsToMany
    {
        return $this->belongsToMany(Tag::class, 'task_tags');
    }

    public function learningNote(): HasOne
    {
        return $this->hasOne(LearningNote::class);
    }

    public function parentTask(): BelongsTo
    {
        return $this->belongsTo(Task::class, 'parent_task_id');
    }

    public function childTasks(): HasMany
    {
        return $this->hasMany(Task::class, 'parent_task_id');
    }

    // アクセサ
    public function getIsCompletedAttribute(): bool
    {
        return $this->status === 'completed';
    }

    // スコープ
    public function scopeCompleted(Builder $query): Builder
    {
        return $query->where('status', 'completed');
    }

    public function scopeByType(Builder $query, string $type): Builder
    {
        return $query->where('task_type', $type);
    }
}
```

#### N+1問題の回避

```php
// ✅ Good: Eager Loading
$tasks = Task::with(['tags', 'learningNote'])->get();

// ❌ Bad: N+1問題発生
$tasks = Task::all();
foreach ($tasks as $task) {
    echo $task->tags->count(); // 各タスクごとにクエリ実行
}
```

## 2. 命名規則

### 2.1 フロントエンド

| 種類 | 規則 | 例 |
|------|------|-----|
| **コンポーネント** | PascalCase | `TaskCard`, `LearningNoteForm` |
| **関数・変数** | camelCase | `fetchTasks`, `taskList` |
| **カスタムフック** | camelCase, `use`始まり | `useTasks`, `useCreateTask` |
| **型・インターフェース** | PascalCase | `Task`, `TaskFilters`, `ApiResponse` |
| **定数** | UPPER_SNAKE_CASE | `API_BASE_URL`, `MAX_TITLE_LENGTH` |
| **ファイル名** | PascalCase (コンポーネント), camelCase (その他) | `TaskCard.tsx`, `apiClient.ts` |

**具体例:**
```typescript
// コンポーネント
export const TaskCard = ({ task }: TaskCardProps) => { /* ... */ };

// カスタムフック
export const useTasks = (filters?: TaskFilters) => { /* ... */ };

// 型定義
export interface Task {
  id: number;
  title: string;
}

// 定数
export const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL;

// ユーティリティ関数
export const formatDate = (date: Date): string => { /* ... */ };
```

### 2.2 バックエンド

| 種類 | 規則 | 例 |
|------|------|-----|
| **クラス** | PascalCase | `Task`, `TaskController`, `TaskService` |
| **メソッド・変数** | camelCase | `getTasks`, `createTask`, `taskData` |
| **定数** | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE`, `DEFAULT_PER_PAGE` |
| **データベーステーブル** | snake_case (複数形) | `tasks`, `learning_notes`, `task_tags` |
| **カラム名** | snake_case | `task_type`, `created_at`, `parent_task_id` |

**具体例:**
```php
// コントローラー
class TaskController extends Controller
{
    // メソッド
    public function index(Request $request): JsonResponse
    {
        $taskFilters = $request->all();
        // ...
    }
}

// モデル
class Task extends Model
{
    // 定数
    const TYPE_IMPLEMENTATION = 'implementation';
    const TYPE_LEARNING = 'learning';

    // リレーション
    public function learningNote(): HasOne
    {
        return $this->hasOne(LearningNote::class);
    }
}
```

## 3. スタイリング規約（TailwindCSS）

### 3.1 クラス順序

推奨される順序：
1. レイアウト（display, position）
2. ボックスモデル（width, height, margin, padding）
3. タイポグラフィ（font, text）
4. ビジュアル（background, border, shadow）
5. その他（cursor, transition）

```tsx
// ✅ Good: 順序が整理されている
<div className="flex items-center justify-between w-full p-4 bg-white border rounded-lg shadow-sm hover:shadow-md transition-shadow">
  {/* ... */}
</div>

// ❌ Bad: 順序がバラバラ
<div className="shadow-sm bg-white hover:shadow-md p-4 transition-shadow flex border rounded-lg w-full items-center justify-between">
  {/* ... */}
</div>
```

### 3.2 クラス名結合

`clsx` を使用してクラス名を結合：

```tsx
import { clsx } from 'clsx';

// ✅ Good: clsx で条件付きクラス
<button
  className={clsx(
    'px-4 py-2 rounded-md font-medium transition-colors',
    {
      'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
      'bg-gray-200 text-gray-800 hover:bg-gray-300': variant === 'secondary',
      'opacity-50 cursor-not-allowed': disabled,
    }
  )}
>
  {children}
</button>

// ❌ Bad: 文字列連結
<button
  className={
    'px-4 py-2 rounded-md font-medium transition-colors ' +
    (variant === 'primary' ? 'bg-blue-600 text-white hover:bg-blue-700' : '') +
    (disabled ? ' opacity-50 cursor-not-allowed' : '')
  }
>
  {children}
</button>
```

### 3.3 カスタムスタイル

Tailwindで表現できないスタイルのみCSSモジュールを使用：

```tsx
// ✅ Good: 複雑なアニメーションはCSS
import styles from './LoadingSpinner.module.css';

export const LoadingSpinner = () => (
  <div className={styles.spinner} />
);

// LoadingSpinner.module.css
.spinner {
  @apply w-8 h-8 border-4 border-blue-600 border-t-transparent rounded-full;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

## 4. テスト規約

### 4.1 フロントエンド

**テストの種類:**
- **単体テスト**: ユーティリティ関数、カスタムフック
- **コンポーネントテスト**: UIコンポーネント
- **E2Eテスト**: ユーザーフロー全体

**命名規則:**
```typescript
// ✅ Good: describe/it の組み合わせ
describe('TaskCard', () => {
  it('should render task title', () => {
    // ...
  });

  it('should call onEdit when edit button is clicked', () => {
    // ...
  });
});

// コンポーネントテスト例
import { render, screen, fireEvent } from '@testing-library/react';
import { TaskCard } from './TaskCard';

describe('TaskCard', () => {
  const mockTask: Task = {
    id: 1,
    title: 'Test Task',
    task_type: 'implementation',
    status: 'todo',
  };

  it('renders task title correctly', () => {
    render(<TaskCard task={mockTask} onEdit={() => {}} onDelete={() => {}} />);

    expect(screen.getByText('Test Task')).toBeInTheDocument();
  });

  it('calls onEdit with correct id when edit button is clicked', () => {
    const handleEdit = vi.fn();
    render(<TaskCard task={mockTask} onEdit={handleEdit} onDelete={() => {}} />);

    const editButton = screen.getByRole('button', { name: /編集/i });
    fireEvent.click(editButton);

    expect(handleEdit).toHaveBeenCalledWith(1);
  });
});
```

**カスタムフックのテスト:**
```typescript
import { renderHook, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useTasks } from './useTasks';

describe('useTasks', () => {
  it('should fetch tasks successfully', async () => {
    const queryClient = new QueryClient();
    const wrapper = ({ children }) => (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );

    const { result } = renderHook(() => useTasks(), { wrapper });

    await waitFor(() => expect(result.current.isSuccess).toBe(true));
    expect(result.current.data).toBeDefined();
  });
});
```

### 4.2 バックエンド

**テストの種類:**
- **単体テスト**: Service、Modelのメソッド
- **機能テスト**: APIエンドポイント

**命名規則:**
```php
// ✅ Good: test_ プレフィックスまたは @test アノテーション
class TaskControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_it_returns_tasks_list(): void
    {
        // Arrange
        Task::factory()->count(3)->create();

        // Act
        $response = $this->getJson('/api/tasks');

        // Assert
        $response->assertStatus(200)
            ->assertJsonCount(3, 'data');
    }

    public function test_it_creates_task_with_valid_data(): void
    {
        // Arrange
        $taskData = [
            'title' => 'New Task',
            'task_type' => 'implementation',
            'status' => 'todo',
        ];

        // Act
        $response = $this->postJson('/api/tasks', $taskData);

        // Assert
        $response->assertStatus(201)
            ->assertJsonPath('data.title', 'New Task');

        $this->assertDatabaseHas('tasks', ['title' => 'New Task']);
    }

    public function test_it_validates_required_fields(): void
    {
        // Act
        $response = $this->postJson('/api/tasks', []);

        // Assert
        $response->assertStatus(422)
            ->assertJsonValidationErrors(['title', 'task_type']);
    }
}
```

**テストデータ:**
```php
// ✅ Good: Factoryを活用
class TaskFactory extends Factory
{
    protected $model = Task::class;

    public function definition(): array
    {
        return [
            'title' => $this->faker->sentence(),
            'description' => $this->faker->paragraph(),
            'task_type' => $this->faker->randomElement(['implementation', 'learning']),
            'status' => 'todo',
            'priority' => $this->faker->randomElement(['low', 'medium', 'high']),
        ];
    }

    public function completed(): static
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'completed',
            'completed_at' => now(),
        ]);
    }
}

// 使用例
$tasks = Task::factory()->count(5)->create();
$completedTask = Task::factory()->completed()->create();
```

## 5. Git規約

### 5.1 ブランチ戦略

**ブランチ命名規則:**
```
<type>/<issue-number>-<short-description>

例:
feature/123-add-learning-note-form
fix/456-task-filter-bug
refactor/789-extract-task-service
```

**ブランチタイプ:**
- `feature/` - 新機能
- `fix/` - バグ修正
- `refactor/` - リファクタリング
- `docs/` - ドキュメント更新
- `test/` - テスト追加・修正
- `chore/` - ビルド、設定変更

### 5.2 コミットメッセージ

**フォーマット:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type:**
- `feat`: 新機能
- `fix`: バグ修正
- `refactor`: リファクタリング
- `style`: コードスタイル（機能に影響しない）
- `test`: テスト追加・修正
- `docs`: ドキュメント
- `chore`: ビルド、設定

**例:**
```
feat(tasks): タスク完了時の学習メモ入力機能を追加

タスクを完了する際に学習メモを記録できるように
LearningNoteFormコンポーネントを実装しました。

Closes #123
```

```
fix(api): タスクフィルタのタグ検索が動作しない問題を修正

tag_idsパラメータが正しく処理されていなかった問題を修正。
クエリビルダーでwhereHasを使用するように変更。

Fixes #456
```

### 5.3 プルリクエスト

**タイトル:**
```
[<type>] <short-description>

例:
[Feature] 学習メモ入力フォームの実装
[Fix] タスクフィルタのバグ修正
```

**テンプレート:**
```markdown
## 概要
この変更の目的を簡潔に説明

## 変更内容
- 変更点1
- 変更点2
- 変更点3

## テスト内容
- [ ] ユニットテスト追加
- [ ] 手動テスト実施
- [ ] E2Eテスト追加

## スクリーンショット（UI変更の場合）
（画像を添付）

## 関連Issue
Closes #123
```

### 5.4 コミット前のチェック

**Husky + lint-staged で自動化:**

```json
// package.json (フロントエンド)
{
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md}": [
      "prettier --write"
    ]
  }
}
```

**チェック項目:**
- ✅ ESLint エラーなし
- ✅ TypeScript型エラーなし
- ✅ テスト通過
- ✅ コードフォーマット済み

## 6. コードレビュー規約

### 6.1 レビュー観点

**機能:**
- 要件を満たしているか
- エッジケースを考慮しているか

**設計:**
- 適切な責務分担か
- 拡張性・保守性は高いか

**品質:**
- テストは十分か
- エラーハンドリングは適切か
- パフォーマンスに問題ないか

**セキュリティ:**
- XSS、SQLインジェクション対策は十分か
- 機密情報の漏洩リスクはないか

### 6.2 レビューコメント

**建設的なフィードバック:**
```
✅ Good:
「このロジックは将来複雑になる可能性があるので、
Serviceクラスに抽出することを検討してはいかがでしょうか？」

❌ Bad:
「このコードは良くない」
```

**修正レベルの明示:**
```
[Must] 必須の修正
[Should] 推奨される修正
[Nit] 些細な指摘
[Question] 質問
```

## 7. パフォーマンス規約

### 7.1 フロントエンド

**コンポーネントの最適化:**
```typescript
// ✅ Good: React.memo で不要な再レンダリング防止
export const TaskCard = React.memo(({ task }: TaskCardProps) => {
  return <div>{task.title}</div>;
});

// ✅ Good: useCallback でメモ化
const handleEdit = useCallback((id: number) => {
  editTask(id);
}, [editTask]);

// ✅ Good: useMemo で重い計算をメモ化
const sortedTasks = useMemo(() => {
  return tasks.sort((a, b) => a.title.localeCompare(b.title));
}, [tasks]);
```

**画像最適化:**
```tsx
// ✅ Good: next/image を使用
import Image from 'next/image';

<Image
  src="/task-icon.png"
  alt="Task Icon"
  width={24}
  height={24}
  priority
/>
```

### 7.2 バックエンド

**クエリ最適化:**
```php
// ✅ Good: 必要なカラムのみ取得
$tasks = Task::select(['id', 'title', 'status'])
    ->with('tags:id,name')
    ->get();

// ❌ Bad: すべてのカラムを取得
$tasks = Task::with('tags')->get();
```

**ペジネーション:**
```php
// ✅ Good: ペジネーション
$tasks = Task::paginate(20);

// ❌ Bad: 全件取得
$tasks = Task::all();
```

## 8. セキュリティ規約

### 8.1 フロントエンド

**XSS対策:**
```tsx
// ✅ Good: DOMPurify でサニタイズ
import DOMPurify from 'dompurify';

const sanitizedHtml = DOMPurify.sanitize(userInput);
<div dangerouslySetInnerHTML={{ __html: sanitizedHtml }} />

// ❌ Bad: サニタイズなし
<div dangerouslySetInnerHTML={{ __html: userInput }} />
```

**機密情報の扱い:**
```typescript
// ✅ Good: 環境変数から取得
const apiUrl = process.env.NEXT_PUBLIC_API_URL;

// ❌ Bad: ハードコード
const apiUrl = 'http://api.example.com';
const apiKey = 'secret-key-12345'; // 絶対にNG
```

### 8.2 バックエンド

**SQLインジェクション対策:**
```php
// ✅ Good: Eloquent ORM使用
$tasks = Task::where('user_id', $userId)->get();

// ✅ Good: パラメータバインディング
$tasks = DB::select('SELECT * FROM tasks WHERE user_id = ?', [$userId]);

// ❌ Bad: 生のSQL結合
$tasks = DB::select("SELECT * FROM tasks WHERE user_id = $userId");
```

**入力バリデーション:**
```php
// ✅ Good: FormRequestで厳密にバリデーション
class CreateTaskRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => 'required|string|max:255',
            'task_type' => 'required|in:implementation,learning',
            'tag_ids' => 'nullable|array',
            'tag_ids.*' => 'exists:tags,id',
        ];
    }
}
```

## 9. ドキュメント規約

### 9.1 コードコメント

**必要な場合:**
- 複雑なロジックの説明
- なぜその実装をしたかの理由
- TODOやFIXME

**不要な場合:**
- コードを読めば分かる内容
- 変更履歴（Gitで管理）

```typescript
// ✅ Good: 複雑なロジックの説明
// タスク完了時に親タスクがあれば、親タスクの
// 子タスクがすべて完了しているかチェックする
const checkParentTaskCompletion = (task: Task) => {
  // ...
};

// ❌ Bad: 当たり前のことを書く
// タスクを取得する
const task = await getTask(id);
```

### 9.2 READMEの記載

各リポジトリに以下を含むREADMEを配置：

```markdown
# DevTaskLog Frontend/Backend

## 概要
簡潔なプロジェクト説明

## 技術スタック
- Next.js 14
- React 18
- TypeScript 5
- TailwindCSS 3

## セットアップ
### 前提条件
- Node.js 20.x
- pnpm 8.x

### インストール
\`\`\`bash
pnpm install
\`\`\`

### 環境変数
\`\`\`bash
cp .env.example .env.local
\`\`\`

### 起動
\`\`\`bash
pnpm dev
\`\`\`

## テスト
\`\`\`bash
pnpm test
\`\`\`

## ビルド
\`\`\`bash
pnpm build
\`\`\`

## ライセンス
MIT
```

## 10. まとめ

このガイドラインは開発の一貫性と品質を保つためのものです。
疑問点や改善提案があれば、チームで議論して更新していきましょう。

**重要な原則:**
- コードは書くよりも読まれる時間の方が長い
- 早すぎる最適化は避ける
- テストは将来の自分への投資
- レビューは学びの機会
