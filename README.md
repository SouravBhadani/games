# Game Center

A small collection-ready home for browser games. The first game is **Gaon Goti** (Nine Men's Morris), a traditional two-player strategy game.

## Play

Open the site through GitHub Pages once it is enabled, or open [index.html](./index.html) directly in a modern browser. The game is self-contained and works offline after loading.

## Features

- Responsive board for phones and desktops
- Local two-player mode and a simple computer opponent
- Undo, redo, restart and move hints
- Custom piece colours and board themes
- No dependencies or build step

## Publish with GitHub Pages

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

The site will be available at:

https://souravbhadani.github.io/games/

## Android app

An Android wrapper for `index.html` is included in `app/`. Open this repository in Android Studio, select **Build > Build APK(s)** or run the `app` configuration on a device/emulator.

The app loads the game entirely from local Android assets and does not require network access.
