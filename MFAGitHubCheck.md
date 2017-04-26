# GitHub の 2段階認証 確認事項

2段階認証を設定した状態で、**携帯をなくしたり、壊したり、買い換えた場合**、二度と GitHub にログインできなくなる恐れがあります。以下の手順でそのような事態を避けることができます。必ず確認を行ってください。

2段階認証で使用するアプリケーションなど、基本的な事柄については、[こちら](https://github.com/saitoco/docs/wiki/MFACommon)をお読みください。

まだ GitHub に2段階認証を設定していない場合は、[こちら](https://github.com/saitoco/docs/wiki/MFAGitHub) の手順で設定してください。

その後、以下のご確認をお願いします。 **確認が終わるまでは、GitHub からログアウトしないでください。**

## 1. "Two-factor authentication" の設定画面を開く

右上のアイコンから Settings をクリック。

![20170418125350](https://cloud.githubusercontent.com/assets/11028/25114002/48867e24-2436-11e7-9d7e-c28d36634d85.png)

Security をクリック。Two Factor Authentication をクリック。

![image](https://cloud.githubusercontent.com/assets/11028/25114044/9edee4fa-2436-11e7-8036-890b87632819.png)

で以下の URL が開きます。

https://github.com/settings/two_factor_authentication/configure

まだ 2 段階認証を設定していない場合は、[こちら](https://www.google.co.jp/#q=github+2%E6%AE%B5%E9%9A%8E%E8%AA%8D%E8%A8%BC) を参考に設定してください。

## 2. リカバリコードを確認する

![20170418130815](https://cloud.githubusercontent.com/assets/11028/25114309/c5b39d62-2438-11e7-83a3-bbd0576a01a6.png)

View Recovery Codes をクリックして、手元に保存されているリカバリコードと一致するかどうか確認してください。

もし、どこに保存したかわからない場合は、 Generate new recovery codes で再生成し、再生成した旨と日付のメモと一緒に改めて保存し直してください。紙に印刷して、紛失しない安全な場所に保管するか、1 Password 等で暗号化してクラウド上に保存してください。

## 3. SMS 用の番号を確認する

Fallback SMS number に自分の携帯の番号が表示されているかどうかを確認してください。

表示されていない場合は、登録してください。

![20170418130639](https://cloud.githubusercontent.com/assets/11028/25114701/9bd10608-243b-11e7-955a-2eb160d166a0.png)

 * Phone Number には `0` から始まる電話番号を入力してください
 * 入力してもメッセージが送られてこない場合、携帯キャリアの制限がかかっていないかご確認ください
   * http://www.softbank.jp/mobile/support/antispam/settings/indivisual/fromoversea/
   * https://www.au.com/support/service/mobile/trouble/forestalling/mail/sms-spam/
   * https://www.nttdocomo.co.jp/info/spam_mail/sms/
   * https://www.nttdocomo.co.jp/service/sms/usage/
     * http://blog.pg1x.com/entry/2014/09/27/224710

👇 携帯に6桁の番号が送られてくるので、入力します。

![20170418130708](https://cloud.githubusercontent.com/assets/11028/25114713/a9fd99a8-243b-11e7-82d2-d4578f18e316.png)

## 4. リカバリコードが保存済み、SMS に携帯の番号を登録済みになったら

これで、携帯をなくしたり買い換えたときに復旧できます。

Authy を使っている場合は、リカバリコードや SMS を使わずに、Authy が保存しているバックアップから復旧できます。いざという時には、先にバックアップからの復旧をお試しください。

もし、何らかの理由で二段階認証を無効にして再度有効にした場合、リカバリコードが変わります。もう一度最初から、このページに書かれた確認を行ってください。