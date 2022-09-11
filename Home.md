# 2022年8月の作業内容

- スコア用のテーブルの作成

- スコアデータ取得後、ランキングのフォームに表示させる（バグあり）

# 9月やること

- スコア用のテーブルにサンプルデータを入れる

- スコアの取得処理と登録処理の修正

# メモ
CREATE TABLE score_tbl(
    score_id INT(11) AUTO_INCREMENT NOT NULL, 
    name VARCHAR(30) NOT NULL ,
    score INT(11) NOT NULL,
    PRIMARY KEY (score_id));