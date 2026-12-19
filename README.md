# Beyo Swap

**Beyo Swap** is a Windows app for customizing Rocket League on your own PC: swap or spawn items, recolor arenas and cars, load workshop maps, add in-game overlays and more. It is a fork of [RocketSwap](https://github.com/RocketSwapDev/RocketSwap) (GPL-3.0), with these changes:

- No Discord: Rich Presence, Discord role sync and special titles are removed.
- No donation page, donation reminders or holiday event pop-ups.
- No automatic updates and no remote changelog: Beyo Swap never downloads or installs upstream releases.
- No "Report on GitHub" button: error reports can still be copied from Settings.
- The app, its window, tray menu, messages, icon and logos are named Beyo Swap. Messages from the prebuilt helpers are shown as Beyo Swap too.
- No RocketSwap server and no RocketSwap install needed: the signed game keys ship in `assets/keys` (`keys.txt` + `keys.txt.sig`). After a Rocket League update that changes the keys, replace both files there.
- Beyo Swap has its own single-instance lock and window class, so it runs even while RocketSwap is open.

Beyo Swap is not affiliated with Psyonix or Epic Games. It changes game files and memory on your own computer: use it at your own risk, and only with a copy of the game you own.

## What still uses the network

Only when you use these features (no RocketSwap or Discord server is contacted):

| Feature | Address |
|---|---|
| Workshop maps | `bakkesplugins.com`, `modifyapp.com` |
| Custom textures from AlphaConsole | `alphaconsole.io` |
| RLBot | `github.com/RLBot`, `rlbot.org` |
| Rank / MMR tracker | `api.tracker.gg`, `mmr.kmdw.dev` |
| Decal Studio texture tool | `www.gildor.org` |
| Input overlay keyboard skin | `raw.githubusercontent.com/Akuma-RL` |

## Building

Requirements: Windows 10/11 x64, Visual Studio 2022 or newer with **Desktop development with C++**.

1. **Get the helper programs** (about 1.3 GB, not stored in the source). They come from the upstream release package:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File tools\get-helpers.ps1
   ```

   Or from a RocketSwap install folder or `rocketswap.zip` you already have:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File tools\get-helpers.ps1 -From "<RocketSwap install folder>"
   powershell -NoProfile -ExecutionPolicy Bypass -File tools\get-helpers.ps1 -Zip "<path to rocketswap.zip>"
   ```

2. **Build without CMake** (MSVC only):

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File build-beyoswap.ps1 -StageAssets
   ```

   Output: `build\direct\bin\BeyoSwap.exe` with `assets\` beside it.

   **Or with CMake + Ninja** from a *Developer PowerShell for VS*:

   ```powershell
   cmake --preset release
   cmake --build --preset release --target RocketSwap
   ```

   Output: `build\release\bin\BeyoSwap.exe`.

## License

Beyo Swap is licensed under the **GNU General Public License v3.0**: see [LICENSE](LICENSE). It is based on RocketSwap by nata & Storm. Third-party code keeps its own license: Dear ImGui, nlohmann/json and miniz in `third_party/` (all MIT), and the notices in `assets/licenses/`. Offline bot matches are powered by [RLBot](https://rlbot.org) (MIT License, see `assets/licenses/RLBot.LICENSE.txt`).
