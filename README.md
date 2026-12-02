# PrepMaster

**IELTS & SAT exam preparation app with adaptive practice, mock tests, an AI study coach, and college application guides.**

![Flutter](https://img.shields.io/badge/Flutter-3.29-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.7-0175C2?logo=dart)
![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%7C%20Auth%20%7C%20Functions-FFCA28?logo=firebase&logoColor=black)
![Architecture](https://img.shields.io/badge/architecture-Clean%20%2B%20BLoC-6C63FF)

<!-- Add 3–4 phone screenshots here, e.g.:
<p align="center">
  <img src="screenshots/home.png" width="220" />
  <img src="screenshots/practice.png" width="220" />
  <img src="screenshots/progress.png" width="220" />
</p>
-->

## Features

- **Daily & adaptive practice**: question pools adjust to the learner's weak skills and difficulty levels
- **Full mock tests** for IELTS and SAT, including IELTS Reading passages and Listening (on-device text-to-speech)
- **AI study coach**: Gemini-generated insights from the learner's progress, with a local fallback when offline
- **Progress dashboard**: streaks, skill breakdown, accuracy trends, and topic analytics
- **College application guides**
- **Global leaderboard**, synced server-side from user XP
- **Offline-first**: content is cached locally and refreshed when the device is back online

## Engineering highlights

- **Content ships without app releases.** Questions, mock tests, and guides live in Firestore, not in the binary. Updating content is a seed script, not an App Store submission.
- **Layered data sources.** Firestore is the primary source, with a local cache for offline use and public trivia APIs as a last-resort fallback.
- **Server-side AI.** Gemini calls run in a Cloud Function (`generateProgressInsights`) with the API key stored in Firebase Secret Manager, never on the device. Results are cached for 6 hours to control cost.
- **Clean Architecture per feature.** Each feature (`auth`, `practice`, `exams`, `quiz`, `progress`, `college_guides`) is split into data, domain, and presentation layers, with dependency injection via `get_it` + `injectable`.
- **Typed error handling.** Repositories return `Either<Failure, T>` (dartz) instead of throwing across layers.

## Architecture

```
┌──────────────────────────── Flutter app ────────────────────────────┐
│ Presentation   pages · widgets · BLoC / Cubit                       │
│ Domain         entities · use cases · repository contracts          │
│ Data           Firestore · SharedPreferences cache · APIs           │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
            ┌──────────────────┴───────────────────┐
            │              Firebase                │
            │ Auth · Firestore · Cloud Functions   │
            │   ├─ generateProgressInsights → Gemini
            │   └─ syncLeaderboardOnProgress       │
            └──────────────────────────────────────┘
```

Content loading order: **Firestore** → **local cache** (offline) → **trivia APIs** (only if Firestore is empty).

## Tech stack

| Layer | Tools |
|---|---|
| App | Flutter, Dart, flutter_bloc, get_it / injectable, dartz, freezed, dio |
| Storage | Cloud Firestore, SharedPreferences (offline cache) |
| Backend | Firebase Auth, Cloud Functions (Node.js), Gemini API |
| UI | fl_chart, flutter_screenutil, shimmer, confetti, flutter_tts |

## Project structure

```
lib/
  core/          shared data sources, networking, theme, errors, DI helpers
  features/
    auth/  practice/  exams/  quiz/  progress/  college_guides/  settings/
functions/       Cloud Functions (AI coach, leaderboard sync)
scripts/         Firestore seeding
assets/data/     seed content (uploaded to Firestore, not bundled)
```

## Getting started

**Prerequisites:** Flutter 3.29+, Node.js 20+, Firebase CLI, and a Firebase project.

```bash
# 1. Install dependencies
flutter pub get

# 2. Point the app at your Firebase project
flutterfire configure

# 3. Deploy Firestore rules and indexes
firebase deploy --only firestore:rules,firestore:indexes

# 4. Seed quiz content
cd functions && npm install && npm run seed && cd ..

# 5. (Optional) enable the AI coach
firebase functions:secrets:set GEMINI_API_KEY
firebase deploy --only functions

# 6. Run
flutter run
```

In the Firebase console, enable **Authentication** (Email/Password and Anonymous) and **Firestore**. Cloud Storage is not required, so the app runs on the free Spark plan. Deploying Cloud Functions needs the Blaze plan. Without them, the app still works and the Progress page shows local fallback tips.

### Updating content

Edit `assets/data/quiz_bank.json` (or edit directly in the Firebase console), then re-run `npm run seed` in `functions/`. Users receive new content on their next launch.

| Collection | Purpose |
|---|---|
| `quiz_questions/{id}` | SAT and IELTS questions |
| `mock_tests/{id}` | Mock test metadata and `questionIds` |
| `content_meta/catalog` | Content version and counts |
| `vocabulary`, `college_guides` | Other curated content |

## Troubleshooting

- **Android build fails with a snap Flutter path:** install Flutter manually instead of via snap, or run `./scripts/setup_flutter_sdk.sh`.
- **"Could not connect to Kotlin compile daemon":** the project targets JDK 21. Run `flutter config --jdk-dir=<path-to-jdk-21>`, then `cd android && ./gradlew --stop`.

## Author

**Tewodros Genetu**: [GitHub](https://github.com/tedy21) · [LinkedIn](https://www.linkedin.com/in/tewodros-genetu)
