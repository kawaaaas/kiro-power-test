# 検索と分析

このガイドでは、GitHub リポジトリの検索、コード分析、統計情報の取得に関するワークフローを説明します。

## ユースケース

### 1. リポジトリの検索

**目標**: 特定の条件に合うリポジトリを検索する

**手順**:

1. **基本的なリポジトリ検索**

   ```
   search_repositories ツールを使用
   - query: "language:javascript stars:>100"
   ```

2. **高度な検索クエリ**

   ```
   search_repositories ツールを使用
   - query: "topic:machine-learning language:python created:>2023-01-01"
   ```

   検索クエリの例:

   - `language:python` - Python 言語
   - `stars:>100` - スター数 100 以上
   - `forks:>50` - フォーク数 50 以上
   - `created:>2023-01-01` - 2023 年以降に作成
   - `topic:web-development` - 特定のトピック
   - `user:username` - 特定ユーザーのリポジトリ
   - `org:organization` - 特定組織のリポジトリ

### 2. コード検索

**目標**: リポジトリ内のコードを検索する

**手順**:

1. **特定のリポジトリ内でコード検索**

   ```
   search_code ツールを使用
   - query: "function authenticate repo:username/repository"
   ```

2. **複数リポジトリでのコード検索**

   ```
   search_code ツールを使用
   - query: "class UserModel language:python"
   ```

   コード検索クエリの例:

   - `function authenticate` - 関数名で検索
   - `class UserModel` - クラス名で検索
   - `import React` - インポート文で検索
   - `language:javascript` - 特定言語のコード
   - `extension:py` - 特定の拡張子
   - `path:src/` - 特定のパス内

### 3. イシューとプルリクエストの検索

**目標**: 特定の条件でイシューやプルリクエストを検索する

**手順**:

1. **イシューの高度な検索**

   ```
   search_issues ツールを使用
   - query: "is:issue is:open label:bug author:username"
   ```

2. **プルリクエストの検索**

   ```
   search_pull_requests ツールを使用
   - query: "is:pr is:merged author:username created:>2024-01-01"
   ```

   検索クエリの例:

   - `is:issue is:open` - オープンなイシュー
   - `is:pr is:closed` - クローズされた PR
   - `label:enhancement` - 特定のラベル
   - `milestone:"v1.0"` - 特定のマイルストーン
   - `assignee:username` - 特定の担当者
   - `mentions:username` - 特定ユーザーがメンション

### 4. リポジトリ統計の取得

**目標**: リポジトリの活動状況や統計情報を分析する

**手順**:

1. **基本的なリポジトリ情報**

   ```
   get_repository ツールを使用
   - owner: "username"
   - repo: "repository-name"
   ```

   取得できる統計:

   - スター数
   - フォーク数
   - ウォッチャー数
   - オープンイシュー数
   - 言語統計
   - 作成日・最終更新日

2. **コントリビューター統計**

   ```
   list_contributors ツールを使用
   - owner: "username"
   - repo: "repository-name"
   ```

3. **言語統計**
   ```
   get_languages ツールを使用
   - owner: "username"
   - repo: "repository-name"
   ```

### 5. アクティビティの分析

**目標**: リポジトリの活動状況を分析する

**手順**:

1. **最近のコミット活動**

   ```
   list_commits ツールを使用
   - since: "2024-01-01T00:00:00Z"
   - per_page: 100
   ```

2. **イシューの活動状況**

   ```
   list_issues ツールを使用
   - state: "all"
   - since: "2024-01-01T00:00:00Z"
   ```

3. **プルリクエストの活動状況**
   ```
   list_pull_requests ツールを使用
   - state: "all"
   - sort: "updated"
   - direction: "desc"
   ```

## 実用的な分析ワークフロー例

### プロジェクト健全性の分析

```
1. 基本統計の取得
   - get_repository でスター数、フォーク数を確認
   - get_languages で使用言語の分布を確認

2. 活動状況の分析
   - list_commits で最近のコミット頻度を確認
   - list_issues で未解決イシューの状況を確認
   - list_pull_requests でPRの処理状況を確認

3. コントリビューション分析
   - list_contributors でコントリビューターの分布を確認
   - 特定期間のコミット数を分析

4. 課題の特定
   - 長期間オープンなイシューを特定
   - レビュー待ちのPRを特定
```

### 競合分析のワークフロー

```
1. 類似リポジトリの検索
   - search_repositories で同じトピック・言語のリポジトリを検索
   - スター数やフォーク数で人気度を比較

2. 機能比較
   - search_code で特定の機能実装を検索
   - README.mdやドキュメントを比較

3. 活動度比較
   - 各リポジトリのコミット頻度を比較
   - イシューやPRの処理速度を比較

4. トレンド分析
   - 作成日や最終更新日で成長トレンドを分析
   - スター数の増加率を比較
```

### セキュリティ監査のワークフロー

```
1. セキュリティ関連コードの検索
   - search_code で認証・認可関連のコードを検索
   - パスワードやAPIキーのハードコーディングを検索

2. 依存関係の確認
   - get_file_contents でpackage.jsonやrequirements.txtを確認
   - 古いライブラリや脆弱性のあるパッケージを特定

3. セキュリティイシューの確認
   - search_issues でセキュリティ関連のイシューを検索
   - 未解決のセキュリティ問題を特定

4. 設定ファイルの監査
   - 設定ファイルで機密情報の漏洩をチェック
   - セキュリティ設定の適切性を確認
```

## 高度な検索テクニック

### 複合検索クエリ

```
# 複数条件の組み合わせ
"language:javascript stars:>1000 forks:>100 created:>2023-01-01"

# 除外条件の使用
"topic:web-development NOT language:php"

# 範囲指定
"stars:100..1000 created:2023-01-01..2023-12-31"

# 正確なマッチ
"exact phrase match"

# ワイルドカード
"test*" (testで始まる単語)
```

### 日付範囲の指定

```
# 特定の日付以降
created:>2024-01-01
updated:>2024-01-01

# 特定の日付以前
created:<2024-01-01

# 日付範囲
created:2024-01-01..2024-12-31
```

## よくあるエラー

### エラー: "Search query too complex"

**原因**: 検索クエリが複雑すぎる
**解決方法**: クエリを簡素化するか、複数の検索に分割する

### エラー: "Rate limit exceeded"

**原因**: 検索 API の利用制限に達した
**解決方法**:

- しばらく待ってから再実行
- 検索頻度を調整する

### エラー: "Invalid search syntax"

**原因**: 検索クエリの構文が正しくない
**解決方法**:

- GitHub 検索構文を確認
- クエリの構文を修正

## ベストプラクティス

- **効率的なクエリ**: 必要な結果を得るための最小限のクエリを使用する
- **結果の絞り込み**: 大量の結果を避けるため、適切なフィルターを使用する
- **定期的な分析**: プロジェクトの健全性を定期的にチェックする
- **トレンド追跡**: 競合他社や業界のトレンドを継続的に監視する
- **セキュリティ監査**: 定期的にセキュリティ関連の検索を実行する
