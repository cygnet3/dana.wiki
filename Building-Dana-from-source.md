Although we offer pre-built APK's for Android, here are some instructions to build Dana from source. This is only recommended if you want to want to help out with development for Dana wallet.

### Requirements:

- fvm 
    - You can also use flutter directly, but for consistency we recommend using fvm
    - `curl -fsSL https://fvm.app/install.sh | bash`
- the rust toolchain (installed via rustup)
    - Installing rust through Homebrew or other package managers may lead to issues with Cargokit
    - `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- flutter_rust_bridge_codegen
    - After installing the rust toolchain, this can be installed using 
    - `cargo install flutter_rust_bridge_codegen`
- just
    - Not strictly required, you can also manually execute the commands from the justfile
    - `sudo pacman -S just` / `sudo apt install just`


### Building for Android

After installing the requirements, plug in your Android phone and enable debugging mode. Then execute

```
fvm flutter devices
```

Check to make sure your phone is on this list. If your phone is visible, execute

```
just prepare
just run
```

should take care of the rest.

### Building for Linux

Linux requires basically the same setup, except you don't need the Android SDK. After installing the requirements, execute

```
just prepare
just run
```

### Building for other platforms

Other platforms (Windows/macOS/iOS) should also be possible, but we haven't tried this ourselves. I suspect you will just need to run `just` again and it should hopefully work.