**MacOS:**
1. `brew install node`
2. `brew install watchman`
3. `npm install -g react-native-cli`
4. [Install JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

    ** JDK 10 is cause of https://github.com/invertase/react-native-firebase/issues/1070
5. [Download and install Android Studio](https://developer.android.com/studio/index.html). Don't forget to check all params during installation:
    - Android SDK
    - Android SDK Platform
    - Performance (Intel ® HAXM)
    - Android Virtual Device
6. Install the Android SDK (Android 8.0 (Oreo)):
    - Android SDK Platform 26
    - Google APIs Intel x86 Atom_64 System Image
    - Android SDK Build-Tools 26.0.3
7. Configure the ANDROID_HOME environment variable:
   ```
    export ANDROID_HOME=$HOME/Library/Android/sdk
    export PATH=$PATH:$ANDROID_HOME/tools
    export PATH=$PATH:$ANDROID_HOME/tools/bin
    export PATH=$PATH:$ANDROID_HOME/platform-tools
    export PATH=$PATH:$ANDROID_HOME/emulator
   ```
8. **Mock Credentials** (required to run project even in development mode):

   Edit the file `~/.gradle/gradle.properties` or `android/gradle.properties`, and add the following:
   ```
   MYAPP_RELEASE_STORE_FILE=my-release-key.keystore
   MYAPP_RELEASE_KEY_ALIAS=my-key-alias
   MYAPP_RELEASE_STORE_PASSWORD=*****
   MYAPP_RELEASE_KEY_PASSWORD=*****
   ```

