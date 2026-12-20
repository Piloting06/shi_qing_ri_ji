<p align="center">
  <img src="docs/images/app-icon.png" width="104" alt="ShiQing Journal" />
</p>

<h1 align="center">ShiQing · 拾晴日记</h1>

<p align="center"><a href="README.md">简体中文</a> | English</p>

<p align="center">Weather meets mood. Write it down, share it as a letterpress card.</p>

A local-first **Weather × Mood** journal app built with Flutter and Node.js. Every mood entry automatically binds real-time weather conditions; each day renders as a traditional letterpress sheet whose solar term, poetic colophon, and ink-wash sky shift with live weather and time of day.

**v2.21.0** | Android (iOS project ready) | Flutter + Node.js

<img src="docs/images/cards-4.jpg" width="760" alt="ShiQing Mood Cards across four traditional paper palettes" />

<p align="center"><sub>Letterpress Mood Cards — Development Branch Preview</sub></p>

## Visual System: Letterpress & Ink-Wash

- **Paper & Woodblock Aesthetics**: Xuan paper texture, layered mounting, hand-crafted woodblock header art with brush strokes and poetic solar-term colophons.
- **Dynamic Ink-Wash Skies**: 6 weather states × 4 time-of-day periods = 24 custom-painted animated ink-wash skies (drifting clouds, falling rain, snow) isolating redraws to weather layers.
- **Carved Seals & Typography**: Custom vermilion/carved seals with weathered edges; Song/Kai/Zhuque Fangsong typographic hierarchy.
- **258 Custom Line Icons**: Replaced all default Material icons with bespoke linework; unified theming across spinners, pull-to-refresh, toasts, and dialogs.
- **Dual Themes**: Plain Letterpress (`素笺`) & Celadon Porcelain (`磁青`).

## Core Features

- **Journaling**: 8 traditional pigment mood colors, tags, ruled-paper composition, daily ledger, weekly pigment grid, On This Day, long-form solar-term chapters, and scheduled Time Capsules (local notifications + email reminders).
- **Weather & Location Chain**: Local cache → GPS → IP geolocation (server-forwarded real client IP) → fallback city; 3-day Open-Meteo forecasts cached server-side with per-entry weather snapshots.
- **Shareable Card Factory**: 12 card templates + weather-reactive skins + deterministic mood fortune cards, local card album, and 1:1 / vertical exports.
- **City Mood Map & Friends**: City mood boards with carved place seals; explicit 7-day expiring friend visibility grants; moderated anonymous tree-hole notes.

## Technical Stack

| Layer | Technology |
| --- | --- |
| Client | Flutter 3.x / Dart, Provider state management |
| Rendering | Fully custom-painted skies, woodblock headers, seals, and 258 line icons |
| Backend | Node.js / Express 5, JWT auth, Helmet, rate-limit, CORS allowlist |
| Storage | SQLite (`sql.js`) with debounced atomic rename persistence + daily dual-directory backups (14-day retention) |
| Weather & Geo | Open-Meteo; `geolocator` + forwarded-IP geolocation |
| Notifications | `flutter_local_notifications` + `timezone`; Resend email delivery |

## Quickstart

```bash
# Client
flutter pub get
flutter analyze   # expected: 0 issues
flutter test
flutter run

# Release APK
flutter build apk --release --target-platform android-arm64

# Backend
cd server && npm install && node index.js   # port 3001
```

## Privacy Principles

- Mood and weather data stay on self-hosted storage with zero third-party analytics SDKs.
- Friend access requires explicit opt-in and expires automatically after 7 days.
- Card album remains strictly on-device.

## License

Personal project (all rights reserved). Contact: [Piloting06](https://github.com/Piloting06).
