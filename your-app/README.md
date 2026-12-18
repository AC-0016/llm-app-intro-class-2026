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
| --- | --- | --- |
| session08/exercise/design.md | 評価用質問 | 評価用質問を記載した |
| session08/exercise/design.md | レベル3実装内容 | レベル3で実装する予定の機能について記載した |
| your-app/keyword-app/data/family-recipe | .mdファイルとして新たに追加した | レシピアプリのレシピ(資料)を保存するため |
| your-app/keyword-app/static/index.html | 6,14,15,21行目を変更 | 表示されるタイトルや入力例をレシピアプリ用に変更 |
| your-app/keyword-app/static/index.html | 14,15,16,17行目 | 資料にあるレシピを一覧表示するボタンを追加するため |
| your-app/keyword-app/static/style.css | 5～12,21～32 | レシピ一覧ボタンのデザイン用に変更 |
| your-app/keyword-app/static/app.js | 9～68 | 表示と閉じるの役割を兼ねた表示ボタンにするため |
| your-app/keyword-app/static/main.py | 111～122 | 登録したレシピをブラウザに渡し、一覧ボタンで表示させるため |
| your-app/keyword-app/llm.py | 7,9行目を変更 | レシピアプリ用にLLMへの指示を変更した |
| --- | --- | --- |


## 評価と限界
評価用質問10問の結果（第8回の evaluation.md と同じ形）。
できないこと、公開しない理由。

## 資料の出典（keyword-app・vector-appの場合）
入手方法と利用許可。

## 調べて入れたこと（さらに発展の場合）
何を調べ、どこに入れたか。

## 作業で使用するファイル

- `session08/design.md`
- `your-app/keyword-app/data/family-recipe.md`
- `your-app/keyword-app/static/index.html`
- `your-app/keyword-app/static/style.css`
- `your-app/keyword-app/static/app.js`
- `your-app/keyword-app/static/main.py`
- `your-app/keyword-app/static/main.py`
- `your-app/keyword-app/llm.py`
- `your-app/vector-app/data/family-recipe.md`

## 作業のログ

### 第9回(2026年12月4日)

- 制作物の決定→実家の味を再現！レシピ表示app！！
- 扱うappの決定→keyword-app
- `session08/exercise/design.md`の編集(完了したので最終提出前に確認を行う予定)
- `your-app/keywoed-app/data/session01.md`の編集(コメントアウトの追加)
- `your-app/RWADME.md`の編集(session09から雛形をコピーし使い方の部分まで書き込んだ)
- dataに入力するレシピの内容の作成(実際に入力はしていない)

### 2026年12月8日

- 資料作成完了
- chatGPTに表形式になる.mdに書き換えてもらった

### 2026年12月9日

- `your-app/keyword-app/data`の`session01.md`を削除
- `your-app/keyword-app//data`に新しく`family-recipe.md`を追加
- `your-app/keyword-app/data/family-recipe.md`にレシピ資料を記載
- `python inti_db.py`で資料を保存した
- `your-app/static/index.html`をレシピ用に変更

### 2026年12月10日

- `your-app/README.md`に変更したファイル,変更した項目,変更した理由を記述

### 第10回

#### 2026年12月11日

- APIkeyを使用し問題なく動作することを確認→**レベル1達成**
- `session08/exercise/design.md`に評価用質問を記載

#### レベル2の作業

- 画面に資料(family-recipe)に保存した料理を一覧で表示する機能を作成することを決定
- `your-app/keyword-app/static/index.html`をレシピ一覧ボタン配置版に変更(14,15,16,17行目)
- `your-app/keyword-app/static/style.css`をレシピ一覧ボタン用フォントとサイズの設定
- `your-app/keyword-app/static/main.py`をレシピ一覧ボタン用に変更
- `your-app/keyword-app/static/app.js`をレシピ一覧表示可能に変更
- `your-app/README.md`に変更したファイル,変更した項目,変更した理由を記述

**レベル2到達**

#### レベル3の作業

#### 2026年12月18日

- レベル3の到達条件を確認
- レベル3の実装に必要なファイルと変更箇所を確認
- `session08/design.md` に、1つの質問に対してキーワード検索とベクトル検索を実行し、検索結果をまとめて1つの回答を出力する方針を記載
- `your-app/vector-app/data/` に `family-recipe.md` を追加
- `your-app/README.md` を最新版に更新