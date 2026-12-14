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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：E2QIC3ILJPGYJ9
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T05:51:03.457000+00:00 2026/12/07/[$LATEST]0e2aca70a85f4686a31d8b829a87020c Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:51:04.117000+00:00 2026/12/07/[$LATEST]0e2aca70a85f4686a31d8b829a87020c Bedrock response: {"output": {"message": {"content": [{"text": "Amazon S3は、オンラインストレージサービスです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 13, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:51:04.138000+00:00 2026/12/07/[$LATEST]0e2aca70a85f4686a31d8b829a87020c REPORT RequestId: d0257f60-3cc6-45b8-92e8-a93eadb6420e      Duration: 2462.67 ms    Billed Duration: 2784 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 320.99 ms
```

- 気づき・疑問：ログイン前に同じAPIへ質問すると401になり、ログイン後の質問にはLambdaのログにモデル名と回答が記録された。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2の2-2まで実施。発展2-1のエイリアス設定は自分で編集し、以降のAWS操作・測定・記録はCodexに依頼した。2-2では3回の報告を読んで判断した。
- やったこと：TerraformでチャットアプリをAWSにデプロイし、ログイン後のS3への質問と未ログイン時の401を確認した。Nova Lite、Nova Micro、Geminiの応答を比較した。発展2ではLambdaの版ごとの配信と切り戻しを試し、出力上限が短いGreenの全体切り替えを見送った。

- 基礎の記録
  - 動作：2026年12月7日14:51（日本時間）のCloudWatch Logsで、Amazon Nova Liteが「Amazon S3は、オンラインストレージサービスです。」と回答したことを確認した。入力は18トークン、出力は13トークンで、Lambdaの実行時間は2,462.67ミリ秒だった。
  - 公開範囲：URLを知っている人はログイン画面を開ける。質問を送るにはログインが必要で、未ログインでAPIを呼ぶと401になった。教材の設定では、利用者は管理者が招待し、画面からの新規登録はできない。
  - 構成：画面のファイルをS3に保存し、CloudFrontがブラウザに配信する。ログインはCognitoが担当する。質問はAPI GatewayからLambdaのPython関数に渡り、LambdaがBedrockのNova Liteを呼び出す。実行結果はCloudWatch Logsで確認できる。Terraformのstateは、画面用とは別のS3バケットに保存する。
  - 月額試算：100人が1日10回、月20日質問すると仮定し、月20,000回とした。毎回が今回と同じ入力18・出力13トークンなら、月の入力は36万トークン、出力は26万トークンになる。Nova Liteの単価は100万トークン当たり入力0.06米ドル、出力0.24米ドルなので、推論料は月0.36 × 0.06 ＋ 0.26 × 0.24 ＝ 0.084米ドルと見積もった。無料利用枠を適用する前のBedrock推論料のみを対象とした。

- AIツールを使った箇所と、自分で確かめた範囲：Codexにコマンドの意味、AWSサービスの役割、ログの読み方、料金の計算方法、記入例を聞いた。VS Codeでのコマンド実行、ブラウザでのログインと質問送信、未ログイン時の401応答、CloudWatch Logsの数値は自分で確認した。発展2ではエイリアス用の設定を自分で編集し、以降のコマンド実行・集計・記録をCodexに依頼した。
- 気づき・疑問：TerraformでLambdaにPythonコードを登録し、画面から質問を送ると、そのコードが実行されることが分かった。Lambdaのログで、使ったモデルと回答、実行時間を確認できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：同じ質問に対する回答を比較するため、`terraform.tfvars` の `model_id` を Nova Lite から Nova Micro に変更した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。更新対象は `aws_lambda_function.chat` で、環境変数 `MODEL_ID` が `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変わった。
- 変更の前後の結果：「Amazon S3は何をするサービスですか？ 日本語で1文で答えてください。」と両方のモデルに質問した。Nova Liteの回答は「Amazon S3は、オンラインストレージサービスです。」、Nova Microの回答は「Amazon S3は、大規模なデータの長期保存やバックアップ、およびクラウドベースのアプリケーションのデータストレージとして利用される高耐久性のオブジェクトストレージサービスです。」だった。この試行では、Microは長期保存とバックアップという具体的な用途も挙げた。変更後のログには `Using model: us.amazon.nova-micro-v1:0` とあり、`Bedrock response` の本文も画面の回答と一致した。
- 戻し方と、戻した結果：`model_id` を元の `us.amazon.nova-lite-v1:0` に戻し、変更計画を確認して再適用した。適用結果は `0 added, 1 changed, 0 destroyed`。同じ質問を送り、ログに `Using model: us.amazon.nova-lite-v1:0` が出て、画面とログの回答も一致した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：GoogleのGemini APIに接続し、`gemini-3.5-flash-lite` を使った。
- API の仕様（認証・リクエストとレスポンスの形）：`generateContent` にPOSTで質問を送った。認証には `x-goog-api-key` ヘッダーを使った。質問と会話履歴は `contents` に入れ、利用者の発言を `user`、AIの発言を `model` として送った。回答は `candidates[0].content.parts` の `text` から取り出し、トークン数は `usageMetadata` で確認した。
- API キーの渡し方：手元の `.env` からAWS CLIを通じて、キーをSecrets Managerに保存した。Lambdaには環境変数 `GEMINI_SECRET_ARN` で保存先の識別子を渡した。Lambdaの実行ロールにそのキーを読み取る権限を付け、Pythonから `GetSecretValue` で取得した。
- 観測した失敗と、その原因・修正の根拠：今回の接続確認ではエラーは観測しなかった。VS Codeからの直接呼び出しはHTTP 200で桃太郎の回答が返り、Lambda経由でもS3についての回答がブラウザに表示された。
- 動作の結果（Lambda のログなど）：Nova Lite・Nova Microのときと同じ質問を送り、画面に「Amazon S3は、大規模なデータの長期保存やバックアップ、およびクラウドベースのアプリケーションのデータストレージとして利用される高耐久性のオブジェクトストレージサービスです。」と表示された。Lambdaのログでは、モデルは `gemini-3.5-flash-lite`、入力19トークン、出力28トークン、実行時間は3,051.41ミリ秒だった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：切り戻しの計画は Plan: 0 to add, 1 to change, 1 to destroy. だった。適用後に同じ質問を送り、ログに Using model: us.amazon.nova-lite-v1:0 が出たことと、Bedrockの回答が画面表示と一致したことを確認した。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：同じS3の質問を30回送り、エラーが0件で、Greenの回答がS3の用途を述べており、初回起動を除く実行時間の中央値がBlueの2倍以内なら切り替える。Greenが3件未満、または比較用の実行時間が取れなければ追加測定する。
- 2-1 Green の変更：Blueはバージョン1（Nova Lite）。GreenはモデルだけをNova Microに変更したバージョン2。`live` はBlueを指したまま、Greenに10%を流した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`（API GatewayのデプロイとLambdaの許可を置換）。10%配信 `Plan: 0 to add, 2 to change, 0 to destroy.`（関数とエイリアス）。全体切り替えと通常の切り戻しはどちらも `Plan: 0 to add, 1 to change, 0 to destroy.`（エイリアスのみ）。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：同じS3の質問を30回送った。Blue（Nova Lite）は26回、Green（Nova Micro）は4回で、エラーは両方0件。起動時間を含む回を除いたLambda実行時間の中央値はBlueが426.14 ms（24回）、Greenが448.73 ms（2回）。Greenの4件すべてで保存用途に触れたが、「ファイルストレージ」と表現した回答もあり、S3を正確に説明するには「オブジェクトストレージ」が適切。試験はエイリアスを直接呼び出して行い、変更後のブラウザ経由の動作は未確認。
- 2-1 切り替えたか、切り戻したか、その理由：Greenが3件以上あり、エラーはなく、実行時間の中央値がBlueの約1.05倍で、回答も事前に決めた用途の基準を満たしたため、いったん全体をGreenに切り替えた。 切り替え後は30回すべてバージョン2で成功した。その後、切り戻しの練習としてBlueに戻し、バージョン1のNova Liteの回答を確認した。
- 2-1 切り戻しにかかった時間：22.1秒。Terraformのplan開始から、保存したplanのapply完了までを計測した。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：CLIで `live` をバージョン2に直接変更した。Terraformは `Plan: 0 to add, 1 to change, 0 to destroy.` と表示し、保存したコードのバージョン1に戻す変更を検出した。切り戻したBlueを正とし、planを適用して `live = 1` を再確認した。
- 2-2 使った AI と、指示（貼り付け）：Codexを使用。依頼は「あなたの方で実行してanswer.mdに書いてもらえますか」。2-2の試験条件はCodexが教材に沿って設定した。Blueと同じNova Liteで、Greenだけ出力上限を512から16トークンに下げる。エラー0件、起動直後を除く応答時間の中央値がBlueの2倍以内、回答の途中終了（`stopReason = max_tokens`）が0件なら切り替える。Greenが3件未満なら追加測定する。デプロイ前、測定後、最終適用前に本人が判断する。
- 2-2 ① デプロイの報告と、自分の判断：Codexが講義用アカウントと学生ロールの一致を確認した。`Plan: 0 to add, 2 to change, 0 to destroy.` で、変更はLambda関数と `live` の2件、削除・置き換えは0件だった。Blueと同じNova Liteで出力上限だけを変え、10%で試す計画を読んで「承認して10%で試す」と回答した。
- 2-2 ② カナリアの状況の報告と、自分の判断：同じ質問（S3のバックアップ用途とアクセス管理を一文ずつ説明）を60回送った。最初の30回ではGreenが2回だったため、さらに30回測った。Blue（版1）は55回、エラー0件、実行時間の中央値842.33 ms（初回起動を除いた55回）、途中終了0件。Green（版3）は5回、エラー0件、中央値404.65 ms（同4回）、5件ともログで `stopReason = max_tokens`。回答の一例は「Amazon」で途切れ、アクセス管理の説明に届かなかった。途中終了0件という条件を満たさず、「承認して切り戻し計画を作る」と判断した。
- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しの計画は `Plan: 0 to add, 1 to change, 0 to destroy.` で、変更対象は `aws_lambda_alias.live` だけだった。「承認して切り戻す」と回答した。 適用結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。切り戻し後の10回はすべてBlue（版1、Nova Lite）で、エラー0件、途中終了0件だった。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：2-1はエイリアスの設定を自分で書き、その後の実行・集計はCodexに代行してもらった。2-2では、エラー0件という集計に加えて、回答本文とログの終了理由を照合した報告を読み、切り戻しを選んだ。 2-2の3か所では都度承認を求められ、承認前の適用はなかった。

## 片付け

- 片付けの状況：完了（2026年12月14日）
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。
- 発展1でAWS Secrets Managerに保存したGemini APIキーのシークレットも削除した。
- 削除後、AWS CLIを使用して、S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logs、IAMロール及びSecrets Managerに、今回の演習で作成した対象リソースが残っていないことを確認した。
