# 初回実装タスクリスト

## 進捗状況

**全体進捗:** 0 / 123 タスク完了

**マイルストーン別:**
- [ ] Milestone 1: 環境構築 (0/32)
- [ ] Milestone 2: Tasks CRUD (0/35)
- [ ] Milestone 3: Tags管理 (0/15)
- [ ] Milestone 4: Learning Notes (0/20)
- [ ] Milestone 5: 統合・仕上げ (0/21)

---

## Milestone 1: 環境構築 (0/32)

### 1.1 ドキュメント管理の準備
- [ ] `docs/`、`.steering/`、`CLAUDE.md` をバックエンドリポジトリで管理することを確認

### 1.2 Dockerネットワーク作成
- [ ] Dockerネットワーク `devtasklog-network` を作成

### 1.3 バックエンド環境構築
- [ ] `devtasklog-backend` ディレクトリ作成
- [ ] Laravel新規プロジェクト作成 (`composer create-project laravel/laravel devtasklog-backend`)
- [ ] `docs/` ディレクトリをバックエンドリポジトリにコピー
- [ ] `.steering/` ディレクトリをバックエンドリポジトリにコピー
- [ ] `CLAUDE.md` をバックエンドリポジトリにコピー
- [ ] `.env` ファイル設定（DB接続情報）
- [ ] `Dockerfile` 作成（PHP 8.2-fpm）
- [ ] `docker/nginx/default.conf` 作成
- [ ] `docker/php/local.ini` 作成
- [ ] `docker-compose.yml` 作成（app, nginx, db）
- [ ] `.dockerignore` 作成
- [ ] Docker起動確認 (`docker-compose up -d`)
- [ ] Laravel動作確認（http://localhost:8000）
- [ ] CORS設定（`config/cors.php`）

### 1.4 フロントエンド環境構築
- [ ] `devtasklog-frontend` ディレクトリ作成
- [ ] Next.js新規プロジェクト作成 (`pnpm create next-app`)
- [ ] 依存関係インストール（TailwindCSS, TanStack Query, react-hook-form, zod, react-markdown, dompurify等）
- [ ] `.env.docker.example` ファイル作成
- [ ] `.env.local` ファイル作成
- [ ] `Dockerfile` 作成
- [ ] `docker-compose.yml` 作成
- [ ] `.dockerignore` 作成
- [ ] Docker起動確認 (`docker-compose up -d`)
- [ ] Next.js動作確認（http://localhost:3000）

### 1.5 GitHubリポジトリ設定
- [ ] GitHubで `devtasklog-backend` リポジトリ作成
- [ ] GitHubで `devtasklog-frontend` リポジトリ作成

### 1.6 バックエンド - Git初期化とプッシュ
- [ ] バックエンドディレクトリで `git init`
- [ ] `.gitignore` 確認・調整
- [ ] `README.md` 作成（セットアップ手順記載）
- [ ] 初回コミット (`git add .` & `git commit -m "Initial commit"`)
- [ ] リモートリポジトリ追加 (`git remote add origin`)
- [ ] GitHubにプッシュ (`git push -u origin main`)
- [ ] プッシュ確認（GitHub上でファイル確認）

### 1.7 フロントエンド - Git初期化とプッシュ
- [ ] フロントエンドディレクトリで `git init`
- [ ] `.gitignore` 確認・調整
- [ ] `README.md` 作成（セットアップ手順記載）
- [ ] 初回コミット (`git add .` & `git commit -m "Initial commit"`)
- [ ] リモートリポジトリ追加 (`git remote add origin`)
- [ ] GitHubにプッシュ (`git push -u origin main`)
- [ ] プッシュ確認（GitHub上でファイル確認）

---

## Milestone 2: Tasks CRUD (0/35)

### 2.1 データベース設計・マイグレーション
- [ ] `create_tasks_table` マイグレーション作成
- [ ] `create_tags_table` マイグレーション作成
- [ ] `create_task_tags_table` マイグレーション作成
- [ ] `create_learning_notes_table` マイグレーション作成
- [ ] マイグレーション実行 (`php artisan migrate`)
- [ ] マイグレーション確認（テーブル作成確認）

### 2.2 Eloquentモデル作成
- [ ] `Task` モデル作成
  - [ ] fillable設定
  - [ ] casts設定（日付型）
  - [ ] リレーション定義（tags, learningNote, parentTask, childTasks）
  - [ ] スコープ定義（completed, byType）
- [ ] `Tag` モデル作成
  - [ ] fillable設定
  - [ ] リレーション定義（tasks）
- [ ] `LearningNote` モデル作成
  - [ ] fillable設定
  - [ ] リレーション定義（task）

### 2.3 FormRequest作成
- [ ] `CreateTaskRequest` 作成（バリデーションルール）
- [ ] `UpdateTaskRequest` 作成
- [ ] `CompleteTaskRequest` 作成

### 2.4 APIリソース作成
- [ ] `TaskResource` 作成
- [ ] `TaskCollection` 作成
- [ ] `TagResource` 作成

### 2.5 サービスクラス作成
- [ ] `TaskService` 作成
  - [ ] `getTasks()` メソッド（フィルタリング対応）
  - [ ] `createTask()` メソッド
  - [ ] `updateTask()` メソッド
  - [ ] `completeTask()` メソッド
  - [ ] `deleteTask()` メソッド

### 2.6 コントローラー作成
- [ ] `TaskController` 作成
  - [ ] `index()` メソッド（一覧取得）
  - [ ] `show()` メソッド（詳細取得）
  - [ ] `store()` メソッド（作成）
  - [ ] `update()` メソッド（更新）
  - [ ] `destroy()` メソッド（削除）
  - [ ] `complete()` メソッド（完了）

### 2.7 APIルート定義
- [ ] `routes/api.php` にTaskのルート追加

### 2.8 APIテスト（Postman/Thunder Client）
- [ ] GET `/api/tasks` テスト
- [ ] GET `/api/tasks/{id}` テスト
- [ ] POST `/api/tasks` テスト
- [ ] PUT `/api/tasks/{id}` テスト
- [ ] DELETE `/api/tasks/{id}` テスト
- [ ] PATCH `/api/tasks/{id}/complete` テスト

### 2.9 フロントエンド：型定義
- [ ] `src/features/tasks/types/index.ts` 作成（Task型定義）
- [ ] `src/types/api.ts` 作成（ApiResponse型定義）

### 2.10 フロントエンド：APIクライアント
- [ ] `src/lib/api-client.ts` 作成（axios設定）
- [ ] `src/lib/query-client.ts` 作成（TanStack Query設定）
- [ ] `src/providers/QueryProvider.tsx` 作成

### 2.11 フロントエンド：API関数
- [ ] `src/features/tasks/api/getTasks.ts` 作成
- [ ] `src/features/tasks/api/getTask.ts` 作成
- [ ] `src/features/tasks/api/createTask.ts` 作成
- [ ] `src/features/tasks/api/updateTask.ts` 作成
- [ ] `src/features/tasks/api/deleteTask.ts` 作成
- [ ] `src/features/tasks/api/completeTask.ts` 作成

### 2.12 フロントエンド：カスタムフック
- [ ] `src/features/tasks/hooks/useTasks.ts` 作成
- [ ] `src/features/tasks/hooks/useTask.ts` 作成
- [ ] `src/features/tasks/hooks/useCreateTask.ts` 作成
- [ ] `src/features/tasks/hooks/useUpdateTask.ts` 作成
- [ ] `src/features/tasks/hooks/useDeleteTask.ts` 作成
- [ ] `src/features/tasks/hooks/useCompleteTask.ts` 作成

### 2.13 フロントエンド：共通UIコンポーネント
- [ ] `src/components/ui/button/Button.tsx` 作成
- [ ] `src/components/ui/input/Input.tsx` 作成
- [ ] `src/components/ui/select/Select.tsx` 作成
- [ ] `src/components/ui/textarea/Textarea.tsx` 作成
- [ ] `src/components/ui/card/Card.tsx` 作成
- [ ] `src/components/ui/badge/Badge.tsx` 作成

### 2.14 フロントエンド：Tasksコンポーネント
- [ ] `src/features/tasks/components/TaskCard.tsx` 作成
- [ ] `src/features/tasks/components/TaskList.tsx` 作成
- [ ] `src/features/tasks/components/TaskDetail.tsx` 作成
- [ ] `src/features/tasks/components/TaskForm.tsx` 作成（react-hook-form + zod）

### 2.15 フロントエンド：ページコンポーネント
- [ ] `src/app/layout.tsx` 作成（RootLayout）
- [ ] `src/app/(dashboard)/layout.tsx` 作成（DashboardLayout）
- [ ] `src/app/(dashboard)/page.tsx` 作成（タスク一覧）
- [ ] `src/app/(dashboard)/tasks/new/page.tsx` 作成（タスク作成）
- [ ] `src/app/(dashboard)/tasks/[id]/page.tsx` 作成（タスク詳細）
- [ ] `src/app/(dashboard)/tasks/[id]/edit/page.tsx` 作成（タスク編集）

### 2.16 動作確認
- [ ] タスク一覧表示確認
- [ ] タスク作成確認
- [ ] タスク詳細表示確認
- [ ] タスク編集確認
- [ ] タスク削除確認
- [ ] タスク完了確認（学習メモなし）

---

## Milestone 3: Tags管理 (0/15)

### 3.1 バックエンド：FormRequest
- [ ] `CreateTagRequest` 作成
- [ ] `UpdateTagRequest` 作成

### 3.2 バックエンド：コントローラー
- [ ] `TagController` 作成
  - [ ] `index()` メソッド
  - [ ] `store()` メソッド
  - [ ] `update()` メソッド
  - [ ] `destroy()` メソッド

### 3.3 バックエンド：ルート定義
- [ ] `routes/api.php` にTagのルート追加

### 3.4 バックエンド：シーダー作成
- [ ] `TagSeeder` 作成（初期タグデータ）
- [ ] シーダー実行確認

### 3.5 フロントエンド：型定義
- [ ] `src/features/tags/types/index.ts` 作成

### 3.6 フロントエンド：API関数
- [ ] `src/features/tags/api/getTags.ts` 作成
- [ ] `src/features/tags/api/createTag.ts` 作成
- [ ] `src/features/tags/api/updateTag.ts` 作成
- [ ] `src/features/tags/api/deleteTag.ts` 作成

### 3.7 フロントエンド：カスタムフック
- [ ] `src/features/tags/hooks/useTags.ts` 作成
- [ ] `src/features/tags/hooks/useCreateTag.ts` 作成
- [ ] `src/features/tags/hooks/useUpdateTag.ts` 作成
- [ ] `src/features/tags/hooks/useDeleteTag.ts` 作成

### 3.8 フロントエンド：Tagsコンポーネント
- [ ] `src/features/tags/components/TagBadge.tsx` 作成
- [ ] `src/features/tags/components/TagSelector.tsx` 作成（TaskFormに統合）
- [ ] `src/features/tags/components/TagManager.tsx` 作成（タグ管理UI）

### 3.9 フロントエンド：TaskFormにタグ選択統合
- [ ] `TaskForm` にタグセレクター追加

### 3.10 動作確認
- [ ] タグ一覧取得確認
- [ ] タグ作成確認
- [ ] タグ編集確認
- [ ] タグ削除確認
- [ ] タスク作成時にタグ選択確認

---

## Milestone 4: Learning Notes (0/20)

### 4.1 バックエンド：FormRequest
- [ ] `CreateLearningNoteRequest` 作成

### 4.2 バックエンド：APIリソース
- [ ] `LearningNoteResource` 作成

### 4.3 バックエンド：サービスクラス
- [ ] `LearningNoteService` 作成
  - [ ] `createLearningNote()` メソッド
  - [ ] `generateLearningTask()` メソッド（学習タスク自動生成）

### 4.4 バックエンド：コントローラー
- [ ] `LearningNoteController` 作成
  - [ ] `show()` メソッド
  - [ ] `store()` メソッド

### 4.5 バックエンド：ルート定義
- [ ] `routes/api.php` にLearningNoteのルート追加

### 4.6 バックエンド：TaskService更新
- [ ] `completeTask()` でcompleted_atを記録するように修正

### 4.7 フロントエンド：型定義
- [ ] `src/features/learning-notes/types/index.ts` 作成

### 4.8 フロントエンド：API関数
- [ ] `src/features/learning-notes/api/getLearningNote.ts` 作成
- [ ] `src/features/learning-notes/api/createLearningNote.ts` 作成

### 4.9 フロントエンド：カスタムフック
- [ ] `src/features/learning-notes/hooks/useLearningNote.ts` 作成
- [ ] `src/features/learning-notes/hooks/useCreateLearningNote.ts` 作成

### 4.10 フロントエンド：Markdownエディタ
- [ ] `src/features/learning-notes/components/MarkdownEditor.tsx` 作成
  - [ ] Textareaコンポーネント
  - [ ] プレビュー表示（react-markdown）
  - [ ] タブ切り替え（編集/プレビュー）

### 4.11 フロントエンド：学習メモコンポーネント
- [ ] `src/features/learning-notes/components/LearningNoteForm.tsx` 作成
  - [ ] 4つのセクション（Questions, Research, Learned, Pending Learning）
  - [ ] 各セクションにMarkdownEditor統合
  - [ ] 学習タスク生成チェックボックス
  - [ ] react-hook-form統合
- [ ] `src/features/learning-notes/components/LearningNoteDisplay.tsx` 作成
  - [ ] 学習メモの表示
  - [ ] Markdownレンダリング（DOMPurifyでサニタイズ）

### 4.12 フロントエンド：TaskDetailに統合
- [ ] `TaskDetail` に完了ボタン追加
- [ ] 完了ボタンクリックで学習メモフォーム表示
- [ ] 学習メモ保存後、タスク詳細に学習メモ表示

### 4.13 動作確認
- [ ] タスク完了時に学習メモフォーム表示確認
- [ ] 学習メモ入力・保存確認
- [ ] 学習メモ表示確認（Markdown）
- [ ] 学習タスク自動生成確認
- [ ] 親タスクとのリレーション確認

---

## Milestone 5: 統合・仕上げ (0/21)

### 5.1 フィルタリング・検索機能
- [ ] `TaskFilter` コンポーネント作成
  - [ ] タスクタイプフィルタ
  - [ ] ステータスフィルタ
  - [ ] タグフィルタ
- [ ] `TaskSearch` コンポーネント作成
  - [ ] テキスト検索入力
  - [ ] デバウンス処理
- [ ] タスク一覧ページにフィルタ・検索統合
- [ ] バックエンド：TaskService のフィルタリングロジック確認
- [ ] 動作確認（フィルタ・検索）

### 5.2 学習履歴画面
- [ ] `src/features/learning-history/components/LearningHistoryCard.tsx` 作成
- [ ] `src/features/learning-history/components/LearningHistoryList.tsx` 作成
- [ ] `src/features/learning-history/hooks/useLearningHistory.ts` 作成
- [ ] `src/app/(dashboard)/learning-history/page.tsx` 実装
- [ ] 完了タスク一覧表示確認
- [ ] 学習メモサマリー表示確認
- [ ] 技術スタックフィルタ確認

### 5.3 レイアウト・ナビゲーション
- [ ] `src/components/layout/Header.tsx` 作成
- [ ] `src/components/layout/Navigation.tsx` 作成
- [ ] ダッシュボードレイアウトに統合
- [ ] タスク一覧⇔学習履歴のナビゲーション確認

### 5.4 エラーハンドリング
- [ ] フロントエンド：エラーバウンダリー設定
- [ ] フロントエンド：API エラー時のトースト通知
- [ ] バックエンド：バリデーションエラーのレスポンス整形確認
- [ ] 404ページ作成
- [ ] エラーページ作成

### 5.5 レスポンシブ対応
- [ ] モバイル表示確認（タスク一覧）
- [ ] モバイル表示確認（タスク詳細）
- [ ] モバイル表示確認（タスクフォーム）
- [ ] タブレット表示確認

### 5.6 パフォーマンス最適化
- [ ] React.memo 適用（必要なコンポーネント）
- [ ] TanStack Query のキャッシュ設定調整
- [ ] Eloquent Eager Loading 確認

### 5.7 ドキュメント整備
- [ ] フロントエンド README.md 作成
- [ ] バックエンド README.md 作成
- [ ] Docker起動手順ドキュメント確認

### 5.8 リファクタリング
- [ ] コードレビュー（不要なコメント削除）
- [ ] TypeScript型エラー確認
- [ ] ESLint エラー確認・修正
- [ ] 重複コードのリファクタリング

### 5.9 最終動作確認
- [ ] E2Eフロー確認（タスク作成→編集→完了→学習メモ記録→学習タスク生成）
- [ ] 全API エンドポイント動作確認
- [ ] 全画面遷移確認
- [ ] エラーケース確認

---

## 完了条件

以下をすべて満たしたら初回実装完了：

- [ ] すべてのマイルストーンが完了
- [ ] Docker環境でフロントエンド・バックエンドが起動できる
- [ ] タスクのCRUDが正常に動作する
- [ ] 学習メモの記録と表示ができる
- [ ] 学習タスクが自動生成される
- [ ] フィルタリング・検索が動作する
- [ ] 学習履歴が確認できる
- [ ] レスポンシブデザインが機能する
- [ ] 重大なバグがない
- [ ] README が整備されている

---

## 注意事項

- このタスクリストは実装中に調整される可能性があります
- 新しいタスクが発見された場合は随時追加してください
- 完了したタスクは `[x]` にチェックを入れてください
- 実装中に問題が発生した場合は、このドキュメントに記録してください

---

## 次回以降のタスク（Phase 2）

Phase 1完了後、以下を検討：
- ユーザー認証機能
- チーム機能
- Git統合
- CLI対応
- 統計・分析機能
- 通知機能
- エクスポート機能
- デプロイ
