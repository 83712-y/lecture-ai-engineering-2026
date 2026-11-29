# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}) / aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service'})
- 気づき・疑問：エージェント本体のコードを変えずに app/mcp_servers.json だけでツールを1個から7個へ増やせたのが便利だった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の1行を追加し、ツール一覧の確認、`--trace` 付きでの質問実行、`pytest` を実行した。
- 結果：- `git status` で変更ファイルが `app/mcp_server.py` のみであることを確認した。
   `--list-tools` でモデルに見えているツールに`glossary_get_lecture_summary` が追加された。
  - `uv run pytest -q` で `21 passed in 4.47s` となり、すべてのテストが通った。
- 気づき・疑問：サーバー側を1行追加するだけでエージェント側のコードや設定を変えずに新ツールが認識・利用されることを確認できた。運用時にサーバー側とクライアント側でどのようにバージョンなどを管理するのかが気になった。

