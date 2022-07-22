# GitHub 2段階認証設定手順

👉 [English Version](https://github.com/saitoco/docs/wiki/MFAGitHubEN)

2段階認証の一般的な話は[こちら](https://github.com/saitoco/docs/wiki/MFACommon)を参照してください。

## 1. "Two-factor authentication" の設定画面を開く

👇 右上のアイコンから `Settings` をクリック。

<img width="500" src="https://cloud.githubusercontent.com/assets/11028/25114002/48867e24-2436-11e7-9d7e-c28d36634d85.png">

👇 `Password & Authentication` をクリック。 `Enable two-factor authentication` をクリック。

<img width="500" alt="image" src="https://user-images.githubusercontent.com/11028/180389737-ae704064-a9ed-4da9-8500-7e3c6ed13fef.png">

👇 `Setup using an app` を選んで、`Continue` をクリック

<img width="396" alt="image" src="https://user-images.githubusercontent.com/11028/180391443-3efe15e8-9be1-474b-9541-8a3a012e0515.png">

👇 アプリ (Authy) で QR コードを読み込んで、6 桁の数字を入力。

![20170421130436](https://cloud.githubusercontent.com/assets/11028/25262625/3077d944-2694-11e7-8305-743155d36a03.png)

👇 リカバリコードが表示されるので、紙に印刷して安全な場所に保存するか、1Password 等で暗号化してクラウド上に保存してください。

<img width="410" alt="image" src="https://user-images.githubusercontent.com/11028/180392205-b90313a4-03e4-4252-8178-3e9d7811642a.png">

保存が完了したら、`I have saved my recovery codes` をクリックします。

続いて、[SMS の設定](https://github.com/saitoco/docs/wiki/MFAGitHubCheck) を行います。以下のページから「SMS の番号を確認する」の手順を実行してください。

 * https://github.com/saitoco/docs/wiki/MFAGitHubCheck