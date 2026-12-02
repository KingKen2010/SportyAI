# Sporty AI — Android MVP

A native Android Studio project built with Kotlin and Jetpack Compose.

## Current working features
- Sport selector covering football, basketball, tennis, rugby, cricket, hockey, baseball, volleyball and other sports.
- Manual event, market, decimal-odds and estimated-probability entry.
- Odds-implied probability and estimated edge calculation.
- Conservative paper-stake suggestion: only when estimated edge is at least 3 percentage points; stake capped at 2% of current virtual bankroll and uses a quarter-Kelly fraction.
- Confirmation before recording a simulated/paper pick.
- Persistent ₦5,000 virtual bankroll and pick history.
- Mark paper picks won, lost or void.
- Reset simulation.

## Important limitations
This is an offline MVP, not a live sports prediction service. It does **not** fetch fixtures, injuries, player statistics or live SportyBet odds. The probability is supplied by the user; the app compares that estimate with the entered odds. It does not log in to SportyBet, place wagers, or connect to payment/account systems. Do not treat its calculations as a guarantee or as financial advice.

## Build an APK
1. Install Android Studio on a computer.
2. Extract this ZIP.
3. In Android Studio choose **Open**, then select the `SportyAI-Android` folder.
4. Allow Gradle sync and install the required Android SDK (compile SDK 35).
5. Connect an Android phone with USB debugging enabled, or use an emulator.
6. Press **Run** to install the app.
7. To create an APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
8. Android Studio will show the APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).

Minimum Android version: Android 6.0 (API 23).

## Next development step
To add genuine automated match analysis, the app needs a licensed sports-data/odds API and an API key, plus a secure backend. SportyBet does not provide an assumed public betting-placement API here. Keep any future real-money action behind an explicit user confirmation.


## Build an APK using only an Android phone (GitHub Actions)

This project includes `.github/workflows/android-build.yml`. GitHub's cloud runner builds the APK; you do not need Android Studio or a laptop.

1. In Chrome on your Android phone, sign in at https://github.com and create a **new private repository** named `SportyAI`.
2. Extract this ZIP on your phone. On the repository page choose **Add file → Upload files** and upload the contents of the `SportyAI-Android` folder, including `.github`.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab. Enable workflows if asked. Select **Build Sporty AI Android APK** and tap **Run workflow** (or wait for the first push build).
5. When the run finishes successfully, open it, scroll to **Artifacts**, and download `SportyAI-debug-apk`.
6. Extract that downloaded ZIP and tap `app-debug.apk` to install it. If Android asks, allow Chrome or your file manager to install unknown apps.

If Android's file picker hides the `.github` folder, tell me what screen you see and I'll guide you through creating the workflow file directly on GitHub.

## Important limitations and betting safeguards

This workflow only compiles the existing prototype. The app still uses manually entered match details, odds, and estimated probabilities; it does not fetch live SportyBet data or place bets. The ₦1,000 maximum is a requested target, not an active real-money wagering control in this prototype. Real-money betting requires a verified, authorised SportyBet integration and a secure approval flow. Never share your SportyBet password, OTP, or payment details or put them in GitHub.
