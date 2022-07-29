# GitHub の 2要素認証 確認事項

👉 [English Version](https://github.com/saitoco/docs/wiki/MFAGitHubCheckEN)

2要素認証を設定した状態で、**携帯をなくしたり、壊したり、買い換えた場合**、二度と GitHub にログインできなくなります。以下の手順でそのような事態を避けることができます。**必ず、今すぐ確認してください**。

2要素認証で使用するアプリケーションなど、基本的な事柄については、[こちら](https://github.com/saitoco/docs/wiki/MFACommon)をお読みください。特に理由がなければ、2要素認証には Authy をお使いください。まだ GitHub に2要素認証を設定していない場合は、[こちら](https://github.com/saitoco/docs/wiki/MFAGitHub) の手順で設定してください。

その後、以下のご確認をお願いします。

**確認が終わるまでは、GitHub からログアウトしないでください。**

## 1. Security 設定画面を開く

以下の URL にアクセスします。

https://github.com/settings/security

少し下にスクロールして、Two-factor authentication を見てください。

<img alt="image" src="https://user-images.githubusercontent.com/11028/60861222-9f97f780-a254-11e9-8250-134f2cb3d084.png">

もし、Two-factor authentication の横に Enabled と表示されていない場合は、[こちらの文書](https://github.com/saitoco/docs/wiki/MFAGitHub)を読んでセットアップを行ってください。

## 2. Authenticator app が Configured になっているのを確認

<img alt="image" src="https://user-images.githubusercontent.com/11028/60861320-fdc4da80-a254-11e9-829a-505ad70b19fa.png">

Configured と表示されていない場合は、[こちらの文書](https://github.com/saitoco/docs/wiki/MFAGitHub)を読んでセットアップを行ってください。

## 3. Recovery codes が保存された値と一致するのを確認

Recovery Codes の横の Shows をクリックして、リカバリーコードを表示します。
<img alt="image" src="https://user-images.githubusercontent.com/11028/60861575-dd495000-a255-11e9-83eb-eeeef4924aa8.png">

表示された値が、手元に保存されている値と一致しているのを確認してください。

もし、どこに保存したかわからない場合は、 Generate new recovery codes で再生成し、再生成した旨と日付のメモと一緒に改めて保存し直してください。紙に印刷して、紛失しない安全な場所に保管するのがおすすめです。1 Password 等のパスワードマネージャに保存することもできますが、GitHub のパスワードと同じ場所に保存するのは避けてください。

## 3. SMS 用の番号を確認する

Fallback SMS number に自分の携帯の番号が表示されているかどうかを確認してください。

<img alt="image" src="https://user-images.githubusercontent.com/11028/60861723-4e890300-a256-11e9-98e2-315d70ab1144.png">

表示されていない場合は、登録してください。

<img width="405" alt="image" src="https://user-images.githubusercontent.com/11028/180394307-5e35f12b-e769-46d1-842f-91e8b11483e0.png">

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

半年に1回くらい、以下のような画面で登録が変わっていないか聞かれます。特に SMS number が自分の携帯番号の末尾4桁になっているか、毎回確認してください。

<img width="243" alt="image" src="https://user-images.githubusercontent.com/11028/181689686-d8e910a7-df3a-417a-935a-0217d76d2b35.png">
