# ApexRep v8.0 (com.haxxel.apexrep) — Phase Report & Known Limits

## Implemented Across Phases 1–7
- **Phase 1 — 3D Muscle Anatomy:** Front & Back interactive 3D Y-axis rotation, double-tap & button flip, pinch zoom + Zoom in/out buttons, Clear, all 17 muscles, default All exercises, primary filtering for 1 muscle, max 2 muscles with AND/OR switch, Search bar, and visible BodyParts3D (CC BY-SA 2.1 Japan) reference credit.
- **Phase 2 — Exercise Videos:** `assets/videos.json` with 14 supplied Fit'distance YouTube links + form cues; `youtube-nocookie.com/embed` with honest `Referer: https://com.haxxel.apexrep/` (no fake User-Agent); 1-tap `Watch on YouTube` fallback via `url_launcher` + Android 11+ `<queries>`.
- **Phase 3 — Progressive Overload:** Sets, reps, weight (kg), RPE 1–10; live Epley 1RM & total volume (kg); `NEW PR!` toast; rest timer 90 s (150 s when RPE >= 9) with `−15 s`, `+15 s`, and `Skip`.
- **Phase 4 — Nutrition:** 1,190 cleaned Tamil/Indian foods across 10 categories (0 Devanagari chars remaining); USDA FoodData Central (user enters free key in Profile, no key committed) + Open Food Facts (visible ODbL 1.0 credit); graceful offline error messages; non-alarming macro progress bars.
- **Phase 5 — Steps & 400 m Laps:** Hardware `pedometer` sensor with `ACTIVITY_RECOGNITION`; stride = heightCm × 0.415 / 100; displays steps, estimated km, 400 m laps, pace (min/km), clearly labeled as an estimate.
- **Phase 6 — Design & Storage:** OLED dark (`#05080F`, `#00E676`, `#38BDF8`), activity rings, profile screen, `shared_preferences` offline storage.
- **Phase 7 — Build:** `.github/workflows/build.yml` pinned to Flutter `3.27.4`, AGP `8.1.1`, package `com.haxxel.apexrep`, `assets/icon-512.png` launcher icons, `flutter analyze` and `flutter test` required before APK build.

## Known Limits & Not Tested Locally
1. **No local Flutter SDK in sandbox VM:** `flutter pub get`, `flutter analyze`, `flutter test`, and `flutter build apk` were **not** executed locally; they run on GitHub Actions (`.github/workflows/build.yml`).
2. **Real BodyParts3D `.glb` mesh not supplied:** This package uses your clean front/back images (`anatomy_front.jpg` & `anatomy_back.jpg`) with `Matrix4` 3D rotation and clickable hotspots. If you later supply a BodyParts3D `.glb` file (CC BY-SA 2.1 Japan), swap it into `anatomy_studio_screen.dart` using `model_viewer_plus`.
3. **Local database migration:** Currently uses `shared_preferences` for offline storage; migrate workout/meal logs to SQLite (`sqflite` or `drift`) if history grows beyond a few thousand rows.
4. **Hardware pedometer & WebView embeds:** Verify live step counts, `ACTIVITY_RECOGNITION` prompt, and YouTube iframe playback on a physical Android phone.

## v9.0 Update — 358 Exercises (20–25 Primary Variations per Muscle, Zero API Keys)
- Added **358 unique real exercises** across all 17 muscles (20–25 **primary** variations per muscle; 27–98 total including secondary).
- **14 verified `Fit'distance` YouTube IDs** play inside the `youtube-nocookie.com` embed player (`Embed`).
- All other **344 exercises** include a **1-tap `Watch Form Demo on YouTube`** button (`url_launcher`) opening an exact YouTube form search — zero API keys needed, zero fabricated/broken video IDs.
