# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "594154735524"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
# aws_lambda_function.chat will be created

```text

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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
api_gateway_url = "https://cun1we7q0d.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "594154735524"
aws_region = "us-east-1"
chat_api_endpoint = "https://cun1we7q0d.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E2JYKEO2GXLGAV"
cloudfront_url = "https://d2zy7r2rivu0ja.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "3g98mna2frbugmtb5eavmcotlk"
user_pool_id = "us-east-1_ICUuefEgt"
website_bucket_name = "simplechat-web-d99e33114fbc10f61db04801c6"

- STEP 4 の `cloudfront_distribution_id`：
api_gateway_url = "https://cun1we7q0d.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "594154735524"
aws_region = "us-east-1"
chat_api_endpoint = "https://cun1we7q0d.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E2JYKEO2GXLGAV"
cloudfront_url = "https://d2zy7r2rivu0ja.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "3g98mna2frbugmtb5eavmcotlk"
user_pool_id = "us-east-1_ICUuefEgt"
website_bucket_name = "simplechat-web-d99e33114fbc10f61db04801c6"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：モデルの変更
# model_id = "us.amazon.nova-lite-v1:0"
model_id = "us.amazon.nova-micro-v1:0"

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
api_gateway_url = "https://cun1we7q0d.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "594154735524"
aws_region = "us-east-1"
chat_api_endpoint = "https://cun1we7q0d.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E2JYKEO2GXLGAV"
cloudfront_url = "https://d2zy7r2rivu0ja.cloudfront.net"
model_id = "us.amazon.nova-micro-v1:0"
user_pool_client_id = "3g98mna2frbugmtb5eavmcotlk"
user_pool_id = "us-east-1_ICUuefEgt"
website_bucket_name = "simplechat-web-d99e33114fbc10f61db04801c6"

- AI ツールを使った箇所と、自分で確かめた範囲：
質問：今日、12月6日の大阪の天気を教えて


回答：
申し訳ありませんが、私は現在のリアルタイムの情報にアクセスする能力がありません。したがって、2023年10月6日にこの回答を提供していますので、その時点での最新の天気情報は提供できません。

大阪の12月6日の天気情報を確認したい場合は、以下の手順を試してみてください：

1. **天気予報ウェブサイト**：天気予報ウェブサイト（例：ウェザーニュース、Yahoo!天気、天気.comなど）にアクセスし、大阪の12月6日の天気予報を検索します。

2. **天気アプリ**：スマートフォンやタブレットの天気アプリで、大阪の12月6日の天気を確認します。

3. **地元のニュース**：地元のニュースチャンネルやラジオをチェックして、最新の天気情報を得ることができます。

これらの手段を利用して、12月6日の大阪の天気情報を最新の状態でお調べください。

- 気づき・疑問：
初回のAWSのアプリケーションにログインしパスワード変更する作業がなかなかうまくいかず
Quriにいろいろ教えてもらって実行まで辿り着けた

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
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

state に管理中のリソースはありません。
削除するには、バケット名を入力してください: simplechat-tfstate-594154735524-us-east-1
Versions: 15 件を削除しました。
DeleteMarkers: 9 件を削除しました。
バケット simplechat-tfstate-594154735524-us-east-1 を削除しました。
