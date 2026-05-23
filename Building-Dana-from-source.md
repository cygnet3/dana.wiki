Although we offer pre-built APK's for Android, here are some instructions to build Dana from source. This is only recommended if you want to want to help out with development for Dana wallet.

### Requirements:

- fvm (or flutter)
    - We recommend fvm for consistency
- the rust toolchain (installed via rustup)
    - Installing rust through Homebrew or other package managers may lead to issues with Cargokit
- flutter_rust_bridge_codegen
    - After installing the rust toolchain, this can be installed using `cargo install flutter_rust_bridge_codegen`
- `just`
    - Not strictly required, you can also manually execute the commands from the justfile


### Building

After installing the requirements, executing the command

```
just
```

should take care of the rest.