# 設定リファレンス

環境変数、設定ファイル、および設定オプションの包括的な説明。

## 設定ファイル

設定は `~/.claude-mem/settings.json` に保存されます(初回実行時にデフォルト設定が自動作成されます)。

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
    "show_token_counts": true,
    "include_user_prompts": true,
    "timeline_format": "chronological"
  }
}
```

## 設定オプション

### AI モデル

```json
{
  "ai_model": "claude-3-5-sonnet-20241022"
}
```

サポートされているモデル:
- `claude-3-5-sonnet-20241022`(推奨)
- `claude-3-opus-20240229`
- `claude-3-haiku-20240307`

### Worker サービス

```json
{
  "worker_port": 37777
}
```

Worker サービスのリスニングポート。変更後は Worker の再起動が必要です。

### データディレクトリ

```json
{
  "data_dir": "~/.claude-mem"
}
```

データベース、ログ、設定の保存場所。

### ログレベル

```json
{
  "log_level": "info"
}
```

利用可能な値:
- `debug` - 詳細なデバッグ情報
- `info` - 一般的な情報(推奨)
- `warn` - 警告情報
- `error` - エラーのみ

### コンテキスト設定

#### 最大観察数

```json
{
  "context": {
    "max_observations": 50
  }
}
```

セッション開始時に注入される最大観察数(デフォルト: 50)。

#### セッション履歴深度

```json
{
  "context": {
    "session_history_depth": 10
  }
}
```

読み込む最近のセッションのサマリー数(デフォルト: 10)。

#### サマリー詳細を表示

```json
{
  "context": {
    "show_summary_details": true
  }
}
```

セッションサマリーの完全な詳細を表示するかどうか(デフォルト: true)。

#### 観察タイプフィルタ

```json
{
  "context": {
    "observation_types": ["decision", "bugfix", "feature"]
  }
}
```

指定されたタイプの観察のみを含めます。省略するとすべてのタイプが含まれます。

#### ファイルごとにグループ化

```json
{
  "context": {
    "group_by_file": true
  }
}
```

コンテキスト内で観察をファイルごとにグループ化(デフォルト: true)。

#### トークン数を表示

```json
{
  "context": {
    "show_token_counts": true
  }
}
```

インデックスで各観察のトークン数を表示(デフォルト: true)。

## 環境変数

### CLAUDE_MEM_DATA_DIR

データディレクトリの場所を上書き:

```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

### ANTHROPIC_API_KEY

Claude Agent SDK 用の API キー:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

## 設定のベストプラクティス

1. **デフォルトから開始**: デフォルト設定を使用し、必要に応じて調整
2. **段階的に調整**: 一度に1つの設定を変更し、効果を観察
3. **設定をバックアップ**: 有効な設定の組み合わせを保存
4. **影響を監視**: トークン使用量とパフォーマンスの変化に注意

## 一般的な設定シナリオ

### シナリオ1: 最小トークン使用

```json
{
  "context": {
    "max_observations": 20,
    "session_history_depth": 3,
    "show_summary_details": false
  }
}
```

### シナリオ2: 最大コンテキスト

```json
{
  "context": {
    "max_observations": 100,
    "session_history_depth": 20,
    "show_summary_details": true
  }
}
```

### シナリオ3: 重要な観察のみ

```json
{
  "context": {
    "observation_types": ["decision", "gotcha", "trade-off"],
    "max_observations": 30
  }
}
```

## 次のステップ

- [コンテキスト設定](/usage/context-configuration) - 設定使用ガイド
- [プログレッシブディスクロージャ](/core-concepts/progressive-disclosure) - コンテキスト戦略の理解