The Native Development Kit (NDK) is a set of tools that allows you to use C and C++ code with Android, and provides platform libraries you can use to manage native activities and access physical device components, such as sensors and touch input.

NDK can be useful for cases in which you need to do one or more of the following:

* Squeeze extra performance out of a device to achieve low latency or run computationally intensive applications, such as games or physics simulations.
* Reuse your own or other developers' C or C++ libraries.

### Download the NDK and Tools

To compile and debug native code for your app, you need the following components:

* The Android Native Development Kit (NDK): a set of tools that allows you to use C and C++ code with Android.
* CMake: an external build tool that works alongside Gradle to build your native library. You do not need this component if you only plan to use ndk-build.
* LLDB: the debugger Android Studio uses to debug native code.

You can install these components using the **SDK Manager**:

1. From an open project, select Tools > Android > SDK Manager from the main menu.
2. Click the SDK Tools tab.
3. Check the boxes next to LLDB, CMake, and NDK, as shown in figure 1.
![Figure 1. Installing LLDB, CMake, and the NDK from the SDK Manager.](https://developer.android.com/studio/images/projects/ndk-install_2-2_2x.png)
**Figure 1**. Installing LLDB, CMake, and the NDK from the SDK Manager. 

4. Click **Apply**, and then click **OK** in the next dialog.
5. When the installation is complete, click **Finish**, and then click **OK**.

### Create or Import a Native Project

Once you set up Android Studio, you can simply Create a [**New Project with C/C++ Support**](https://developer.android.com/studio/projects/add-native-code.html#new-project). However, if you want to add or import native code to an existing Android Studio project, you need to follow this basic process:

1. [Create new native source files](https://developer.android.com/studio/projects/add-native-code.html#create-sources) and add them to your Android Studio project.
 * You can skip this step if you already have native code or want to import a prebuilt native library.
* [Create a CMake build script](https://developer.android.com/studio/projects/add-native-code.html#create-cmake-script) to tell CMake how to build your native sources into a library. You also require this build script if you are importing and linking against prebuilt or platform libraries.
 * You can skip this step if your existing native library already has a `CMakeLists.txt` build script, or uses ndk-build and includes an [Android.mk](https://developer.android.com/ndk/guides/android_mk.html) build script.
* [Link Gradle to your native library ](https://developer.android.com/studio/projects/add-native-code.html#link-gradle) by providing a path to your CMake or ndk-build script file. Gradle uses the build script to import source code into your Android Studio project and package your native library (the SO file) into the APK.
* Build and run your app by clicking **Run** ![run](https://developer.android.com/studio/images/buttons/toolbar-run.png). Gradle adds your CMake or ndk-build process as a dependency to compile, build, and package your native library with your APK.

Once your app is running on a physical device or the emulator, you can use Android Studio to [Debug Your App.](https://developer.android.com/studio/debug/index.html). Otherwise, to learn more about the NDK and its components, read the [Concepts](https://developer.android.com/ndk/guides/concepts.html) page.