# Amazon Bedrock AgentCore MyFirstAgent

このプロジェクトは `agentcore create --template basic` CLIツールによって生成されたAIエージェントプロジェクトです。

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/r3-yamauchi/AgentCoreMyFirstAgent)

## プロジェクト概要

AWS Bedrock AgentCoreを使用したAIエージェントで、以下の機能を持っています：

- **Strandsフレームワーク**: エージェントの基盤として使用
- **AWS Bedrock**: モデルプロバイダーとして使用
- **コード実行機能**: AgentCoreCodeInterpreterによるPythonコード実行
- **MCP統合**: Model Context Protocol対応のツール統合
- **カスタムツール**: 数値計算などの独自ツール

## プロジェクト構造

```
MyFirstAgent/
├── src/                          # メインソースコード
│   ├── main.py                   # エージェントのエントリーポイント
│   ├── mcp_client/               # MCPクライアント実装
│   └── model/                    # モデルプロバイダー設定
├── test/                         # テストファイル
├── .bedrock_agentcore.yaml       # AgentCore設定ファイル
└── pyproject.toml               # プロジェクト依存関係
```

### src/ディレクトリ

- **`src/main.py`**: アプリケーションのメインエントリーポイント。AgentCore SDK の `@app.entrypoint` デコレーターを使用して、選択したエージェントフレームワークSDKを実行するStarlette ASGIアプリを定義
- **`src/mcp_client/client.py`**: 選択したエージェントフレームワークSDKのライブラリを使用したMCPクライアントの実装
- **`src/model/load.py`**: 選択したモデルプロバイダーのインスタンス化

### test/ディレクトリ

デフォルトではテストは定義されていません。独自のpytestテストをここに追加してください。

## ローカル開発

インストールが成功していれば、依存関係がインストールされた仮想環境が既に作成されています。

### 開発環境の準備

```bash
# プロジェクトディレクトリに移動
cd MyFirstAgent

# 仮想環境をアクティベート
source .venv/bin/activate
```

### 開発サーバーの起動

```bash
# ローカル開発サーバーを起動（0.0.0.0:8080で起動）
agentcore dev
```

### エージェントのテスト

新しいターミナルで以下のコマンドを実行してエージェントをテストできます：

```bash
# 開発サーバーに対してリクエストを送信
agentcore invoke --dev "何ができますか？"

# 数値計算のテスト
agentcore invoke --dev "5と3を足してください"

# コード実行のテスト
agentcore invoke --dev "Pythonで1から10までの合計を計算してください"
```

## デプロイメント

### 設定のカスタマイズ（オプション）

プロジェクトをカスタマイズしたい場合は、デプロイ前に以下を実行：

```bash
agentcore configure
```

### AWSへのデプロイ

```bash
# AWS認証情報を設定後、AgentCoreにデプロイ
agentcore deploy

# デプロイされたエージェントを呼び出し
agentcore invoke "こんにちは"

# デプロイ状況の確認
agentcore status

# セッション停止（リソース節約）
agentcore stop-session

# リソースの削除（開発完了時）
agentcore destroy --dry-run  # 削除内容の確認
agentcore destroy            # 実際の削除
```

## 主な機能

1. **自然言語処理**: 日本語・英語での対話が可能
2. **コード実行**: Pythonコードの動的実行と結果表示
3. **数値計算**: カスタムツールによる基本的な算術演算
4. **MCP統合**: 外部ツールとの連携機能
5. **セッション管理**: 会話の継続性を保持

## 開発のヒント

- コードを変更すると開発サーバーが自動的にリロードされます
- `agentcore invoke --dev` でローカルテストを頻繁に実行しましょう
- エラーが発生した場合は、開発サーバーのログを確認してください
- メモリ機能を追加する場合は、まず `mode: NO_MEMORY` でデプロイしてから統合してください