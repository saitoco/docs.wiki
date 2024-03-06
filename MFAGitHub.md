# GitHub 2要素認証 (2FA) の設定手順

 * この手順を実行する前に、[2FA についての説明](https://github.com/saitoco/docs/wiki/MFACommon) をお読みいただき、Authy のインストールを完了させてください
 * 👉 [English Version](https://github.com/saitoco/docs/wiki/MFAGitHubEN) (old)

## 1. "Two-factor authentication" の設定画面を開く

👇 **パソコンで** GitHub にログインします。右上のアイコンからメニューを開いて `Settings` をクリックします。

<img width="400" alt="image" src="https://github.com/saitoco/docs/assets/11028/409a735a-0fe0-4bf8-8b34-d6f619eecd23">


👇 `Password & Authentication` をクリック。 `Enable two-factor authentication` をクリックします。

<img width="500" alt="image" src="https://user-images.githubusercontent.com/11028/180389737-ae704064-a9ed-4da9-8500-7e3c6ed13fef.png">

## 2. Authy で QR コードを読み込む

👇 スマホで Authy を起動して、Add Account をタップします。

<img src="https://github.com/saitoco/docs/assets/11028/f3f4aaad-a2a2-483d-bb73-3bb2ffec8e91" width="300">

👇 パソコンの画面に表示されている QR コードをスマホで読み込みます。スマホに表示された 6 桁の数字を下の欄に入力します。

<img src="https://github.com/saitoco/docs/assets/11028/9caaa613-41c9-4764-b363-01aacab5d707" width="400">

## 3. リカバリコードを保存する

👇 リカバリコードが表示されるので、紙に印刷して安全な場所に保存するか、1Password 等で暗号化してクラウド上に保存してください。

<img width="410" alt="image" src="https://user-images.githubusercontent.com/11028/180392205-b90313a4-03e4-4252-8178-3e9d7811642a.png">

> [!IMPORTANT]
> このリカバリーコードは、携帯を買い換えたり紛失した時に必要になります。大切に保管してください。

> [!TIP]
> 通帳と印鑑のように、パスワードとリカバリコードは別々に保管した方が安全です。

保存が完了したら、`I have saved my recovery codes` をクリックします。

## 4. SMS 設定

続いて、[SMS の設定](https://github.com/saitoco/docs/wiki/MFAGitHubCheck) を行います。以下の手順に従い、設定を行ってください。

 * https://github.com/saitoco/docs/wiki/MFAGitHubCheck