# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：MCPサーバーを活用することで、エージェントがより適切な回答を生成することができることがわかった。思っていたよりも簡単に外部のMCPサーバーを使うことができることに驚いた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎に取り組んだ
- やったこと：app/mcp_server.pyを変更し、glossary_get_lecture_summaryもツールとして使える状態にした。
- 結果：エージェント側を変えずに、一覧にglossary_get_lecture_summaryが増えたことを確認できた。「第2回では何を学びますか？」と質問したとき、glossary_get_lecture_summaryが呼ばれることが確認できた。テストがすべて通ることを確認できた。
- 気づき・疑問：なぜ、エージェント側のコードを変えずにmcp_server.pyを変更するだけでツールが使えるのか、どこかでglossary_get_lecture_summaryを定義しているのか疑問に思った。Quriに聞いたところ、app/tools.pyでget_lecture_summaryを定義しており、MCPツール名がglossary_get_lecture_summaryとなっているのは、glossaryというサーバーの名前が関数名の前についているだけであるという説明を読んで納得した。