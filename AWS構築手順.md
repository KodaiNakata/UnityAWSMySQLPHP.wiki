# 0.AWSアカウント作成（ルートユーザーとIAMユーザーのアカウントを作成済みの場合は手順１へ飛ばす）

## 0.1.ルートユーザーのアカウント作成
- 右のURLにアクセス（https://aws.amazon.com/jp/）
- 下記画像の「コンソールにサインイン」をクリック
![image](https://user-images.githubusercontent.com/22285365/203486145-05594d0a-74e4-486b-8c33-0a062de93052.png)
- 下記画像の「新しいAWSアカウントの作成」をクリック
![image](https://user-images.githubusercontent.com/22285365/203486806-15551ec6-eb75-4770-b3e0-fac0da881ccc.png)
- 「ルートユーザーのEメールアドレス」と「AWSアカウント名」を入力
![image](https://user-images.githubusercontent.com/22285365/203488334-7ac229bc-f81f-47ed-b17c-18e2287f156e.png)

## 0.2.IAMユーザーのアカウント作成
- ルートユーザーでサインインして、以下の「IAM」というサービスを開く（リンクがない場合は検索欄にIAMを入力後に開く） 
![image](https://user-images.githubusercontent.com/22285365/203493333-def01479-127a-45c9-a599-ace61e6b99ad.png)
- アクセス管理の「ユーザー」をクリック
![image](https://user-images.githubusercontent.com/22285365/203498471-0459d410-4849-4546-aa53-c74d09273e74.png)
- 「ユーザーを追加」をクリック
![image](https://user-images.githubusercontent.com/22285365/203498606-9c7ac825-c146-4a76-b17e-71b18d808610.png)
- ユーザー名の入力とAWSアクセスの種類をチェックする

※パスワード・AWSマネジメントコンソールへのアクセスをチェックした場合はコンソールのパスワードの入力とパスワードのリセットが必要のチェックを実施する

![image](https://user-images.githubusercontent.com/22285365/203499708-2e36c723-f4c1-400e-bbbf-9704bbccf698.png)

- 以下のグループを選択して次へ（※グループがない場合はグループ作成を実施する（個人で作成方法を調べてね））

![image](https://user-images.githubusercontent.com/22285365/203500038-7359f21a-9d63-46b9-a1a4-bdc516fe412c.png)

- タグの追加して次へ（※タグの追加は任意のため飛ばしてもよい）
![image](https://user-images.githubusercontent.com/22285365/203500978-747c4691-d22e-4bb6-924b-6aa4e6821559.png)

- IAMユーザーの情報に問題がないか確認して「ユーザーの作成」をクリック

- 「成功」と緑色の文字が出たら「csvのダウンロード」をクリックして任意のフォルダにダウンロード後、「閉じる」をクリック

# 1.EC2（IAMユーザーでサインインすること）

## 1.1インスタンス作成
- 


# 2.RDS