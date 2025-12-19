---
name: "github-management"
displayName: "GitHub Management"
description: "GitHubリポジトリ、イシュー、プルリクエストの包括的な管理と開発プロセスの自動化を支援します。リポジトリ作成からコードレビューまでの全ワークフローをカバーします。"
keywords:
  ["github", "repository", "issue", "pull-request", "development", "automation"]
author: "kiro"
---

# GitHub Management

## 概要

この Power は、GitHub を使用した開発プロセス全体を自動化・効率化するための包括的なツールセットを提供します。各ユースケースは独立して実行でき、必要な機能のみを効率的に利用できます。

## 利用可能な Steering ファイル

各ユースケースに特化したワークフローガイドを提供しています：

- **repository-management** - リポジトリの作成、フォーク、設定、ファイル操作
- **issue-management** - イシューの作成、更新、検索、ラベル管理
- **pull-request-workflow** - プルリクエストの作成、レビュー、マージプロセス
- **branch-operations** - ブランチの作成、管理、コミット操作
- **search-and-analysis** - リポジトリ検索、コード分析、統計情報取得

必要なワークフローに応じて、`readSteering`アクションで特定のガイドを読み込んでください。

## オンボーディング

### 前提条件

- GitHub アカウント
- GitHub Personal Access Token（Classic）
- インターネット接続

### 設定

**1. GitHub トークンの取得**

1. GitHub.com にログイン
2. Settings → Developer settings → Personal access tokens → Tokens (classic)
3. "Generate new token (classic)"をクリック
4. 必要な権限を選択：
   - `repo` - リポジトリへのフルアクセス
   - `issues` - イシューの読み書き
   - `pull_requests` - プルリクエストの読み書き
   - `user` - ユーザー情報の読み取り
5. トークンを生成してコピー

**2. 環境変数の設定**

```bash
# 一時的な設定
export GITHUB_TOKEN="your_github_token_here"

# 永続的な設定（推奨）
echo 'export GITHUB_TOKEN="your_github_token_here"' >> ~/.zshrc
source ~/.zshrc
```

**3. 設定の確認**

Kiro を再起動して、GitHub MCP サーバーが正常に接続されることを確認してください。

## トラブルシューティング

### MCP サーバー接続の問題

**問題**: MCP サーバーが起動しない、または接続できない
**解決方法**:

1. GitHub トークンが正しく設定されているか確認: `echo $GITHUB_TOKEN`
2. トークンの権限を確認（repo、issues、pull_requests）
3. Kiro を再起動

### 認証エラー

**エラー**: "Authentication failed"
**解決方法**:

1. トークンの有効期限を確認
2. 必要な権限が付与されているか確認
3. 新しいトークンを生成して再設定

### レート制限エラー

**エラー**: "Rate limit exceeded"
**解決方法**:

1. しばらく待ってから再実行
2. 大量の操作を行う場合は間隔を空ける

## ベストプラクティス

- **セキュリティ**: GitHub トークンは安全に管理し、必要最小限の権限のみ付与する
- **効率性**: 必要なワークフローの steering ファイルのみを読み込んでコンテキストを最小化する
- **組織化**: 適切なラベルとマイルストーンを使用してイシューとプルリクエストを整理する

## 設定

**環境変数**:

- `GITHUB_TOKEN`: GitHub Personal Access Token（必須）

**MCP サーバー情報**:

- **パッケージ**: `@modelcontextprotocol/server-github`
- **サーバー名**: github

---

**GitHub MCP Server**: `@modelcontextprotocol/server-github`
**インストール**: `npx -y @modelcontextprotocol/server-github`
