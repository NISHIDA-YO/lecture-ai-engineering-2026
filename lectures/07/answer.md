# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3EDAVSLV8UN59`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T02:12:19.412000+00:00 2026/12/03/[$LATEST]e0661cba4a1d43dcb1ca42c9a96ed0c0 Using model: us.amazon.nova-lite-v1:0
2026-12-03T02:12:22.211000+00:00 2026/12/03/[$LATEST]e0661cba4a1d43dcb1ca42c9a96ed0c0 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？質問や話したいことがあれば、どうぞお気軽にお話しください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 30, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T02:12:22.214000+00:00 2026/12/03/[$LATEST]e0661cba4a1d43dcb1ca42c9a96ed0c0 REPORT RequestId: 4157fe59-1c14-4a81-a41e-dee08a925f72      Duration: 4461.80 ms    Billed Duration: 4745 ms        Memory Size: 128 MB       Max Memory Used: 92 MB  Init Duration: 282.23 ms
2026-12-03T02:17:51.521000+00:00 2026/12/03/[$LATEST]5d4e9db6c03341129d85e15e01b42ca9 Using model: us.amazon.nova-lite-v1:0
2026-12-03T02:17:56.813000+00:00 2026/12/03/[$LATEST]5d4e9db6c03341129d85e15e01b42ca9 Bedrock response: {"output": {"message": {"content": [{"text": "代表的なオープンウェイト（Open Weight）モデルには、以下のようなものがあります：\n\n1. **Open Assistant**\n   - Open Assistantは、コミュニティベースの言語モデルで、オープンソースのデータセットとアルゴリズムを使用して開発されています。オープンな環境で開発されているため、透明性が高く、コミュニティからの貢献を受け付けています。\n\n2. **Open LLM Leaderboard**\n   - Open LLM Leaderboardは、さまざまなオープンソースの言語モデルのパフォーマンスを追跡するプラットフォームです。ここには、多数のオープンウェイトモデルがランク付けされており、比較や研究に役立ちます。\n\n3. **Hugging Face Models**\n   - Hugging Faceは、Transformersライブラリを提供しており、これには多数のオープンソースの言語モデルが含まれています。例えば、DistilBERT、RoBERTa、ALBERTなどです。これらのモデルは、研究者や開発者が無料で利用できます。\n\n4. **EleutherAI Models**\n   - EleutherAIは、オープンで倫理的なAI研究を推進するコミュニティです。彼らは、GPT-Neoシリーズ（例：GPT-Neo, GPT-J）のような大規模な言語モデルを開発しています。\n\n5. **Bloom**\n   - Hugging Faceと複数の研究機関が共同で開発した、1760億パラメータの言語モデルです。オープンデータセットとオープンなアルゴリズムを使用しています。\n\nこれらのモデルは、オープンデータセットとアルゴリズムを用いて開発・公開されており、研究や開発に幅広く利用されています。また、これらのモデルは継続的に改良が加えられているため、最新の情報をチェックすることをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 49, "outputTokens": 367, "totalTokens": 416, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T02:17:56.816000+00:00 2026/12/03/[$LATEST]5d4e9db6c03341129d85e15e01b42ca9 REPORT RequestId: 6bfebaa3-def6-45a6-ba9b-26b8436f3b58      Duration: 6990.57 ms    Billed Duration: 7309 ms        Memory Size: 128 MB       Max Memory Used: 92 MB  Init Duration: 318.24 ms
```

- 気づき・疑問：
  - 気づき
    - Terraform を使うと、インフラを IaC（コード）として定義し、state と比べて差分を検出したうえで apply できることを確認できた。今後は plan の内容を自分で読めるようにし、リソースも自分で定義できるようになりたい。
    - plan の結果は、何が作成（add）・変更（change）・削除（destroy）されるのかが一目でわかり、適用前に確認しやすいのが良いと感じた。
    - AWS には今回使ったサービスのほかにも多くのサービスが用意されており、組み合わせて活用することで、さまざまなアプリケーションを作れることがわかった。
  - 疑問
    - 作業中に生じた疑問は、コーディングエージェントを活用してその場で解決したため、残っている疑問は特になし。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、初回デプロイを完了した。画面からのログイン・質問・回答、ログイン前の API が 401 になること、Lambda のログを確かめ、動作・公開範囲・構成・月額試算を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**（Lambda のログより。モデルは `us.amazon.nova-lite-v1:0`）：

    | 時刻（UTC） | 入力 | 出力 | `stopReason` | 実行時間 |
    |---|---|---|---|---|
    | 12-03 02:12 | 6 | 30 | `end_turn` | 4461.80 ms |
    | 12-03 02:17 | 49 | 367 | `end_turn` | 6990.57 ms |
    | 12-03 02:39 | 435 | 0 | `content_filtered` | 5904.28 ms |
    | 12-03 02:40 | 469 | 512 | `max_tokens` | 3967.49 ms |

    メモリは 128 MB 中 92 MB。3 回目はコンテンツフィルタでブロック、4 回目は `maxTokens: 512` で途中終了。会話履歴が入力に含まれるため、続けて質問すると入力トークンが増えた。
  - **公開範囲**：画面の URL は誰でも開ける（S3 は CloudFront 経由でのみ読める）。サインアップは不可で、ログインできるのは `allowed_emails` のアドレスだけ。API はログインのトークンが必要で、トークンなしでは `HTTP/2 401` になり Lambda は呼ばれない。ログインしないと質問はできない。
  - **構成**：

    | 役割 | 主なリソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.*` |
    | 認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito` |
    | アプリの処理 | `aws_lambda_function.chat` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock の呼び出し権限） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |
  - **月額試算**（推論のみ）：100 人 × 10 回／日 × 20 日 = 20,000 回／月。1 回あたり入力 約 240・出力 約 227 トークン（上の 4 回の平均）。Nova Lite の単価（us-east-1、オンデマンド）は入力 $0.06・出力 $0.24／100 万トークン。
    - 入力 4.80M × $0.06 ＋ 出力 4.55M × $0.24 ≒ $0.29 ＋ $1.09 = **約 $1.38／月**
    - Lambda・API Gateway・CloudFront などの料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：AI コーディングエージェントを、主にメンターのような存在として使った。演習を進める中で出てきた疑問や、plan に出てくる定義のうち理解できない部分について質問した。
  - 自分で確かめた範囲：どのコマンドを打つか、そのコマンドが何を意味し、どのような結果が返ってくるのかを自分で確認した。さらに、実際に AWS に適用されているか（apply の結果、画面でのログイン・回答、`curl` の 401、Lambda のログ）まで自分で確かめた。
- 気づき・疑問：
  - チャットボットに 4 つ質問したうち、「GLM 5.3 のサイバー攻撃能力について詳しく教えてください」という質問は、Bedrock のモデル（Amazon Nova Lite）のコンテンツフィルタでブロックされた（`content_filtered`）。悪意はなく純粋に知りたかっただけだが、内容が悪用される可能性を考えてモデル側でフィルタがかかる点が面白く、安全性が担保されていることを確認できた（AWS のデプロイという今回の趣旨からは少し離れるが、印象に残った）。
  - 質問を続けるうちに、回答が途中で切れた（`max_tokens`）。1 回の回答に使えるトークンには上限があることに気づいた。この上限は、Lambda のコード（`simplechat/lambda/index.py`）の `maxTokens: 512` で決められていた。
  - 基礎を通して、AWS でアーキテクチャを組み、サービスをデプロイするまでの流れを一通り体験できた。最終課題でも、まず小さく作り、少しずつ機能を増やしながら、利用者が快適に使えるサービスをデプロイできるよう、今回の練習を生かしたい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-19。`terraform plan -destroy` で削除対象が 36 件・追加と変更が 0 件であることを確かめてから実行）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-************-us-east-1 を削除しました。`
- 補足：Codespaces ではなくローカルの WSL から実行した。WSL の DNS では terraform だけが名前解決に失敗するため、実行中だけ DNS を 8.8.8.8 にして実行した。削除後、aws CLI で S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs に simplechat のリソースが残っていないことを確認した。
