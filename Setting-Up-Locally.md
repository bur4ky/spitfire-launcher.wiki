## Prerequisites

1. **Install Node.js**
    - Download from [nodejs.org](https://nodejs.org)
2. **Install PNPM**
    - Run the following command in your terminal:
        ```sh
        npm install -g pnpm
        ```
3. **Setup Tauri**
    - See their extensive guide [here](https://v2.tauri.app/start/prerequisites).

## Running the App

```shell
pnpm install
pnpm tauri dev
```

Running and building the app for the first time will take a while as it needs to download and compile all the dependencies. Subsequent runs will be much faster.

## Running the App On Android

1. **Setup Android Environment**
    - See their extensive guide [here](https://v2.tauri.app/start/prerequisites/#android).

2. **Temporarily remove Legendary binary**
    - Remove the `"../bin/legendary"` entry from `bundle.externalBin` in `src-tauri/tauri.conf.json`
    - We need to remove this because Tauri expects all external binaries to support all target platforms.
    - Remember to add the entry back after you are done.

3. **Run on Android**
    - `pnpm tauri android dev`