# 開発ガイド

Claude-Mem のビルド、テスト、コントリビューションに関する完全なガイドです。

## 開発環境のセットアップ

### 前提条件

- Node.js 18.0.0 以上
- Bun 1.0.0 以上
- Git

### リポジトリのクローン

```bash
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem
```

### 依存関係のインストール

```bash
npm install
```

### プロジェクトのビルド

```bash
npm run build
```

これにより以下が実行されます:
- TypeScript を JavaScript にコンパイル
- esbuild を使用してフックスクリプトをバンドル
- `dist/` ディレクトリを生成

## プロジェクト構造

```
claude-mem/
├── src/                    # ソースコード
│   ├── hooks/              # ライフサイクルフック
│   ├── services/           # Worker サービス
│   ├── types/              # TypeScript 型定義
│   └── utils/              # ユーティリティ関数
├── plugin/                 # プラグインファイル
│   ├── hooks/              # フック設定
│   ├── scripts/            # Worker スクリプト
│   └── ui/                 # Web ビューアー UI
├── tests/                  # テストファイル
├── docs/                   # ドキュメント
├── scripts/                # ビルドスクリプト
└── dist/                   # コンパイル出力
```

## 開発ワークフロー

### 1. ビルド

```bash
npm run build
```

### 2. プラグインマーケットプレースに同期

```bash
npm run sync-marketplace
```

これによりビルドされたファイルが Claude Code プラグインディレクトリにコピーされます。

### 3. Worker の再起動

```bash
npm run worker:restart
```

### 4. ログの表示

```bash
npm run worker:logs
```

またはリアルタイムで監視:

```bash
npm run worker:tail
```

## テスト

### 全テストの実行

```bash
npm test
```

### 特定のテストの実行

```bash
# SQLite テスト
npm run test:sqlite

# Agent テスト
npm run test:agents

# 検索テスト
npm run test:search

# コンテキストテスト
npm run test:context
```

### テストの作成

テストには Node.js 組み込みのテストランナーを使用します:

```typescript
import { test } from 'node:test';
import assert from 'node:assert';

test('should process observation', async () => {
  const result = await processObservation(data);
  assert.strictEqual(result.type, 'bugfix');
});
```

## デバッグ

### デバッグログの有効化

`settings.json` で設定:

```json
{
  "log_level": "debug"
}
```

### VS Code でのデバッグ

`.vscode/launch.json`:

```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Worker",
  "program": "${workspaceFolder}/plugin/scripts/worker-service.cjs",
  "args": ["start"]
}
```

### フックのデバッグ

フックスクリプトに console.log を追加すると、ログは Claude Code の出力に表示されます。

## コントリビューションガイドライン

### 1. リポジトリのフォーク

GitHub で https://github.com/thedotmack/claude-mem をフォークします

### 2. フィーチャーブランチの作成

```bash
git checkout -b feature/my-new-feature
```

### 3. 変更を加える

- 明確なコードを記述
- テストを追加
- ドキュメントを更新

### 4. 変更のコミット

```bash
git add .
git commit -m "feat: add new feature"
```

[Conventional Commits](https://www.conventionalcommits.org/) 規約に従ってください。

### 5. フォークへのプッシュ

```bash
git push origin feature/my-new-feature
```

### 6. プルリクエストの作成

GitHub でプルリクエストを作成し、変更内容を詳しく説明してください。

## コードスタイル

### TypeScript

- ES2022 構文を使用
- strict モードを有効化
- 意味のある変数名を使用
- JSDoc コメントを追加

### フォーマット

プロジェクトでは prettier を使用します(設定されている場合):

```bash
npm run format
```

## リリースプロセス

### 1. バージョンの更新

```bash
npm version patch  # または minor または major
```

### 2. Changelog の生成

```bash
npm run changelog:generate
```

### 3. タグのプッシュ

```bash
git push && git push --tags
```

### 4. GitHub リリース

GitHub Actions により自動的に作成されます。

## 一般的な開発タスク

### 新しいフックの追加

1. `src/hooks/` に新しいフックファイルを作成
2. `plugin/hooks/hooks.json` に登録
3. ビルドしてテスト

### 新しい API エンドポイントの追加

1. `src/services/` にルートハンドラーを追加
2. Express アプリケーションにルートを登録
3. テストを追加

### 新しい観察タイプの追加

1. `src/types/` で型定義を更新
2. 処理ロジックにタイプ処理を追加
3. ドキュメントを更新

## リソース

- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)
- [Bun ドキュメント](https://bun.sh/docs)
- [TypeScript ハンドブック](https://www.typescriptlang.org/docs/)

## 次のステップ

- [アーキテクチャ概要](/architecture/overview) - システム設計の理解
- [トラブルシューティング](/troubleshooting) - 開発問題の解決
- [設定リファレンス](/configuration) - 設定オプション