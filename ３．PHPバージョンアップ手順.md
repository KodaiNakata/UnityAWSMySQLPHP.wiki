# 1.0.PHPバージョンアップ手順（※AWS構築完了が前提）（参考URL：https://omkz.net/ec2-php8-laravel8/）

- 「php -v」を打ってPHPのバージョンを確認

![image](https://user-images.githubusercontent.com/22285365/214068093-0e333bca-e3af-4905-ad9a-1338e2dece16.png)

- 「yum -y remove php-*」でコマンドを打ってPHPパッケージをすべてアンインストールする

![image](https://user-images.githubusercontent.com/22285365/214068705-d1182270-f1ec-433c-bc67-4b41d0eb8eb0.png)

- 「yum update -y amazon-linux-extras」でamazon-linux-extrasをすべてアップデートする

![image](https://user-images.githubusercontent.com/22285365/214069895-e2f6c4c1-e492-4a75-ac18-5fb8e78ab382.png)

- 「amazon-linux-extras」で使用中のパッケージと使えるパッケージを確認

![image](https://user-images.githubusercontent.com/22285365/214070794-28f796da-5b05-4235-a7a5-76eee17477b7.png)

- 「amazon-linux-extras enable php8.1」でPHP8.1を使えるようにする

![image](https://user-images.githubusercontent.com/22285365/214071094-457bb62b-7642-471f-9ebc-8388eedc33c7.png)

- インストールするパッケージの案内により表示されたコマンドを実行（以下は「yum clean metadata && yum install php-cli php-pdo php-fpm php-json php-mysqlnd」）して、最後に「y」を入力

![image](https://user-images.githubusercontent.com/22285365/214072019-95901095-5899-48e7-a785-737aa79ef43c.png)

![image](https://user-images.githubusercontent.com/22285365/214072193-5cca7a5d-a70c-4bca-adfc-54202ecbced1.png)
