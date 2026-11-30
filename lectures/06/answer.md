# 第6回 解答

## 演習

<!-- [tool call] の行は、実行時のターミナル出力から転記。 -->

- STEP 1 のツールの名前：
  - 第5回までのエージェント：`search_materials`
  - MCPサーバー経由：`glossary_search_glossary`

- STEP 2 の [tool call]：

```text
[tool call] glossary_search_glossary({'query': '3レベル'})
```

- STEP 3 の [tool call]：

```text
[tool call] fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
```

- STEP 4 の [tool call]：

```text
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview'})
```

- 気づき・疑問：

  エージェントに直接登録したツールも、MCPサーバーから取得したツールも、名前・説明文・引数という形で情報が表示されていた。ツールの説明文には、機能だけでなく、どのような場面で使うかという指示も含まれていた。

  STEP 2では、用語集の検索結果が返り、モデル応答が2回になった。ツールの呼び出しを要求する応答と、検索結果を受けて回答する応答があることを確認できた。

  STEP 3・4では、エージェント本体のコードを変更せず、設定ファイルへの追加で利用できるツールが増えた。glossaryとfetchは自分のDocker内で起動し、AWSのサーバーにはURLで接続するという違いがあった。

  STEP 4では、日本語と英語の検索語でAWSの資料を検索していた。最終回答だけでなく実行記録を見ることで、どのツールに何を渡し、何が返ったかを確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：

  比較対象にCodexを選び、公式ドキュメントと[演習の設定ファイル](../../app/mcp_servers.json)、[設定を読み込むコード](../../app/mcp_agent.py)を確認した。設定場所、コマンド起動、URL接続、適用範囲を比較し、追加で認証やツールの管理機能の違いを調べた。今回は資料とコードによる比較であり、CodexへのMCPサーバー登録や接続テストは実施していない。

- 確認日：2026年11月30日
- 公式資料：

  - [OpenAI：Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) — 「Connect Codex to an MCP server」「Configure with config.toml」の「STDIO servers」「Streamable HTTP servers」「Other configuration options」を確認。
  - [OpenAI：Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) — ユーザー設定とプロジェクト設定の場所、読み込み条件、優先順位を確認。

- 結果：

| 比較項目 | 今回の演習 | Codex |
|---|---|---|
| 設定ファイルと形式 | 講義プロジェクト内の `app/mcp_servers.json`。JSON形式 | ユーザー共通の `~/.codex/config.toml`、またはプロジェクト内の `.codex/config.toml`。TOML形式 |
| サーバーの登録方法 | `mcpServers` の中にサーバー名をキーとして記述 | `[mcp_servers.サーバー名]` という設定のまとまりを作る |
| コマンドで起動 | `command` と `args` を指定 | 同じく `command` と `args` を指定。STDIOで通信する |
| URLで接続 | `url` を指定 | 同じく `url` を指定。Streamable HTTPで通信する |
| 設定の適用範囲 | 自作のPythonエージェントが、コードと同じフォルダにある設定ファイルを読む | ユーザー共通設定とプロジェクト設定を使い分けられる。プロジェクト設定は信頼済みの場合に読み込まれ、同じ設定項目ではユーザー共通設定より優先される |

コマンド起動の例として、演習のfetch設定は次の形になる。比較のためfetchだけを抜き出した。

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"]
    }
  }
}
```

Codexでは、同じ起動内容を次のように記述する。

```toml
[mcp_servers.fetch]
command = "uvx"
args = ["mcp-server-fetch==2026.11.11", "--no-readability-js"]
```

URL接続の例として、演習のAWS設定は次の形になる。

```json
{
  "mcpServers": {
    "aws": {
      "url": "https://knowledge-mcp.global.api.aws"
    }
  }
}
```

Codexでは、次のように記述する。

```toml
[mcp_servers.aws]
url = "https://knowledge-mcp.global.api.aws"
```

JSONではキーと値を `:` で結び、CodexのTOMLでは `=` で結ぶ。JSONの `mcpServers` とCodexの `mcp_servers` は表記が異なる。コマンド起動ではプログラムを起動し、URL接続では稼働中のMCPサーバーにネットワーク経由で接続する。

Codexには、次の追加設定もある。

| 機能 | Codexの設定・操作 | 今回の演習コードとの違い |
|---|---|---|
| 起動する作業フォルダ | `cwd` | 演習コードは設定から作業フォルダを指定する処理を持たない |
| リモートサーバーの認証 | `bearer_token_env_var`、OAuth対応サーバーへの `codex mcp login` など | 演習コードのURL接続部分は、設定から認証情報を渡す処理を持たない |
| サーバーの一時的な無効化 | `enabled = false` | 演習コードは `enabled` を読み取らない |
| 利用するツールの制限 | `enabled_tools`、`disabled_tools` | 演習コードはこれらの項目を使ったツールの選別を行わない |
| 待ち時間の指定 | `startup_timeout_sec`、`tool_timeout_sec` | 演習コードは設定からこれらの待ち時間を指定する処理を持たない |

- 気づき・疑問：

  同じMCPサーバーでも、クライアントごとに設定ファイルの場所や書式が異なる。演習のJSONを書き換えてもCodexには自動的に登録されない。一方、起動コマンドや接続先URLは共通に使えるため、サーバーとクライアントを分けて理解できた。

  ユーザー共通の設定は複数のプロジェクトで使うサーバーに、プロジェクト限定の設定は講義固有の用語集などに向いている。ユーザー共通とは、同じユーザー・同じ環境での共通設定であり、別のPCにも自動的に共有されるという意味ではない。

  演習のコマンドはDockerのDev Container内で動いていた。Mac上のCodexから同じコマンドを起動する場合は、Mac側にも実行コマンドや依存関係が必要になる。また、講義のPythonモジュールを起動するときは、作業フォルダも確認する必要がある。

  認証やツールの制限などの違いは、JSONとTOMLそのものの機能差ではなく、設定を読み込むクライアントの実装の違いである。Codex用の項目を演習のJSONに追加するだけでは、同じ機能は使えない。
