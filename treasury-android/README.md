# LOC1415 Treasury — Android App

## OPTION A: Build with Android Studio (produces a real APK)

**Time needed: ~20 minutes (mostly downloading)**

### Step 1 — Install Android Studio (free)
1. Go to: https://developer.android.com/studio
2. Download Android Studio for Windows / Mac / Linux
3. Run the installer — use all default settings
4. On first launch, it will download the Android SDK automatically (~1GB)

### Step 2 — Open this project
1. Open Android Studio
2. Click "Open an existing project"
3. Navigate to and select THIS folder (treasury-android)
4. Wait for Gradle sync to finish (bottom status bar will say "Sync finished")

### Step 3 — Build the APK
1. In the top menu: Build → Build Bundle/APK → Build APK(s)
2. Wait ~2 minutes
3. A notification will appear: "APK(s) generated successfully"
4. Click "locate" to find the APK file at:
   app/build/outputs/apk/debug/app-debug.apk

### Step 4 — Install on your Android phone
1. Copy the APK file to your phone (USB cable, WhatsApp, email, etc.)
2. On your phone: Settings → Security → "Install unknown apps" → enable for your file manager
3. Open the APK on your phone and tap Install
4. Done! Find "LOC1415 Treasury" on your home screen.

---

## OPTION B: PWABuilder (no installation needed, 5 minutes)

This method requires your HTML file to be hosted online first.

1. Upload treasury-pwa.html to GitHub Pages (free):
   - Go to github.com → Create a new repository named "treasury"
   - Upload treasury-pwa.html
   - Rename it to index.html
   - Go to repository Settings → Pages → Enable GitHub Pages
   - Copy your URL (e.g. https://yourname.github.io/treasury)

2. Go to: https://www.pwabuilder.com
3. Paste your URL and click Start
4. Click "Package for Store" → Android → Download Package
5. Unzip the download — it contains an APK ready to install

---

## OPTION C: Install directly from Chrome (no APK needed)

If you don't want to build anything:
1. Open the treasury-pwa.html file in Chrome on your Android phone
2. Tap the 3-dot menu (top right)
3. Tap "Add to Home screen" → Install
4. The app appears on your home screen and works offline

---

## About the app

- All data is encrypted with AES-256-GCM using your PIN
- Auto-locks after 5 minutes of inactivity
- Works fully offline — no internet required
- Data stored securely on your device
- Downloads (reports) save to your Downloads folder

## Support
Built for LOC1415 group treasury management.
