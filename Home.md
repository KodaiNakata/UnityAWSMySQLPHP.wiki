# 2022年9月の作業内容

- スコア用のテーブルにサンプルデータを入れる

- スコアの取得処理と登録処理の修正

- スコアのランキングの表示(Debug.Logで)

# 10月やること

- スコアのランキングをビュー内に表示

- スコアの登録処理の動作確認

# メモ
CREATE TABLE score_tbl(
    score_id INT(11) AUTO_INCREMENT NOT NULL, 
    name VARCHAR(30) NOT NULL ,
    score INT(11) NOT NULL,
    PRIMARY KEY (score_id));