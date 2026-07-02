# Stax

**A multi-mode mobile arcade stacking game — built with Phaser 3 and Capacitor, shipping to iOS & Android.**

> ⚠️ This folder documents Stax's architecture and design. The implementation is closed-source; this is a docs-only showcase.

---

## Concept

Stax started as a single tap-to-drop stacking game (originally prototyped as "Neon Stack") and was redesigned into a **multi-mode platform** rather than a single-mechanic title — classic tap-stack is one of the most saturated genres on both app stores, so a single-mode launch would struggle for retention regardless of polish. Stax works as an umbrella brand: each game mode ships as new content inside the same app, all sharing the same skins, monetization, and progression systems.

## Mode Roadmap

| Version | Mode | Mechanic |
|---|---|---|
| v1.0 | **Classic** | Tap-to-drop, trim overhang |
| v1.0 | **Swing** | Pendulum release timing |
| v1.1 | **Balance** | Physics-based block stacking (Matter.js) |
| v1.2 | **Merge** | 2048-style number stacking |
| v2.0 | **Smash** | Helix-style pseudo-3D descent |

Classic and Swing shipped together at v1.0 specifically to counter genre saturation — a single mode at launch wasn't going to hold retention on its own.

## Architecture

- **Shared systems, per-mode content.** Core services (`Skins.js`, `IapService.js`, `AdService.js`, `DailyChallenge.js`/`Rng.js`, `Button.js`) are written once and reused across every mode — new modes are additive content, not new apps.
- **Mode-namespaced storage.** Best scores and daily records are stored per mode (e.g. `stax_best_classic`, `stax_best_swing`), while skins, ads-removed status, and streaks stay global since they're account-level rather than mode-level.
- **Seeded daily challenge.** A shared `Rng.js` drives a deterministic daily challenge with streak tracking, rotating across modes as more are added.
- **Monetization.** AdMob (banner, interstitial, rewarded) integrated per platform, plus a non-consumable "remove ads" IAP.
- **Testing.** Core game math (drop resolution, scoring, RNG, skin unlocks) is kept Phaser-free and unit tested — e.g. `Block.test.js`, `Rng.test.js`, `Skins.test.js` — so game logic can be verified independently of the rendering layer.

## Design Decisions

| Decision | Why |
|---|---|
| Launch with 2 modes, not 1 | Classic tap-stack alone is saturated; Swing was cheap to build (reuses all core systems) and meaningfully improves Day-7+ retention odds. |
| One app, many modes | Every new mode inherits skins, IAP, ads, and daily-challenge infrastructure for free — no per-mode monetization rebuild. |
| Framework-agnostic game logic | Decoupling core math from Phaser scenes keeps the logic unit-testable and portable if the rendering layer ever changes. |
| Matter.js reserved for Balance mode only | Physics simulation is only pulled in where the mechanic actually needs it, keeping Classic/Swing lightweight. |

## Tech Stack

`Phaser 3` · `Capacitor` · `TypeScript` · `Matter.js` (Balance mode) · `AdMob`

## Status

In final pre-launch stages for iOS & Android (Google Play organization account and App Store listing pending business verification).

---

<p align="center"><i>Built by <a href="https://github.com/ShankyRana">Shanky Rana</a> · Full-Stack & Game Developer</i></p>
