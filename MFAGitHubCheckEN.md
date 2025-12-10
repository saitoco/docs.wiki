# GitHub two-factor authentication verification

👉 [Japanese Version](https://github.com/saitoco/docs/wiki/MFAGitHubCheck)

If you lose, break, or renew your cell phone with two-factor authentication set, you will never be able to log in to GitHub again. You can avoid such a situation by following the steps below.

Please read [here](https://github.com/saitoco/docs/wiki/MFACommonEN) for basic matters such as applications used in two-factor authentication. If you have not set up two-factor authentication on GitHub yet, please set it by the procedure of [here](https://github.com/saitoco/docs/wiki/MFAGitHubEN).

Then please check the following.

**Please do not log out from GitHub until you're done.**

## 1. Open the Security setting screen

Access the following URL:

https://github.com/settings/security

Scroll down a bit and see the "Two-factor authentication" part.

<img alt="image" src="https://user-images.githubusercontent.com/11028/60861222-9f97f780-a254-11e9-8250-134f2cb3d084.png">

If "Enabled" button is not displayed next to "Two-factor authentication", please read [this document](https://github.com/saitoco/docs/wiki/MFAGitHubEn) and set it up.

## 2. Confirm Authenticator app is Configured

<img alt="image" src="https://user-images.githubusercontent.com/11028/60861320-fdc4da80-a254-11e9-829a-505ad70b19fa.png">

If it does not show "Configured", please read [this document](https://github.com/saitoco/docs/wiki/MFAGitHubEn) and set it up.

## 3. Confirm that Recovery codes match saved values

Click `Show` next to Recovery Codes to view the recovery codes.
<img alt = "image" src = "https://user-images.githubusercontent.com/11028/60861575-dd495000-a255-11e9-83eb-eeeef4924aa8.png">

Make sure that the displayed value matches the values you've kept.

If you do not know where you saved it, please regenerate it with Generate new recovery codes, and save it again together with a note that it has been regenerated and a date. Print it on paper and store it in a safe place where it will not be lost, or encrypt it using an application like 1Password and save it on the cloud.

## 4. Confirm the number for SMS

Please check if your mobile number is displayed in the Fallback SMS number.

<img alt="image" src="https://user-images.githubusercontent.com/11028/60861723-4e890300-a256-11e9-98e2-315d70ab1144.png">

If it is not displayed, please register.

👇 6-digit number will be sent to the phone, so enter it.

![20170418130708](https://cloud.githubusercontent.com/assets/11028/25114713/a9fd99a8-243b-11e7-82d2-d4578f18e316.png)

**If you change your mobile number, be sure to re-authenticate.**

## 5. Once the recovery code has been saved and you have registered your mobile number in SMS

Now you can log in again when you lose or replace your phone.

If you use Authy, you can recover from Authy's backups without using recovery code or SMS. In case of emergency, please try recovery from backup first.

If for some reason you disable and re-enable 2-step verification, the recovery code will be changed. Please do the confirmation written on this page from the beginning again.