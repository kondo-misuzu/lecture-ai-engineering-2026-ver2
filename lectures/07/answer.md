# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E3SB4SM79ZIKZR"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T17:09:25.969000+00:00 2026/12/02/[$LATEST]0660ea57ba7a47bf968350b4f6520ca9 Using model: us.amazon.nova-lite-v1:0
2026-12-02T17:09:27.039000+00:00 2026/12/02/[$LATEST]0660ea57ba7a47bf968350b4f6520ca9 Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどんなことをしたい気分ですか？映画を見たり、本を読んだり、リラックスしたりするのもいいかもしれませんね。何か特別なことを計画していますか、それともアドバイスや情報を探しているのでしょうか？何でもお気軽に聞いてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 65, "totalTokens": 71, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T17:09:27.050000+00:00 2026/12/02/[$LATEST]0660ea57ba7a47bf968350b4f6520ca9 REPORT RequestId: e4fa6b84-790c-441e-98e6-c904d2231613    Duration: 2800.47 ms    Billed Duration: 3129 msMemory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 327.62 ms
```

- 気づき・疑問：planコマンドで確認することで、変更を実行する前に変更内容が適切かどうか確認できることがわかった。AIを使って実装がすぐに行えるようになった分、想定外の変更が実行されてしまう可能性もあるため、planコマンドを用いて確認することが大事なのだと気づいた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWSにログインし、planで公開範囲や権限を確認した後、初回デプロイを行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
-- 構成：Amazon Cognitoで利用者の認証を行った後、利用できる仕組みになっている。画面の配信はAmazon CloudFrontで行い、画面ファイルの保存はAmazon S3で行っている。また、回答の生成はAmazon Bedrockで行っている。
-- 公開範囲：利用するには認証を行う必要がある。認証なしでログインしようとした場合は利用できないことの確認も実施済みである。
-- 動作：公開後のアプリにログインし「こんばんは」と送ったところ、回答が返ってきた。
-- 月額試算：今回使用している、Amazon nova liteは、100万トーク当たり、入力トークンが$0.06、出力トークンが$0.24となっている。人の利用者が1日あたり約10回利用するとし、1回あたりの入力を1000トークン、1回あたりの出力を500トークンとすると、月額試算は$0.27(約43円)になる。
- AI ツールを使った箇所と、自分で確かめた範囲：月額試算はAIツールを使って行った。1Mあたりの入力・出力トークンの価格は自分で確かめた。AIツールは試算方法を調べることに使った。
- 気づき・疑問：使用するモデルによって、かかる費用に差があることがわかった。月額試算をするには、利用トークン数も考える必要があり、自分で実際に何度か使ってトークン数を確認し、その数をもとに試算すると良さそうだと気づいた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。
