# MOVIRA – Folk Dance Learning Mobile App

**Tagline:** *Discover. Learn. Celebrate Folk Dance.*

MOVIRA is an Android mobile application built with **React Native, Expo, TypeScript, React Navigation, AsyncStorage**, and a **Node.js + Express + MongoDB** backend. It helps learners discover regional Indian and international folk dances, explore cultural history, watch verified YouTube tutorials and performances, complete step-by-step lessons, browse galleries, take cultural quizzes, and save favourites offline.

---

## Repository Structure

| Folder | Description |
|---|---|
| `Source-Code/movira/` | React Native + Expo (`SDK 58`) + TypeScript mobile application (all 12 screens, light/dark themes, EN/HI/ES support, YouTube IFrame Player API integration, offline `AsyncStorage` cache, and EAS config) |
| `Source-Code/movira-backend/` | Node.js + Express + Mongoose REST API (auth, dances, lessons, gallery, favourites, quiz, and YouTube Data API / live search caching) |
| `apk/` | Release APK documentation & local `MOVIRA-updated.apk` output (published on GitHub Releases) |
| `assets/` | Template screenshots & media directory |
| `setup/` | Template scaffolding and commit tooling |

---

## Quick Start

### 1. Run the Backend (`Source-Code/movira-backend/`)
```powershell
cd Source-Code\movira-backend
npm install
# Optional: copy .env.example to .env and configure MONGODB_URI, JWT_SECRET, YOUTUBE_API_KEY
npm start
npm test
```

### 2. Run the Mobile App (`Source-Code/movira/`)
```powershell
cd Source-Code\movira
npm install
npx tsc --noEmit
npx expo start
```

### 3. Android Release APK
- **Package ID:** `com.movira.folkdance`
- **Version:** `1.0.1` (`versionCode: 3`)
- Download `MOVIRA-updated.apk` from the **Releases** tab of this repository (or build via `npx eas-cli@latest build -p android --profile production`).
