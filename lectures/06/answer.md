# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`。一覧には1個表示され、引数 `query` は文字列だった。
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 Versioning overview'})`
- 気づき・疑問：fetchは公開サイトを読みに行くが、サーバー自体はCodespace内でuvxが起動した。一方、AWSの資料検索では既に動いているサーバーのURLに接続し、検索結果の先頭に「Amazon S3 FAQs」が返った。

## 宿題

- 取り組んだレベル：基礎
- やったこと：演習終了時の接続設定を使い、サーバー側に `server.tool()(tools.get_lecture_summary)` を1行追加した。
- 結果：外部サーバーを含む一覧には8個が表示され、用語集には検索と要点取得の2ツールが並んだ。「第2回では何を学びますか？」のtraceは `[tool call]   glossary_get_lecture_summary({'lecture': 2})` だった。「第2回 ファインチューニングとLoRA」の要点が返り、回答にもLoRAを使う演習が反映された。モデル応答は2回、テストは21件すべて成功した。
- 気づき・疑問：クライアントは接続時に公開一覧を取得するため、既存の関数をサーバーに登録するだけで新しい質問に対応できた。一覧への掲載と、モデルが質問に応じてその関数を選んだことは、別々に確認できる。 同じ質問をHTTPでも試すと、127.0.0.1:8000/mcpで待ち受けた用語集サーバーに同じ名前・引数で要点取得を依頼できた。stdioではクライアントが子プロセスを起動し、HTTPでは別プロセスを先に起動してポートを指定した。
