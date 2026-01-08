# ライフサイクルフック

Claude-Mem は 4 つのライフサイクルフックを使用して、Claude Code のセッション管理とシームレスに統合されています。

## フック概要

### 1. SessionStart

**トリガータイミング**:セッション開始時

**機能**:
- Worker サービスの起動(必要に応じて)
- データベースから最近の観察を取得
- コンテキストをフォーマットして Claude に注入
- プログレッシブディスクロージャーインデックスの表示

**出力例**:
```markdown
### 最近観察

| ID | 時間 | T | 標題 | Token |
|----|------|---|-------|--------|
| #123 | 2:00 PM | 🔴 | Hook 超時問題 | ~150 |
| #124 | 2:05 PM | 🟡 | 修復 Worker 啓動 | ~200 |
```

### 2. UserPromptSubmit

**トリガータイミング**:ユーザーがプロンプトを送信した時

**機能**:
- データベースに新しいセッションを作成
- ユーザーの元のプロンプトを保存
- セッションメタデータ(タイムスタンプ、プロジェクト)を記録

### 3. PostToolUse

**トリガータイミング**:Claude がツールを使用した後

**機能**:
- ツール名とパラメータをキャプチャ
- ツール出力をキャプチャ
- `<private>` タグ内のコンテンツをフィルタリング
- 観察を処理キューに追加

**キャプチャされるツール**:
- Read, Write, Edit
- Bash, Glob, Grep
- すべての Claude Code ツール

### 4. Stop

**トリガータイミング**:Claude が応答を完了した時

**機能**:
- セッションサマリーを生成
- 重要な学習と決定を抽出
- データベースを更新
- 次回セッション用に準備

## フック実装

すべてのフックは TypeScript スクリプトで、JavaScript にコンパイルされ、esbuild によってバンドルされます。

### データフロー

<!-- afs:image id="hooks-data-flow" key="hooks-flow" desc="フックデータフロー図、Claude Code からフックスクリプト、データベース、Worker サービスへのデータフローを示す" -->

```
Claude Code
    ↓ (stdin/stdout)
フックスクリプト
    ↓ (SQL)
SQLite データベース
    ↓ (HTTP)
Worker サービス
    ↓ (Claude Agent SDK)
AI 処理
    ↓ (SQL)
データベース更新
```

## フック設定

フックは `plugin/hooks/hooks.json` で設定されます:

```json
{
  "hooks": [
    {
      "name": "SessionStart",
      "script": "dist/hooks/context-hook.js"
    },
    {
      "name": "UserPromptSubmit",
      "script": "dist/hooks/user-prompt-hook.js"
    },
    {
      "name": "PostToolUse",
      "script": "dist/hooks/post-tool-use-hook.js"
    },
    {
      "name": "Stop",
      "script": "dist/hooks/stop-hook.js"
    }
  ]
}
```

## ベストプラクティス

1. **フック実行時間の最小化**:迅速な応答、ブロッキングを回避
2. **エラー処理**:適切に失敗し、Claude Code に影響を与えない
3. **ログ記録**:デバッグ用の詳細なログ
4. **データベースロック**:並行アクセスを適切に処理

## 次のステップ

- [Worker サービス](/architecture/worker-service) - バックグラウンド処理について学ぶ
- [データベース設計](/architecture/database) - データストレージ構造
- [システム概要](/architecture/overview) - 完全なアーキテクチャビュー