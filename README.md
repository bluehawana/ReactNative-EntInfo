# 2watch: film and TV discovery app (React Native)

2watch (app name `2watchhub`) is a cross-platform mobile app for finding films and TV series and seeing where to stream them. It uses The Movie Database (TMDB) API for content, shows trending titles by country, and keeps a watchlist that syncs to the cloud when the user signs in.

## Features

- Tabs for Home, Movies, TV, Search, Trending by region and Profile
- Detail pages with cast, ratings, genres and streaming providers for the user's region
- Open a title directly in a streaming app through deep links, with a web fallback
- Trending titles for 15 countries; the default region comes from the device locale
- Watchlist stored locally with AsyncStorage, and in Firestore after sign-in
- Sign-in with Google, Apple and email link through Firebase Authentication

## Tech stack

| Area | Technology |
|------|------------|
| App | Expo SDK 54, React Native 0.81, React 19, TypeScript |
| Navigation and data | React Navigation (bottom tabs, native stack), TanStack Query, axios |
| Backend services | TMDB API, Firebase Authentication, Cloud Firestore |
| Testing | Jest, React Native Testing Library, axios-mock-adapter |
| Build and release | EAS Build and Submit, GitHub Actions, Xcode Cloud |

## Project structure

```
App.tsx              Navigation (tabs and stack)
components/screens/  Screens (Home, Movies, TVs, Search, Trending, Detail, Watchlist, Profile)
components/ui/       Reusable UI components
hooks/               Data, auth and watchlist hooks
services/            TMDB client, auth, watchlist, streaming deep links (with tests)
theme/, types/       Styling and TypeScript types
android/, ios/       Native projects
docs/                Static privacy policy page
```

## Running locally

Requirements: Node.js, the Expo CLI, and Xcode or Android Studio for native builds. The app uses native Firebase modules, so it needs a development build rather than Expo Go.

```bash
npm install
cp .env.example .env      # fill in the values
npm run setup:firebase    # generates the Firebase config files from .env
npm run ios               # or: npm run android
```

Environment variables (see `.env.example`): `TMDB_API_KEY`, the `FIREBASE_*` settings for iOS and Android, and `GOOGLE_WEB_CLIENT_ID`.

Tests:

```bash
npm test
```

## CI/CD

- `.github/workflows/ci.yml` runs the Jest test suite on pushes and pull requests.
- `.github/workflows/cd.yml` builds a production Android App Bundle with EAS and submits it to the Google Play internal testing track.
- `ios/ci_scripts/ci_post_clone.sh` prepares Xcode Cloud builds for iOS.

## Related repositories

- [EntInfoTV](https://github.com/bluehawana/EntInfoTV) and [what2watch-swift-tvos-tmdb](https://github.com/bluehawana/what2watch-swift-tvos-tmdb): native Apple TV versions of the same idea, built with SwiftUI.

## Privacy

See [PRIVACY_POLICY.md](PRIVACY_POLICY.md).
