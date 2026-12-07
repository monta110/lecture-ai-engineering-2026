# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：  # aws_lambda_function.chat will be created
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

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E137NV8NIQX90W
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:21:36.473000+00:00 2026/12/07/[$LATEST]88c1af2c3c404ae395563112da435931 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:21:37.518000+00:00 2026/12/07/[$LATEST]88c1af2c3c404ae395563112da435931 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現時点での天気予報は提供できません。リアルタイムの天気情報を確認するには、天気予報ウェブサイト、スマートフォンの天気アプリ、または地域の気象局にアクセスすることをお勧めします。これらのリソースは、最新かつ正確な天気情報を提供します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 71, "totalTokens": 78, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:21:37.531000+00:00 2026/12/07/[$LATEST]88c1af2c3c404ae395563112da435931 REPORT RequestId: caf2db48-33d4-41df-96a7-4ffc6119fa02    Duration: 3021.57 ms Billed Duration: 3384 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 361.49 ms
```

- 気づき・疑問：
ログインなしでは API Gateway が 401 を返し、Lambda は呼ばれなかった。質問1回は入力7・出力71トークンで、Lambda の実行は約3.0秒（初回起動 0.36秒を含まず）、メモリは128MB中90MBだった。モデルはリアルタイムの情報（天気）には答えられないと返した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->
- どこまで進んだか：実装
- やったこと：simplechat を Terraform で AWS にデプロイし、ログイン・質問・未ログイン時の 401・Lambda のログを確かめた
- 基礎の記録：
  - 動作：2026-12-07 07:21 UTC、モデル us.amazon.nova-lite-v1:0、入力 7・出力 71 トークン、Lambda の実行 3021.57 ms（初回起動 361.49 ms）、メモリ使用 90/128 MB
  - 公開範囲：画面の URL は誰でも開けるが、ログイン画面だけが出る。API はログインのトークンがないと 401 で、Lambda まで届かない。サインアップはできず、allowed_emails のアドレスだけがログインできる
  - 構成：画面の配信＝aws_cloudfront_distribution.website、画面ファイル＝aws_s3_bucket.website と aws_s3_object、認証＝aws_cognito_user_pool.chatbot と aws_cognito_user.allowed、API＝aws_api_gateway_rest_api.chatbot と aws_api_gateway_authorizer.cognito、処理＝aws_lambda_function.chat、回答の生成＝Bedrock（呼ぶ権限は aws_iam_role_policy.chat_lambda_bedrock）、ログ＝aws_cloudwatch_log_group.chat_lambda
  - 月額試算：100人×1日10回×20日＝20,000回/月。1回あたり入力7・出力71トークン（今回のログ）。Nova Lite の単価を入力 $0.06・出力 $0.24／100万トークンとして、20,000×(7×0.06＋71×0.24)÷1,000,000 ≒ $0.35/月。会話を続けると入力が増えるので、実際はこれより高くなる
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認と記録の下書きに AI を使った。デプロイ・ログイン・curl・ログは自分で実行して確かめた
- 気づき・疑問：
  - ログインしていない API 呼び出しは API Gateway が 401 で止め、Lambda のログには何も出なかった。認証を入口で済ませるので、不正なアクセスに Lambda や Bedrock の料金がかからない
  - Lambda の実行時間は 3021 ms だったが、ログの時刻では「Using model」から「Bedrock response」までは約 1.0 秒だった。残りの約 2 秒は、Bedrock の呼び出しの前（クライアントの準備や、共有の Bedrock への切り替えなど）にかかっていると思う。2 回目以降の質問で短くなるか、確かめたい
  - 課金される時間（Billed Duration 3384 ms）は、実行時間に初回起動（Init Duration 361 ms）を足した値になっていた。しばらく使わないと起動し直すので、まばらにしか使われないアプリでは、この分が毎回かかる
  - 1 回の質問は入力 7・出力 71 トークンで、月 2 万回でも推論は約 $0.35 と小さかった。ただし、会話を続けると、それまでの履歴が毎回入力に含まれるので、入力トークンは回数に比例して増えていく。履歴の上限（index.py では 20 件）が費用の上限にも効いている
  - 推論の費用が小さい一方で、CloudFront・API Gateway・CloudWatch Logs などは利用量とは別にかかる部分もある。小さなアプリでは、推論以外の費用のほうが大きくなる可能性があると思った
  - モデルは、天気のようなリアルタイムの情報には答えられないと返した。外部の情報が必要な用途では、検索やツールの呼び出しを組み合わせる必要がある

### 実装 の記録

- 変更したところと理由：simplechat/lambda/index.py の inferenceConfig の maxTokens を 512 から 64 に変えた。出力の上限を下げると、回答の長さ・出力トークン数・stopReason に違いが出るので、変更の効果をログで確かめやすいと考えた
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. 変わるのは aws_lambda_function.chat だけで、source_code_hash が "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" から "u8NARhk5W7u5lLnmwxjfh9vgjzKHcLRw8M4QA9JCIY8=" に更新（update in-place）。ほかの 30 の属性は変わらず、削除や置き換えはなかった
- 変更の前後の結果（同じ質問での違い）：質問は「クラウドの利点を10個、各2文で説明して」
  - 変更前（maxTokens 512）：出力 512 トークン、stopReason は max_tokens。9 個目の途中で切れた。Lambda の実行 2144 ms
  - 変更後（maxTokens 64）：出力 64 トークン、stopReason は max_tokens。1 個目の途中で切れた。Lambda の実行 2632 ms（初回起動 341 ms を含まず）
  - 変更後は同じ会話の続きで質問したため、入力が 548 トークンに増えていた（変更前は 18）。前の回答が履歴として入力に含まれたためで、比べるなら新しい会話で質問するべきだった
- 戻し方と、戻した結果：git restore ../lambda/index.py で index.py を元に戻し、plan と apply をやり直した。plan は Plan: 0 to add, 1 to change, 0 to destroy. で、source_code_hash が元の "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" に戻ることを確かめた。apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed. 戻したあと同じ質問を送ると、出力は 512 トークン（stopReason は max_tokens、9 個目の途中で終了）、Lambda の実行は 4317 ms で、変更前と同じ長さの回答に戻った。入力は同じ会話の続きのため 635 トークンに増えていた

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。