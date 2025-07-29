## Prerequisites

1. **Install Node.js**
    - Download from [nodejs.org](https://nodejs.org)
2. **Install PNPM**
    - Run the following command in your terminal:
        ```sh
        npm install -g pnpm
        ```
3. **Setup Tauri**
    - See their guide [here](https://v2.tauri.app/start/prerequisites).

## Running the App

```shell
pnpm install
pnpm tauri dev
# pnpm tauri android dev
```

## Configuring Android
To build the launcher for Android, you need to create and configure a signing keystore.
See their guide [here](https://v2.tauri.app/distribute/sign/android/#configure-the-signing-key).  
You can skip the Gradle steps since it is already configured.