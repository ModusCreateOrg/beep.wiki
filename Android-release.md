1. Navigate to `./android/signing`
2. Create a keystore 
```sh
keytool -genkey -v -keystore beep.keystore -alias beep -keyalg RSA -keysize 2048 -validity 10000
```
3. Create a file called `keystore.properties`
```
storeFile=../signing/beep.keystore
storePassword=myKeyStorePasswordHere
keyAlias=beep
keyPassword=myKeyPasswordHere
```
4. Navigate to `./android`
5. Execute `fastlane release`
6. Find the release apk in `app/build/outputs/apk/release/`


## HockeyApp
1. Make sure you have `HOCKEY_API_TOKEN` env variable populated with your token. You can obtain it in HockeyApp console under your account settings. Your token needs upload capabilities
2. `cd android`
3. `fastlane hockeybeta`