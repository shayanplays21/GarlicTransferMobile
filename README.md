# GarlicTransfer Mobile

A cross-platform companion project for GarlicTransfer.

## Project layout

- `web/` — installable browser PWA for iOS Safari and Android Chrome.
- `android/` — upstream native Android port, included as a Git submodule.
- `.github/workflows/pages.yml` — GitHub Pages deployment.

## Important platform boundary

The PWA provides the shared interface, local save library, import/export, and offline shell. iOS Safari does not expose the raw TCP/UDP sockets required by the PS5 Data Transfer protocol, so it cannot perform direct console transfers by itself. Android transfers remain in the native app.

## Android source

The Android app is included from [earthonion/GarlicTransfer](https://github.com/earthonion/GarlicTransfer), pinned to the upstream commit recorded in `.gitmodules` and the gitlink. See `android/README.md` after initializing submodules.

## GitHub Pages

The Pages workflow publishes the contents of `web/`. In repository Settings → Pages, choose **GitHub Actions** as the build and deployment source.

## Compatibility

PS5 firmware 14.23 has not yet been validated on this fork. Do not assume compatibility until tested on the actual console.
