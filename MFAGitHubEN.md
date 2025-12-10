# GitHub two-factor authentication setting procedure

👉 [Japanese Version](https://github.com/saitoco/docs/wiki/MFAGitHub)

At first, please read [this document](https://github.com/saitoco/docs/wiki/MFACommon) for the general story of MFA / Two-factor authentication.

The official document is [here](https://help.github.com/en/articles/configuring-two-factor-authentication). Please follow the "TOTP mobile app" instructions.

 * https://help.github.com/en/articles/configuring-two-factor-authentication

The below is machine translated instructions. We recommend the above official instcutions.

---

## 1. Open the setting screen of "Two-factor authentication"

Settings Click Settings from the upper right icon.

![20170418125350](https://cloud.githubusercontent.com/assets/11028/25114002/48867e24-2436-11e7-9d7e-c28d36634d85.png)

👇 Click on Security. Click on Setup two-factor authentication.

![20170421130124](https://cloud.githubusercontent.com/assets/11028/25262627/3085e322-2694-11e7-9537-7105998852ec.png)

👇 Click on Setup using an app.

![20170421130249](https://cloud.githubusercontent.com/assets/11028/25262626/308290d2-2694-11e7-9ba3-90de1f20f21c.png)

👇 Load the QR code with the app (Authy) and enter a 6 digit number.

![20170421130436](https://cloud.githubusercontent.com/assets/11028/25262625/3077d944-2694-11e7-8305-743155d36a03.png)

👇 The recovery code will be displayed, so please print it on paper and save it in a safe place, or encrypt it with 1Password etc. and save it in the cloud.

![20170421130528](https://cloud.githubusercontent.com/assets/11028/25262624/306002c4-2694-11e7-8020-86cfd8b01936.png)

Then, do [SMS settings](https://github.com/saitoco/docs/wiki/MFAGitHubCheckEN). Please follow the steps in "Verifying SMS Number" from the following page.

 * https://github.com/saitoco/docs/wiki/MFAGitHubCheckEN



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