# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})
glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：
search_glossaryツールが他のツールとともに呼び出されていたことに気づいた。１つのクエリに対して複数のクエリが動かされることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 実装 
- やったこと：toolにmake_quizがなかったので過去のブランチからコピーして追加しました。また、make_quizのコードを一部改変し、存在しない回を引数に与えれた場合は、その回が存在しない旨を返すようにしました。
- 結果：
--- trace ---
[tool call]   glossary_make_quiz({'lecture': 89})
[tool return] glossary_make_quiz -> 第89回は存在しません。…
[usage] 入力 5,520 tokens / 出力 95 tokens / モデル応答 2 回
- 気づき・疑問：
MCPサーバーを使うと、入力トークンが大幅に増加することに気づいた。
MCPを使えば、ツールを選ぶ手間が省けるというメリットがあるがトークンの消費量を節約したいのであれば、直接ツールを選んだほうがよいと思った。また、条件が限られていれば、MCPサーバーのように入力クエリによって使用ツールを選択するコードも作成できるのではないかと疑問に思った。
