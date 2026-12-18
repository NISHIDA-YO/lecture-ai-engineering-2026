# 第9回 演習の記録

<!-- 演習は提出不要。宿題（answer.md）にそのまま使えるよう、手元の記録として残す。 -->

## 使った環境

- 環境：open-quri（手元のパソコン・WSL）
- LLM_PROVIDER：gemini
- インデックス：`aie-index-gemini.zip`（`apps/demo-api/data/index.sqlite`）
- モデル（トレースの `[versions]` の `model=`）：gemini-3.5-flash-lite

## 準備でつまずいたこと

| 症状 | 原因 | 対処 |
|---|---|---|
| 回答は返るが、ターミナルに `--- trace ---` が出ない | zip を展開した結果が `apps/demo-api/aie-index-gemini/data/index.sqlite` と 1 段深くなり、インデックスが見つからず MSW モックモードで起動していた（返った回答はモックのもの） | `data/` を `apps/demo-api/data/` に移して、`pnpm dev` を起動し直した |
| open-quri を講座リポジトリの中に clone していた | `git add -A` で巻き込むおそれ（教材インデックス・`.env`・容量 889MB） | `.gitignore` と `.git/info/exclude` に `open-quri/` を追加 |

## STEP 1：起動して、質問を 1 つ送る

- 起動：demo-api（LLM_PROVIDER=gemini）が起動し、トレースが出ることを確認
- 送った質問：第１回の内容を教えて
- トレースで読んだこと：
  - `[tool call]`（query）：`keyword_search(query="第1回")`
  - `[tool return]`（件数・主なチャンク）：5件。すべて「第一回　講義資料」、検索の種類は keyword、スコアは 1.00
    - 09e9f14a：講座の進め方・本講座の地図（工程と各回の対応）
    - 45bf3485：第1回の内容・目的（AI にコードを書かせる前提の AI …）
    - b3447dcc：講座の進め方・カリキュラム（全13回）・第1回の内容
    - c564196c：必要なスキルの全体像（AI Engineering Skills Map）
    - a94e76f8：表紙（第1回 AI エンジニアリング概論と AI コーディング…）
  - `[answer basis]`：grounded、申告 5 / 採用 5 / 外した 0
  - `[citations]`：第一回　講義資料 × 5
  - `[answer]`（字数・秒数・トークン数）：742字、4.2秒、入力 5,363 / 出力 623 トークン
  - `[versions]`（model・prompt）：model=gemini-3.5-flash-lite、prompt=06e16ae09f78（変更前のシステムプロンプト）

## STEP 2：質問を 3 つ送り、一言メモを書く

| # | 観点 | 質問 | 判定（○・△・×） | 一言メモ（原因がありそうなところ） |
|---|---|---|---|---|
| 1 | 回をまたぐ | 第3回と第5回の演習の違いは？ | × | 根拠にしたのは文字起こし（非表示）で、引用には無関係な第2回だけが残った |
| 2 | 条件がつく | AIエンジニアリング講座の修了条件を教えて下さい | ○ | keyword は 0 件だったが、vector で「修了要件」のチャンク（事務アナウンス・受講の手引き）が返り、それを根拠にできた |
| 3 | 用語・概念を聞く | スケール則について教えてください | ○ | 適切なチャンク（スケール則が記載されているチャンク）を基に回答していたから |

### #1 のトレースの要点

- 検索：`keyword_search` 3 回・`vector_search` 2 回、計 25 件。第3回・第5回の演習資料は 1 件も返らなかった（インデックスには入っている）
  - keyword：第2回・第6回・第8回の資料（スコアはすべて 1.00）
  - vector：第4回（第3回宿題の解説）、第6回（第5回宿題の振り返り）、第3回・第6回の文字起こし
- `[answer basis]`：grounded、申告 3 / 採用 1 / 外した 2
  - 外した 2 件は「表示可（visible）でない ID」：`1508cbf6…`（第3回 文字起こし資料）、`1dfa7570…`（第6回 文字起こし資料）
- `[citations]`：第二回　講義資料
- `[answer]`：511字、10.2秒、入力 42,423 / 出力 533 トークン（STEP 1 の約 8 倍の入力）
- `[versions]`：model=gemini-3.5-flash-lite、prompt=e8bc154203bc
  - STEP 1（`06e16ae09f78`）と違うのは、画面で開いていた講義（スコープ）がシステムプロンプトに入るため。STEP 3 の前後比較は同じ画面の状態で送る

### #2 のトレースの要点

- 検索：`keyword_search(query="修了条件")` は 0 件（教材の言葉は「修了要件」で、文字列が一致しない）。続く `vector_search(query="修了条件")` で 5 件
  - 第一回　事務アナウンス「【重要】修了要件」（0.82、同じチャンク `6c6cac28` が 0.77 でもう一度返っている）
  - 受講の手引き Student Guide「修了要件（変更の可能性あり）」（0.80）、個別の修了可否の問い合わせについて（0.78）
  - 第6回 文字起こし資料（0.77、無関係）
- `[answer basis]`：grounded、申告 3 / 採用 3 / 外した 0
- `[citations]`：第一回　事務アナウンス / 受講の手引き Student Guide / 受講の手引き Student Guide
- `[answer]`：412字、4.4秒、入力 6,175 / 出力 394 トークン
- `[versions]`：model=gemini-3.5-flash-lite、prompt=761a034bdf7d（#1 と違う。送ったときの画面の状態の違いによるもの）

### #3 のトレースの要点

- 検索：`keyword_search(query="スケール則")` の 1 回だけで 2 件
  - 第二回　講義資料（事前学習：大量の文章で、次のトークン予測を学ぶ）
  - 第二回 文字起こし資料
- `[answer basis]`：grounded、申告 2 / 採用 1 / 外した 1
  - 外した 1 件は「表示可（visible）でない ID」：`62e279f2…`（第二回 文字起こし資料）
- `[citations]`：第二回　講義資料
- `[answer]`：538字、3.6秒、入力 5,063 / 出力 384 トークン
- `[versions]`：model=gemini-3.5-flash-lite、prompt=e8bc154203bc（#1 と同じ）

## STEP 3：システムプロンプトを 1 か所変えて、同じ質問を送る

- 変えた 1 か所：`packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py` の `_ANSWER_RULES`。`...general-knowledge supplement.` の後ろに次の 1 文を追加
  > Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.
- 比べた質問（STEP 2 の #）：#1「第3回と第5回の演習の違いは？」。変更前・変更後とも、新しいスレッドでスコープなし（講義やコースを選ばない状態）で送った
- 変更前の回答（要点）：本文は未記録。トレース上は grounded と申告し、引用元は無関係な第二回　講義資料だけ（判定 ×）
  - `prompt=`：e8bc154203bc
- 変更後の回答（要点）：第3回は「ツールを使わせる（エージェント）」、第5回は「情報を渡す（RAG）」と、テーマの違いを箇条書きで説明。「コース資料に基づき」と書いていて、一般知識による補足だという印はどこにもない。演習で使うファイルや手順には触れていない
  - `prompt=`：657aa0594389
- トレースの前後比較：

| 項目 | 変更前 | 変更後 |
|---|---|---|
| `prompt=` | e8bc154203bc | 657aa0594389 |
| スコープ | なし | なし |
| 検索 | keyword 3 回・vector 2 回 | keyword 4 回 |
| 第3回・第5回の演習資料 | 返らず | 第5回 演習資料（`69ce12b2`）が 1 件返った（根拠には申告せず）。第3回は返らず |
| `[answer basis]` | grounded、申告 3 / 採用 1 / 外した 2（文字起こし 2 件） | grounded、申告 1 / 採用 0 / 外した 1（第6回 文字起こし資料 `1dfa7570`、表示可でない） |
| `[citations]` | 第二回　講義資料 | なし |
| `[answer]` | 511字、10.2秒、入力 42,423 / 出力 533 | 425字、4.6秒、入力 38,332 / 出力 409 |

- 違い（変わらなかった・読みにくくなった、もそのまま）：
  - 変わらなかった：一般知識による補足だという印は付かず、`[answer basis]` も grounded のまま。根拠に申告したのは文字起こし（非表示）だけで、引用元は 0 件になった。それでも「コース資料に基づき」と書いている
  - 変わらなかった：検索は今回も外れ（第5回 演習資料が 1 件返ったが使われず）、演習の具体的な違いは答えられていない
  - 足した 1 文は「教材が回答の大部分を支えている場合」の指示だが、この質問は教材の支えがほとんどない場合なので、指示の対象から外れていた可能性がある

## STEP 4：後片付け

- [x] 質問・判定・メモ・前後の回答と `prompt=` を記録した
- [x] `pydantic_ai_engine.py` を元に戻して保存した
- [x] `pnpm dev` を Ctrl+C で止めた

## 気づき・疑問

-
