# Zim Wiki Android — Setup Guide

This guide takes you from zero to running the app on your phone. No Android development experience required.

**Time needed:** 45–90 minutes (mostly downloading).

**Build stack:** AGP 9.1.0, Kotlin 2.1.0, Gradle 9.4.1, Jetpack Compose

---

## What You Need

- **Computer:** Windows 10/11, macOS, or Linux
- **RAM:** 8 GB minimum, 16 GB recommended
- **Disk space:** ~15 GB free
- **Internet connection** for downloads
- **Android phone** running Android 8.0+ (2017 or newer), OR you can use the built-in emulator

---

## Step 1: Install Android Studio

1. Go to **https://developer.android.com/studio**
2. Download Android Studio (about 1 GB)
3. Run the installer, accept all defaults
4. On first launch, choose **Standard** setup and let it download SDK components (10–20 minutes)

---

## Step 2: Open the Project

1. **Extract** the `zim-wiki-android.zip` to a folder you can find easily
2. Open Android Studio
3. Click **Open** on the welcome screen
4. Navigate to the `zim-android` folder (the one containing `build.gradle.kts`) and select it
5. Click **OK**

### Wait for Gradle Sync

Android Studio will download dependencies. This takes **5–15 minutes** the first time. You will see a progress bar at the bottom. Do not close Android Studio during this process.

**If it asks to update the Gradle wrapper:** click **OK**.

**If it says "SDK not found":** go to File → Project Structure → SDK Location and browse to your Android SDK folder. On Windows this is usually `C:\Users\YourName\AppData\Local\Android\Sdk`. On macOS it is `~/Library/Android/sdk`.

**If you see deprecation warnings** (yellow triangles): these are harmless. They do not stop the build.

---

## Step 3: Connect Your Phone

### Option A: USB cable (recommended)

**Enable Developer Options on your phone:**
1. Go to **Settings → About Phone**
2. Tap **Build Number** 7 times quickly
3. You will see "You are now a developer"

**Enable USB Debugging:**
1. Go to **Settings → Developer Options** (sometimes under System)
2. Turn on **USB Debugging**
3. Confirm the warning

**Connect:**
1. Plug phone into computer with a USB cable
2. On your phone, tap **Allow** when asked about USB debugging
3. In Android Studio, your phone should appear in the device dropdown at the top

### Option B: WiFi pairing

1. Go to **Settings → Developer Options → Wireless Debugging** on your phone
2. Turn it on and tap **Pair device with pairing code**
3. In Android Studio, go to **Tools → Device Manager → Physical → Pair using WiFi**
4. Enter the pairing code and port shown on your phone

### Option C: Emulator (no phone needed)

1. In Android Studio, go to **Tools → Device Manager**
2. Click **Create Virtual Device**
3. Choose **Pixel 7**, click **Next**
4. Download a system image (click the download icon next to a recommended one)
5. Click **Next → Finish**

---

## Step 4: Run the App

1. Make sure your phone (or emulator) is selected in the **device dropdown** at the top of Android Studio
2. Click the **green Play button ▶** (or press Shift+F10)
3. Wait for the build (1–3 minutes first time)
4. The app installs and opens automatically on your device

**IMPORTANT:** The **Play ▶** button builds AND installs. The **hammer 🔨** button only builds. If you click the hammer, the app will NOT appear on your phone.

---

## Step 5: Test the App

### Copy the sample notebook to your phone

The project includes a `sample-notebook/` folder for testing.

**Using a file manager:** Connect your phone to your computer, copy the `sample-notebook` folder to your phone's internal storage (e.g., `Internal Storage/ZimNotebooks/sample-notebook`).

**Using adb (from terminal):**
```
adb push sample-notebook /sdcard/ZimNotebooks/sample-notebook
```

### Open the notebook

1. In the app, tap **Open Notebook**
2. Navigate to where you copied `sample-notebook`
3. Select the folder (the one containing `notebook.zim`)
4. The notebook loads and shows the Home page

### What you can do

- **Swipe from left** or tap ☰ to open the page tree
- **Tap any page** to view it with rendered formatting, including images and LaTeX equations
- **Tap the pencil icon** ✏️ to edit the raw wiki markup (your changes autosave every 3 seconds)
- **Tap links** to navigate between pages, open websites in your browser, or open linked files (PDFs, images, etc.) with other apps
- **Tap images** in a note to open them full-screen in your gallery app
- **Tap the calendar icon** 📅 to create today's journal entry
- **Tap the checklist icon** ☑️ to see all tasks from every page
- **Tap ⋮** (three dots) for Share, Refresh, and Delete options
- **Use the back button** to go to the previous page
- **Search** using the search bar in the navigation drawer
- Your edits are **backed up automatically** — the previous version is kept as a `.bak` file
- If someone else edits the file while you have it open, the app will **warn you before overwriting**

---

## Step 6: Use With Your Own Notebooks

If you use Zim Desktop Wiki on your computer:

1. Copy your notebook folder to your phone (via USB, cloud storage, or Syncthing)
2. In the app, tap **Open Notebook** and select it
3. The app remembers your last notebook — next time you open the app, it goes straight there

**Syncing:** The app saves edits back to the original folder location. If you sync that folder between devices (using Syncthing, Dropbox, Google Drive, etc.), your edits will appear on your desktop too. Use **Refresh from source** in the ⋮ menu to pick up changes made on your desktop.

---

## Building an APK to Share

### Debug APK (quick, for testing)
1. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**
2. Wait for the build
3. Click **locate** in the notification at the bottom
4. The APK is at `app/build/outputs/apk/debug/app-debug.apk`
5. Send this to any Android phone, open it to install (enable "Install from unknown sources" in Settings first)

### Signed Release APK (for distribution)
1. Go to **Build → Generate Signed Bundle / APK**
2. Choose **APK**
3. Click **Create new** to make a keystore (remember the password)
4. Fill in the details, click **Next**, choose **release**, click **Create**
5. The signed APK will be in `app/release/`

---

## Making Simple Changes

### Change the app name
Edit `app/src/main/res/values/strings.xml`, change the text inside `<string name="app_name">`.

### Change theme colours
Edit `app/src/main/java/com/zimwiki/android/ui/theme/Theme.kt`. The colour constants are at the top of the file. The current palette uses amber (#FFB300), cyan (#00E5FF), and magenta (#FF4081).

### Change the app icon
Replace the PNG files in `app/src/main/res/mipmap-*/ic_launcher.png` with your own image. Also replace `app/src/main/res/drawable/zim_logo.png` for the welcome screen.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Gradle sync failed" | Check internet. Try File → Invalidate Caches → Invalidate and Restart |
| "No device found" | Check USB cable, enable USB Debugging, try a different port |
| "SDK not found" | File → Project Structure → SDK Location, browse to your SDK |
| Build succeeds but app not on phone | You clicked Build (hammer) not Run (play). Click the green ▶ |
| App crashes on launch | Check Logcat panel at bottom, filter by "FATAL" |
| Emulator very slow | Enable hardware acceleration in BIOS (Intel VT-x or AMD-V) |
| "Compose compiler mismatch" | File → Sync Project with Gradle Files |
| Notebook won't load | Make sure you selected the folder containing `notebook.zim`, not a parent folder |
| Links don't work | Make sure you have the latest version of the app (LinkAnnotation fix) |

---

## Glossary

| Term | Meaning |
|------|---------|
| **Android Studio** | The program for writing Android apps |
| **Gradle** | The build tool that downloads libraries and compiles code |
| **APK** | Android Package — the app installer file |
| **SDK** | Software Development Kit — Android tools and libraries |
| **Emulator** | Virtual phone that runs on your computer |
| **Kotlin** | The programming language this app is written in |
| **Jetpack Compose** | Android's toolkit for building user interfaces |
| **USB Debugging** | Setting that lets Android Studio talk to your phone |
| **SAF** | Storage Access Framework — how Android apps access files |
| **Logcat** | Log viewer in Android Studio showing what the app is doing |
| **AGP** | Android Gradle Plugin — builds Android apps |
| **BOM** | Bill of Materials — manages library version compatibility |
