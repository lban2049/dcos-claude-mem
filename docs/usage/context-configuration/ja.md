# コンテキスト設定

11の設定項目でコンテキスト注入動作を細かく制御できます。

## 設定ファイルの場所

設定は `~/.claude-mem/settings.json` に保存されます(初回実行時にデフォルト設定が自動作成されます)。

## コンテキスト注入設定

### 観測値の制限

```json
{
  "context": {
    "max_observations": 50
  }
}
```

セッション開始時に注入される最大観測値数を制御します。

### セッション履歴の深さ

```json
{
  "context": {
    "session_history_depth": 10
  }
}
```

読み込まれる最近のセッション要約の数を制御します。

### 要約の表示

```json
{
  "context": {
    "show_summary_details": true
  }
}
```

セッション要約の完全な詳細を表示するかどうかを制御します。

## 完全な設定例

```json
{
  "ai_model": "claude-3-5-sonnet-20241022",
  "worker_port": 37777,
  "data_dir": "~/.claude-mem",
  "log_level": "info",
  "context": {
    "max_observations": 50,
    "session_history_depth": 10,
    "show_summary_details": true,
    "observation_types": ["decision", "bugfix", "feature", "discovery"],
    "group_by_file": true,
    "show_token_counts": true
  }
}
```

## 利用可能な設定

- `ai_model` - 処理に使用するAIモデル
- `worker_port` - Workerサービスポート(デフォルト: 37777)
- `data_dir` - データ保存ディレクトリ
- `log_level` - ログレベル(debug、info、warn、error)
- `context.max_observations` - 最大観測値数
- `context.session_history_depth` - セッション履歴の深さ
- `context.show_summary_details` - 要約詳細の表示
- `context.observation_types` - 含める観測値のタイプ
- `context.group_by_file` - ファイルごとに観測値をグループ化
- `context.show_token_counts` - トークン数の表示

## 次のステップ

- [設定リファレンス](/configuration) - 完全な設定ドキュメント
- [段階的開示](/core-concepts/progressive-disclosure) - コンテキスト戦略の理解