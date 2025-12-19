# プルリクエストワークフロー

このガイドでは、GitHub プルリクエストの作成、レビュー、マージに関するワークフローを説明します。

## ユースケース

### 1. プルリクエストの作成

**目標**: 機能開発やバグ修正のプルリクエストを作成する

**手順**:

1. **基本的なプルリクエストを作成**

   ```
   create_pull_request ツールを使用
   - title: "機能追加: ユーザー認証システム"
   - head: "feature/user-auth" (変更を含むブランチ)
   - base: "main" (マージ先ブランチ)
   - body: |
     ## 概要
     ユーザー認証システムを実装しました

     ## 変更内容
     - ログイン機能の追加
     - パスワードハッシュ化
     - セッション管理

     ## テスト
     - [ ] ユニットテスト実行
     - [ ] 統合テスト実行
     - [ ] 手動テスト完了
   ```

2. **ドラフトプルリクエストを作成**
   ```
   create_pull_request ツールを使用
   - title: "[WIP] 機能開発中: ダッシュボード"
   - head: "feature/dashboard"
   - base: "main"
   - draft: true
   - body: "開発中のプルリクエストです。レビューはまだ不要です。"
   ```

### 2. プルリクエストの更新

**目標**: 既存のプルリクエストの情報を更新する

**手順**:

1. **タイトルや説明を更新**

   ```
   update_pull_request ツールを使用
   - pull_number: 42
   - title: "更新されたタイトル"
   - body: "更新された説明"
   - state: "open" または "closed"
   ```

2. **ドラフトを本格的なプルリクエストに変更**
   ```
   update_pull_request ツールを使用
   - pull_number: 42
   - draft: false
   ```

### 3. プルリクエストレビュー

**目標**: コードレビューを実施し、フィードバックを提供する

**手順**:

1. **承認レビューを作成**

   ```
   create_pull_request_review ツールを使用
   - pull_number: 42
   - event: "APPROVE"
   - body: "コードを確認しました。問題ありません。LGTM!"
   ```

2. **変更要求レビューを作成**

   ```
   create_pull_request_review ツールを使用
   - pull_number: 42
   - event: "REQUEST_CHANGES"
   - body: "いくつか修正が必要な箇所があります。"
   - comments: [
       {
         "path": "src/auth.js",
         "line": 25,
         "body": "パスワードの最小長チェックが必要です"
       }
     ]
   ```

3. **コメントのみのレビュー**
   ```
   create_pull_request_review ツールを使用
   - pull_number: 42
   - event: "COMMENT"
   - body: "全体的に良い実装ですが、いくつか提案があります。"
   ```

### 4. プルリクエストへのコメント

**目標**: プルリクエストに対してコメントや質問を追加する

**手順**:

1. **一般的なコメントを追加**

   ```
   add_pull_request_comment ツールを使用
   - pull_number: 42
   - body: "テスト結果を確認しました。すべて通過しています。"
   ```

2. **特定の行にコメント**
   ```
   create_pull_request_review_comment ツールを使用
   - pull_number: 42
   - path: "src/utils.js"
   - line: 15
   - body: "この関数の戻り値の型を明示した方が良いでしょう"
   ```

### 5. プルリクエストのマージ

**目標**: レビュー完了後、プルリクエストをマージする

**手順**:

1. **通常のマージ**

   ```
   merge_pull_request ツールを使用
   - pull_number: 42
   - merge_method: "merge"
   - commit_title: "機能追加: ユーザー認証システム (#42)"
   - commit_message: "詳細な説明..."
   ```

2. **スカッシュマージ**

   ```
   merge_pull_request ツールを使用
   - pull_number: 42
   - merge_method: "squash"
   - commit_title: "Add user authentication system"
   - commit_message: "複数のコミットを1つにまとめてマージ"
   ```

3. **リベースマージ**
   ```
   merge_pull_request ツールを使用
   - pull_number: 42
   - merge_method: "rebase"
   ```

### 6. プルリクエストの検索・一覧取得

**目標**: 特定の条件でプルリクエストを検索する

**手順**:

1. **基本的な一覧取得**

   ```
   list_pull_requests ツールを使用
   - state: "open" (オープンなPRのみ)
   - base: "main" (特定のベースブランチ)
   - head: "feature/auth" (特定のヘッドブランチ)
   ```

2. **高度な検索**
   ```
   search_pull_requests ツールを使用
   - query: "is:pr is:open author:username label:bug"
   ```

## 実用的なワークフロー例

### 機能開発のフルワークフロー

```
1. 機能ブランチでの開発完了後
   - create_pull_request でPR作成
   - タイトル: "機能追加: 〇〇機能"
   - 詳細な説明と変更内容を記載

2. レビュー依頼
   - チームメンバーにレビューを依頼
   - 必要に応じてドラフトから正式なPRに変更

3. レビュー実施
   - create_pull_request_review でレビュー
   - 必要に応じて変更要求やコメント

4. 修正対応
   - add_pull_request_comment で修正完了を報告
   - 追加のコミットをプッシュ

5. 最終承認・マージ
   - create_pull_request_review で承認
   - merge_pull_request でマージ実行
```

### ホットフィックスのワークフロー

```
1. 緊急バグ修正
   - create_pull_request で緊急修正PR作成
   - タイトル: "ホットフィックス: 〇〇バグの修正"
   - 優先度の高いラベルを付与

2. 迅速レビュー
   - create_pull_request_review で迅速レビュー
   - 必要最小限のチェック

3. 即座にマージ
   - merge_pull_request で即座にマージ
   - squashマージで履歴を整理
```

## よくあるエラー

### エラー: "Pull request not found"

**原因**: プルリクエスト番号が間違っているか、PR が存在しない
**解決方法**: 正しい PR 番号を確認する

### エラー: "Cannot merge pull request"

**原因**: マージコンフリクトがあるか、必要なチェックが完了していない
**解決方法**:

- コンフリクトを解決する
- 必要な CI チェックの完了を待つ
- ブランチ保護ルールを確認する

### エラー: "Invalid merge method"

**原因**: 指定したマージ方法がリポジトリで許可されていない
**解決方法**: リポジトリ設定で許可されているマージ方法を確認する

### エラー: "Review cannot be submitted"

**原因**: 自分のプルリクエストに対してレビューしようとしている
**解決方法**: 他の人のプルリクエストのみレビュー可能

## ベストプラクティス

- **明確なタイトル**: 変更内容が分かりやすいタイトルを付ける
- **詳細な説明**: 変更理由、実装内容、テスト結果を記載する
- **小さな PR**: レビューしやすい適切なサイズに分割する
- **テンプレートの活用**: PR テンプレートを使用して一貫性を保つ
- **適切なマージ方法**: プロジェクトの方針に従ってマージ方法を選択する
- **ブランチの削除**: マージ後は不要なブランチを削除する
