# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
# aws_lambda_function.chat will be created
    641   + resource "aws_lambda_function" "chat" {
    642       + architectures                  = (known after apply)
    643       + arn                            = (known after apply)
    644       + code_sha256                    = (known after apply)
    645       + filename                       = "./.build/chat_lambda.zip"
    646       + function_name                  = "simplechat-chat"
    647       + handler                        = "index.lambda_handler"
    648       + id                             = (known after apply)
    649       + invoke_arn                     = (known after apply)
    650       + last_modified                  = (known after apply)
    651       + memory_size                    = 128
    652       + package_type                   = "Zip"
    653       + publish                        = false
    654       + qualified_arn                  = (known after apply)
    655       + qualified_invoke_arn           = (known after apply)
    656       + region                         = "us-east-1"
    657       + reserved_concurrent_executions = -1
    658       + response_streaming_invoke_arn  = (known after apply)
　　659       + role                           = (known after apply)
    660       + runtime                        = "python3.14"
    661       + signing_job_arn                = (known after apply)
    662       + signing_profile_version_arn    = (known after apply)
    663       + skip_destroy                   = false
    664       + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    665       + source_code_size               = (known after apply)
    666       + tags_all                       = {
    667           + "Environment" = "Dev"
    668           + "ManagedBy"   = "Terraform"
    669           + "Project"     = "simplechat"
    670         }
    671       + timeout                        = 30
    672       + version                        = (known after apply)
    673 
    674       + environment {
    675           + variables = {
    676               + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
    677               + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
    678             }
    679         }
    680 
    681       + ephemeral_storage (known after apply)
    682 
    683       + logging_config (known after apply)
　  684 
    685       + tracing_config (known after apply)
    686     }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-7d575ad1660f195740f319ea8a"

- STEP 4 の `cloudfront_distribution_id`："E30YFWL3YPTYRV"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-11T04:12:22.719000+00:00 2026/12/11/[$LATEST]fb275b771805484197d7df7070dddedb Using model: us.amazon.nova-lite-v1:0
2026-12-11T04:12:23.416000+00:00 2026/12/11/[$LATEST]fb275b771805484197d7df7070dddedb Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T04:12:23.420000+00:00 2026/12/11/[$LATEST]fb275b771805484197d7df7070dddedb REPORT RequestId: 466c8de8-338c-41b0-a81b-5193f3ae464d       Duration: 2474.82 ms    Billed Duration: 2809 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 333.40 ms
2026-12-11T04:13:12.687000+00:00 2026/12/11/[$LATEST]fb275b771805484197d7df7070dddedb Using model: us.amazon.nova-lite-v1:0
2026-12-11T04:13:14.752000+00:00 2026/12/11/[$LATEST]fb275b771805484197d7df7070dddedb Bedrock response: {"output": {"message": {"content": [{"text": "No problem at all! I understand that some problems can be challenging, and it's great that you're seeking help. Let's break it down together. Here are a few steps you can take to tackle difficult problems:\n\n1. **Understand the Problem**: Read the problem carefully. Try to identify what is being asked and what information is given. If it's a math problem, for example, make sure you understand all the variables and constants.\n\n2. **Break it Down**: Divide the problem into smaller, more manageable parts. This can make it easier to tackle each piece individually.\n\n3. **Identify the Type of Problem**: Determine what kind of problem you're dealing with. Is it a math problem, a logic puzzle, a physics question, etc.? Knowing the type can guide you to the right approach or formula.\n\n4. **Research or Recall Relevant Concepts**: If you're stuck, revisit the concepts or formulas that might be relevant. For example, if it's a math problem, make sure you understand the relevant theorems or formulas.\n\n5. **Work Through Examples**: Sometimes working through similar, simpler examples can give you insights into how to approach the problem.\n\n6. **Ask for Help**: Don't hesitate to ask for help from teachers, classmates, or online resources. Sometimes a fresh perspective can make all the difference.\n\n7. **Practice**: The more problems you solve, the better you'll become. Practice regularly to build your skills and confidence.\n\nIf you share the specific problem you're having trouble with, I can provide more targeted assistance. Just give me the details, and we'll work through it together!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 69, "outputTokens": 339, "totalTokens": 408, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T04:13:14.759000+00:00 2026/12/11/[$LATEST]fb275b771805484197d7df7070dddedb REPORT RequestId: a93ba81e-9153-424c-a8a2-c5dbe9f47844       Duration: 2072.26 ms    Billed Duration: 2073 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- `terraform.tfvars` に自分のAWSアカウントIDと許可するメールアドレスを設定した。
- AWS SSOでログインし、`aws sts get-caller-identity` で実行アカウントとロールを確認した。
- Amazon BedrockのNova Liteを呼び出せることを確認した。
- Terraformのstate保存用バケットを準備した。
- `terraform init`、`terraform fmt -check`、`terraform validate`、`terraform plan` を実行した。
- `terraform plan` で作成されるLambdaの設定を確認した。
- Terraformで初回デプロイを実行した。
- 認証なしでチャットAPIを呼び出し、`401 Unauthorized` になることを確認した。
- ブラウザからログインして質問を送信し、LambdaのログをCloudWatch Logsから確認した。
- `answer.md` に動作、公開範囲、構成、月額試算を記録した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
STEP 5の質問を2回送信し、どちらもLambdaからBedrockへリクエストされ、回答が返ることを確認した。

1回目：

- 使用モデル：`us.amazon.nova-lite-v1:0`
- 入力トークン数：1
- 出力トークン数：52
- 合計トークン数：53
- Lambda実行時間：2474.82 ms
- 課金対象時間：2809 ms
- 最大使用メモリ：90 MB

2回目：

- 使用モデル：`us.amazon.nova-lite-v1:0`
- 入力トークン数：69
- 出力トークン数：339
- 合計トークン数：408
- Lambda実行時間：2072.26 ms
- 課金対象時間：2073 ms
- 最大使用メモリ：90 MB
#### 公開範囲

- 画面はCloudFront経由で公開されている。
- 利用できるメールアドレスは、`allowed_emails` に設定したアドレスに限定されている。
- 認証なしでAPIにPOSTすると、`401 Unauthorized` が返った。
- したがって、ログインしない利用者はチャットAPIを利用できない。
- サインアップを自由に行える構成ではなく、許可された利用者だけがログインできる。
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

#### 構成

| 役割 | 対応するAWSサービス・Terraformリソース |
|---|---|
| 画面ファイルの保存 | S3 |
| 画面の配信 | CloudFront |
| 利用者の認証 | Amazon Cognito |
| APIの入口と認証 | API Gateway |
| アプリケーション処理 | Lambda |
| LLMによる回答生成 | Amazon Bedrock |
| 実行ログ | CloudWatch Logs |
| インフラの構成管理 | Terraform |

## 月額試算

前提：

- 利用者数：100人
- 1人あたりの利用：1日10回
- 利用日数：20日/月
- 月間質問数：20,000回
- 1回あたりの入力：69 tokens
- 1回あたりの出力：339 tokens
- モデル：`us.amazon.nova-lite-v1:0`

月間トークン数：

- 入力：20,000 × 69 = 1,380,000 tokens
- 出力：20,000 × 339 = 6,780,000 tokens

単価：

- 入力：$0.06 / 1M tokens
- 出力：$0.24 / 1M tokens

推論費用：

20,000 × ((69 / 1,000,000) × 0.06
+ (339 / 1,000,000) × 0.24)
= 約 $1.71/月

この金額は推論費用だけであり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsの料金は含まない。無料利用枠適用前の金額として扱う。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-[アカウント ID]-us-east-1 を削除しました。