# MFA / 2段階認証の設定手順

👉 [English Version](https://github.com/saitoco/docs/wiki/MFACommonEN)

MFA は Multi Factor Authentication の略で、多要素認証、2段階認証などとも呼ばれます。

通常の ID とパスワードに加えて、携帯に表示される6桁の番号で認証します。携帯を持っていることが、その人本人であることの証明になります。

**携帯を買い換えたり、無くしたり、壊したりした場合、そのアカウントにログインする方法が無くなってしまいます。** これを避けるため、通常は各サービスで復旧用のコード(リカバリコード)が発行されます。リカバリコードは印刷するなどして、大事に保管しておいてください。

## スマホに Authy をインストールする

MFA 用のアプリを入れます。基本的には Authy を使ってください。

 * https://www.authy.com/

インストール手順は以下を参照。

 * http://dev.classmethod.jp/cloud/aws/authy/

Authy は Authy 用のパスワードと電話番号から、設定のリカバリができます。リカバリコードを使わずに設定を引き継げるので、携帯を変えた時に非常にラクです。(Authy 用のパスワードを忘れると困るので、時々忘れていないかどうかダイアログで聞かれます)

Authy 以外のアプリ、例えば Google Authenticator を使う場合、携帯を変えたときに各サービスでリカバリ作業が発生することを覚えておいてください。

## Authy の設定確認

👇 電話番号とメールアドレスが正しく設定されているか確認してください。

<img src="https://cloud.githubusercontent.com/assets/11028/25261550/559bec44-268d-11e7-8b7c-dcc2141c5d33.png" alt="img_3198"  width="300">

👇 バックアップをオンにしてください。

<img src="https://cloud.githubusercontent.com/assets/11028/25261549/5571caa4-268d-11e7-84f3-d44179d128f4.png" alt="img_3201"  width="300">

👇 マルチデバイスをオンにしてください。新しい携帯に引き継ぐ際に、ここにデバイスが追加されます。古い携帯、使っていないデバイスは消してください。

<img src="https://cloud.githubusercontent.com/assets/11028/25261548/55719192-268d-11e7-9cb7-a1551ca84f2c.png" alt="img_3202" width="300">
