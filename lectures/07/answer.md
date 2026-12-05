# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Terraform has compared your real infrastructure against your configuration and found no differences, so no changes are needed.
Releasing state lock. This may take a few moments...
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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
```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EY8XF7KZ6F6X8
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
日本の朝食は、様々な種類があり、伝統的なものから現代的なものまで幅広い選択肢があります。以下にいくつかの一般的な日本の朝食の例を紹介します：\n\n### 伝統的な朝食\n1. **和朝食（Washoku）**\n   - **ご飯**：白米が主流で、味噌汁と一緒に食べられます。\n   - **味噌汁**：大豆を発酵させた味噌ベースの汁物で、具材は季節によって異なります（例：わかめ、豆腐、魚など）。\n   - **焼き魚**：例えば、さんまやさばなどが焼かれて提供されます。\n   - **納豆**：発酵大豆で、独特の食感と風味があります。\n   - **漬物**：様々な野菜を塩や酢で漬けたもの。\n   - **玉子焼き**：卵を焼いたもの。\n   - **海苔**：ご飯と一緒に食べられる乾燥海苔。\n\n### 現代的な朝食\n1. **洋風朝食**\n   - **トースト**：バターやジャムを塗ったものが一般的。\n   - **卵料理**：スクランブルエッグや目玉焼き。\n   - **ハムやベーコン**：パンに挟んで食べられることも多い。\n   - **ヨーグルト**：フルーツと一緒に食べられることが多い。\n\n2. **カフェスタイルの朝食**\n   - **クロワッサン**や**ベーグル**などのパン類。\n   - **コーヒー**や**紅茶**などのドリンク。\n   - **サラダ**：フルーツサラダや野菜のサラダ。\n   - **スムージー**：バナナやヨーグルトなどの材料をブレンドしたもの。\n\n### 軽食やおやつ\n1. **おにぎり**：ご飯を握ってラップなどで包んだ簡単な軽食。\n2. **パン**：コンビニで買えるパンも人気。\n3. **お菓子**：和菓子や洋菓子など。\n\nこれらの朝食は、日本の家庭で一般的なものですが、地域によっても多少異なる場合があります。また、ビジネスマンや学生
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：Microsoft EdgeでBedrockURLを実行。演習と同じ質問「日本の朝食は何ですか」を聞いた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：ログインとチャットは問題なく作動した。
公開範囲：チャット画面を使用できるのは、terraform.fvarsに登録されたメールアドレスとログインパスワードが分かるユーザーのみである。
構成：

## 1. データソース・設定情報

| state | 役割 |
|---|---|
| `data.archive_file.chat_lambda` | Lambdaに配置するアプリのソースコードをZIP化する |
| `data.aws_caller_identity.current` | 現在利用しているAWSアカウントのIDなどを取得する |
| `data.aws_cloudfront_cache_policy.caching_optimized` | CloudFrontのキャッシュ設定を取得する |
| `data.aws_cloudfront_response_headers_policy.security_headers` | CloudFrontが返すセキュリティ用HTTPヘッダーの設定を取得する |
| `data.aws_iam_policy_document.chat_lambda_bedrock` | LambdaがBedrockを呼び出すためのIAMポリシー文書を作成する |
| `data.aws_iam_policy_document.lambda_assume_role` | LambdaがIAMロールを引き受けるための信頼ポリシーを作成する |
| `data.aws_iam_policy_document.website_bucket` | S3バケットへのアクセス許可ポリシーを作成する |
| `data.aws_region.current` | 現在使用しているAWSリージョンを取得する |

## 2. API Gateway

| state | 役割 |
|---|---|
| `aws_api_gateway_rest_api.chatbot` | チャットAPI全体を作成する |
| `aws_api_gateway_resource.chat` | APIの`/chat`パスを作成する |
| `aws_api_gateway_method.chat_post` | `/chat`に対するPOSTメソッドを作成する |
| `aws_api_gateway_authorizer.cognito` | Cognitoの認証情報を使ってAPI利用者を認証する |
| `aws_api_gateway_integration.chat_post` | `/chat`のPOSTリクエストをLambdaに接続する |
| `aws_api_gateway_deployment.chatbot` | API Gatewayの設定をデプロイする |
| `aws_api_gateway_stage.prod` | デプロイしたAPIの`prod`ステージを作成する |
| `aws_api_gateway_permission.api_gateway` | API GatewayがLambdaを呼び出す権限を付与する |
| `aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]` | 4xxエラーへのCORSヘッダーを設定する |
| `aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]` | 5xxエラーへのCORSヘッダーを設定する |

### OPTIONS関連

| state | 役割 |
|---|---|
| `aws_api_gateway_method.options["chat"]` | `/chat`へのOPTIONSリクエストを受け付ける |
| `aws_api_gateway_method.options["root"]` | ルートパスへのOPTIONSリクエストを受け付ける |
| `aws_api_gateway_integration.options["chat"]` | `/chat`のOPTIONSリクエストをCORS応答に接続する |
| `aws_api_gateway_integration.options["root"]` | ルートのOPTIONSリクエストをCORS応答に接続する |
| `aws_api_gateway_integration_response.options["chat"]` | `/chat`のOPTIONSに対する応答内容を設定する |
| `aws_api_gateway_integration_response.options["root"]` | ルートのOPTIONSに対する応答内容を設定する |
| `aws_api_gateway_method_response.options["chat"]` | `/chat`のOPTIONS応答で返すヘッダーなどを定義する |
| `aws_api_gateway_method_response.options["root"]` | ルートのOPTIONS応答で返すヘッダーなどを定義する |

OPTIONSは、ブラウザが本来のリクエストを送る前に行う**CORSの事前確認**に使われます。

## 3. CloudFront

| state | 役割 |
|---|---|
| `aws_cloudfront_distribution.website` | WebアプリをHTTPSで配信するCDNを作成する |
| `aws_cloudfront_origin_access_control.website` | CloudFrontだけがS3のWebファイルを取得できるようにする |

この構成では、利用者はCloudFrontのURLにアクセスし、CloudFrontがS3から`index.html`やJavaScriptなどを取得します。講義資料でも、CloudFrontはUIの配信、S3はUIファイルの保存を担当すると説明されています。【c683e165-f67d-4fd3-a5f1-b0a61c328a1b】

## 4. Cognito

| state | 役割 |
|---|---|
| `aws_cognito_user_pool.chatbot` | ユーザーの登録・ログイン情報を管理するユーザープール |
| `aws_cognito_user_pool_client.chatbot` | フロントエンドからCognitoを利用するためのクライアント設定 |
| `aws_cognito_user.allowed[0]` | 演習で使用できるCognitoユーザーを作成する |

Cognitoは、利用者の認証とログイン後のトークン発行を担当します。

## 5. Lambda・Bedrock・ログ

| state | 役割 |
|---|---|
| `aws_lambda_function.chat` | チャット処理を実行するLambda関数 |
| `aws_iam_role.chat_lambda` | LambdaがAWSサービスを利用するためのIAMロール |
| `aws_iam_role_policy.chat_lambda_bedrock` | LambdaにBedrock利用権限を与えるIAMポリシー |
| `aws_iam_role_policy_attachment.chat_lambda_basic` | Lambdaの基本実行権限をIAMロールに付与する |
| `aws_cloudwatch_log_group.chat_lambda` | Lambdaの実行ログを保存するロググループ |

このLambdaがBedrockを呼び出して、チャットへの回答を生成します。講義資料の構成でも、Lambdaがアプリ処理、Bedrockが回答生成、CloudWatch Logsがログ保存を担当します。【c683e165-f67d-4fd3-a5f1-b0a61c328a1b】

## 6. S3

| state | 役割 |
|---|---|
| `aws_s3_bucket.website` | Webアプリのファイルを保存するS3バケット |
| `aws_s3_bucket_cors_configuration.website` | ブラウザからのアクセスに必要なS3のCORS設定 |
| `aws_s3_bucket_policy.website` | CloudFrontなどにS3オブジェクトの読み取りを許可する |
| `aws_s3_bucket_public_access_block.website` | S3バケットを直接公開しないための設定 |
| `aws_s3_object.index_html` | Webアプリのトップページである`index.html` |
| `aws_s3_object.config_js` | APIのURLなど、フロントエンドの設定ファイル |
| `aws_s3_object.frontend["assets/index-CcxwEGk7.css"]` | フロントエンドのCSSファイル |
| `aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]` | フロントエンドのJavaScriptファイル |

## アプリの役割との対応

最後に、課題の表には次のようにまとめると分かりやすいです。

| アプリ上の役割 | 主なstate |
|---|---|
| UIを配信する | `aws_cloudfront_distribution.website` |
| UIファイルを保存する | `aws_s3_bucket.website`、`aws_s3_object.*` |
| ユーザーを認証する | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot` |
| APIのトークンを検証する | `aws_api_gateway_authorizer.cognito` |
| `/chat` APIを提供する | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post` |
| APIからLambdaを呼び出す | `aws_api_gateway_integration.chat_post` |
| チャット処理を実行する | `aws_lambda_function.chat` |
| AIの回答を生成する | `aws_iam_role_policy.chat_lambda_bedrock`とLambdaからのBedrock呼び出し |
| ログを保存する | `aws_cloudwatch_log_group.chat_lambda` |
| CORSに対応する | `aws_api_gateway_method.options[*]`、`aws_api_gateway_integration.options[*]`など |
月額料金：
# 月額コストの試算

## 前提

利用量を次のように仮定する。

- 利用者数：1,000人
- 1人あたりの利用回数：15回／日
- 1か月の日数：30日
- 月間質問数：

  $$1{,}000 \times 15 \times 30 = 450{,}000\text{回/月}$$

- 1回あたりの入力トークン数：10 tokens
- 1回あたりの出力トークン数：390 tokens
- モデル：`us.amazon.nova-lite-v1:0`
- リージョン：`us-east-1`
- 無料利用枠：差し引かない

講義資料にあるAmazon Nova Liteの単価を使う。

- 入力：$0.06／100万トークン
- 出力：$0.24／100万トークン

## 1. Amazon Bedrock

月間の入力トークン数は、

$$450{,}000 \times 10 = 4{,}500{,}000\text{ tokens} = 4.5\text{M tokens}$$

月間の出力トークン数は、

$$450{,}000 \times 390 = 175{,}500{,}000\text{ tokens} = 175.5\text{M tokens}$$

したがって、推論料金は、

$$
4.5 \times \$0.06 + 175.5 \times \$0.24
= \$0.27 + \$42.12
= \$42.39／月
$$

## 2. AWS Lambda

Lambdaは、1回の質問につき1秒実行され、メモリ使用量は512MBと仮定する。

512MBは0.5GBなので、月間の計算量は、

$$
450{,}000 \times 1\text{秒} \times 0.5\text{GB}
= 225{,}000\text{ GB秒}
$$

Lambdaのコンピューティング料金を$0.0000166667／GB秒、リクエスト料金を$0.20／100万リクエストと仮定する。

- コンピューティング料金：

  $$225{,}000 \times \$0.0000166667 \simeq \$3.75$$

- リクエスト料金：

  $$0.45 \times \$0.20 = \$0.09$$

- Lambda合計：

  $$\$3.75 + \$0.09 = \$3.84／月$$

## 3. API Gateway

API Gatewayへのリクエスト数を、質問数と同じ450,000回と仮定する。

REST APIの料金を$3.50／100万リクエストと仮定すると、

$$
0.45 \times \$3.50 = \$1.575／月
$$

したがって、API Gatewayは約$1.58／月とする。

## 4. CloudFront

CloudFrontは画面配信に使用する。利用者1人あたり月10MBの画面データを配信すると仮定する。

月間転送量は、

$$
1{,}000 \times 10\text{MB}
= 10{,}000\text{MB}
\simeq 10\text{GB}
$$

データ転送料金を$0.085／GB、HTTPSリクエスト数を利用者1人あたり4回、合計4,000回と仮定する。

- データ転送料金：

  $$10 \times \$0.085 = \$0.85$$

- HTTPSリクエスト料金：

  $$\frac{4{,}000}{10{,}000} \times \$0.01 = \$0.004$$

- CloudFront合計：

  $$\$0.85 + \$0.004 = \$0.854／月$$

したがって、CloudFrontは約$0.85／月とする。

なお、チャットAPIはAPI Gatewayを経由する構成であり、CloudFrontでは画面ファイルを配信するものとして計算した。

## 5. Amazon S3

S3には、画面ファイル合計10MBを保存すると仮定する。

ストレージ料金を$0.023／GB・月とすると、

$$
0.01\text{GB} \times \$0.023
= \$0.00023／月
$$

また、S3オブジェクトの取得を4,000回、GETリクエスト料金を$0.0004／1,000リクエストと仮定すると、

$$
\frac{4{,}000}{1{,}000} \times \$0.0004
= \$0.0016／月
$$

- S3合計：

  $$\$0.00023 + \$0.0016 \simeq \$0.0018／月$$

したがって、S3は約$0.002／月とする。

## 6. CloudWatch Logs

Lambdaのログ量を、1質問あたり5KBと仮定する。

月間ログ量は、

$$
450{,}000 \times 5\text{KB}
= 2{,}250{,}000\text{KB}
\simeq 2.25\text{GB}
$$

ログ取り込み料金を$0.50／GB、ログ保存料金を$0.03／GB・月と仮定する。

- ログ取り込み料金：

  $$2.25 \times \$0.50 = \$1.125$$

- ログ保存料金：

  $$2.25 \times \$0.03 = \$0.0675$$

- CloudWatch Logs合計：

  $$\$1.125 + \$0.0675 = \$1.1925／月$$

したがって、CloudWatch Logsは約$1.19／月とする。

## 7. 月額合計

無料利用枠を差し引く前の概算は次のとおりである。

| サービス | 月額試算 |
|---|---:|
| Amazon Bedrock | $42.39 |
| AWS Lambda | $3.84 |
| API Gateway | $1.58 |
| CloudFront | $0.85 |
| S3 | 約$0.002 |
| CloudWatch Logs | $1.19 |
| **合計** | **約$49.85／月** |

したがって、今回の仮定では、月額費用は約$49.85となる。

この金額は、入力10トークン、出力390トークン、月間450,000回の質問を前提にした概算である。特に実際のLambda実行時間、ログ量、CloudFrontの転送量によって金額は変化する。また、無料利用枠、データ転送、Cognitoなどの料金はこの試算では差し引いていないため、最終的な請求額とは異なる可能性がある。
- AI ツールを使った箇所と、自分で確かめた範囲：AIツールを使って、構成の各stateの役割をまとめる作業と月額利用料金の計算を行った。自分で確かめた範囲は、別ブラウザでの動作確認と公開範囲の確認である。
- 気づき・疑問：
入力トークンが少なくても、出力トークンが多いことに気づいた。トークンの量を減らす方法の１つとして、ツールを変更するがあるが、外部サービスのクラウドに保管されているawsのAIにツールを追加できるのか疑問に思った。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：aws_s3_bucket.website: Destruction complete after 1s
