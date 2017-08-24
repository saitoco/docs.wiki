## AWS IAM の2段階認証

S3 などの Amazon AWS のサービスにアクセスするため、一部の方に IAM (アイアム) と呼ばれるアカウントを発行しています。

IAM のアカウントをお持ちの方は、かならず MFA を設定してください。他人に IAM のアカウントを奪われた場合、たとえばサイトからウィルスを配布してしまう、データを消される、偽のページを追加されて個人情報を抜かれる、といったリスクが考えられます。

**IAM の MFA はリカバリコードを発行しません。管理者側で簡単にリカバリできるので、あまり心配する必要はありません。** 


パスワードがわからない、MFA が通らない、といった場合は、管理者にご連絡ください。


### AWS IAM のパスワードについて

IAM には以下のような画面からログインします。お知らせした URL からアクセスしていれば、アカウントにプロジェクトの名前が予め入力されているはずです。

![image](https://user-images.githubusercontent.com/11028/29667389-33b1af64-8917-11e7-8cdc-bcf2b3b82fa3.png)

初回ログイン時にパスワードの設定が求められます。パスワードには、以下のような制限があります。(例です。プロジェクトによって異なります)

![shot 242](https://cloud.githubusercontent.com/assets/11028/17992098/6bd5064a-6b7f-11e6-9230-ed0a437d8874.png)

クリティカルなアカウントなので、厳しめに設定してあります。[1 Password](https://1password.com/) のようなパスワード管理ツールを導入し、ランダムに生成したパスワードを利用することをお薦めします。パスワード管理ツールの導入が難しい場合は、[こちらのページを参照](https://github.com/saitoco/docs/wiki/RandomPassword) してください。

### AWS IAM の MFA 設定手順

最初に、[こちらのページ](https://github.com/saitoco/docs/wiki/MFACommon) を参考に、ご自身のスマホに Authy をインストールしてください。

ID と パスワードで AWS にログインします。

画面左上の **サービス** をクリックし、 **IAM** をクリックしてください。
![image](https://user-images.githubusercontent.com/11028/29667144-4cb3d6be-8916-11e7-8d96-c3667646ac38.png)

**ユーザ＞自分のユーザ名**をクリック
![image](https://user-images.githubusercontent.com/11028/29667027-d078edfa-8915-11e7-9549-ed02d0420b84.png)

**認証情報＞MFA デバイスの割り当て**をクリック
![image](https://user-images.githubusercontent.com/11028/27170723-e019ffe6-51e9-11e7-8dc6-ce6846f23b6a.png)

**仮想 MFA デバイス**を選択
![shot 255](https://cloud.githubusercontent.com/assets/11028/18192753/ede7e430-7111-11e6-8bc3-7b5afe583ecc.png)

お手元のスマホで Authy を開き、 QR コードを読み取り。表示された数字を認証コード1に入力。**Authy の数字が変わるのを待って**、もう1つ別の数字を認証コード2に入力。
![shot 255](https://cloud.githubusercontent.com/assets/11028/18192704/8f0beaba-7111-11e6-88cc-1c9f30172655.png)

仮装MFA デバイスの有効化をクリック。

一旦サインアウトして、

 * サインイン時に ID / パスワードを入力後 MFA の入力が求められること
 * 数字を入力してログインできること

を確認してください。