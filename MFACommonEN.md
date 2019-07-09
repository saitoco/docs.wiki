#  Setting procedure of Multi Factor Authentication (MFA)

MFA stands for Multi Factor Authentication, and in Japanese it is called 2-step authentication / multi-step authentication.

In addition to the regular ID and password, it authenticates with the 6-digit number displayed on the mobile phone. Having a cell phone is proof of your identity.

**If you replace, lose, or destroy your phone, you lose the way to log in to that account.** To avoid this, each service usually issues a recovery code (recovery code). Print out the recovery code and keep it in a safe place. 

##  Install Authy on your smartphone

Put the app for MFA. Basically, use Authy.

 * https://www.authy.com/

 The installation procedure is below. 

 * http://dev.classmethod.jp/cloud/aws/authy/

Authy can recover settings from Authy's password and phone number. Because you can take over the settings without using the recovery code, it is very easy when you change the phone. (You will sometimes be asked in the dialog if you forgot your password for Authy, so you may not forget it from time to time)

If you use apps other than Authy, such as Google Authenticator, keep in mind that each service will cause recovery when you switch phones. 

## Confirming Authy configuration 

👇  Make sure that the phone number and e-mail address are set correctly. 

<img src="https://cloud.githubusercontent.com/assets/11028/25261550/559bec44-268d-11e7-8b7c-dcc2141c5d33.png" alt="img_3198"  width="300">

👇 Please turn on backup. 

<img src="https://cloud.githubusercontent.com/assets/11028/25261549/5571caa4-268d-11e7-84f3-d44179d128f4.png" alt="img_3201"  width="300">

👇 Turn on the multi device. The device will be added here when taking over to a new mobile. Please delete old mobile devices and unused devices.

<img src="https://cloud.githubusercontent.com/assets/11028/25261548/55719192-268d-11e7-9cb7-a1551ca84f2c.png" alt="img_3202" width="300">
