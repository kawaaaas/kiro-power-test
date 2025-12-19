# リポジトリ管理

このガイドでは、GitHub リポジトリの作成、設定、ファイル操作に関するワークフローを説明します。

## ユースケース

### 1. 新規リポジトリの作成

**目標**: 新しい GitHub リポジトリを作成し、初期設定を行う

**手順**:

1. **リポジトリを作成**

   ```
   create_repository ツールを使用
   - name: "my-new-project"
   - description: "プロジェクトの説明"
   - private: false (公開) または true (プライベート)
   - auto_init: true (README.mdを自動作成)
   ```

2. **初期ファイルを追加**

   ```
   create_or_update_file ツールを使用
   - path: "README.md"
   - content: "# プロジェクト名\n\n説明文"
   - message: "Initial commit"
   ```

3. **ライセンスファイルを追加**
   ```
   create_or_update_file ツールを使用
   - path: "LICENSE"
   - content: "ライセンステキスト"
   - message: "Add license"
   ```

**完全な例**:

```
ユーザー: 「my-awesome-app」という名前の新しいパブリックリポジトリを作成して、README.mdとMITライセンスを追加してください

エージェント手順:
1. create_repository で新規リポジトリ作成
2. create_or_update_file でREADME.md作成
3. create_or_update_file でLICENSE作成
```

### 2. リポジトリのフォーク

**目標**: 既存のリポジトリをフォークして、自分のアカウントにコピーする

**手順**:

1. **リポジトリをフォーク**

   ```
   fork_repository ツールを使用
   - owner: "元のオーナー名"
   - repo: "リポジトリ名"
   ```

2. **フォークしたリポジトリを確認**
   ```
   get_repository ツールを使用
   - owner: "自分のユーザー名"
   - repo: "リポジトリ名"
   ```

### 3. ファイルの作成・更新

**目標**: リポジトリ内のファイルを作成または更新する

**手順**:

1. **単一ファイルの作成・更新**

   ```
   create_or_update_file ツールを使用
   - path: "src/index.js"
   - content: "ファイルの内容"
   - message: "コミットメッセージ"
   - branch: "main" (オプション)
   ```

2. **複数ファイルの一括更新**
   ```
   push_files ツールを使用
   - files: [
       {"path": "file1.js", "content": "内容1"},
       {"path": "file2.js", "content": "内容2"}
     ]
   - message: "複数ファイルを更新"
   - branch: "main"
   ```

### 4. ファイル内容の取得

**目標**: リポジトリ内のファイル内容を読み取る

**手順**:

1. **ファイル内容を取得**

   ```
   get_file_contents ツールを使用
   - owner: "オーナー名"
   - repo: "リポジトリ名"
   - path: "src/index.js"
   - branch: "main" (オプション)
   ```

2. **ディレクトリ構造を取得**
   ```
   get_file_contents ツールを使用
   - path: "src/" (ディレクトリパス)
   ```

### 5. リポジトリ情報の取得

**目標**: リポジトリの詳細情報を確認する

**手順**:

1. **リポジトリ情報を取得**

   ```
   get_repository ツールを使用
   - owner: "オーナー名"
   - repo: "リポジトリ名"
   ```

   取得できる情報:

   - スター数
   - フォーク数
   - 説明
   - デフォルトブランチ
   - 作成日時
   - 最終更新日時

## よくあるエラー

### エラー: "Repository already exists"

**原因**: 同じ名前のリポジトリが既に存在する
**解決方法**: 別の名前を使用するか、既存のリポジトリを削除する

### エラー: "Not Found"

**原因**: リポジトリが存在しないか、アクセス権限がない
**解決方法**:

- リポジトリ名（owner/repo）を正確に指定
- プライベートリポジトリの場合、アクセス権限を確認

### エラー: "Invalid file path"

**原因**: ファイルパスの形式が正しくない
**解決方法**:

- パスの先頭に"/"を付けない
- 正しい形式: "src/index.js"
- 誤った形式: "/src/index.js"

## ベストプラクティス

- **明確なコミットメッセージ**: 変更内容が分かりやすいメッセージを使用する
- **適切なブランチ**: 重要な変更は専用ブランチで行う
- **README.md の充実**: プロジェクトの目的と使い方を明確に記載する
- **ライセンスの明示**: オープンソースプロジェクトには適切なライセンスを設定する
