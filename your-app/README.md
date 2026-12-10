# アプリ名
実家の味を！再現レシピapp！！
## このアプリは何か
対象者:一人暮らしの人
困りごと:実家の味が恋しい
　　　　 作る度に電話するのは面倒くさい
　　　　 実家に帰ってメモを取るのも面倒くさい

## 使い方
質問の例を3つと、どんな答えが返るかを書く。
Q.炊き込みご飯のレシピを教えて。
A.炊き込みご飯のレシピを出力。

Q.カレーのレシピを教えて。
A.カレーのレシピを出力。

Q.肉じゃがのレシピを教えて。
A.肉じゃがのレシピを出力。

## 起動手順
1. ターミナルで `export OPENAI_API_KEY=sk-********`（キーはファイルに書かない）
2. `cd your-app/keyword-app`
3. `python init_db.py`（keyword-app・vector-appのとき。資料を変えたら毎回）
4. `python main.py` を実行し、「ポート」タブから8001番を開く

## 出発点にした sample-app と狙ったレベル
keyword-app（`your-app/keyword-app/` を書き換えた）。レベル1（→ 2を目指す）

## 変えた場所
| ファイル | 変えたこと | 理由 |
| --- | --- | --- | --- |
| your-app/keyword-app/data/family-recipe | .mdファイルとして新たに追加した | レシピアプリのレシピ(資料)を保存するため |
| your-app/keyword-app/llm.py | 7,9行目を変更 | レシピアプリ用にLLMへの指示を変更した |
| your-app/keyword-app/static/index.html| 6,14,15,21行目を変更 | 表示されるタイトルや入力例をレシピアプリ用に変更 |
|  |  |  |

## 評価と限界
評価用質問10問の結果（第8回の evaluation.md と同じ形）。
できないこと、公開しない理由。

## 資料の出典（keyword-app・vector-appの場合）
入手方法と利用許可。

## 調べて入れたこと（さらに発展の場合）
何を調べ、どこに入れたか。

## 作業で使用するファイル
・session08/design.md
・your-app/keywoed-app/data/session01.md
・your-app/RWADME.md

## 作業のログ
第9回(2026年12月4日)
・制作物の決定→実家の味を再現！レシピ表示app！！
・扱うappの決定→keyword-app
・session08/exercise/design.mdの編集(完了したので最終提出前に確認を行う予定)
・your-app/keywoed-app/data/session01.mdの編集(コメントアウトの追加)
・your-app/RWADME.mdの編集(session09から雛形をコピーし使い方の部分まで書き込んだ)
・dataに入力するレシピの内容の作成(実際に入力はしていない)

