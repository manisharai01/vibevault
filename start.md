# How to start VibeVault
Expo / React Native app (Android, iOS, web; Expo SDK 55) for live fashion prices and "when to buy" advice, with a Supabase backend (Postgres + Edge Functions). Package `com.vibevault.app`. README.md has the full details.

## One-time setup
- Node.js 22 (`.nvmrc` = 22; `engines` needs >= 22.12.0) and Git.
- Optional: Chrome/Chromium/Edge for `npm run e2e`, the Expo Go app on a phone, and Android Studio + JDK 17 (Android SDK and NDK) to build an APK.
- Install and set up:
```powershell
npm ci             # exact versions from package-lock.json
npm run setup      # checks Node, creates .env and supabase\functions\.env from the examples (never overwrites)
```
- `.env`: fill in `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` (Supabase > Project Settings > API). Never put the service_role key here. Without them the app still runs but shows "Live prices aren't connected". In Nov 2026 there was no `.env` in this folder, so `npm run setup` creates it.
- `supabase\functions\.env` is only needed to deploy the backend: `REFRESH_CRON_SECRET` plus marketplace keys (variable names are in `supabase\functions\.env.example`). KEYS.md explains how to get each key.

## Start it
PowerShell, from `C:\projects\vibevault`:
```powershell
npm start          # Expo dev server; then press a = Android, i = iOS, w = web
```
Shortcuts: `npm run android` / `npm run web` (they run `expo start --android` / `--web`).
What you should see: Metro with a QR code in the terminal. `a` opens the app on a running Android emulator (Expo Go), `w` opens it in the browser, and a phone can scan the QR code with Expo Go. The port isn't set in the repo, so use what Metro prints.

## Everyday commands
| What | Command |
| --- | --- |
| Everything CI runs | `npm run check` (typecheck + lint + Jest + DB tests) |
| Type-check / lint / unit tests | `npm run typecheck` / `npm run lint` / `npm test` |
| Database tests (PGlite, no Docker) | `npm run test:db` |
| End-to-end in Chrome/Edge | `npm run e2e` (`-- --headed` to watch, `-- --skip-build` to reuse the build) |
| Test your API keys | `npm run providers:check` |
| Static web build | `npm run export:web` gives `dist\` |
| Android APK | `npx expo prebuild --platform android`, then `cd android; .\gradlew.bat assembleRelease; cd ..` gives `android\app\build\outputs\apk\release\app-release.apk` |
| Play Store bundle | `cd android; .\gradlew.bat bundleRelease; cd ..` (sign with your own upload key first) |

The APK is signed with a debug key, which is fine for sideloading. `.env` values are baked in at build time, so rebuild after changing them. If prebuild offers to change the `android`/`ios` scripts in package.json, keep the existing ones.
Backend (only when redeploying): `npx supabase@3 login`, `link --project-ref <ref>`, `db push --remote`, `secrets set --env-file supabase/functions/.env`, `functions deploy refresh-catalog live-item --use-api --no-verify-jwt`, then run `supabase/setup/schedule.sql` in the SQL editor. README "Setup > 2. Backend" has the details.
Not confirmed: EAS cloud builds (`npx eas-cli build`, in README) have no `eas.json` in the repo.

## If it doesn't start
- Windows `Failed to get the SHA-1 for ...`: always start through the npm scripts (`npm start`, `npm run android`, `npm run export:web`), not plain `npx expo start` from a lowercase `c:\` terminal.
- `npm run e2e` says "No Chrome, Chromium or Edge found": `$env:CHROME_PATH = "<path to chrome.exe or msedge.exe>"`. If it says "Port 8787 is in use", free port 8787.
- Gradle can't download dependencies: `$env:JAVA_TOOL_OPTIONS = "-Djava.net.preferIPv4Stack=true"` before `.\gradlew.bat`.
- Expo Go on a phone refuses the project: this is SDK 55, and the Play Store Expo Go may only support the newest SDK. Use an emulator, the web (`w`), or the APK.

_Written 2026-11-28 from commit f4dfa99 (2026-11-28)._
