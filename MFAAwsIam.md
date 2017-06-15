## AWS IAM の2段階認証

S3 などの Amazon AWS のサービスにアクセスするため、一部の方に IAM (アイアム) と呼ばれるアカウントを発行しています。

IAM のアカウントをお持ちの方は、かならず MFA を設定してください。他人に IAM のアカウントを奪われた場合、たとえばサイトからウィルスを配布してしまう、データを消される、偽のページを追加されて個人情報を抜かれる、といったリスクが考えられます。

**IAM の MFA はリカバリコードを発行しません。管理者側で簡単にリカバリできるので、あまり心配する必要はありません。** 


パスワードがわからない、MFA が通らない、といった場合は、管理者にご連絡ください。


### AWS IAM のパスワードについて

初回ログイン時にパスワードの設定が求められます。パスワードには、以下のような制限があります。(例です。プロジェクトによって異なります)

![shot 242](https://cloud.githubusercontent.com/assets/11028/17992098/6bd5064a-6b7f-11e6-9230-ed0a437d8874.png)

クリティカルなアカウントなので、厳しめに設定してあります。[1 Password](https://1password.com/) のようなパスワード管理ツールを導入し、ランダムに生成したパスワードを利用することをお薦めします。パスワード管理ツールの導入が難しい場合は、[こちらのページを参照](https://github.com/saitoco/docs/wiki/RandomPassword) してください。

### AWS IAM の MFA 設定手順

最初に、[こちらのページ](https://github.com/saitoco/docs/wiki/MFACommon) を参考に、ご自身のスマホに Authy をインストールしてください。

ID と パスワードで AWS にログインし、Identity & Access Management を探してクリックしてください。
![shot 255](https://cloud.githubusercontent.com/assets/11028/18192775/16f78128-7112-11e6-876f-6e00e2ecf861.png)

**ユーザ＞自分のユーザ名**をクリック
![shot 253](https://cloud.githubusercontent.com/assets/11028/18192705/8f4c3e76-7111-11e6-95f5-f2de75f78235.png)

**認証情報＞MFA デバイスの管理**をクリック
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