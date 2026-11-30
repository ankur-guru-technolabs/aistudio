# AI Studio — Native Android WebView Wrapper

A native Android (Kotlin + Material 3) WebView wrapper project for `https://aistudio.google.com`.

## Implemented Native Capabilities

- **Google Sign-In & Persistent Session**: Sanitizes `; wv` from the default User-Agent so `accounts.google.com` authentication succeeds, enables third-party cookies, and flushes session cookies across lifecycle pauses.
- **OAuth & Consent Popups**: `AIStudioChromeClient.onCreateWindow` opens `window.open()` flows inside an in-app modal WebView sharing `CookieManager`.
- **File Uploads & Camera Capture**: `onShowFileChooser` supports multi-file selection, document pickers, and direct camera photo capture via `FileProvider`.
- **Blob & HTTP Downloads**: Intercepts both standard HTTP downloads (`DownloadManager`) and in-browser `blob:`/`data:` exports (`BlobDownloadBridge` via `MediaStore.Downloads`).
- **Live Audio & Camera Permissions**: Bridges `WebChromeClient.onPermissionRequest` to Android runtime `RECORD_AUDIO` and `CAMERA` permissions.
- **Edge-to-Edge & IME Resizing**: Uses `enableEdgeToEdge()` + `WindowInsetsCompat` with `adjustResize` so the bottom prompt composer stays visible above the keyboard.
- **Smart Pull-to-Refresh & Back Stack**: Prevents pull-to-refresh when `webView.scrollY > 0`; handles predictive back through WebView history and popup dialogs.
- **Offline Error Screen & Auto-Reconnect**: `NetworkMonitor` displays a native retry screen when offline and reloads automatically when connectivity returns.

## Building the APK

### Option 1: Android Studio (Recommended)
1. Open this folder in **Android Studio** (Ladybug / Meerkat or newer).
2. Let Gradle Sync download dependencies automatically.
3. Connect an Android device (API 26+) with USB Debugging enabled, or start an Emulator.
4. Click **Run** or choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Output APK path: `app/build/outputs/apk/debug/app-debug.apk`.

### Option 2: Command Line (with Gradle 8.11+ & JDK 17)
```bash
gradle assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Option 3: GitHub Actions CI
Push this directory to GitHub and trigger the included `.github/workflows/build-apk.yml` workflow to download `aistudio-wrapper-debug-apk`.
