# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
   STEP 1 合格
   STEP 2 不合格（指示を変更したため）
   STEP 3 合格（agent.pyをrestoreしたため)
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
　　instructions_shaが異なっていた。検索は、回（lecture）とページ番号（page）を返している
　　→ 原因は検索ではなく、指示の変更
- 気づき・疑問：
　　LLMを使ってコードチェックを行える、ということを知った。
## 宿題

AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name 予備モデル

uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000

宿題.pdfの３ページ参照
<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：予備のモデルで、同じゲートを 3 回まわしてベースラインと比べる
- 結果：
- 気づき・疑問：

