# Worker サービス

Worker サービスは Claude-Mem のバックグラウンド処理エンジンであり、HTTP API、観察処理、セッションサマリー生成を提供します。

## 主要機能

### HTTP API

Worker サービスはポート 37777 で動作し、以下を提供します:

- REST API エンドポイント(10 個の検索エンドポイント)
- Web ビューアインターフェース
- SSE リアルタイム更新
- MCP ツール統合

### 観察処理

ツール使用の観察を処理します:

1. データベースから生の観察を読み取る
2. Claude Agent SDK を通じて処理
3. タイトル、ナラティブ、事実、概念を抽出
4. 観察タイプを分類
5. データベースを更新

### セッションサマリー

セッションサマリーを生成します:

1. セッション内のすべての観察を集約
2. リクエスト、調査、学習、完了を抽出
3. 次のアクションを識別
4. 将来の使用のためにサマリーを保存

## 技術実装

### Bun プロセス管理

- PM2 の代わりにネイティブ Bun を使用
- PID ファイル: `~/.claude-mem/.worker.pid`
- ポートファイル: `~/.claude-mem/.worker.port`
- 自動再起動とヘルスチェック

### Express.js サーバー

```typescript
const app = express();
app.listen(37777);
```

ルート:
- `/api/observations` - 観察クエリ
- `/api/sessions` - セッションクエリ
- `/api/search/*` - 検索エンドポイント
- `/` - Web ビューア

### Claude Agent SDK

`@anthropic-ai/claude-agent-sdk` を使用して AI タスクを処理します:

```typescript
const response = await agent.process({
  prompt: extractionPrompt,
  context: observation
});
```

## API エンドポイント

### 検索エンドポイント

- `POST /api/search/observations` - 観察を検索
- `POST /api/search/sessions` - セッションを検索
- `POST /api/search/timeline` - タイムラインクエリ
- `POST /api/search/files` - ファイルで検索

### データエンドポイント

- `GET /api/observations` - 観察リストを取得
- `GET /api/observation/:id` - 単一の観察を取得
- `GET /api/sessions` - セッションリストを取得
- `GET /api/session/:id` - セッション詳細を取得

## Worker 管理

### 起動

```bash
npm run worker:start
```

または自動起動(SessionStart フック)

### 停止

```bash
npm run worker:stop
```

### 再起動

```bash
npm run worker:restart
```

### ステータス

```bash
npm run worker:status
```

## ログ

ログは `~/.claude-mem/logs/` に保存されます:

```
worker-2025-01-08.log
```

ログを表示:

```bash
npm run worker:logs
```

リアルタイム監視:

```bash
npm run worker:tail
```

## 次のステップ

- [データベース設計](/architecture/database) - データストレージについて学ぶ
- [検索アーキテクチャ](/architecture/search) - 検索実装の詳細
- [システム概要](/architecture/overview) - 完全なアーキテクチャビュー