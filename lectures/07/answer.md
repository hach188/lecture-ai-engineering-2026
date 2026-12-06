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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E6LZZ01KGQM4A"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:20:53.895000+00:00 2026/12/06/[$LATEST]8deeece08acd48a4a473c2ec1c90a978 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:20:57.549000+00:00 2026/12/06/[$LATEST]8deeece08acd48a4a473c2ec1c90a978 Bedrock response: {"output": {"message": {"content": [{"text": "運動学（きねまてぃくす、kinematics）と動力学（だんりきがく、dynamics）は、物体の運動を研究する物理学の分野ですが、それぞれ異なる側面に焦点を当てています。\n\n### 運動学\n運動学は、物体の運動の記述に焦点を当てます。具体的には、物体の位置、速度、加速度などの運動パラメータを時間の関数として表現します。力学的な要因（質量、力など）には関与せず、純粋に幾何学的な観点から運動を研究します。\n\n- **位置（Position）**: 物体の位置を空間座標系で表します。\n- **速度（Velocity）**: 位置の時間変化率。ベクトル量です。\n- **加速度（Acceleration）**: 速度の時間変化率。ベクトル量です。\n\n### 動力学\n動力学は、物体の運動の原因に焦点を当てます。つまり、力やトルクなど、物体の運動を変化させる原因とその影響を研究します。運動学に加え、力学的要因を考慮に入れます。\n\n- **力（Force）**: 物体の運動を変化させる原因。ベクトル量です。\n- **質量（Mass）**: 物体の運動抵抗の尺度。\n- **運動量（Momentum）**: 物体の質量と速度の積。ベクトル量です。\n- **トルク（Torque）**: 回転運動における力の回転効果。ベクトル量です。\n\n### 関係\n運動学と動力学は密接に関連しています。運動学的な分析から得られた速度や加速度は、動力学的な分析に必要な情報となります。また、動力学的な分析から得られた力や加速度は、運動学的な分析に役立ちます。\n\n### ニュートンの運動方程式\n動力学を数式的に表現する場合、ニュートンの運動方程式がよく用いられます。\n\n- **第一法則（慣性の法則）**: 物体は静止しているか、一定速度で直線運動している限り、その状態が変わることはない。\n"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 10, "outputTokens": 512, "totalTokens": 522, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:20:57.556000+00:00 2026/12/06/[$LATEST]8deeece08acd48a4a473c2ec1c90a978 REPORT RequestId: 46d2b7b5-2dcf-409b-957a-28faafceda54      Duration: 5454.82 ms    Billed Duration: 5795 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 339.88 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：simplechatのデプロイまで、最後までできました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：授業で解説された範囲
- 気づき・疑問：AWSサービスの内容がよくわからなかったのでterraform.tfvarsの内容を後で復習します。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
