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


### Building

After installing the requirements, executing the command

```
just
```

should take care of the rest.