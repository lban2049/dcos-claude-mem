# アーキテクチャ設計

Claude-Mem はモジュラーアーキテクチャを採用し、ライフサイクルフック、Worker サービス、データベース、検索システムで構成されています。

<!-- afs:image id="architecture-overview" key="claude-mem-arch" desc="Claude-Mem システムアーキテクチャ図、ライフサイクルフック、Worker サービス、SQLite データベース、Chroma ベクトルデータベース、Web ビューアー間の関係とデータフローを示す" -->

## コアコンポーネント

### ライフサイクルフック

4 つのライフサイクルフックが Claude Code のセッション管理と統合されています:

1. **SessionStart** - セッション開始時にコンテキストを注入
2. **UserPromptSubmit** - ユーザープロンプトを保存
3. **PostToolUse** - ツール使用の観察をキャプチャ
4. **Stop** - セッション終了時にサマリーを生成

詳細は [ライフサイクルフック](/architecture/hooks) を参照してください。

### Worker サービス

HTTP API サービスはポート 37777 で動作し、Bun によって管理されます。提供する機能:

- REST API エンドポイント
- Web ビューアーインターフェース
- 観察の処理と分類
- セッションサマリーの生成

詳細は [Worker サービス](/architecture/worker-service) を参照してください。

### SQLite データベース

永続化ストレージには SQLite を使用し、以下をサポートします:

- セッション、観察、サマリーの保存
- FTS5 全文検索
- 効率的なインデックスとクエリ

詳細は [データベース設計](/architecture/database) を参照してください。

### Chroma ベクトルデータベース

ハイブリッド検索システムは以下を組み合わせます:

- セマンティック検索(ベクトル埋め込み)
- キーワード検索(FTS5)
- インテリジェントなコンテキスト検索

詳細は [検索アーキテクチャ](/architecture/search) を参照してください。

## データフロー

<!-- afs:image id="data-flow-diagram" key="data-flow" desc="データフロー図、ツール使用のキャプチャ、観察の保存、処理と抽出、検索インデックス、コンテキスト注入までの完全なデータフローを示す" -->

1. **キャプチャ**: PostToolUse フックがツール使用をキャプチャ
2. **保存**: 観察を SQLite データベースに保存
3. **処理**: Worker サービスがセマンティック情報を抽出
4. **インデックス**: FTS5 とベクトルインデックスを更新
5. **検索**: SessionStart フックがクエリを実行しコンテキストを注入

## 設計原則

- **段階的な開示**: まずインデックスを表示し、必要に応じて詳細を取得
- **トークン効率**: コンテキスト消費を最小化
- **自律的な意思決定**: Agent が検索を制御
- **モジュール性**: コンポーネントは独立し交換可能
- **拡張性**: プラグインと拡張をサポート

## 次のステップ

- [システム概要](/architecture/overview) - 詳細なコンポーネント説明
- [アーキテクチャの進化](/architecture/evolution) - v3 から v5 への変遷
- [ライフサイクルフック](/architecture/hooks) - フックメカニズムの詳細
- [Worker サービス](/architecture/worker-service) - Worker 実装の詳細
- [データベース設計](/architecture/database) - データベーススキーマ
- [検索アーキテクチャ](/architecture/search) - 検索システムの実装