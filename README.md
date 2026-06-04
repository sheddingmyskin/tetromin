# Tetromin

**A fully open-source, privacy-first Android clone of classic Tetris**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9%2B-blue?logo=kotlin)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-1.6%2B-green?logo=jetpackcompose)](https://developer.android.com/jetpack/compose)
[![Android](https://img.shields.io/badge/Android-API%2024%2B-brightgreen?logo=android)](https://developer.android.com)

Tetromin brings the timeless gameplay of the original 1984/1989 Tetris to modern Android devices — with zero tracking, zero network access, and a strong focus on privacy, security, and clean code.

> **"The best Tetris is the one that respects your data and runs entirely on your device."**

## Features

- **Authentic Classic Gameplay**: 10×20 grid, 7 tetrominoes (I, O, T, S, Z, J, L), classic rotation, line clearing, scoring, and progressive speed levels.
- **Smooth Touch Controls**: Swipe left/right to move, swipe down for soft drop, tap or swipe up to rotate, long-press or double-tap for hard drop.
- **Visual Polish**: Ghost piece (landing preview), next-piece preview (up to 3 pieces), hold piece (future), clean pixel-art style blocks.
- **Local Persistence**: High scores and settings saved securely on-device using Jetpack DataStore (encrypted where appropriate).
- **Performance Optimized**: Pure Compose `Canvas` rendering + Kotlin coroutines game loop — buttery smooth even on older devices.
- **Completely Offline**: No internet permission. Runs 100% locally.
- **Accessibility Ready**: High contrast support, scalable UI elements, and clear visual feedback.
- **Extensible Architecture**: Clean separation between pure Kotlin game engine and UI layer — easy to add features later.

## Project Goals

This project was created with several clear goals in mind:

1. **Privacy by Default**  
   Deliver a fully functional Tetris experience with **zero data collection**, **zero telemetry**, and **zero external dependencies** that could compromise user privacy. The app requests no dangerous permissions and never connects to the internet.

2. **Learning Resource for New Android Developers**  
   Serve as a practical, well-documented example for developers who are new to mobile development. The codebase demonstrates modern Kotlin + Jetpack Compose patterns, game loop implementation, collision detection, state management, and secure local storage — all in a fun, self-contained project.

3. **Security-First Coding Practices**  
   Apply secure development principles suitable for production apps: immutable data models, input validation, encrypted local storage, minimal attack surface, and clear separation of concerns.

4. **Modular & Extensible Design**  
   Build a clean architecture (game logic in pure Kotlin, UI in Compose) that makes it trivial to create additional build variants — for example, an optional "ads" flavor that adds monetization without touching or compromising the core privacy-focused version.

5. **Faithful to the Original Spirit**  
   Capture the simple, addictive joy of the original Tetris while adding modern polish (ghost piece, smooth animations, responsive controls) that feel natural on touchscreens.

6. **Open Source & Community Friendly**  
   Release under the permissive MIT license so anyone can learn from, modify, fork, or distribute the code. Encourage contributions that maintain the privacy and simplicity ethos.

7. **Future-Proof Foundation**  
   Lay the groundwork for planned enhancements (sound effects, themes, statistics, optional cloud sync opt-in, etc.) while keeping the base experience lightweight and private.

## Tech Stack & Architecture

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose (declarative UI + `Canvas` for high-performance game rendering)
- **Game Loop**: Kotlin Coroutines + `LaunchedEffect` / `Ticker`
- **State Management**: MVI-inspired unidirectional data flow (or simple ViewModel + State)
- **Persistence**: Jetpack DataStore (Preferences + Proto) — encrypted for sensitive data
- **No External Game Engine**: Everything built from scratch for maximum control and learning value
- **Build System**: Gradle with Kotlin DSL, product flavors for future monetization variants

### High-Level Architecture

```
Tetromin/
├── core/                  # Pure Kotlin game engine (no Android deps)
│   ├── Tetromino.kt
│   ├── Board.kt
│   ├── GameEngine.kt
│   └── Scoring.kt
├── ui/                    # Jetpack Compose screens & Canvas drawing
├── viewmodel/             # State holders & game loop orchestration
├── storage/               # Local DataStore repositories
└── di/                    # Simple dependency injection (manual or Hilt later)
```

This separation makes the game logic fully testable and reusable (e.g., future desktop or web ports).

## Screenshots & Demo

*(Screenshots and gameplay GIFs will be added here once the first playable version is complete)*

**Planned visuals**:
- Main game screen with classic block grid
- Pause / Game Over overlays
- High score screen
- Settings (controls help, vibration toggle, etc.)

## Getting Started

### Prerequisites
- Android Studio Hedgehog | 2023.1.1 or newer (or latest stable)
- JDK 17+
- Android SDK 34+ (target), minSdk 24

### Clone & Run

```bash
git clone https://github.com/sheddingmyskin/Tetromin.git
cd Tetromin
```

1. Open the project in Android Studio.
2. Let Gradle sync (it will download Compose and other dependencies).
3. Select a device or emulator (API 24+ recommended).
4. Click **Run** ▶️.

The app will launch with a fully playable classic Tetris experience.

## Building from Source

```bash
./gradlew assembleDebug          # Debug APK
./gradlew assembleRelease        # Release APK (signed)
```

Future product flavors will be added:
- `privacy` (current — no ads, no network)
- `ads` (optional AdMob integration in a separate flavor)

## 🔒 Privacy & Security

**This app is designed from the ground up to respect your privacy:**

- ❌ No internet permission in the manifest
- ❌ No analytics, crash reporting, or telemetry
- ❌ No third-party SDKs that phone home
- ✅ All game state and high scores stored locally using encrypted DataStore
- ✅ Minimal permissions (none required for core gameplay)
- ✅ Open source — you can audit every line of code

We follow Android security best practices and treat user data as sacred.

## Roadmap

### Phase 1 (Current)
- [x] Core game loop & tetromino logic
- [x] Compose Canvas rendering
- [x] Touch gesture controls
- [ ] High score persistence
- [ ] Polish (animations, particles, sound placeholders)

### Phase 2
- Sound effects & background music (local assets only)
- Settings screen + control customization
- Multiple themes / color palettes
- Statistics & achievements (local)

### Phase 3 (Extensibility)
- Product flavor for optional ads / in-app purchases
- Optional cloud sync (explicit opt-in only)
- Leaderboards (self-hosted or privacy-respecting service)
- Multiplayer (local Wi-Fi / Bluetooth)

### Long-term Vision
- Become a reference implementation for privacy-respecting casual games on Android
- Possibly port core engine to Kotlin Multiplatform (desktop, web)

## Contributing

Contributions are very welcome — especially from fellow learners!

Please read the [CONTRIBUTING.md](CONTRIBUTING.md) (to be added) for guidelines. In short:

- Keep the privacy-first philosophy
- Maintain clean, well-commented Kotlin + Compose code
- Add tests where practical
- Open an issue before large changes

All contributors will be credited.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

You are free to use, modify, distribute, and even sell derivatives, as long as the original license and copyright notice are preserved.

## Acknowledgments

- Alexey Pajitnov for creating the original Tetris (1984)
- The countless open-source Tetris implementations that inspired clean code patterns
- The Android developer community and Jetpack Compose team for making modern Android development a joy
- Electronic Frontier Foundation (EFF) - https://www.eff.org/
- Everyone who believes that great games and strong privacy can coexist

---

**Made with a deep respect for both classic games and digital sovereignty.**

If you enjoy Tetromin, please star the repo and share it with others who value privacy-first software!

For questions, suggestions, or just to say hi: open an issue or reach out on GitHub.

---

*This README was generated as a living document. It will evolve alongside the project.*
