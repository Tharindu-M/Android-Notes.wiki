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

resorces: [Efficiency and fun from using ADB Shell, Part 1 - Basics](https://ar-g.github.io/ADB-Shell-Part-1/)