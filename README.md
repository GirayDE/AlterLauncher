# AQW Pure Game Loader (`loader.swf`)

A lightweight, standalone Flash loader designed **purely to load and run the official AdventureQuest Worlds (AQW) game client**—with no bots, no third-party overlays, and no unnecessary extras.

---

## Overview

`loader.swf` acts as a clean entry point to launch AQW directly in a Flash Player or custom desktop/mobile launcher. It connects straight to the official AQW servers, fetches the latest game client, and hands control over to the game so you can log in and play immediately.

---

## Key Benefits

- **Pure & Clean Experience**
  Contains only what is needed to load the game—no bot scripts, no cluttered menus, and no gameplay modifications.
- **Always Up to Date**
  Automatically checks the official AQW server for the latest client version every time it starts, so you never have to manually update the loader when the game patches.
- **Lightweight & Fast**
  At only ~4.2 KB, it starts up almost instantly and uses minimal memory before handing the stage over to AQW.
- **Resilient Connection Handling**
  Built-in automatic retries and fallback handling help recover smoothly from brief network hiccups during startup.
- **Responsive Scaling**
  Automatically scales the `960x550` game screen proportionally to fit your window size.
- **Launcher-Ready**
  Works both standalone in Flash Player and embedded inside custom wrappers or launchers (such as C#, AIR, or Electron-based apps).

---

## Quick Info

| Item | Details |
| :--- | :--- |
| **File** | `loader.swf` |
| **Resolution** | `960 x 550` (proportional scaling) |
| **Target Runtime** | Adobe Flash Player 32 |
| **File Size** | ~4.2 KB |

---

## How to Use

1. **With Standalone Flash Player**
   - Open `FlashPlayer.exe` (Flash Player 32 Projector).
   - Drag and drop `loader.swf` into the window, or use **File → Open** to select it.
2. **With a Custom Launcher**
   - Point your launcher's Flash container directly to `loader.swf`.

---

## Troubleshooting

- **Stuck on loading or connection error**: Check your internet connection and make sure `game.aq.com` is not blocked by a firewall or proxy.
- **Blank screen or game won't start**: Ensure you are running **Adobe Flash Player 32** (or a compatible Flash runtime with HTTPS/TLS 1.2+ support).
