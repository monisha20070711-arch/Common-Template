# apk/

Release APKs are built via Expo EAS (`production` profile) and published on the repository's **GitHub Releases** page (binary `.apk` files are excluded from Git commits via `.gitignore`).

## Latest Release Artifact
- **File:** `MOVIRA-updated.apk` (`82.63 MB`)
- **Application Name:** `MOVIRA`
- **Package Name:** `com.movira.folkdance`
- **Version:** `1.0.1` (`versionCode: 3`)
- **Expo EAS Build URL:** https://expo.dev/artifacts/eas/JBGzHinFJ28OnMR2S9hRFoWHy9rh0_jgfU-lDij_EMY.apk
- **GitHub Release:** https://github.com/monisha20070711-arch/Common-Template/releases/tag/v1.0.1

## Build Command
```powershell
cd ..\Source-Code\movira
npx eas-cli@latest build -p android --profile production
```

## Install on Android
1. Download `MOVIRA-updated.apk` from the **GitHub Releases** page (or send as a Document via WhatsApp).
2. Allow **Install unknown apps** for your browser or WhatsApp when prompted by Android.
3. Tap **Install** and open **MOVIRA**.
