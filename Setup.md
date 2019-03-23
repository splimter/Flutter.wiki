# Gathering tools

* Install the Java SDK:

Download and install the [Java JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

* Install the Android SDK and Emulator:

Download and install [Android Studio](https://developer.android.com/studio), make sure to install the SDK (do not chose the pre/beta/last release version) and HAXM, after finishing make a virtual device in AVD manager.

Open the System pane under System and Security in the Windows Control Panel, then click on Change settings.... Open the Advanced tab and click on Environment Variables and create a new ANDROID_HOME user variable that points to the path to your Android SDK.


* Install the Dart SDK:

Download and install [nodeJS](https://nodejs.org/en/download/).

Open the PowerShell and run this command (lunch as admin): (network connection is needed)
```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

To use Chocolatey to install a stable release of the Dart SDK, run this command:
`choco install dart-sdk`

To install a dev release, run this command:
`choco install dart-sdk --pre`

To upgrade the Dart SDK, run this command (add --pre to upgrade the dev release):
`choco upgrade dart-sdk`

<i>Text Editor</i>:
[Visual Studio Code](https://code.visualstudio.com/download), [Sublime](https://www.sublimetext.com/), [Notepad++](https://notepad-plus-plus.org/) are good Text Editor were u can edit your React Native project.

_Text Editor_:
[Visual Studio Code](https://code.visualstudio.com/download), [Sublime](https://www.sublimetext.com/), [Notepad++](https://notepad-plus-plus.org/) are good Text Editor were u can edit your React Native project.

_Online Dart Practice_: [DartPad](https://dartpad.dartlang.org/)
