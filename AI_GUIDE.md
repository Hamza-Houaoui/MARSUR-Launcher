# AI_GUIDE.md — MARSUR Launcher

> **Purpose of this file**: Complete technical and functional reference for **MARSUR Launcher** (`com.marsur.launcher`, v1.1.4 / `versionCode=15`). Any AI assistant reading this file can understand the app's architecture, tech stack, navigation model, features, themes, customization options, and system integrations without reading source code.

---

## 1. Repository & Project Status

- **App Name**: Marsur Launcher
- **Package ID**: `com.marsur.launcher`
- **Version**: `1.1.4` (`versionCode=15`)
- **Upstream Repo**: `https://github.com/BawnKley/MARSUR-Launcher.git`
- **Fork / Working Repo**: `https://github.com/Hamza-Houaoui/MARSUR-Launcher.git`
- **Repository Contents**: Currently contains `README.md`, `AI_GUIDE.md`, and `assets/screenshots/` (20 UI screenshots + 1 demo video). The Android source code is **not** hosted in this repository.

---

## 2. Tech Stack & Build Configuration

Verified from the installed `com.marsur.launcher` v1.1.4 APK (`arm64-v8a`):

- **Platform**: Native Android (`minSdk = 24` / Android 7.0, `targetSdk = 36` / Android 16)
- **Language & Async**: Kotlin + Kotlin Coroutines (`kotlinx.coroutines` core, android, play-services, reactive)
- **UI Framework**: Jetpack Compose + Material 3 (`androidx.compose.ui`, `foundation`, `animation`, `material3`, `material-icons-extended`, `activity-compose`, `lifecycle-viewmodel-compose`)
- **Dependency Injection**: Dagger (`com.google.dagger`)
- **Local Persistence**:
  - **Room** (`room-runtime`, `room-ktx`, `sqlite`) — structured local data (notes, RSS/Atom feeds, app metadata/categories/usage)
  - **DataStore Preferences** (`datastore-preferences`) — launcher settings & visual configuration
  - **AndroidX Security Crypto** (`security-crypto`) — encrypted storage (e.g., Hidden Apps Vault 4-digit PIN)
- **Background Tasks**: WorkManager (`work-runtime`)
- **Web & Reader**: Chrome Custom Tabs (`androidx.browser`) and `androidx.webkit`
- **Analytics / Monetization**: Firebase (`FirebaseInitProvider`) and Google Mobile Ads / AdMob (`MobileAdsInitProvider` — e.g., optional "Watch Ad" & "Buy Coffee" support actions in Settings)
- **Backup & Sharing**: `androidx.core.content.FileProvider` (`com.marsur.launcher.fileprovider`) for JSON backup export/restore and sharing

---

## 3. Core Android Components & Permissions

- **Launcher Entry Point**: `com.example.MainActivity`
  - Intent filters: `ACTION_MAIN` with `CATEGORY_LAUNCHER`, `CATEGORY_HOME`, `CATEGORY_DEFAULT` (acts as primary Android Home screen).
- **Notification Listener**: `com.example.notification.ZephyrNotificationListener` (`NotificationListenerService`, bound via `BIND_NOTIFICATION_LISTENER_SERVICE`)
  - Powers the Home/Widgets Live Notifications Glance and Dynamic Notification Theming.
- **Key Requested Permissions**:
  - `QUERY_ALL_PACKAGES`, `REQUEST_INSTALL_PACKAGES`, `REQUEST_DELETE_PACKAGES` (app drawer, app management)
  - `POST_NOTIFICATIONS` (notifications)
  - `READ_CONTACTS`, `READ_CALENDAR` (universal search & widgets/calendar intents)
  - `RECORD_AUDIO` (voice search)
  - `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`
  - `EXPAND_STATUS_BAR`, `VIBRATE`, `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, `WAKE_LOCK`, `AD_ID`

---

## 4. Five-Way Spatial Navigation Model

Marsur Launcher is organized around a central **Home Screen** with 4 directional swipe destinations:

1. **Home (Center)**:
   - Time-of-day greeting (e.g., *"Good evening!"*) and date header (independently toggleable and vertically repositionable to clear camera cutouts).
   - Paired **Clock & Battery** live cards (vertically repositionable together).
   - **Active Media Player** widget (appears automatically only while audio is playing).
   - **Notification Glance Pill** (e.g., *"1 active notifications"*).
   - **Pinned Dock**: Up to 4 pinned apps.
   - **Docked Search Bar**: Universal Home Search at the bottom.
2. **Swipe Up — App Drawer**:
   - **Layouts**: Multi-Column List, App Icon Grid, or Single-Column List.
   - **Alphabet Wave Scroller**: Interactive scroller on the left or right edge.
   - **Sorting & Filtering**: Sort A–Z, Z–A, Most Used, or Recently Opened; filter by category.
   - **Per-App Actions** (long-press): Pin, rename, recategorize, or hide.
   - **Icon Customization**: Size, shape (`Circle`, `Squircle`, `Rounded Square`, `Soft Tile`), and style (`System Original`, `Monochrome`, `Accent Tint`).
3. **Swipe Down — Widgets Hub**:
   - Scrollable, stackable widget board with **3 size presets** (`Compact`, `Standard`, `Expanded`), reordering, and a continuous transition for Home Clock & Battery cards.
   - **Built-in Widgets**: Quick Toggles (Wi-Fi, Bluetooth, Sound, Flashlight/Torch), Media Player, Battery & Storage telemetry, Live Notifications Glance, Pinned Apps, Clock & Alarms, Quick Note, and native **Android System App Widgets**.
4. **Swipe Left — Briefings (RSS/Atom Reader)**:
   - Curated or custom RSS/Atom feeds, source filtering, clean in-app article previews, and story sharing.
5. **Swipe Right — Persistent Notes**:
   - Create, pin, search, resize, and share local notes directly from the home screen.

---

## 5. Themes, Visual Studio & Customization Options

Marsur Settings (`Marsur Settings` -> *Visual Studio*, *Layout & Behavior*, *System & Marsur*):

### A. Surface & Glass Themes (10 presets)
Applied across cards, backdrop frosting, and optional in-icon glass glazing:
1. `Liquid Glass` (Specular refractive rim with luminous translucent sheen)
2. `Soft Glass`
3. `Frosted Glass`
4. `Simple Clear`
5. `Aurora Prism`
6. `Matte Ceramic`
7. `Neon Wireframe`
8. `Smoked Onyx`
9. `Chrome Mirror`
10. `Minimal Ink`

### B. Launcher Color Themes (20 presets)
Includes:
- `System Wallpaper Colors` (dynamic accent palette extracted from system wallpaper)
- `Stario Orbital Lavender` (signature lavender glow on deep obsidian)
- `AMOLED Pitch Black`
- Light themes, dark themes, and high-contrast palettes (20 total).

### C. App Icon Styles (3 styles) & Shapes (4 shapes)
- **Styles**: `System Original`, `Monochrome`, `Accent Tint`
- **Shapes**: `Circle`, `Squircle`, `Rounded Square`, `Soft Tile`

### D. Clock Styles (20 presets) & Battery Indicators (10 presets)
- **Clock Styles (20)**: `Minimal Digital`, `Dot Matrix`, `Orbital Sweep`, `Dual Split Pill`, `Analog Dials`, `Retro Flip Clock`, `Binary Matrix`, `Typography Word Clock`, `Radial Gauge`, and 11 additional presets. Supports 12h/24h format, AM/PM label toggle, seconds toggle, and scalable sizing.
- **Battery Indicators (10)**: `Orbital Ring`, `Liquid Wave Orb`, `Speedometer Gauge`, `Segmented Bars`, `Dot Matrix Grid`, `Silicon Cell`, and 4 additional presets.

### E. Background & Wallpaper Modes (10 modes)
- Native Android System Wallpaper (`Live` / system)
- Custom Gallery Image (via Android Photo Picker)
- Solid RGB Color
- Animated `Orbital Arcs`
- `Pitch Black AMOLED`
- Gradients with adjustable dimming

### F. Typography Presets (7 presets)
1. `System Font` (follows device Android system font)
2. `San Francisco`
3. `Minimal Sans`
4. `Elegant Serif`
5. `Futuristic Cyber`
6. `Retro Monospace`
7. `Soft Rounded`

### G. Dynamic Notification Theming
- Optional mode that shifts launcher accent colors for **10 seconds** to match a notifying app's color, then smoothly reverts.

---

## 6. Search, Privacy, Gestures & System Controls

- **Universal Home Search**:
  - Searches installed apps, device contacts, accounts, Downloads, user-linked folders, and web queries.
  - **7 Search Engines**: Google, DuckDuckGo, Kagi, Ecosia, Brave Search, Startpage, Perplexity.
  - Built-in **inline math & unit conversion calculator** + search history.
- **Hidden Apps Vault**:
  - Hides private apps from the App Drawer and Universal Search.
  - Opened via a **two-finger zoom gesture** on Home, protected by a **4-digit PIN**.
- **Custom Gestures & Haptics**:
  - Configurable actions for vertical/horizontal swipes, double-tap, single-tap, and long-press.
  - **Clean / Ambient Mode** toggle for distraction-free home screen.
- **System Bars & Performance Profiles**:
  - Toggleable status bar and navigation bar visibility.
  - **3 Performance Profiles**: `Maximum Smoothness`, `Balanced Standard`, `Ultra Fast / Low-End`.
- **Backup & Restore**:
  - Full launcher setup export and restore via **JSON backup**.
