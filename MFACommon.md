# MFA / 2要素認証の設定手順

👉 [English Version](https://github.com/saitoco/docs/wiki/MFACommonEN)

MFA は Multi Factor Authentication の略で、多要素認証、2要素認証、2FA などとも呼ばれます。

通常の ID とパスワードに加えて、携帯電話に表示される6桁の番号で認証します。携帯を持っていることが、その人本人であることの証明になります。

**MFA を有効にすると、携帯を買い換えたり、無くしたり、壊したりした場合、そのアカウントにログインする方法が無くなってしまいます。** これを避けるため、通常は各サービスで復旧用のコード(リカバリコード)が発行されます。リカバリコードは印刷するなどして、大事に保管しておいてください。

## 時計を合わせる

MFA は、携帯に保存された鍵と現在時刻を使って、6桁の数字 (ワンタイムパスワード) を生成します。

携帯の時計が、あまり大きくずれていると認証に失敗する可能性があります。
時計があっているかをご確認ください。今のスマホは自動で時計を合わせてくれます。わざと時計を進めたりしないでください。

## 携帯に Authy をインストールする

MFA 用のアプリを入れます。基本的には Authy を使ってください。

 * https://www.authy.com/

<img src="https://github.com/saitoco/docs/assets/11028/23b9f6b9-d184-47c4-986d-7949a4256b4f" width="300">

インストール手順は以下を参照してください。

 * http://dev.classmethod.jp/cloud/aws/authy/

Authy は Authy 用のパスワードと電話番号を使って、設定のリカバリができます。Authy 以外のアプリを使うと、携帯を変えたり紛失した際に、全てのサービスで、リカバリ作業が必要になる可能性があります。

携帯の電話番号を変える場合はご相談ください。

## Authy の設定確認

👇 電話番号とメールアドレスが正しく設定されているか確認してください。

<img src="https://cloud.githubusercontent.com/assets/11028/25261550/559bec44-268d-11e7-8b7c-dcc2141c5d33.png" alt="img_3198"  width="300">

👇 バックアップをオンにしてください。

<img src="https://github.com/saitoco/docs/assets/11028/638fbaf2-1692-4e29-8bfd-cfb8e4907540" width="300">

👇 マルチデバイスをオンにしてください。新しい携帯に引き継ぐ際に、ここにデバイスが追加されます。古い携帯、使っていないデバイスは消してください。

<img src="https://cloud.githubusercontent.com/assets/11028/25261548/55719192-268d-11e7-9cb7-a1551ca84f2c.png" alt="img_3202" width="300">
