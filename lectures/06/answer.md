# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})
  - aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問：質問の内容に応じて使う MCP ツールが変わる。AWS の検索では、最初の検索の後に英語の検索語で再度検索していた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：OpenAIのCodex公式ドキュメントでMCPサーバーの設定方法を調べ、演習の `app/mcp_servers.json` と比べた。
- 結果：
  - 設定場所：通常は `~/.codex/config.toml`。プロジェクトごとに設定する場合は `.codex/config.toml`（信頼済みプロジェクトのみ）。
  - コマンドで起動する場合：`[mcp_servers.glossary]` のようなテーブルに `command = "uv"` と `args = ["run", "python", "-m", "app.mcp_server"]` を書く。
  - URLで接続する場合：`[mcp_servers.aws]` のようなテーブルに `url = "https://knowledge-mcp.global.api.aws"` を書く。
  - 有効範囲：ユーザー設定はすべてのプロジェクトで使え、プロジェクト設定はそのプロジェクト用。Codexのデスクトップアプリ、CLI、IDE拡張で設定が共有される。
  - 演習の `app/mcp_servers.json` は `mcpServers` 配下にJSONで設定するが、Codexは `config.toml` に `[mcp_servers.<サーバー名>]` の形式で設定する。どちらも、コマンド起動には `command` / `args`、URL接続には `url` を使う。
  - 参照：OpenAI Codex公式ドキュメント「Model Context Protocol」 https://developers.openai.com/codex/mcp
- 気づき・疑問：接続先や起動コマンドの考え方は演習と共通だが、設定ファイルの形式と置き場所が異なる。Codexではユーザー全体の設定と、信頼済みプロジェクトだけに適用する設定を選べる。
