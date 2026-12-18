# FlexiWalls project guide

FlexiWalls helps people discover image and video wallpapers, preview them on a phone, save them, and apply them on Android. The mobile app and website share one account and catalog API. The web dashboard gives administrators a way to publish and organize that catalog.

**Code reference · 18 December 2026**  
This guide describes the implementation in the three repositories below. Configuration values describe the code defaults. A deployed environment or a Google Play listing can differ.

[Product and access](#product-and-access) · [Architecture](#architecture) · [Mobile app](#mobile-app) · [Identity](#identity) · [Downloads](#downloads) · [Premium and billing](#premium-and-billing) · [Website and administration](#website-and-administration) · [Data model](#data-model) · [API reference](#api-reference) · [Development](#development) · [Release checks](#release-checks) · [Troubleshooting](#troubleshooting)

## Product and access

| Capability | Guest | Signed-in free account | Active Premium |
| --- | --- | --- | --- |
| Browse, search and preview | Yes | Yes | Yes |
| Download free wallpapers | Up to 5 per server day | Up to 5 per server day | No free-tier daily cap |
| Download Premium originals | Sign in and upgrade | Upgrade required | Yes |
| Save account favorites and likes | Sign in first | Yes | Yes |
| View server download history | Local records only | Yes | Yes |
| Buy or manage Premium | Sign in first | Can purchase | Depends on plan and provider |
| Mobile advertising | Subject to consent and availability | Subject to consent and availability | Premium is designed to suppress ads |

A guest can open the app without creating an account. The API tracks guest and account usage separately. A saved file on the phone, a favorite on an account and a download counted by the server are three distinct records.

### Typical user journeys

1. **Find a wallpaper.** Start on Home, open a category or search, then inspect the wallpaper details. Trending and related items provide other ways to discover content.
2. **Try it on the phone.** Open the crop preview. Choose the home screen, lock screen or both for a static image. A live wallpaper goes through Android’s system preview, which controls the final target options.
3. **Keep a copy.** Download the wallpaper, then open Downloads to find the local asset. A favorite is a separate account action and does not save a file.
4. **Upgrade.** Sign in, select a plan, complete the provider’s checkout and wait for the API to confirm access. Reopen the account or Premium screen to refresh the status.
5. **Manage the account.** Open Settings for notification preferences, Wi-Fi-only downloads, privacy choices, support, subscription management and account deletion.

## Architecture

| Repository | Responsibility | Start reading here |
| --- | --- | --- |
| [App](https://github.com/sudeep-gorai-arch/App) | React Native 0.85.3, React 19.2.3, Expo SDK 56, TypeScript and native Android code | [App.tsx](App.tsx), [navigation](src/navigation), [services](src/services) |
| [backend-trail](https://github.com/sudeep-gorai-arch/backend-trail) | Node.js, Express 4, TypeScript, Prisma 7, PostgreSQL, media and payment integrations | [Server](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/server.ts), [API assembly](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/app.ts), [routes](https://github.com/sudeep-gorai-arch/backend-trail/tree/main/src/routes) |
| [webapp-trail](https://github.com/sudeep-gorai-arch/webapp-trail) | Next.js 16.2.7 App Router, React 19.2.4, TypeScript and Tailwind CSS | [Pages](https://github.com/sudeep-gorai-arch/webapp-trail/tree/main/src/app), [client services](https://github.com/sudeep-gorai-arch/webapp-trail/tree/main/src/services) |

```mermaid
flowchart TD
    Mobile["Mobile app"] --> API["Express API on Render"]
    Site["Website and admin dashboard"] --> API
    Mobile --> Android["Android media and wallpaper services"]
    API --> DB["PostgreSQL via Prisma"]
    API --> Media["Cloudflare R2"]
    API --> Identity["Google identity verification"]
    API --> Billing["Payment verification"]
    Mobile --> Play["Google Play Billing"]
    Site --> Pay["Razorpay Checkout"]
    Billing --> Play
    Billing --> Pay
```

Both clients default to [https://flexiwalls.onrender.com/api](https://flexiwalls.onrender.com/api). Mobile reads [src/services/api.ts](src/services/api.ts) and uses a 15-second Axios timeout. The [web API client](https://github.com/sudeep-gorai-arch/webapp-trail/blob/main/src/services/api.ts) reads `NEXT_PUBLIC_API_URL` and uses 30 seconds. Requests go through Express middleware, route validation, controllers and services. Prisma stores structured records. Object storage holds media.

The [health endpoint](https://flexiwalls.onrender.com/api/health) runs a database query. A successful result confirms API and database connectivity at that moment. Sign-in, object delivery and both billing providers require separate checks.

## Mobile app

### Build identity

| Setting | Value in source |
| --- | --- |
| Display name and Expo slug | FlexiWalls and `flexiwalls` |
| Android application ID | `com.flexiwalls.app` |
| URL scheme | `flexiwalls` |
| App version and Gradle version code | `1.0.0` and `1` |
| Build profiles | EAS preview produces an APK. Production produces an Android App Bundle and enables automatic version increments. |
| Version source | EAS uses remote versioning. Confirm the packaged version before publishing. |

See [app.json](app.json), [eas.json](eas.json) and [Android Gradle settings](android/app/build.gradle). The npm package version is independent of the store version. An iOS project exists. Wallpaper application and the Google Play purchase flow described here are Android-specific.

### Launch and navigation

[App.tsx](App.tsx) loads the Syne font, initiates the ad consent flow and hides the splash screen. Safe area, authentication and toast providers wrap the app. [PlayPurchaseRecovery](src/components/PlayPurchaseRecovery.tsx) runs alongside navigation so purchases can be reconciled outside the payment screen.

| Area | What the user sees | Implementation |
| --- | --- | --- |
| Home | Featured items and latest wallpapers | [HomeScreen](src/screens/Home/HomeScreen.tsx) |
| Categories | Category grid, category detail and filters | [CategoryDetailScreen](src/screens/CategoryDetail/CategoryDetailScreen.tsx) |
| Trending and search | Ranked results and search results | [TrendingScreen](src/screens/Trending/TrendingScreen.tsx), [SearchScreen](src/screens/Search/SearchScreen.tsx) |
| Favorites and Profile | Saved items, account information and settings | [FavoritesScreen](src/screens/Favorites/FavoritesScreen.tsx), [ProfileScreen](src/screens/Profile/ProfileScreen.tsx) |
| Wallpaper details | Media preview, save and apply actions | [WallpaperDetailsScreen](src/screens/WallpaperDetails/WallpaperDetailsScreen.tsx) |
| Crop preview | Positioning, crop and screen target | [WallpaperCropPreviewScreen](src/screens/WallpaperCropPreview/WallpaperCropPreviewScreen.tsx) |
| Downloads | Files tracked on this device | [DownloadsScreen](src/screens/Downloads/DownloadsScreen.tsx) |
| Premium | Plan selection, purchases and existing plan management | [PremiumScreen](src/screens/Premium/PremiumScreen.tsx), [ManagePremiumScreen](src/screens/ManagePremium/ManagePremiumScreen.tsx) |

The five visible bottom tabs are **Home, Categories, Trending, Favorites and Profile**. Search and Premium are additional routes. Check [RootNavigator](src/navigation/RootNavigator.tsx), [BottomTabs](src/navigation/BottomTabs.tsx) and [TAB_ITEMS](src/utils/constants.ts) together when changing navigation.

The visual system uses a dark `#0F0F10` base, translucent panels, violet and blue gradients, a sliding tab indicator and the Syne font. Shared tokens live in [colors.ts](src/styles/colors.ts) and [typography.ts](src/styles/typography.ts).

### Device storage and preferences

| Store | Contents | Source |
| --- | --- | --- |
| Expo SecureStore | Current bearer token and cached user profile | [authSessionStorage.ts](src/services/authSessionStorage.ts) |
| AsyncStorage | Notification and Wi-Fi preferences, retry IDs and migration markers | [preferencesService.ts](src/services/preferencesService.ts), [downloadCoordinator.ts](src/services/downloadCoordinator.ts) |
| SQLite | `flexiwalls-downloads.db` contains `device_downloads` rows with asset references, media kind, owner type, request ID and sync state | [deviceDownloadRepository.ts](src/services/deviceDownloadRepository.ts) |
| Device media library | Saved image or video bytes and their asset identifiers | [deviceMediaService.ts](src/services/deviceMediaService.ts) |

Notifications and Wi-Fi-only downloads default to off. Enabling notifications requests permission when necessary. With Wi-Fi-only enabled, the network check can stop a download before the server receives it.

### Advertising

[MobileAds.ts](src/ads/MobileAds.ts) gathers consent and checks whether ads may be requested before initialization. The app preloads interstitial and rewarded ads when allowed. [AdConfig.ts](src/ads/AdConfig.ts) sets counter thresholds of four wallpaper opens, two downloads and two apply actions, with a 45-second interstitial cooldown. Actual display depends on which screens invoke the controller, consent, account status, cooldown and ad availability. These thresholds are not a guarantee of an impression or an extra download.

## Identity

- The mobile [AuthContext](src/context/AuthContext.tsx) restores the cached session and configures Google sign-in. A Google ID token goes to `POST /auth/google`. The API verifies the identity and returns a FlexiWalls session and profile.
- The website uses the same Google endpoint. The signup route redirects to sign-in. New accounts use Google. Existing local accounts can use email and password through `POST /auth/login`.
- The [authentication service](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/services/auth.service.ts) closes earlier active sessions for the account on a new login. Signing in on the website can therefore require signing in again on mobile.
- Protected requests carry `Authorization: Bearer <token>`. The server checks an active account session. Catalog administration also requires the admin role.
- On mobile, a 401 clears the session only when the rejected token still matches the saved one. A timeout or temporary server error preserves the cached login for a later retry. The web client stores its token and profile in browser local storage and clears them on a 401.

### Privacy and deletion

The in-app path is **Settings → Delete Account and Data**. The service handles `DELETE /users/me`. The website’s `/delete-account` page opens a prefilled support email, which the user must send. The support address in the app is [support.flexiwalls@gmail.com](mailto:support.flexiwalls@gmail.com).

The [in-app privacy text](src/screens/PrivacyPolicy/PrivacyPolicyScreen.tsx) describes processing emailed requests within three days, verifying ownership and keeping limited residual records for up to 15 days, subject to stated exceptions. These are published policy statements. Verify actual operations and retention separately. Deleting an account leaves files already saved on a device and does not cancel Google Play renewal.

## Downloads

The server decides whether a download is allowed. For guests, Android derives a stable UUID from a hash of the Android identifier in the [native wallpaper module](android/app/src/main/java/com/flexiwalls/app/AndroidWallpaperModule.kt). Other platforms use a generated guest ID saved in SecureStore. Guest download calls send `x-guest-id`. Signed-in calls use the account session.

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant API as Download API
    participant DB as PostgreSQL
    participant Media as Media storage
    participant Phone as Device library
    App->>App: Check preferences and existing file
    App->>API: Preflight wallpaper ID
    API-->>App: Eligibility and quota information
    App->>App: Save a request UUID
    App->>API: Commit wallpaper ID and request UUID
    API->>DB: Check access and record usage atomically
    DB-->>API: Download record or matching retry
    API-->>App: Authorized media URL and counts
    App->>Media: Fetch media
    Media-->>App: Image or video
    App->>Phone: Save file and index it in SQLite
```

**Why retry IDs matter.** The server commits usage before the media transfer. If the connection fails after that commit, a retry can reuse the stored `clientRequestId`. The unique download record lets the service return the same authorization without consuming a second slot. An interrupted transfer can temporarily leave a server count without a local file.

The daily cap resets on a calendar-day change according to the server clock. A Premium wallpaper requires active Premium even when the free quota has room. The [download service](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/services/download.service.ts) enforces these rules. [downloadService.ts](src/services/downloadService.ts) selects the account or guest route and [downloadCoordinator.ts](src/services/downloadCoordinator.ts) controls retries and local persistence.

**Applying wallpapers.** [applyWallpaperService.ts](src/services/applyWallpaperService.ts) calls the Android bridge. Static images can be cropped for home, lock or both. Video preparation stores the local media and crop configuration before launching the system live wallpaper preview. Test the final target on the actual device.

## Premium and billing

### Available plans

| Plan | API price in INR | Google Play product ID | Web access |
| --- | ---: | --- | --- |
| Monthly | ₹149 | `flexiwalls_premium_monthly` | One calendar month |
| Yearly | ₹399 | `flexiwalls_premium_yearly` | One calendar year |
| Lifetime | ₹799 | `flexiwalls_premium_lifetime` | One-time purchase |

**Quarterly is retired.** The public catalog excludes it, the API rejects new quarterly orders and the website filters it out even if an older response contains it. Historical records and previously issued matching orders remain recognizable. Keep that distinction when changing the database enum or receipt verification.

The [plan configuration](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/config/subscriptionPlans.ts) defines API prices in rupees. The mobile app can use a localized store price when available. The actual Google Play offer and currency should be checked in the purchase sheet. The API’s validity-day metadata and a provider’s actual expiration timestamp serve different purposes. Use the verified expiry for access decisions.

### Android purchases

1. [googlePlayBilling.ts](src/config/googlePlayBilling.ts) maps the three product IDs to `com.flexiwalls.app`. Monthly and yearly are subscriptions. Lifetime is a one-time product.
2. The Premium screen loads store products and starts a purchase. The purchase gate limits repeated attempts. A pending payment alone does not grant Premium.
3. After purchase, the app submits the plan, product ID, purchase token and package name to `POST /subscriptions/google-play/verify`.
4. The [Play billing service](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/services/googlePlayBilling.service.ts) checks the purchase through the Android Publisher API, records the entitlement and handles acknowledgement. Recovery can retry interrupted verification.
5. `GET /subscriptions/status` synchronizes the active purchase before returning the account status. Manage Premium supports recurring renewal cancellation. The lifetime upgrade flow also handles an earlier renewing plan. Check any warning about a renewal that still needs cancellation.

### Website purchases

The [Premium page](https://github.com/sudeep-gorai-arch/webapp-trail/blob/main/src/app/%28website%29/premium/page.tsx) presents the API catalog. The [checkout client](https://github.com/sudeep-gorai-arch/webapp-trail/blob/main/src/services/checkout.ts) opens Razorpay only after the signed-in user receives a matching server order.

| Stage | Expected behavior |
| --- | --- |
| Sign in | A guest returns to the plan section after login. No order is submitted until a plan is chosen. |
| Create order | Send only the plan code. The server determines the price and returns the order ID, checkout key, currency and amount in paise. For example, ₹149 becomes 14,900 paise. |
| Check amount | The browser compares plan, amount and currency with the displayed offer. A change stops the checkout. |
| Verify | The API matches the user, payment platform, plan, order, signature, captured status, amount and currency. A matching paid order can be verified again without granting a duplicate entitlement. |
| Recover | A failed confirmation leaves a verification retry in the same tab, keyed to the user. Retain the payment reference and retry verification before attempting another purchase. |

These web orders are one-time payments. They do not renew automatically. A new web order is blocked for an active Google Play subscription or lifetime plan. An eligible web renewal extends from the existing future expiry. Calendar arithmetic clamps an end-of-month renewal to a valid destination date. See the [subscription service](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/services/subscription.service.ts).

## Website and administration

| Route | Implementation and limits |
| --- | --- |
| `/`, `/categories`, `/wallpaper/[id]` | Public catalog, categories and wallpaper detail |
| `/favorites` | Loads account favorites after a sign-in check |
| `/premium` | Plan list, login return, checkout and payment verification |
| `/login`, `/signup` | Google identity or existing local login. Signup redirects to the login page. |
| `/about`, `/privacy-policy`, `/delete-account` | Product information, policy and email-based deletion instructions |
| `/profile` | Placeholder page. Use mobile Profile for the implemented account experience. |
| `/admin`, `/admin/categories` | Dashboard and category management |
| `/admin/wallpapers`, `/admin/wallpapers/upload`, `/admin/wallpapers/edit/[id]` | Catalog management, upload and edit screens |
| `/admin/users` | Displays the current admin through `/users/me`. The API has no general user directory route. |
| `/admin/complaints` | Demonstration records stored in the page. This screen is not connected to a support inbox. |
| `/admin/settings` | Reads and updates the current admin profile |

### Publishing media

1. Sign in as an administrator and choose an existing category or create one.
2. Use a single or batch upload with the source image or video and appropriate preview or thumbnail files.
3. The API accepts single multipart fields `image`, `video`, `previewImage` and `thumbnail`. Batch equivalents are `images`, `videos`, `previewImages` and `thumbnails`. The router allows up to 50 files per batch field and the upload middleware sets a 120 MiB per-file limit. Hosting limits can be lower.
4. Review the resulting media, title, category, Premium flag, active state and preview. Check the record’s processing status and verify that both the thumbnail and the intended full asset load.
5. Open the published item in the website and app. Check guest and Premium behavior separately. Review [media migration notes](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/SECURITY_MEDIA_MIGRATION.md) before changing CDN paths or storage keys.

## Data model

The [Prisma schema](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/prisma/schema.prisma) is the source for the database structure. The connection comes from `DATABASE_URL`. The repository establishes PostgreSQL as the database engine without establishing which account hosts the production database.

| Models | Role and important relationships |
| --- | --- |
| `User`, `Role`, `UserSession` | Identity, permissions, session activity and cached Premium status. Email and Google identity are unique fields. |
| `Guest` | Guest identity, daily count and reset timestamp |
| `Category`, `Wallpaper` | Collection metadata and media entries. A wallpaper has a unique slug and may have a checksum, storage keys, dimensions, counters and access flags. |
| `WallpaperVariant` | Alternate assets keyed by wallpaper and variant type, including display, original, thumbnails and video previews |
| `Tag`, `WallpaperTag` | Many-to-many classification of wallpapers |
| `Favorite`, `WallpaperLike` | Independent account interactions, each unique per user and wallpaper |
| `Download` | Usage history and unique client request ID for retries |
| `Subscription` | Plan, provider, active state, start and end dates, order identity and purchase references |
| `Payment` | Payment status, amount, currency, provider order and transaction references |

The catalog distinguishes `IMAGE` and `VIDEO`. Quality labels range from HD through Full HD, QHD, 4K and 8K. Upload state can be `PROCESSING`, `READY` or `FAILED`. A quality label alone does not guarantee a particular variant exists.

## API reference

Paths below are relative to `/api`. The [route index](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/routes/index.ts) mounts each router. Typical responses contain `success`, `data` and optional `message` or `pagination`. Check the individual controller when integrating a client.

| Access | Method and path | Purpose |
| --- | --- | --- |
| Public | `GET /health` | Database-backed readiness, HTTP 200 or 503 |
| Public | `POST /auth/google`, `POST /auth/login` | Google ID token or existing local credentials |
| Account | `POST /auth/logout` | End the current session |
| Account | `GET /users/me`, `PUT /users/me`, `DELETE /users/me` | Read, update or delete the current account |
| Public | `GET /categories`, `GET /categories/:slug` | List and inspect categories |
| Public | `GET /wallpapers`, `GET /wallpapers/search`, `GET /wallpapers/category/:slug` | Browse, search and filter |
| Public | `GET /wallpapers/featured`, `GET /wallpapers/trending`, `GET /wallpapers/top-week`, `GET /wallpapers/premium` | Discovery lists |
| Public | `GET /wallpapers/:id`, `GET /wallpapers/slug/:slug`, `GET /wallpapers/:id/related` | Individual items and related content |
| Account | `GET /favorites`, `GET /favorites/live`, `POST /favorites`, `POST /favorites/sync`, `DELETE /favorites/:wallpaperId` | Read and synchronize favorites |
| Account | `POST /likes/:wallpaperId`, `DELETE /likes/:wallpaperId`, `GET /likes/:wallpaperId/status` | Like, unlike and check state |
| Guest | `POST /downloads/public/preflight`, `POST /downloads/public/commit` | Guest flow with `x-guest-id` |
| Account client | `POST /downloads/preflight`, `POST /downloads/commit` | Account flow. The server supports optional authentication for compatibility. |
| Account | `GET /downloads` | History with `limit` and `offset`. Default page size 20, maximum 50. |
| Public | `GET /subscriptions/plans` | Web plan catalog |
| Account | `GET /subscriptions/status` | Current access, expiry and provider status |
| Account | `POST /subscriptions/create-order`, `POST /subscriptions/verify` | Start and verify a web purchase |
| Account | `POST /subscriptions/google-play/verify`, `POST /subscriptions/google-play/cancel` | Verify Android purchase or request renewal cancellation |
| Admin | `POST /categories`, `PUT /categories/:slug`, `PATCH /categories/:slug`, `DELETE /categories/:slug` | Category changes |
| Admin | `POST /wallpapers`, `POST /wallpapers/batch`, `PUT /wallpapers/:id`, `DELETE /wallpapers/:id` | Catalog changes |
| Admin | `PATCH /wallpapers/:id/featured`, `PATCH /wallpapers/:id/premium`, `PATCH /wallpapers/:id/active` | Change publication flags |

For the current download protocol, preflight takes `wallpaperId`. Commit adds `clientRequestId`. Both values are UUIDs. The older `POST /downloads` route remains for compatibility. A wallpaper view or download counter is separate from the two-step authorization flow.

## Development

### Configuration map

Use separate development databases, storage and payment test environments. Keep private values in local environment files or the hosting platform’s secret settings. The [environment validator](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/src/config/env.ts) defines required values and defaults.

| Component | Settings or file |
| --- | --- |
| API runtime | `NODE_ENV`, `PORT` (default 5000), `DATABASE_URL`, `CORS_ORIGIN` |
| Account sessions | `JWT_SECRET`, `JWT_EXPIRES_IN`, `BCRYPT_SALT_ROUNDS` |
| Google identity | Backend `GOOGLE_CLIENT_ID`, website `NEXT_PUBLIC_GOOGLE_CLIENT_ID` and mobile `webClientId` in AuthContext must agree |
| Google Play | `GOOGLE_PLAY_PACKAGE_NAME`, `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` or its `_BASE64` form, and monthly, yearly and lifetime product IDs. See [Play example](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/.env.google-play.example). |
| Web payments | Server-side `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`. The checkout receives the public key ID from the order response. |
| Cloudflare R2 | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` |
| Website | `NEXT_PUBLIC_API_URL` must include `/api`. Set public values before building. |
| Android | [API base](src/services/api.ts), [billing IDs](src/config/googlePlayBilling.ts), [ad configuration](src/ads/AdConfig.ts), [native build](android/app/build.gradle) |

### Start the three projects

Use Node 22.18 or newer and npm. Run each block from its repository root. For native Android builds, install JDK 17 and the Android SDK and connect a device or emulator. The wallpaper bridge, Play purchases and Google sign-in require a native build.

**1. Backend.** Configure the environment and confirm `DATABASE_URL` targets the intended development database before applying migrations.

```sh
npm ci
npm run prisma:generate
npm run prisma:deploy
npm run db:seed
npm run dev
```

The seed upserts ADMIN and USER roles. It creates no default login accounts. Provision any development administrator separately. Check `http://localhost:5000/api/health` and `/api/subscriptions/plans` before starting client tests.

**2. Website.** Point `NEXT_PUBLIC_API_URL` at the development API. Configure the local web origin in backend CORS and the Google web client’s authorized JavaScript origins.

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Rebuild after changing public environment values. Use the same Google audience as the backend.

**3. Mobile.** Set a test API URL reachable from the phone in [api.ts](src/services/api.ts). On a physical device, `localhost` points to the phone. Match the Android package and signing certificate with the Google client registration.

```sh
npm ci
npm run android
```

Use `npm start` to restart Metro for an installed development build. Rebuild the native app after changing Kotlin, Android permissions or native dependencies. The iOS script is `npm run ios` on macOS with Xcode and CocoaPods.

## Release checks

| Repository | Automated checks | What still needs a real environment |
| --- | --- | --- |
| App | `npm run test:security` and `npx tsc --noEmit`. GitHub Actions compiles the Android bridge and checks the merged release manifest. | Sign-in with the release certificate, media permissions, actual wallpaper targets, Play test purchases and recovery |
| Backend | Generate Prisma Client, run `npm run test:security` and `npm run build`. The web payment tests use simulated persistence and provider responses. | Database migration rehearsal, object delivery, Google verification and test payment capture |
| Website | `npx tsc --noEmit`, `npm run build` and `npm run test:checkout`. See the [web README](https://github.com/sudeep-gorai-arch/webapp-trail/blob/main/README.md) for the Chromium install and port 3210 server. | Authorized Google origins, real provider test mode and supported browser checks |

### Release order

1. Deploy compatible API changes first. Check [health](https://flexiwalls.onrender.com/api/health) and [plans](https://flexiwalls.onrender.com/api/subscriptions/plans). Expect monthly, yearly and lifetime only.
2. Verify the Vercel website against that API. Exercise a guest login return, mismatched price, cancelled checkout, delayed confirmation and retry with Razorpay test credentials.
3. Verify the exact Android build using [RELEASE_CHECKS.md](RELEASE_CHECKS.md). Confirm its application ID, signing certificate and version code. The checked-in Gradle release configuration references debug signing, so check the final artifact and EAS signing configuration before store submission.
4. Use a Google Play license tester and test payment method for approval, rejection, cancellation, subscription replacement, lifetime upgrade and restore. Record each result separately. Merging source does not publish a mobile release.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| App opens but no wallpapers load | Check the configured API base, API health and the catalog response separately. For missing images, inspect the returned variant and R2 public URL. |
| Mobile login disappears after web login | A new login closes earlier sessions. Sign in again on the intended device and check the latest session. |
| Google login fails only in one build | Compare the web client audience, Android package, signing certificate and web origin for that environment. |
| A download counted but no file appeared | Check local media availability, Wi-Fi preference and the pending retry ID. Retry the same wallpaper so the committed request can be reused. |
| A plan appears at the wrong price | Compare the API response, web order in paise and localized Google Play offer. Confirm the deployed client version. |
| Payment succeeded but access has not appeared | Keep the payment reference, use verification retry or Play restore and refresh account status. Avoid a second purchase during reconciliation. |
| Admin cannot see all users or real complaints | The current user endpoint is account-scoped and the complaints page contains sample data. These features need additional backend implementation. |

### Keeping this guide current

Update this file when a route, plan, quota, identity rule, environment variable or release step changes. Maintain the [mobile setup guide](README.md), [API setup guide](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/README.md) and [website setup guide](https://github.com/sudeep-gorai-arch/webapp-trail/blob/main/README.md) alongside the implementation. Use the [QA scenario matrix](https://github.com/sudeep-gorai-arch/backend-trail/blob/main/QA_READINESS.md) as historical test context and record fresh evidence for each release.
