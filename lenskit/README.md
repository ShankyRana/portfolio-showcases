# LensKit

**A cross-platform React Native SDK for camera, audio, and video — built on a native JSI/TurboModule core.**

> ⚠️ This repository documents LensKit's architecture and design. The implementation is closed-source and lives in a private repo; this is a docs-only showcase.

---

## Why LensKit

Most React Native camera/media libraries stop at a thin wrapper over platform camera APIs — fine for simple capture, but they fall short once an app needs simultaneous audio session control, custom processing pipelines, or predictable behavior across iOS and Android. LensKit was built to close that gap: a typed, extensible SDK with a real native core instead of a bridge-heavy wrapper.

## Architecture Overview

```
┌─────────────────────────────┐
│   React Hooks Layer          │  useCamera(), useAudioSession(), usePlugin()
├─────────────────────────────┤
│   Typed Plugin System         │  Register/compose capture & processing plugins
├─────────────────────────────┤
│   JSI / TurboModule Bridge    │  Synchronous, low-overhead JS↔Native calls
├─────────────────────────────┤
│   C++ Core                    │  Shared media pipeline logic (iOS + Android)
├─────────────────────────────┤
│   Platform Layer              │  AVFoundation (iOS) · CameraX (Android)
└─────────────────────────────┘
```

### Core components

- **JSI/TurboModule bridge** — Replaces the legacy async bridge with direct JSI bindings, cutting round-trip latency for high-frequency calls (frame callbacks, audio level metering) that the old bridge architecture wasn't built for.
- **C++ core** — Shared media pipeline logic between iOS and Android, so platform-specific code stays limited to the thin native layer (AVFoundation / CameraX bindings) rather than duplicating business logic per platform.
- **Lease-based `AudioSessionManager` (iOS)** — Audio session ownership is modeled as a lease: components request access, get a lease handle, and release it explicitly or on unmount. This avoids the classic React Native problem of multiple components fighting over `AVAudioSession` configuration and silently breaking each other's audio state.
- **Typed plugin system** — Capture and processing behavior (filters, encoders, custom pipelines) are registered as typed plugins rather than hard-coded into the core, so the SDK can grow without becoming a monolith.
- **React hooks layer** — The public API surface (`useCamera`, `useAudioSession`, `usePlugin`, etc.) so consuming apps interact with idiomatic React hooks instead of imperative native module calls.

## Design Decisions

| Decision | Why |
|---|---|
| JSI over the legacy bridge | Frame-rate-sensitive operations (metering, live preview callbacks) need synchronous, low-latency calls — async bridge messaging introduces jank at scale. |
| Shared C++ core | Keeps iOS/Android behavior consistent and avoids maintaining two divergent implementations of the same pipeline logic. |
| Lease-based audio session | Prevents silent audio session conflicts, a common source of bugs in RN apps mixing camera, mic, and playback. |
| Plugin architecture | Lets the SDK support new capture/processing features without every consumer paying the cost of unused functionality. |

## Tech Stack

`React Native` · `TypeScript` · `C++` · `JSI / TurboModules` · `AVFoundation` · `CameraX`

## Status

Actively developed as part of ongoing SDK work. Core is stable for internal use; public package release is planned.

---

<p align="center"><i>Built by <a href="https://github.com/ShankyRana">Shanky Rana</a> · Full-Stack & React Native Developer</i></p>
