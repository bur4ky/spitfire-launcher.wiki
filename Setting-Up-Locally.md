## Prerequisites

1. **Install Bun**
    - Windows: `powershell -c "irm bun.sh/install.ps1 | iex"`
    - Linux & macOS: `curl -fsSL https://bun.sh/install | bash`

3. **Setup Tauri**
    - See their guide [here](https://v2.tauri.app/start/prerequisites).

## Running the App

```shell
bun install
bun tauri dev
# bun tauri android dev
```

## Configuring Android
To build the launcher for Android, you need to create and configure a signing keystore.
See their guide [here](https://v2.tauri.app/distribute/sign/android/#configure-the-signing-key).  
You can skip the Gradle steps since it is already configured.