# FlexiWalls mobile

FlexiWalls is a React Native and Expo app for browsing, saving, cropping and applying wallpapers. Guests can browse and download within their quota. Google sign-in connects favorites and Premium to a FlexiWalls account.

## Run an Android development build

Use Node 22.18 or newer, JDK 17, Android Studio with the Android SDK, and an emulator or USB debugging device. The native wallpaper, ads, Google sign-in and purchase modules require a native build.

```sh
npm ci
npm run android
```

Run `npm start` to restart Metro for an installed development build. For iOS development use macOS with Xcode and CocoaPods and run `npm run ios`. The Android wallpaper bridge and Google Play purchase checks are Android-specific.

## Services

- [API](https://github.com/sudeep-gorai-arch/backend-trail) requests use the base URL in `src/services/api.ts`. The default points to the hosted API. For isolated testing, set it to an HTTPS test backend reachable from the device before building.
- Google sign-in uses the public web client ID in `src/context/AuthContext.tsx`. Match the API's Google client ID and register the Android signing certificate for `com.flexiwalls.app`.
- `src/config/googlePlayBilling.ts` maps monthly and yearly subscriptions and the lifetime purchase. Quarterly purchases are web-only. Keep Google Play service credentials on the server.
- `src/services/downloadCoordinator.ts` coordinates downloads. The native Android bridge handles device media and wallpaper actions.

## Check a change

```sh
npm run test:security
npx tsc --noEmit
```

GitHub Actions also compiles the Kotlin bridge and checks the merged Android release manifest. The EAS preview profile builds an APK and the production profile builds an Android App Bundle.

## Verify a release candidate

Follow [the Android and Play checklist](RELEASE_CHECKS.md) on the exact build being released. Record device and billing results separately from Node and compilation results.
