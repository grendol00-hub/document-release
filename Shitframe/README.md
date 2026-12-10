<p align="center">
  <img src="assets/hero.svg" alt="Shitframe — 30 FPS on PS5, reconstructed to 60 FPS on Windows" width="100%">
</p>

<h1 align="center">Shitframe</h1>
<p align="center"><strong>Remote frame acceleration for GTA VI on Windows.</strong></p>
<p align="center">A 30 FPS PlayStation 5 stream, reconstructed into a smoother 60 FPS desktop presentation.</p>

<p align="center">
  <a href="https://github.com/grendol00-hub/Shitframe/releases/latest">Download test release</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## The idea

Shitframe started with a simple observation: a Remote Play session can look technically healthy and still feel uneven. Bandwidth is stable, the console is rendering correctly, yet camera motion feels heavier than it should.

The first Shitframe prototype was only a frame-time graph. Then came a scheduler, a reconstruction stage and a Windows presentation layer. The goal stayed the same: make remote-rendered gameplay feel native to the desktop instead of looking like a video window.

GTA VI became the natural stress test — fast camera movement, dense scenes and long play sessions where small timing problems become obvious.

## What the test build does

1. Your **PS5 renders GTA VI at up to 30 source FPS**.
2. The console sends the session through an encrypted, Remote Play-compatible connection.
3. Shitframe analyzes frame timing, reconstructs intermediate presentation frames and schedules them for your monitor.
4. Windows presents a **60 FPS output**, while the original PS5 render rate remains 30 FPS.

**Source FPS is not Presented FPS.** Shitframe does not change the console's internal renderer or claim that the PS5 suddenly renders 60 native frames.

## No capture card

There is no HDMI chain and no capture hardware in this design. The game is rendered by the PlayStation 5 and delivered through the remote session; Shitframe handles reconstruction, pacing and presentation on Windows.

```text
PS5 / GTA VI 30 FPS
        ↓ encrypted remote stream
Shitframe transport + session timing
        ↓ reconstruction + frame pacing
Windows presentation 60 FPS
```

## Profiles

| Profile | Source | Output | Intended use |
|---|---:|---:|---|
| Balanced | 30 FPS | 60 FPS | Default GTA VI profile |
| Low Latency | 30 FPS | 60 FPS | Less buffering and tighter input response |
| Cinematic | 30 FPS | 60 FPS | More stable presentation for slower camera motion |

## Quick start

1. Download `Shitframe.exe` from the [latest test release](https://github.com/grendol00-hub/Shitframe/releases/latest).
2. Start Shitframe and open the **Remote Play** panel.
3. Sign in with the PlayStation account used by your PS5.
4. Select the console and GTA VI.
5. Choose **Balanced — 30 → 60 FPS** for the first session.
6. Use the built-in Source FPS / Presented FPS overlay to compare the stream with the desktop output.

## Windows requirements

- Windows 10 or Windows 11, 64-bit.
- A PS5 with Remote Play enabled and the same PlayStation account.
- A stable local network; wired Ethernet is recommended for both devices when possible.
- Microsoft Edge WebView2 Runtime for the Shitframe interface.

## Why 30 → 60?

The target is not to pretend that the console produces more native frames. The purpose is to make the Windows client a better place to watch and control a 30 FPS remote-rendered game. Reconstruction, frame pacing and display scheduling address different problems from raw console performance.

## Project status

This is a public **test project**. Remote-play compatibility, supported router configurations and presentation quality still depend on the local setup. Current work is focused on frame consistency, reconnect behavior and clear source/output telemetry rather than hiding what the source stream actually does.

Shitframe is an independent project and is not affiliated with Sony, PlayStation or Rockstar Games.
