# Shitframe architecture

Shitframe separates remote rendering from desktop presentation. The PlayStation 5 remains responsible for GTA VI; the Windows client is responsible for transport quality, reconstruction and display timing.

## Pipeline

### 1. Console source

The PS5 produces the original GTA VI session at up to **30 source FPS**. Shitframe does not modify the console renderer.

### 2. Remote transport

The session uses an encrypted Remote Play-compatible channel. The transport layer tracks packet timing, reconnects and changing network conditions without presenting network bitrate as an FPS number.

### 3. Session coordinator

The coordinator aligns source timestamps, network arrival times and the local display clock. It decides whether a frame should be shown immediately, held briefly for pacing, or marked late.

### 4. Reconstruction

The reconstruction stage builds intermediate presentation frames for a **60 FPS Windows output**. The source stream still contains 30 console-rendered frames per second.

### 5. Presentation

The desktop scheduler presents frames against the active monitor's refresh rate. Source FPS and Presented FPS remain separate metrics in the interface.

### 6. Operator interface

The Windows interface exposes console/session selection, the active 30 → 60 profile, source/output frame counters and connection status. WebView2 supplies the interface; the native client owns session and display processing.

## Failure handling

- Network interruptions are reported as transport events, not counted as zero rendered frames.
- Reconnects create a fresh presentation sequence.
- Source/output telemetry is reset when a new console session starts.
- A hidden diagnostic mode is reserved for service tests and does not initialize the desktop interface.

## Test checklist

- 30 FPS source stream and 60 FPS presentation counters.
- GTA VI camera motion and dense-scene frame pacing.
- Monitor refresh-rate changes during a session.
- Console disconnect and reconnect without restarting the Windows interface.
- Several monitor configurations and different DPI settings.
- Long-session stability and memory usage.
