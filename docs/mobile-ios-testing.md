# Mobile: testing on iOS (dev build + TestFlight)

Two ways to run the app on a real iPhone. Both need an **Apple Developer Program** membership
and an **Expo account** (the project is `tosinfamzy/lifters-club` on EAS).

| | Development build | TestFlight |
|---|---|---|
| Profile | `development` | `production` |
| API | your machine (`apps/mobile/.env`, LAN IP) | `https://api.theliftersclub.com` |
| Code updates | live reload from `expo start --dev-client` | new build per change |
| Install | link/QR from EAS (device must be registered) | TestFlight app |
| Use for | building features | real-world testing, external testers |

## One-time setup
```bash
cd apps/mobile
npx eas-cli login                 # Expo account
npx eas-cli device:create         # dev build only: registers your iPhone (open the link on the phone)
```
On the iPhone, turn on **Settings → Privacy & Security → Developer Mode** (needed to open dev builds).
The first `eas build` asks for your Apple ID and creates the bundle ID (`com.liftersclub.app`),
certificates and provisioning profiles; let EAS manage them.

## Development build
```bash
npx eas-cli build --profile development --platform ios   # ~15 min on EAS; install via the link
pnpm start:dev-client                                      # then open the app on the phone
```
Rebuild only when native dependencies or `app.json` change; JS changes reload live.
Phone and laptop must be on the same Wi-Fi, and `EXPO_PUBLIC_API_URL` in `.env` must be the
laptop's current LAN IP, with the server running (`pnpm --filter @gymapp/server dev`).

## TestFlight
```bash
npx eas-cli build --profile production --platform ios    # build number auto-increments
npx eas-cli submit --profile production --platform ios --latest
```
The first submit creates the app in App Store Connect. After Apple processes the build
(~10–30 min), add yourself under **TestFlight → Internal Testing**. External testers need a short
Beta App Review on the first build.

## Known gaps
- **Clerk:** all builds use the Clerk *development* instance (`profound-civet-97`), the same one
  production web uses. Fine for testing; move to a production instance before a public launch.
- **Sentry source maps:** uploads are disabled (`SENTRY_DISABLE_AUTO_UPLOAD`) so builds don't need
  a token. Errors still report, with minified stacks. To enable, add `SENTRY_AUTH_TOKEN` as an EAS
  secret env var (`npx eas-cli env:create --name SENTRY_AUTH_TOKEN --visibility secret --environment production`)
  and remove the flag from `eas.json`.
- **App icon:** `assets/icon.png` is the Expo placeholder. Fine for TestFlight; replace before App Store review.
