# ブランチ操作

このガイドでは、GitHub リポジトリでのブランチ作成、管理、コミット操作に関するワークフローを説明します。

## ユースケース

### 1. ブランチの作成

**目標**: 新しい機能開発やバグ修正用のブランチを作成する

**手順**:

1. **メインブランチから新しいブランチを作成**

   ```
   create_branch ツールを使用
   - branch: "feature/user-dashboard"
   - from_branch: "main"
   ```

2. **特定のコミットから新しいブランチを作成**

   ```
   create_branch ツールを使用
   - branch: "hotfix/critical-bug"
   - from_sha: "abc123def456" (特定のコミットハッシュ)
   ```

3. **既存のブランチから新しいブランチを作成**
   ```
   create_branch ツールを使用
   - branch: "feature/dashboard-improvements"
   - from_branch: "feature/user-dashboard"
   ```

### 2. ブランチ一覧の取得

**目標**: リポジトリ内のブランチを確認する

**手順**:

1. **すべてのブランチを取得**

   ```
   list_branches ツールを使用
   ```

2. **保護されたブランチのみを取得**
   ```
   list_branches ツールを使用
   - protected: true
   ```

### 3. ブランチの削除

**目標**: 不要になったブランチを削除する

**手順**:

1. **ブランチを削除**
   ```
   delete_branch ツールを使用
   - branch: "feature/completed-feature"
   ```

**注意**: メインブランチやデフォルトブランチは削除できません

### 4. コミット履歴の確認

**目標**: ブランチのコミット履歴を確認する

**手順**:

1. **特定のブランチのコミット履歴を取得**

   ```
   list_commits ツールを使用
   - sha: "feature/user-auth" (ブランチ名)
   - per_page: 10 (取得件数)
   ```

2. **特定の期間のコミットを取得**

   ```
   list_commits ツールを使用
   - since: "2024-01-01T00:00:00Z"
   - until: "2024-01-31T23:59:59Z"
   ```

3. **特定の作成者のコミットを取得**
   ```
   list_commits ツールを使用
   - author: "username"
   ```

### 5. 特定のコミットの詳細確認

**目標**: コミットの詳細情報と変更内容を確認する

**手順**:

1. **コミットの詳細を取得**

   ```
   get_commit ツールを使用
   - sha: "abc123def456"
   ```

   取得できる情報:

   - コミットメッセージ
   - 作成者情報
   - 変更されたファイル一覧
   - 追加・削除行数

### 6. ファイルの変更とコミット

**目標**: ブランチ上でファイルを変更し、コミットする

**手順**:

1. **単一ファイルの変更**

   ```
   create_or_update_file ツールを使用
   - path: "src/components/Header.js"
   - content: "更新されたファイル内容"
   - message: "ヘッダーコンポーネントを更新"
   - branch: "feature/header-update"
   ```

2. **複数ファイルの一括変更**
   ```
   push_files ツールを使用
   - files: [
       {"path": "src/utils.js", "content": "ユーティリティ関数"},
       {"path": "src/config.js", "content": "設定ファイル"}
     ]
   - message: "ユーティリティと設定を更新"
   - branch: "feature/refactor"
   ```

## 実用的なワークフロー例

### 機能開発ブランチのワークフロー

```
1. 新機能用ブランチを作成
   - create_branch: "feature/shopping-cart"
   - from_branch: "main"

2. 機能を実装
   - create_or_update_file で各ファイルを更新
   - 適切なコミットメッセージで変更を記録

3. 開発完了後
   - list_commits でコミット履歴を確認
   - プルリクエストを作成

4. マージ後のクリーンアップ
   - delete_branch で不要なブランチを削除
```

### ホットフィックスブランチのワークフロー

```
1. 緊急修正用ブランチを作成
   - create_branch: "hotfix/security-patch"
   - from_branch: "main"

2. 修正を実装
   - create_or_update_file で修正
   - 明確なコミットメッセージ

3. 迅速なレビューとマージ
   - プルリクエスト作成
   - 緊急マージ

4. ブランチ削除
   - delete_branch でクリーンアップ
```

### リリースブランチのワークフロー

```
1. リリース用ブランチを作成
   - create_branch: "release/v1.2.0"
   - from_branch: "develop"

2. リリース準備
   - create_or_update_file でバージョン更新
   - CHANGELOG.mdの更新

3. 最終テストと調整
   - 必要に応じて小さな修正をコミット

4. リリース完了後
   - mainブランチにマージ
   - タグ作成
   - delete_branch でリリースブランチ削除
```

## ブランチ命名規則

### 推奨される命名パターン

- **機能開発**: `feature/機能名`

  - 例: `feature/user-authentication`, `feature/shopping-cart`

- **バグ修正**: `bugfix/バグ名` または `fix/バグ名`

  - 例: `bugfix/login-error`, `fix/memory-leak`

- **ホットフィックス**: `hotfix/修正名`

  - 例: `hotfix/security-patch`, `hotfix/critical-bug`

- **リリース**: `release/バージョン`

  - 例: `release/v1.2.0`, `release/2024.01`

- **実験的機能**: `experiment/実験名`
  - 例: `experiment/new-ui`, `experiment/performance-test`

## よくあるエラー

### エラー: "Branch already exists"

**原因**: 同じ名前のブランチが既に存在する
**解決方法**:

- 別の名前を使用する
- 既存のブランチを削除してから作成する

### エラー: "Branch not found"

**原因**: 指定したブランチが存在しない
**解決方法**:

- list_branches でブランチ一覧を確認
- 正しいブランチ名を指定

### エラー: "Cannot delete protected branch"

**原因**: 保護されたブランチを削除しようとしている
**解決方法**:

- ブランチ保護設定を確認
- 保護されたブランチは削除不可

### エラー: "Invalid commit SHA"

**原因**: 指定したコミットハッシュが無効または存在しない
**解決方法**:

- list_commits で有効なコミットハッシュを確認
- 正しい SHA を指定

## ベストプラクティス

- **明確な命名**: ブランチ名から目的が分かるようにする
- **短期間での作業**: ブランチは短期間で作業を完了させる
- **定期的な同期**: 長期ブランチは定期的にメインブランチと同期する
- **適切なコミット**: 論理的な単位でコミットを分割する
- **クリーンアップ**: マージ後は不要なブランチを削除する
- **保護設定**: 重要なブランチには適切な保護設定を適用する
