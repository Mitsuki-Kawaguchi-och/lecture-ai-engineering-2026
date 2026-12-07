# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EDPXI39JRQ8V6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：{"message":"Unauthorized"}
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T12:24:25.669000+00:00 2026/11/30/[$LATEST]b75560d20f4849dc826f9a9a99dcf1db Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:24:28.058000+00:00 2026/11/30/[$LATEST]b75560d20f4849dc826f9a9a99dcf1db Bedrock response: {"output": {"message": {"content": [{"text": "「メッシ」とは、アルゼンチン出身のサッカー選手、リオネル・メッシ（Lionel Messi）のことを指します。彼は世界で最も優れたサッカー選手の一人として広く認められており、多くの記録を保持しています。\n\n主な特徴や功績には以下のようなものがあります：\n\n1. **クラブキャリア**:\n   - メッシはFCバルセロナのユースチームで才能を磨き、トップチームで長年にわたって活躍しました。バルセロナでは、多数のリーグタイトルやUEFAチャンピオンズリーグのタイトルを獲得しました。\n   - 2021年にパリ・サンジェルマンFC（PSG）に移籍しました。\n\n2. **個人記録**:\n   - プリメーラ・ディビシオン（スペインリーグ）での最多得点記録保持者です。\n   - バロンドール（世界最優秀選手賞）を7回以上受賞しています。\n\n3. **国際大会**:\n   - アルゼンチン代表として、コパ・アメリカ2021で初めての国際タイトルを獲得し、さらに2022 FIFAワールドカップでも優勝を果たしました。\n\n4. **プレースタイル**:\n   - ドリブル、パス、そしてゴールを決める能力において非常に優れています。彼のテクニックとボールコントロールは非常に高く評価されています。\n\nメッシは、サッカー界の伝説的選手であり、多くのファンから崇拝されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 321, "totalTokens": 328, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:24:28.070000+00:00 2026/11/30/[$LATEST]b75560d20f4849dc826f9a9a99dcf1db REPORT RequestId: 1b6c3c41-f51a-44d5-8d40-1f37ec7063c9    Duration: 4246.27 ms    Billed Duration: 4598 ms Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 350.87 ms
```

- 気づき・疑問：  
今回の構成では認証するアドレスをterraform上に定義しているが、実際に多数の利用者が見込まれるアプリをリリースする場合は、AWSの認証サービスを組み込み、より可変的に対応できるサービスにする必要がある。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：terraformを利用しアプリを構成。AWS環境上にデプロイ。公開URLからアクセスし、認証を突破し質問を投げかける。ログから動作確認を行う。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：Using model: 2026-11-30T12:24:25.669000+00:00（開始時刻）, us.amazon.nova-lite-v1:0（モデル）, "inputTokens": 7（入力トークン）, "outputTokens": 321（出力トークン）, "totalTokens": 328（全体トークン）, Duration: 4246.27 ms（実行時間）, Billed Duration: 4598 ms（課金実行時間）
     - 公開範囲：設定値内のallowed_emailsで許可されたメールアドレスを持っているユーザーのみ、ログインしないとAWSの認証エラーとなり、回答がされない
     - 構成：

     | 役割 | AWS のサービス | リソース |
     |---|---|---|
     | 画面の配信（CDN） | Amazon CloudFront | aws_cloudfront_distribution,  aws_cloudfront_origin_access_control |
     | 画面ファイルの保存 | Amazon S3 | aws_s3_bucket, aws_s3_bucket_cors_configuration, aws_s3_bucket_policy, aws_s3_bucket_public_access_block, aws_s3_object |
     | 利用者の認証 | Amazon Cognito | aws_cognito_user, aws_cognito_user_pool, aws_cognito_user_pool_client |
     | API の入口 | Amazon API Gateway | aws_api_gateway_integration_response, aws_api_gateway_method, aws_api_gateway_method_response, aws_api_gateway_resource, aws_api_gateway_rest_api, aws_api_gateway_stage |
     | アプリの処理 | AWS Lambda（Python） | aws_lambda_function |
     | 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | arn:aws:iam::{accountId}:role/simplechat-shared-bedrock |
     | ログ | Amazon CloudWatch Logs | aws_cloudwatch_log_group |
     - 月額試算：

     質問数：20,000 ×（入力トークン数：7/1M × 入力単価：USD 0.06 ＋ 出力トークン数：321/1M × 出力単価：USD 0.24） ＝ USD 1.5492
- AI ツールを使った箇所と、自分で確かめた範囲：  
  - AI ツールを使った箇所：なし  
  - 自分で確かめた範囲：terraformで指定したモデルが使用されていること、画面上に表示されたレスポンスと同じ文言がログに出力されていること、ログに時刻、使ったモデル、トークン数、実行時間が出力されていること
- 気づき・疑問：  
試算では月額USD1程度になったが、実際にリリースするようなアプリを構成する場合では予算上限を考える必要があるので、AWS Budgetsなどのサービスを組み込み、コストを管理する必要がある。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-{accountId}-us-east-1 を削除しました。
