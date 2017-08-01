[Android Debug Bridge(adb)](https://developer.android.com/tools/help/adb.html) is a versatile command line tool that lets you communicate with an emulator instance or connected Android-powered device. It is a client-server program which also provides a Unix [https://developer.android.com/tools/device.html#setting-up](tuning) that you can use to run a variety of commands on an emulator/device. ADB included into SDK and you can find it at OurSdkPath/platform-tools. Depending of our operation system we may also need to do additional [tuning](https://developer.android.com/tools/device.html#setting-up).

**Install and Uninstall**

* First let’s install any apk, most likely we have more than one device connected, and need to pick one:

`adb devices`

`//output`

`List of devices attached`

`106a6a4f    device`

`//now specifying device to install simple apk`

`adb -s 106a6a4f install /OurLocalPath/sample.apk`

* We can specify our device for any adb command for ex. to display and update sorted information about processes

`adb -s 106a6a4f top`

*  For uninstall application we just add package-name to command 

`adb uninstall our.package.name`

* To see list of all packages installed on device and associated file we use remote shell and package manager command

`adb shell pm list packages -f`

* Almost for every command from adb exists additional flags most of them you can see with command

`adb help`

Android Development tip: Easier login testing

* **Start an activity**

`adb shell am start PACKAGE_NAME/ACTIVITY_IN_PACKAGE`

`adb shell am start PACKAGE_NAME/FULLY_QUALIFIED_ACTIVITY`

`# example`

`adb shell am start -n com.growingwiththeweb.example/.MainActivity`

`adb shell am start -n com.growingwiththeweb.example/com.growingwiththeweb.example.MainActivity`

* If you're working on an application with a login screen, you probably have to enter the credentials a lot.
You can copy/paste the username or password, but you still have to enter one of them manually.
It is possible to make this step a lot easier by using adb commands.
Once your cursor is in the username edittext, run this:

`adb shell input text yourusername;`
`adb shell input keyevent 66;`
`adb shell input text yourpassword;`

This will enter yourusername in the first edittext, go on to the next one, and enter yourpassword

* **Launch the default browser at a URL**

`adb shell am start -a android.intent.action.VIEW -d URL`

`# example`

`adb shell am start -a android.intent.action.VIEW -d http://www.growingwiththeweb.com`

resorces: 

[Efficiency and fun from using ADB Shell, Part 1 - Basics](https://ar-g.github.io/ADB-Shell-Part-1/)

[Handy adb commands for Android](http://www.growingwiththeweb.com/2014/01/handy-adb-commands-for-android.html)

