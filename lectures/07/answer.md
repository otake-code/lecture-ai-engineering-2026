# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
aws_lambda_function.chat will be created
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
      + source_code_hash               = "ViUGuAuVGZr3M5rOjdYeXB0JTR2TFVdsZfFalmfvEOc="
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
              + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3CMQ7E7FQBJKV
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T08:48:29.006000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 Using model: us.amazon.nova-lite-v1:0
2026-12-14T08:48:30.160000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。東京は日本の政治、経済、文化の中心地であり、多くの政府機関や大使館が所在しています。また、東京は世界有数の大都市であり、多様な文化や生活様式が融合する国際的な都市でもあります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 97, "totalTokens": 102, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T08:48:30.167000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 REPORT RequestId: ad7188e3-712a-4ae6-9d46-4db1cb6f1572  Duration: 2977.45 ms    Billed Duration: 3315 ms        Memory Size: 128 MB        Max Memory Used: 90 MB  Init Duration: 337.04 ms
2026-12-14T08:48:34.192000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 Using model: us.amazon.nova-lite-v1:0
2026-12-14T08:48:35.025000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は現在のリアルタイムの情報にアクセスできないため、今日の天気について具体的な情報を提供することはできません。天気予報は、地域によって大きく異なるため、お住まいの地域や目的地の天気予報を確認することをおすすめします。多くの国では、ウェブ上での天気予報や、スマートフォンの天気アプリ、ラジオやテレビの天気情報など、様々な方法で最新の天気情報を得ることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 112, "outputTokens": 103, "totalTokens": 215, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T08:48:35.046000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 REPORT RequestId: 0fcf8a23-c9ba-4165-ae1d-37211760ed49  Duration: 854.09 ms     Billed Duration: 855 ms Memory Size: 128 MB        Max Memory Used: 90 MB
2026-12-14T08:48:45.369000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 Using model: us.amazon.nova-lite-v1:0
2026-12-14T08:48:46.217000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 Bedrock response: {"output": {"message": {"content": [{"text": "円の面積の公式は以下の通りです：\\n\\n\\\\[ \\\\text{面積} = \\\\pi \\\\times r^2 \\\\]\\n\\nこの公式は、円の半径を \\\\( r \\\\) として表されます。ここで、\\\\( \\\\pi \\\\)（パイ）は円周率で、その値は約3.14159です。\\n\\nこの公式は円の面積を計算する際に使用されます。例えば、半径が5cmの円の面積を計算する場合、次のようにします：\\n\\n\\\\[ \\\\text{面積} = \\\\pi \\\\times 5^2 = \\\\pi \\\\times 25 \\\\approx 78.54 \\\\text{平方cm} \\\\]\\n\\nこのように、半径の値を公式に代入することで、円の面積を求めることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 227, "outputTokens": 179, "totalTokens": 406, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T08:48:46.226000+00:00 2026/12/14/[$LATEST]48953027a8af4e8da5ce27594ed216e8 REPORT RequestId: 82ae52dc-f4b8-48d2-b2eb-240ae6417520  Duration: 856.73 ms     Billed Duration: 857 ms Memory Size: 128 MB        Max Memory Used: 90 MB
```

- 気づき・疑問：ログインせずに API を呼ぶと `HTTP/2 401` が返り、認証が必要なことを確認できた。Lambda のログでは使用モデル、入出力トークン数、実行時間も確認できた。今回の演習を通して、アプリを公開する際には、動作確認だけでなく、権限や公開範囲、利用料金まで考える必要があると気づいた。また、Terraform でインフラ構成をコード管理すると、apply 前に plan で変更内容を確認でき、環境を再現しやすくなる点も学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- 取り組んだレベル：基礎
- やったこと：Terraform で AWS にアプリをデプロイし、ログイン後の応答、未ログイン API の応答、Lambda のログを確認した。
- 基礎の記録：
  - 動作：
    - モデル：`us.amazon.nova-lite-v1:0`
    - 2026-12-14 08:48:30 UTC：入力5、出力97トークン、実行時間2977.45 ms
    - 2026-12-14 08:48:35 UTC：入力112、出力103トークン、実行時間854.09 ms
    - 2026-12-14 08:48:46 UTC：入力227、出力179トークン、実行時間856.73 ms
  - 公開範囲：画面の URL は公開しない。ログインできるのは `allowed_emails` に設定したアドレスだけで、サインアップはできない。未ログインで API を呼ぶと `HTTP/2 401` が返る。
  - 構成：
    - 画面配信：CloudFront（`aws_cloudfront_distribution.website`）
    - 画面ファイル：S3（`aws_s3_bucket.website`）
    - 認証：Cognito（`aws_cognito_user_pool.chatbot`）
    - API：API Gateway（`aws_api_gateway_rest_api.chatbot`）
    - アプリ処理：Lambda（`aws_lambda_function.chat`）
    - 回答生成：Amazon Bedrock の Nova Lite
    - ログ：CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
    - Terraform state：セットアップスクリプトで作成した S3 バケット
  - 月額試算（Bedrock 推論のみ）：
    - 想定：月20,000回（課題の例：利用者100人 × 1日10回 × 20日）
    - 1回あたりの平均：入力115、出力126トークン（STEP 5 のログ3回分を平均し、整数に丸めた）
    - 単価：[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) で確認した Nova Lite の単価は、入力 $0.06／100万トークン、出力 $0.24／100万トークン
    - 計算：20,000 × (115 ÷ 1,000,000 × $0.06 + 126 ÷ 1,000,000 × $0.24) = $0.7428
    - 推論料金の概算：約 $0.74／月。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は含まない
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot にログの整理、料金試算を相談した。自分で apply の完了表示、ログイン前 API の `HTTP/2 401`、CloudWatch Logs のモデル・トークン数・実行時間を確認した。
- 気づき・疑問：会話履歴が増えると入力トークン数も増えるため、推論料金は質問数だけでなく、会話の長さにも左右される。Bedrock の推論料金だけなら月20,000回で、月額約 $0.74 と想像よりも安価だと感じた。しかし今回の試算は Bedrock の推論料金だけなので、実際の利用料金を考えるには他の AWS サービス分も確認する必要もあるので注意が必要だと考える。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-[アカウントID]-us-east-1 を削除しました。
