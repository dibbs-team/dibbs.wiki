# Authentication failed on android
This is probably due to your fingerprint not being added to the android app on Firebase. Supply someone in the team that has Firebase access with your SHA-1.

Follow the following instructions to find your SHA1 key.

Note: You need to have Java installed.

## macOS
* Run `keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore`
* Enter the default password `android`
* Copy `Certificate fingerprint: SHA1: <YOUR SHA1>`

## Windows
* Navigate to the android folder situated inside the project folder. For example: `cd C:\Users\Root\Documents\Development\projects\dibbs\android`
* Run `.\gradlew.bat signinReport`
* Copy the `SHA1: <YOUR SHA1>` under `debugUnitTest`

Detailed instructions can be found [here](https://developers.google.com/android/guides/client-auth).

### Error occurred during initialization of VM Could not reserve enough space for 1572864KB object heap
* Right click on start-button and open "System"
* Search for "Advanced system settings" and open it
* Click the button "Environment Variables ..."
* In System Variables, click "New..."
* New Variable Name: _JAVA_OPTIONS
* New Variable Value: -Xmx512M
* Click OK
* Restart Visual Studio, so the variable is picked up

For further reading see [this](https://stackoverflow.com/questions/26143740/getting-gradle-error-could-not-reserve-enough-space-for-object-heap-constantly) Stackoverflow question 

# “iproxy” cannot be opened because the developer cannot be verified. (macOS)
Run `sudo xattr -d com.apple.quarantine /Users/kallejohansson/development/flutter/bin/cache/artifacts/usbmuxd/iproxy`

Detailed instructions can be found [here](https://medium.com/codespace69/flutter-iproxy-cannot-be-opened-because-the-developer-cannot-be-verified-d1ad3cb9ebd9).

# Running out of disk space on MacOS
Go to `About This Mac > Storage > Manage > Developer` and delete everything there.
Run this [script](https://gist.github.com/maciekish/66b6deaa7bc979d0a16c50784e16d697).
This is safe since everything that is needed will be recreated once you run the app again.