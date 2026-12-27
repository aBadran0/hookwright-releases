# Hookwright: beta builds

Public download host for **Hookwright**, a 2D team fighter on a grappling hook (5v5, with body swapping in the middle of a
match). It was called **Hookline** until r22. Built with Godot 4.7.2 for Windows, Linux and macOS. **The source code is private.**

Website: https://hookline-game.com. Discord: https://discord.gg/j8CQS57xqe

## Download

Take the ZIP for your system from the [latest release](../../releases/latest). From r23 the files are called
`Hookwright-Windows-*.zip`, `Hookwright-Linux-*.zip` and `Hookwright-macOS-*.zip`. Up to r22 they start with `Hookline-`.
Players on different systems can play together.

Coming from Hookline? Your settings, sign in and deeds carry over.

## Get started

1. Extract the whole ZIP to a folder. Do not run the game inside the ZIP viewer.
2. Open the game. No Godot install is needed.
   - **Windows:** `Hookwright.exe`. Keep the `.pck` file and the DLLs beside it. If Windows says it protected your PC, choose
     More info, then Run anyway.
   - **Linux:** `./Hookwright.x86_64`. If your extractor dropped the executable bit, run `chmod +x Hookwright.x86_64` first.
   - **macOS:** `Hookwright.app`. macOS blocks it the first time. Go to System Settings, Privacy & Security, and click Open Anyway.
3. Sign in with Discord or Google, choose a name, pick "Hall of the Keep" and click Enter. You can also play without an
   account: solo, by Direct IP or through Steam.
4. If the normal start reports a graphics driver error, try `Play-Compatibility.cmd` on Windows or `./Play-Compatibility.sh`
   on Linux.

`READ-ME-FIRST.txt` in the ZIP has the full instructions for hosting, joining and Steam.

## Controls

| Key | Action |
|---|---|
| WASD / Space | Move / jump (S drops through one-way platforms) |
| Ctrl | Crouch (Space while crouched also drops) |
| Mouse | Aim |
| Left mouse / E / R / Q | Primary / secondary / ultimate / throw the Venom Bomb |
| Hold right mouse | Grapple (release to drop). W/S reel, A/D pump the swing, hold W at a hooked ledge to climb |
| 1-9, 0, Tab | Pick a teammate's body, then take it, request it or accept a request |
| Hold Caps Lock | Scoreboard |
| F11 or Alt+Enter | Toggle fullscreen |
| C | Free camera while spectating |
| Escape | Menu and settings |

You can change the bindings in Settings > Controls.

## Notes

- Direct IP uses UDP port 7777. The host forwards that port, the joining player does not.
- Linux needs a glibc-based x86_64 distribution (Ubuntu 22.04 or newer and equivalents) with Vulkan or OpenGL 3.3 drivers.
- The builds are not signed by a registered developer. They change no router or firewall settings.
- This is a beta. Things will break.

## Feedback

Tell us on Discord or open an issue: the version, the map and classes, who hosted, what you pressed, what happened and what
you expected. For crashes include `godot.log`. The save folder keeps the old name:

- Windows: `%APPDATA%\Godot\app_userdata\Hookline\logs\`
- Linux: `~/.local/share/godot/app_userdata/Hookline/logs/`
- macOS: `~/Library/Application Support/Godot/app_userdata/Hookline/logs/`

© 2026 Ali Badran
