# Rogue Duelist — Godot Android port

An experimental native Godot Android port of [Yu-Gi-Oh! Rogue Duelist by thronior](https://thronior.itch.io/ygo-rogue), based on source version **0.2.43** (commit `e9d49843117cbed51a8fee68b22d2670ad5c3cc5`). This is an unofficial fan project.

The app installs as **Rogue Duelist**, runs in landscape, and supports touch, keyboard and external-controller navigation. Godot renders the UI; gameplay uses the source campaign/AI rules through native EDOPro, CPython and QuickJS. There is no WebView or WASM runtime in the APK.

- Native deck building, campaign progression, duels, shops, rewards, saves and cosmetics.
- UI/text scaling, localized descriptions, source-derived layouts and presentation effects.
- Horizontal phase controls, legal phase progression buttons and controller navigation.
- Source AI policy retained; unsigned RNG seed handling corrected for native QuickJS.
- Online removed from the main menu. Cloud Save and Link Devices disabled.

The prepared APK is kept locally under `builds/` and excluded from Git. Attach it separately to a GitHub Release if you choose to distribute it. No release or repository has been published by these setup files.

