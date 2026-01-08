# Cursor 統合

Cursor エディタで Claude-Mem を使用し、永続的なメモリ機能をお楽しみください。

## 概要

Claude-Mem は Cursor エディタと統合でき、セッション間で永続的なメモリを提供します。Cursor フックは Claude Code フックと似ていますが、Cursor のワークフローに最適化されています。

## インストール

### 自動インストール

```bash
cd ~/.claude/plugins/marketplaces/thedotmack
npm run cursor:install
```

これにより自動的に以下が実行されます：
- フックスクリプトを Cursor 設定ディレクトリにコピー
- claude-mem フックを使用するように Cursor を設定
- Worker サービスを起動

### 手動インストール

1. `cursor-hooks/` ディレクトリを `~/.cursor/hooks/` にコピー
2. フックを使用するように Cursor 設定を構成
3. Worker サービスを起動

## フックスクリプト

Cursor 統合は以下のフックを提供します：

- **session-init.sh** - セッション初期化
- **user-message.sh** - ユーザーメッセージ処理
- **save-observation.sh** - 観察の保存
- **session-summary.sh** - セッションサマリー
- **context-inject.sh** - コンテキストインジェクション
- **save-file-edit.sh** - ファイル編集の保存

## 機能

- Cursor でのツール使用を自動キャプチャ
- Cursor セッション間での永続的なメモリ
- Claude Code とのデータベース共有（オプション）
- Web ビューアサポート

## 設定

`~/.claude-mem/settings.json` で Cursor 統合を設定します：

```json
{
  "cursor": {
    "enabled": true,
    "hooks_dir": "~/.cursor/hooks",
    "share_database": true
  }
}
```

## 使用方法

インストール後、Cursor は自動的に claude-mem フックを使用します。手動での介入は不要です。

## アンインストール

```bash
npm run cursor:uninstall
```

## ステータス確認

```bash
npm run cursor:status
```

## トラブルシューティング

### フックがトリガーされない

フックファイルが実行可能かどうかを確認してください：

```bash
chmod +x ~/.cursor/hooks/*.sh
```

### Worker が実行されていない

Worker サービスを起動してください：

```bash
npm run worker:start
```

## 次のステップ

- [クイックスタート](/quick-start) - 基本インストール
- [設定リファレンス](/configuration) - 設定オプション
- [トラブルシューティング](/troubleshooting) - よくある質問