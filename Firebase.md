# Troubleshoot
## Authentication failed on android
This is probably due to your fingerprint not being added to the android app on Firebase. Supply someone in the team that has Firebase access with your SHA-1.

Follow the following instructions to find your SHA-1 key.

Note: You need to have Java installed.

### macOS
* Run `keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore`
* Enter the default password `android`
* Copy `Certificate fingerprint: SHA1: <YOUR SHA-1>`

### Windows
TODO

Detailed instructions can be found [here](https://developers.google.com/android/guides/client-auth).