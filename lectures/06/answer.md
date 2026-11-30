# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：
   [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
   [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
   [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `server.tool()` によるツールの追加
  - コマンドを実行して、追加したツールが表示されることを確認
  - 同じく、コマンドを実行して実際にツールを利用
  - mcp_server.py, tools.py あたりのコード理解
- 結果：
```sh
$ uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**をテーマに学びます。

主な内容は以下の通りです：

1. **事前学習とファインチューニング**
   - 両者の違いや、ファインチューニングが向く場面・向かない場面を理解します。
2. **SFT（教師ありファインチューニング）**
   - 入力と望ましい出力のペアを使った学習方法や、データの質・形式の重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新せず、小さな低ランク行列だけを効率よく学習する仕組み（LoRA）や、関連するハイパーパラメータについて学びます。
4. **QLoRAとの関係や過学習の注意点**
   - 量子化を組み合わせたQLoRAの考え方や、過学習、ハルシネーションへの注意点を扱います。
5. **演習**
   - Google Colab上で小さなモデル（Qwen3.5-0.8Bなど）を使い、実際に架空のFAQデータでLoRA学習を体験します。

---
関連する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 273 tokens / モデル応答 2 回
```
- 気づき・疑問：
  - tools という強力な道具を簡単に追加できるということがわかった。拡張性高くて良い。
　