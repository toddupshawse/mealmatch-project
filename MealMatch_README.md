# MealMatch — Intelligent Pantry & Recipe Optimizer
**Todd Upshaw | ECPI University | Mobile App Development**

MealMatch helps users plan meals from existing ingredients and identify food approaching expiration.

## Features
- Pantry inventory with manual entry, expiration dates and removal.
- Dashboard with in-app expiration warnings.
- Offline recipe ranking by available ingredients, missing ingredients and suggested substitutions.
- Dietary filters: vegan, gluten-free and keto (illustrative recipe tags, not medical or allergy guarantees).
- Local JSON persistence using SharedPreferences.

## Run
Open this folder in Android Studio using JDK 17, Android SDK 34 and Gradle 8.2 (Android Gradle Plugin 8.2.2). If prompted, configure a compatible local Gradle distribution; wrapper binaries are not included. Sync and run on an Android 10+ emulator. No API key is needed.

## Test workflow
Add rice, beans and tomato with future expiration dates. Open Recipes and verify the rice bowl matches. Remove rice and verify the missing ingredient changes. Select vegan in Preferences and verify non-vegan recipes are excluded. Add an item expiring today and check the dashboard. Restart to verify persistence.

## Publication screenshots
Capture Dashboard, Pantry, Recipes and Preferences from a running emulator using ShareX. Use sample rather than personal data.

## Scope and status
Native Android prototype, not the proposed cross-platform release. Matching is deterministic and uses a small bundled recipe catalog, not trained AI. Expiration warnings appear in-app, not as push notifications. Barcode/receipt scanning, iOS, nutrition APIs and cloud synchronization are future work. Build and device testing have not been performed in the creation environment. Not published to Google Play.
