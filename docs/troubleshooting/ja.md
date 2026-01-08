# トラブルシューティング

よくある問題の診断と解決方法。

## よくある問題

### Worker サービスが実行されていない

**症状**: コンテキストが注入されない、検索が機能しない

**診断**:

```bash
npm run worker:status
```

**解決方法**:

```bash
# Worker を起動
npm run worker:start

# または再起動
npm run worker:restart
```

### フックがトリガーされない

**症状**: オブザベーションがキャプチャされない

**診断**:

フック設定を確認:

```bash
cat plugin/hooks/hooks.json
```

**解決方法**:

1. フックファイルが `dist/hooks/` に存在することを確認
2. 再ビルド: `npm run build`
3. プラグインマーケットプレースに同期: `npm run sync-marketplace`

### データベースロックエラー

**症状**: `database is locked` エラー

**診断**:

```bash
# 複数の Worker インスタンスが存在するか確認
ps aux | grep worker-service
```

**解決方法**:

```bash
# すべての Worker を停止
npm run worker:stop

# 数秒待機
sleep 3

# 再起動
npm run worker:start
```

### コンテキストが古い

**症状**: 最新ではなく古いコンテキストが表示される

**診断**:

最近のオブザベーションを確認:

```bash
sqlite3 ~/.claude-mem/claude-mem.db "SELECT * FROM observations ORDER BY timestamp DESC LIMIT 5;"
```

**解決方法**:

1. Stop フックが正常にトリガーされることを確認
2. Worker ログを確認: `npm run worker:logs`
3. 必要に応じてサマリー生成を手動でトリガー

### Web ビューアーにアクセスできない

**症状**: http://localhost:37777 が開けない

**診断**:

```bash
# ポートが使用されているか確認
lsof -i :37777
```

**解決方法**:

1. Worker が実行されていることを確認
2. ファイアウォール設定を確認
3. ポートの変更を試す(`settings.json` で設定)

### 高いメモリ使用量

**症状**: Worker が大量のメモリを消費

**診断**:

```bash
# データベースサイズを確認
du -h ~/.claude-mem/claude-mem.db

# プロセスメモリを確認
ps aux | grep worker-service
```

**解決方法**:

1. 古いデータをクリーンアップ:
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "DELETE FROM observations WHERE timestamp < strftime('%s', 'now', '-30 days');"
   ```

2. データベースを VACUUM:
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "VACUUM;"
   ```

3. Worker を再起動:
   ```bash
   npm run worker:restart
   ```

### 検索結果が返されない

**症状**: MCP 検索ツールが空の結果を返す

**診断**:

```bash
# オブザベーション数を確認
sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations;"

# FTS5 インデックスを確認
sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations_fts;"
```

**解決方法**:

1. FTS5 インデックスを再構築:
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "INSERT INTO observations_fts(observations_fts) VALUES('rebuild');"
   ```

2. 検索クエリを検証: クエリ構文が正しいことを確認

### Windows 固有の問題

**症状**: Windows でフックが失敗する

**診断**:

ログファイルを確認: `%USERPROFILE%\.claude-mem\logs\`

**解決方法**:

1. Windows 互換パスを使用していることを確認
2. Bash スクリプトではなく PowerShell スクリプトを使用
3. ファイルアクセス権限を確認

## デバッグツール

### ログの確認

```bash
# 最新 50 行
npm run worker:logs

# リアルタイム監視
npm run worker:tail

# 特定の日付
tail -f ~/.claude-mem/logs/worker-2025-01-08.log
```

### データベースの確認

```bash
# データベースを開く
sqlite3 ~/.claude-mem/claude-mem.db

# セッションをクエリ
SELECT * FROM sessions ORDER BY started_at DESC LIMIT 10;

# オブザベーションをクエリ
SELECT * FROM observations ORDER BY timestamp DESC LIMIT 10;
```

### フックのテスト

フックを手動でトリガーしてテスト:

```bash
# コンテキストフックをテスト
node dist/hooks/context-hook.js
```

## バグの報告

問題が解決しない場合は、自動バグレポートツールを使用:

```bash
cd ~/.claude/plugins/marketplaces/thedotmack
npm run bug-report
```

これにより、以下の内容を含む包括的なレポートが生成されます:
- システム情報
- Claude-Mem バージョン
- Worker ステータス
- 最近のログ
- データベース統計

GitHub でレポートを提出: https://github.com/thedotmack/claude-mem/issues

## ヘルプを得る

- **GitHub Issues**: https://github.com/thedotmack/claude-mem/issues
- **ドキュメント**: https://docs.claude-mem.ai
- **Discord**: (利用可能な場合)

## 次のステップ

- [設定リファレンス](/configuration) - 設定を調整
- [開発ガイド](/development) - 詳細なデバッグ
- [アーキテクチャ概要](/architecture/overview) - システムを理解