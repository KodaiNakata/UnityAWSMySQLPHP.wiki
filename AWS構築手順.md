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

## 1.1.インスタンス作成
- リージョンを「東京」にする

![image](https://user-images.githubusercontent.com/22285365/213896897-84c673a5-fb91-495c-a586-f8163063c21f.png)

- 左側のメニューから「インスタンス」→「インスタンス」をクリック

![image](https://user-images.githubusercontent.com/22285365/213896929-916458fe-6b8f-4d8c-b1cf-9d82414dc75e.png)

- 右上の「インスタンスを起動」をクリック

![image](https://user-images.githubusercontent.com/22285365/213896952-d628367e-3717-4332-aefd-c432d97388ec.png)

- 名前とタグをつける（以下は空白）※名前とタグは任意

![image](https://user-images.githubusercontent.com/22285365/213897452-b479de61-a988-4379-821c-d353a43ef0af.png)

- アプリケーションおよびOSイメージ(Amazonマシンイメージ)でAMIを選択して（以下はAmazon Linux）、アーキテクチャを「64ビット(x86)」にする

![image](https://user-images.githubusercontent.com/22285365/213897026-23aa06d3-093c-4751-8c2d-374a25e7a244.png)

![image](https://user-images.githubusercontent.com/22285365/213897031-6a171e33-e9bf-43bc-a619-42a47cf29156.png)

- インスタンスタイプを「t2.micro」にする

![image](https://user-images.githubusercontent.com/22285365/213897119-8e9abc27-aaed-412f-b803-b7fe96baca9c.png)

- Keypair(login)の「Create new key pair」をクリックして、キーペア名（任意）とタイプ（以下はRSA）とプライベートキーファイル形式（以下は.pem）をつけた後、「キーペアを作成」をクリック

![image](https://user-images.githubusercontent.com/22285365/213897510-0480d093-928d-4cab-a794-ff69d32f8a93.png)

![image](https://user-images.githubusercontent.com/22285365/213897552-5431070e-6333-4955-9567-24aba1248724.png)

- ネットワーク設定で「からのSSHトラフィックを許可する」のプルダウンを選択する（任意）「インターネットからのHTTPSトラフィックを許可」、「インターネットからのHTTPトラフィックを許可」

![image](https://user-images.githubusercontent.com/22285365/213897966-6e808c33-5f88-4897-a24a-57abef6c0157.png)

- ストレージを設定で容量とSSDの種類を選択して（任意）、右側のインスタンスを起動をクリックする（※高度な詳細の設定部分は省略）

![image](https://user-images.githubusercontent.com/22285365/213898008-2f587545-d96d-4d93-92de-fd78286a1bb5.png)

![image](https://user-images.githubusercontent.com/22285365/213898047-705a484d-ec2d-441f-8e17-69bbf446cd9d.png)

- 成功と出ていればOK

![image](https://user-images.githubusercontent.com/22285365/213898052-7ef111ca-a84b-4e1f-a739-5a1d5455d5b9.png)

- インスタンスの表示をクリック後、インスタンスの状態が「実行中」と出ていればOK

![image](https://user-images.githubusercontent.com/22285365/213898121-5ffcd452-06bb-4faa-9392-812fc3892929.png)

## 1.2.EC2のセキュリティグループ作成
- EC2のダッシュボードを開き、左側の「ネットワーク＆セキュリティ」→「セキュリティグループ」を選択

![image](https://user-images.githubusercontent.com/22285365/213898195-1cf38c18-72b4-4cfa-acca-074e6306a1c1.png)

- 「default」ではないセキュリティグループIDをクリック

- 「インバウンドのルールを編集」をクリック

![image](https://user-images.githubusercontent.com/22285365/213898211-a043e6c6-3710-403c-8c2d-58ffbc6d6a66.png)

- 左下にある「ルールを追加」をクリック

![image](https://user-images.githubusercontent.com/22285365/213898306-4f4c69a6-78d7-4ece-b938-2dc38fcdf9a3.png)

- タイプを「MySQL/Aurora」でソースを「Anywhere-IPv4」を追加
- タイプを「MySQL/Aurora」でソースを「Anywhere-IPv6」を追加

![image](https://user-images.githubusercontent.com/22285365/213898344-c3643d32-b978-435a-bc77-fbc6b058bda5.png)

- 右下の「ルールを保存をクリック」

![image](https://user-images.githubusercontent.com/22285365/213898358-1e91a9b6-3e11-4e48-907e-8c9536b2d518.png)

- 正常に変更されましたと出ればOK

![image](https://user-images.githubusercontent.com/22285365/213898439-043ad06f-98e3-4fa1-b761-12752354e2ea.png)

## 1.3.EC2インスタンス接続確認（※以下はTeraTermを使用（TeraTermインストール手順は省略））

- TeraTermを起動

![image](https://user-images.githubusercontent.com/22285365/213898795-250b1735-1c84-4d8e-baa1-90711819cb57.png)

- EC2のダッシュボードの左側にある「インスタンス」をクリック

![image](https://user-images.githubusercontent.com/22285365/213898901-28d20282-f27b-4968-904e-1e4cc6629f1a.png)

- 接続したいインスタンスIDをクリック後、パブリックIPv4アドレスをTeraTermのホストに入力して、OKをクリック

![image](https://user-images.githubusercontent.com/22285365/213898987-94b82820-0e41-4098-9bc9-47e9cd1d4352.png)

- 「このホストをKnown hostsリストに追加する」にチェックを入れた状態で続行をクリック

![image](https://user-images.githubusercontent.com/22285365/213899001-886bc6dc-5d7c-4408-88fb-a9a971d113d0.png)

- SSH認証でユーザ名とパスフレーズを入力（任意）して、認証方式を「RSA/DSA/ECDSA/ED25519鍵を使う」を選択して、pemファイルのパスを入力して、OKをクリック

![image](https://user-images.githubusercontent.com/22285365/213899074-3409de54-d8dc-4662-a892-48287b941d39.png)

- 以下のようにエラーがなければ接続OK

![image](https://user-images.githubusercontent.com/22285365/213899201-e4d0357d-c2c7-4ec0-bc4a-6edac769f5ea.png)

## 1.4.EC2にApacheをインストール

- TeraTermのコンソール画面で「sudo -i」を入力して、$→#に切り替わることを確認（管理者権限でコマンドを実行できる）

- 「yum install httpd」を入力して、「y」を入力する

![image](https://user-images.githubusercontent.com/22285365/213899286-d69b576d-2f60-4ac3-9ea4-dd57999b9900.png)

- 「Complete!」と表示されたらOK（Apacheのインストールが完了）

![image](https://user-images.githubusercontent.com/22285365/213899299-68886018-1fc1-4698-be26-d483917da14d.png)

- 「systemctl start httpd」を入力して、Apacheを起動する

- 「systemctl status httpd」を入力して、Apacheが起動しているか（以下の緑文字のactive(running)になっているか）確認する

![image](https://user-images.githubusercontent.com/22285365/213899383-715de000-f645-4ff2-9958-e3bf4c3ad24d.png)

- ブラウザのURLにパブリックIPv4アドレスを入力後、以下の画面が表示されればOK

![image](https://user-images.githubusercontent.com/22285365/213899426-ea70f444-6de5-41ef-852d-5e20b4472b14.png)

## 1.5.EC2にPHPをインストール

- TeraTermのコンソール画面で「sudo -i」を入力して、$→#に切り替わることを確認（管理者権限でコマンドを実行できる）

- 「yum install php」を入力して、「y」を入力する

![image](https://user-images.githubusercontent.com/22285365/213899619-3ded94e9-3693-4d26-a495-d5781a3a3c39.png)

- 「Complete!」と表示されたらOK（PHPのインストールが完了）

![image](https://user-images.githubusercontent.com/22285365/213899628-355db805-2e38-4129-b2ce-b54a32fff67b.png)

- 「systemctl restart httpd」を入力して、Apacheを再起動する

- 「systemctl enable httpd」を入力して、Apacheを自動起動するように設定する

## 1.6.EC2にPHP-PDOをインストール（PDOクラスを使用しない場合は1.7へ飛ばす）

- TeraTermのコンソール画面で「sudo -i」を入力して、$→#に切り替わることを確認（管理者権限でコマンドを実行できる）

- 「yum install php-pdo」を入力して、「y」を入力する

![image](https://user-images.githubusercontent.com/22285365/213906029-b65e808d-d627-4d57-8aa5-2973aa9a472b.png)

- 「Complete!」と表示されたらOK（PHP-PDOのインストールが完了）

![image](https://user-images.githubusercontent.com/22285365/213906071-23d76d2f-a8b3-462a-9654-1fdce501ab42.png)

- 「systemctl restart httpd」を入力して、Apacheを再起動する

## 1.7.EC2にPHP-MySQLをインストール（MySQLを使用しない場合は1.8へ飛ばす）

- TeraTermのコンソール画面で「sudo -i」を入力して、$→#に切り替わることを確認（管理者権限でコマンドを実行できる）

- 「yum install php-mysql」を入力して、「y」を入力する

![image](https://user-images.githubusercontent.com/22285365/213906913-c3010707-21cf-4f74-9ee5-bae4c886ec17.png)

- 「Complete!」と表示されたらOK（PHP-MySQLのインストールが完了）

![image](https://user-images.githubusercontent.com/22285365/213906966-bfab4fed-497c-4cd9-980f-7d131b215c16.png)

- 「systemctl restart httpd」を入力して、Apacheを再起動する

## 1.7.EC2にMySQLをインストール

- TeraTermのコンソール画面で「sudo -i」を入力して、$→#に切り替わることを確認（管理者権限でコマンドを実行できる）

- 「yum install mysql」を入力して、「y」を入力する

![image](https://user-images.githubusercontent.com/22285365/213903978-95eb9b96-e3bb-4f49-802b-80d7172098c1.png)

- 「Complete!」と表示されたらOK（MySQLのインストールが完了）

![image](https://user-images.githubusercontent.com/22285365/213903995-a9d0b03b-bda3-4a53-8efe-4fc9175c2188.png)

- 「systemctl restart httpd」を入力して、Apacheを再起動する

# 2.RDS

## 2.1.DBの作成

- RDSのダッシュボードを開き、「データベースの作成」をクリック

![image](https://user-images.githubusercontent.com/22285365/213899915-5036607f-f085-4ab8-81b5-e3c76916310f.png)

![image](https://user-images.githubusercontent.com/22285365/213899945-a5d1f0fb-336e-41d2-a3d4-bfe14ed672d1.png)

- データベース作成方法を選択で「標準作成」を選び、エンジンのオプションで「MySQL」を選択

![image](https://user-images.githubusercontent.com/22285365/213899983-eb5f1102-b3a9-490a-93c9-a2ab376d2cd8.png)

- 画面を下にスクロールしてテンプレートで「無料利用枠」を選択

![image](https://user-images.githubusercontent.com/22285365/213900019-939c7ed3-7135-42d8-a653-0d23c22a5370.png)

- DBインスタンス識別子、マスタユーザー名、マスタユーザーのパスワードを任意で入力

- 画面を下にスクロールしてパブリックアクセスで「あり」を選び、既存のVPCセキュリティグループで「default」の隣の「×」をクリックして、コンボボックスから前章で作成したAmazonEC2のセキュリティグループを選択

![image](https://user-images.githubusercontent.com/22285365/213900099-813deea9-052b-41c2-90aa-26723b551447.png)

- 追加設定のデータベース選択肢の最初のデータベース名を任意で入力

- 画面一番下にある「データベースの作成」をクリック

![image](https://user-images.githubusercontent.com/22285365/213900129-62324260-a511-4c6d-b699-68ee811d2878.png)

- ステータスが「利用可能」になるまで待機（※時間がかかる）

![image](https://user-images.githubusercontent.com/22285365/213900342-e1e20560-7864-4b04-83fd-008c27b8fbac.png)

## 2.2.RDSデータベース接続確認（※以下はA5を使用（A5インストール手順は省略））

- データベースの追加時に基本タブで「ホスト名」には「RDSのDBインスタンスのエンドポイント（DB識別子のリンクをクリック→接続とセキュリティのエンドポイントで確認）」、「ポート番号」には「DBインスタンスのポート（DB識別子のリンクをクリック→接続とセキュリティのエンドポイントで確認）」、「ユーザーID」には「マスタユーザー名」、「パスワード」には「マスタユーザーのパスワード」を入力して、テスト接続をクリックする

- 以下のように接続に成功した場合、OKをクリックする

![image](https://user-images.githubusercontent.com/22285365/213900770-a978d2a1-805f-4859-bf59-8b7fe3bb2c92.png)