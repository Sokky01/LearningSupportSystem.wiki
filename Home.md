# GitHub
## クローンの仕方
[GitHub のリポジトリを eclipse に落としてくる（クローンする）](https://qiita.com/sueasen/items/07ae91c5ebbee9a4de81)

※サブモジュールをクローンするにチェックを入れる。

クローンし終わったら、プロジェクト→プロパティ→Javaのビルドパス→mariadb....を除去する。

## プルリクエストの上げ方
・****ステージング****→****コミット****を行う。

・****ブランチ****を切る。（feature/〇〇〇）

・****チーム****から****フェッチ****、****プル****を行う。（リモートの変更を取り込む）

・****チーム****からoriginへ****プッシュ****する。プッシュするときは、「****プッシュ及びプルのアップストリームを構成する****」の****チェックを外す****。

・****GitHub上****で、****プルリクエストが出せる****ようになるので概要を書き、提出する。

# AWS
## 1. ネットワーク構築 (VPC & Security Group) ## 
### VPCの作成 ### 
1. ****VPCダッシュボード****から「Create VPC」をクリック。

2.****「VPC and more」****を選択。

* * Resources to create で VPC and more を選ぶことで、サブネット・ルートテーブル・ゲートウェイが自動作成されます。

nameを入力

IPv4 CIDR block
10.1.0.0/16

3. ****Customize subnets CIDR blocks****: パブリックとプライベートのIP範囲を設定。

10.1.10.0/24

10.1.30.0/24

10.1.20.0/24

10.1.40.0/24

4. ****NAT gateways****: 「In 1 AZ」を選択。

5. ****Endpoint****: 「None」を選択し、「Create VPC」をクリック。

6. ****Route tables****: * ****Route tablesメニュー****から作成されたルートテーブルを選択。

* * 「Subnet associations」タブの「Edit subnet associations」から、対象のサブネットを確実に紐付ける。

* * ****Resource Map****タブで、Internet Gatewayからパブリックサブネットへのルートが繋がっているか視認確認する。

### セキュリティグループの設定（ステートフル） ### 

「Security Groups」メニューから新規作成し、以下のインバウンドルールを追加します。 * ****SSH (22)****: ファイル転送・コマンド操作用 * ****HTTP (80)****: 標準Webアクセス用 * ****Custom TCP (8080): Webアプリ（Tomcat）接続用 * Custom TCP (8025): MailHogの画面を見るためのポート * Custom TCP (1025): アプリからメールを受け取るためのポート**** * ※Sourceはすべて「Anywhere IPv4 (0.0.0.0/0)」に設定。

## 2. EC2インスタンスの生成

1. ****Launch Instance****: Amazon Linux 2023 を選択。

2. ****Key pair****: 「vockey」を選択（鍵認証）。

3. ****Network Settings (Edit)****:

* * ****VPC****: 作成した自分のVPCを選択。

* * ****Subnet****: パブリックサブネットを選択。

* * ****Auto assign public IP****: 「Enable」に設定。

* * ****Firewall (security groups)****: 「Select existing security group」を選び、作成したグループをアタッチ。

4. ****起動****: インスタンスのステータスが「Running」かつ「2/2 checks passed」になるまで待機。

## 3. ファイルのアップロード (SSH/SFTP転送) ## 

転送ツール（WinSCP等）を使用して、PCからEC2へファイルを送ります。

1. ****認証設定****: 「Advanced」→「Authentication」→ ****Private Key files**** にAWSからダウンロードした ****PPK鍵**** を設定。

2. ****接続****:
* * ****Host Name****: EC2のパブリックIPv4アドレス
* * ****User name****: ec2-user

3. ****転送****: 左（PC）から右（EC2）へ、.sql と .war をドラッグ＆ドロップ。
* * ****転送先パス****: /home/ec2-user/

## 4. サーバー環境構築 (コマンド操作) ## 
EC2にSSH接続（Connect）し、sudo su root で管理者権限に切り替えてから実行します。

### ミドルウェアのインストールと設定 ### 

****・ OSアップデートとインストール****

　dnf update -y

　dnf install -y mariadb105-server tomcat9


****・ MariaDBの「大文字小文字区別」を無効化（Linux特有のエラー回避）****

　sh -c 'echo "[mariadb]" > /etc/my.cnf.d/server.cnf'

　sh -c 'echo "lower_case_table_names=1" >> /etc/my.cnf.d/server.cnf'

****・ サービスの起動と自動起動設定****

　systemctl start mariadb tomcat9

　systemctl enable mariadb tomcat9

### データベースのセットアップ

****・ lssdb.sql（冒頭にSET FOREIGN_KEY_CHECKS = 0; を記述したもの）を実行****

　mysql -u root < /home/ec2-user/lssdb.sql

Webアプリ(WAR)のデプロイ
# WARファイルをTomcatのディレクトリへ移動
mv /home/ec2-user/LearningSupportSystem.war /var/lib/tomcat10/webapps/

# 実行権限の付与と、所有権をTomcatユーザーに変更

chmod 755 /var/lib/tomcat10/webapps/LearningSupportSystem.war

chown tomcat:tomcat /var/lib/tomcat10/webapps/LearningSupportSystem.war

# 削除

sudo rm /var/lib/tomcat10/webapps/LearningSupportSystem.war

sudo rm -rf /var/lib/tomcat10/webapps/LearningSupportSystem

## 5. 動作確認

1. ブラウザを立ち上げ、アドレスバーに以下を入力。

 http://54.172.186.180:8080/LearningSupportSystem/AdminLoginServlet

2. ログイン画面またはトップページが表示されれば成功。
