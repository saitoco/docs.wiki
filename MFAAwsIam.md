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

👇 画面左上の自分のユーザ名をクリックし、 「マイセキュリティ資格情報」をクリックします。
<img alt="image" src="https://user-images.githubusercontent.com/11028/64907099-40a99f80-d729-11e9-851f-17eb6f9526fa.png">


👇 「MFA デバイスの割り当て」をクリックします。
<img alt="image" src="https://user-images.githubusercontent.com/11028/64907114-6c2c8a00-d729-11e9-8795-80bd3a8a590f.png">


👇 「仮想 MFA デバイス」を選んで「続行」をクリックします。
<img alt="image" src="https://user-images.githubusercontent.com/11028/64907125-91b99380-d729-11e9-9b92-2dfeb0b48d9b.png">


👇 以下の画面が表示されます。
<img alt="image" src="https://user-images.githubusercontent.com/11028/64907191-2f14c780-d72a-11e9-8619-a0f94f88c120.png">

👆 次の手順で MFA を有効化します。

 1. 「QR コードの表示」をクリック
 2. お手元のスマホで Authy を開き、 QR コードを読み取り
 3. 表示された数字を「MFAコード1」に入力
 4. Authy のカウントダウンが 0 になるまで待つと、数字が変わります
 5. 新しく表示された数字を「MFAコード2」に入力。
 6. 「MFAの割り当て」をクリック

一旦サインアウトして、

 * サインイン時に ID / パスワードを入力後 MFA の入力が求められること
 * 数字を入力してログインできること

を確認してください。