# deploy

PR マージ後に main を取得し、ビルド・サービス再起動・動作確認を行う。

## 引数（任意）

- `$ARGUMENTS`: 削除するブランチ名（例: `sync/upstream-20260617`）。指定された場合、デプロイ後にローカル・リモートブランチを削除する。

## 手順

以下を順番に実行してください：

### 1. main を最新化

```bash
git checkout main
git pull github main
```

- **注意**: `origin`（exe.dev プロキシ）ではなく `github`（直接 GitHub）を使うこと。

### 2. 依存関係とビルド

```bash
yarn install
yarn build:packages
yarn build
```

- `yarn build:packages` は **省略不可**。upstream sync で新パッケージが追加されると `packages/*/dist/` が空になり、`srv.service` 起動時に import エラーが発生する。
- 各コマンドがエラーなく完了したことを確認してから次に進む。

### 3. サービス再起動

```bash
sudo systemctl restart srv.service
```

### 4. 動作確認

1. `systemctl status srv.service` でサービスが `active (running)` であることを確認
2. `journalctl -u srv.service -n 30 --no-pager` で起動ログにエラーがないことを確認
3. 問題があればログの内容をユーザーに報告して指示を仰ぐ

### 5. ブランチ削除（引数が指定された場合のみ）

`$ARGUMENTS` にブランチ名が指定されている場合：

1. `git branch -d <ブランチ名>` でローカルブランチを削除
2. `git push github --delete <ブランチ名>` でリモートブランチを削除
   - 「already deleted」エラーは無視してよい（GitHub が PR マージ時に自動削除済みの場合）

ブランチ名が未指定の場合はこのステップをスキップする。

### 6. 完了報告

デプロイ結果をユーザーに報告する：
- ビルド成功 / 失敗
- サービス状態（running / failed）
- ブランチ削除の結果（該当する場合）
