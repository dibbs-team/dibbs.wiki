# Authentication failed on android
This is probably due to your fingerprint not being added to the android app on Firebase. Supply someone in the team that has Firebase access with your SHA-1.

Follow the following instructions to find your SHA-1 key.

Note: You need to have Java installed.

## macOS
* Run `keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore`
* Enter the default password `android`
* Copy `Certificate fingerprint: SHA1: <YOUR SHA-1>`

## Windows
* Navigate to the android folder situated inside the project folder. For example: `cd C:\Users\Root\Documents\Development\projects\dibbs\android`
* Run `.\gradlew.bat signinReport`
* Copy the `SHA1: <YOUR SHA1>` under `debugUnitTest`


Detailed instructions can be found [here](https://developers.google.com/android/guides/client-auth).

# “iproxy” cannot be opened because the developer cannot be verified. (macOS)
Run `sudo xattr -d com.apple.quarantine /Users/kallejohansson/development/flutter/bin/cache/artifacts/usbmuxd/iproxy`

Detailed instructions can be found [here](https://medium.com/codespace69/flutter-iproxy-cannot-be-opened-because-the-developer-cannot-be-verified-d1ad3cb9ebd9).