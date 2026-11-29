# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'}),
 glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'}), 
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 overview'}), 
glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：外部サーバーへのアクセスと利用はurlを用いれば簡単にできるが、その分セキュリティ上のリスクをはらんでおり、信頼性を考慮する必要がある。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcpサーバーにget_lecture_summaryを公開し、ツールとして追加されていることと、正しく呼び出されるかを確かめた。
- 結果：エージェントによって呼び出したときと同様の挙動が得られた。存在しない回を指定しても「要点が用意されていない」という正しい出力が得られた。
- 気づき・疑問：ツール自体を用意しさえすれば、mcpサーバーへの公開と、サーバー経由でのツール呼び出しは簡単にでき、かつエージェントから呼び出すときとの差はないので、複数のエージェントを用いる場合は積極的にサーバーを経由させる設計をすべきだと分かった。
