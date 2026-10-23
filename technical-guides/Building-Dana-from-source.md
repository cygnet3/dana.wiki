Although we offer pre-built APK's for Android, here are some instructions to build Dana from source. This is only recommended if you want to want to help out with development for Dana wallet.

### Requirements:

- fvm 
    - You can also use flutter directly, but for consistency we recommend using fvm
    - `curl -fsSL https://fvm.app/install.sh | bash`
- the rust toolchain (installed via rustup)
    - Installing rust through Homebrew or other package managers may lead to issues with Cargokit
    - `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- C build dependencies: cmake, clang, ninja
    - On arch linux: `sudo pacman -S cmake clang ninja`

### Building for Linux

Building for Linux is the most straightforward, as there is no cross-compilation happening. After installing dependencies, execute the following:

`fvm flutter run`

This will run the application in debug mode. Node that in debug mode, certain activities such as scanning are dramatically slower compared to a release build.

### Building for Android (from a Linux pc)

Building for android requires OpenJDK and the Android toolchain.

For OpenJDK: `sudo pacman -S jdk21-openjdk`

For the Android toolchain, we will use the command-line tools, rather than going through android studio.

First, download the command line tools: https://developer.android.com/studio#command-line-tools-only

Make a directory for the android tools, and move the downloaded tools in there

```
unzip commandlinetools-linux-15859902_latest.zip
export ANDROID_HOME="$HOME/Android/Sdk"
mkdir -p $ANDROID_HOME/cmdline-tools
mv cmdline-tools $ANDROID_HOME/cmdline-tools/latest
```

Now add the following to your .bashrc or .zshrc:

```
export ANDROID_HOME="$HOME/Android/Sdk"
export PATH="$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator"
```

And source or restart your shell.

Then accept licenses:

```
yes | sdkmanager --licenses
```

And finally, install the android SDK:

```
android sdk install platform-tools platforms/android-36 build-tools/36.0.0
```

To check that everything is working correctly, run `fvm flutter doctor` from the dana directory. This should show the following:

```
[✓] Android toolchain - develop for Android devices (Android SDK version 36.0.0)
```

After installing the requirements, plug in your Android phone and enable debugging mode. Then execute

```
fvm flutter devices
```

This should show your android device. Then you can run

```
fvm flutter run
```

### Building for other platforms

Other platforms (Windows/macOS/iOS) should also be possible, but we haven't tried this ourselves. I suspect you will just need to run `fvm flutter run`. Please let us know if it does or doesn't work, and we'll update this page.
