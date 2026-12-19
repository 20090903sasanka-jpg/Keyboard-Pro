# KEYBOARD PRO — Android Studio Project (Kotlin)

**Create By SINGHA**

## How to Build the APK
1. Open **Android Studio** (Hedgehog / Iguana / Ladybug or newer).
2. Choose **Open** and select this `KEYBOARD_PRO_Android` folder.
3. Wait for Gradle Sync to complete.
4. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Install the generated `app-debug.apk` on your Android phone.

## How to Enable on Phone
1. Open **KEYBOARD PRO**.
2. Tap **Enable Keyboard** and turn on **KEYBOARD PRO** in Android Settings.
3. Tap **Switch Keyboard** and select **KEYBOARD PRO**.
4. Open WhatsApp, Messenger, or SMS and type in **English**, **Sinhala**, or **Singlish** (e.g., `kohomada` → `කොහොමද`).

## Project Structure
- `KeyboardProService.kt` — Native Android `InputMethodService` (real system keyboard)
- `SinglishConverter.kt` — Singlish to Sinhala phonetic converter + dictionary
- `PrefsManager.kt` — SharedPreferences syncing theme, sound, vibration, key size, font size
- `SplashActivity.kt` — Animated Liquid Glass splash screen (`DESIGN BY SINGHA`)
- `MainActivity.kt` — Companion app WebView + Android native bridge
- `assets/index.html` — Full Liquid Glass companion UI
