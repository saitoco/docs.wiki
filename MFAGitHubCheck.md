# GitHub の 2要素認証 確認事項

👉 [English Version](https://github.com/saitoco/docs/wiki/MFAGitHubCheckEN)

2要素認証を設定した状態で、**携帯をなくしたり、壊したり、買い換えた場合**、二度と GitHub にログインできなくなります。以下の手順でそのような事態を避けることができます。必ずご確認ください。

まだ GitHub に2要素認証を設定していない場合は、[こちら](https://github.com/saitoco/docs/wiki/MFAGitHub) の手順で設定してください。その後、以下のご確認をお願いします。

**確認が終わるまでは、GitHub からログアウトしないでください。**

## 1. Security 設定画面を開く

以下の URL にアクセスします。

https://github.com/settings/security

少し下にスクロールして、Two-factor authentication を見てください。

<img width="829" alt="image" src="https://github.com/saitoco/docs/assets/11028/027eb51f-af57-4833-8c29-8dc721103c58">

## 2. Authenticator app が Configured になっているのを確認

Two-factor authentication の横に Enabled という緑のボタンが表示されていることを確認してください。
また、Authenticator app の横に Configured と表示されているのを確認してください。

表示されていない場合は、[こちらの文書](https://github.com/saitoco/docs/wiki/MFAGitHub)を読んで 2FA の設定を行ってください。

## 3. Recovery codes が保存された値と一致するのを確認

Recovery Codes の横の View をクリックします。

<img width="801" alt="image" src="https://github.com/saitoco/docs/assets/11028/1e4403e5-655e-4591-9798-fde17a5d338e">

6桁の番号入力を求められるので、スマホの Authy を開いて、表示されている番号を入力してください。

<img width="321" alt="image" src="https://github.com/saitoco/docs/assets/11028/7bff175f-0a18-46c9-90bf-0ff119a792cc">

正しく入力できていれば、リカバリコードが表示されます。表示されたリカバリコードが、お手元に保存されているコード (印刷した紙) と一致しているのを確認してください。

<img width="576" alt="image" src="https://github.com/saitoco/docs/assets/11028/1e402cf3-8d92-44f8-93d8-2e242e10afd3">

もし、どこに保存したかわからない場合は、 Generate new recovery codes で再生成し、再生成した旨と日付を書いたメモと一緒に改めて保存し直してください。紙に印刷して、紛失しない安全な場所に保管するのがおすすめです。

## 3. SMS 用の番号を確認する

SMS/Text message に自分の携帯の番号が表示されているかどうかを確認してください。

<img width="798" alt="image" src="https://github.com/saitoco/docs/assets/11028/b7e5164e-34b8-49ac-a00c-b1e7543280c0">

表示されていない場合は、登録してください。

<img width="740" alt="image" src="https://github.com/saitoco/docs/assets/11028/1dbbde0d-76be-4181-b82c-b8b7f4b8d50d">

人間が操作していることを確認するため、以下のようなクイズが表示される場合があります。指がさしているのと同じ向きになるようにオブジェクトを回転させます。

<img width="719" alt="image" src="https://github.com/saitoco/docs/assets/11028/99f79697-9c5e-4400-9e9f-36b622a85421">



 * 入力してもメッセージが送られてこない場合、携帯キャリアの制限がかかっていないかご確認ください
   * http://www.softbank.jp/mobile/support/antispam/settings/indivisual/fromoversea/
   * https://www.au.com/support/service/mobile/trouble/forestalling/mail/sms-spam/
   * https://www.nttdocomo.co.jp/info/spam_mail/sms/
   * https://www.nttdocomo.co.jp/service/sms/usage/
     * http://blog.pg1x.com/entry/2014/09/27/224710

👇 携帯に6桁の番号が送られてくるので、入力します。

![20170418130708](https://cloud.githubusercontent.com/assets/11028/25114713/a9fd99a8-243b-11e7-82d2-d4578f18e316.png)

**もし携帯の番号を変えた場合は、忘れずに認証し直してください。**

## 4. リカバリコードが保存済み、SMS に携帯の番号を登録済みになったら

これで、携帯をなくしたり買い換えたときに再ログインできます。

Authy を使っている場合は、リカバリコードや SMS を使わずに、Authy が保存しているバックアップから復旧できます。いざという時には、先にバックアップからの復旧をお試しください。

もし、何らかの理由で2要素認証を無効にして再度有効にした場合、リカバリコードが変わります。もう一度最初から、このページに書かれた確認を行ってください。

半年に1回くらい、以下のような画面で登録情報に変更がないかを聞かれます。特に SMS number が自分の携帯番号の末尾4桁になっているか、毎回確認してください。

<img alt="image" src="https://user-images.githubusercontent.com/11028/181689686-d8e910a7-df3a-417a-935a-0217d76d2b35.png">
