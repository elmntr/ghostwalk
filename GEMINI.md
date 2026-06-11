# GhostWalk — Gemini Project Spec

## Project Overview

**GhostWalk** is a native Android GPS spoofing app built in Kotlin. It registers as a mock location provider and feeds fake coordinates to the system, making location-aware apps (like Orna) believe the user is physically somewhere else. The app supports manual pinning, A-to-B route simulation with walking speed interpolation, saved favorites, and a persistent foreground service with a quick toggle.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Language | Kotlin |
| Min SDK | API 26 (Android 8.0) |
| Target SDK | API 35 |
| Map Library | OSMDroid (no API key required) |
| Build System | Gradle (Kotlin DSL) |
| Architecture | MVVM + Repository |
| DI | Manual (no Hilt for simplicity) |
| Persistence | SharedPreferences (favorites, settings) |
| Service | Foreground Service (persistent spoofing) |

---

## Features

### 1. Map UI — Pick Location
- OSMDroid map as the main screen
- Tap anywhere on the map to set a fake location pin
- Pin shows current spoofed coordinates
- Map centers on last known real location on first launch

### 2. Coordinate Input (Manual)
- Bottom sheet or dialog with two fields: Latitude, Longitude
- "Go" button applies the coordinates and moves the map pin
- Input validates range: lat -90 to 90, lng -180 to 180

### 3. Route Simulation (A → B Walking)
- User taps two points on the map: origin and destination
- App draws a straight-line path (or snapped to OSMDroid road tiles visually)
- Interpolates coordinates between A and B based on selected speed
- Pushes each interpolated coordinate to `LocationManager` at a set interval
- Loops or stops at destination (user toggle)

### 4. Speed Control
- Slider with presets: Slow Walk (1 m/s), Walk (1.4 m/s), Jog (3 m/s), Custom
- Speed affects interpolation step size and interval timing
- Adjustable mid-route without stopping

### 5. Favorites / Saved Locations
- Save any pinned location with a custom name
- Listed in a bottom sheet or drawer
- Tap to jump to that location instantly
- Long press to delete

### 6. Quick Toggle (Notification)
- Persistent foreground service notification while spoofing is active
- Notification has a **Stop** action button to kill spoofing instantly
- Service survives app backgrounding

---

## Permissions Required

```xml
<uses-permission android:name="android.permission.ACCESS_MOCK_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" /> <!-- OSMDroid tile loading -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" /> <!-- OSMDroid tile cache on older devices -->
```

> **Note:** `ACCESS_MOCK_LOCATION` cannot be granted at runtime. User must manually set GhostWalk as the Mock Location App in Developer Options. App should detect if it's set and show a prompt if not.

---

## Project Structure

```
ghostwalk/
├── app/
│   └── src/main/
│       ├── java/com/example/ghostwalk/
│       │   ├── MainActivity.kt
│       │   ├── service/
│       │   │   └── GhostService.kt          # Foreground service, location pusher
│       │   ├── ui/
│       │   │   ├── MapFragment.kt           # OSMDroid map, pin tap, route tap
│       │   │   ├── CoordInputSheet.kt       # Manual lat/lng input bottom sheet
│       │   │   ├── FavoritesSheet.kt        # Saved locations list
│       │   │   └── SpeedControlView.kt      # Speed slider component
│       │   ├── model/
│       │   │   ├── FavoriteLocation.kt      # Data class: name, lat, lng
│       │   │   └── RouteState.kt            # Data class: origin, destination, progress
│       │   ├── repository/
│       │   │   ├── LocationRepository.kt    # Wraps LocationManager mock calls
│       │   │   └── FavoritesRepository.kt   # SharedPreferences CRUD for favorites
│       │   └── viewmodel/
│       │       └── GhostViewModel.kt        # State: active pin, route, speed, favorites
│       └── res/
│           ├── layout/
│           ├── drawable/
│           └── values/
├── build.gradle.kts
└── gemini.md                                # This file
```

---

## Key Implementation Notes

### Mock Location Core (LocationRepository.kt)
```kotlin
fun startSpoofing(lat: Double, lng: Double) {
    locationManager.addTestProvider(
        LocationManager.GPS_PROVIDER,
        false, false, false, false, false,
        true, true, 1, 1
    )
    locationManager.setTestProviderEnabled(LocationManager.GPS_PROVIDER, true)
    pushLocation(lat, lng)
}

fun pushLocation(lat: Double, lng: Double) {
    val loc = Location(LocationManager.GPS_PROVIDER).apply {
        latitude = lat
        longitude = lng
        accuracy = 1.0f
        altitude = 0.0
        time = System.currentTimeMillis()
        elapsedRealtimeNanos = SystemClock.elapsedRealtimeNanos()
    }
    locationManager.setTestProviderLocation(LocationManager.GPS_PROVIDER, loc)
}
```

Mock both `GPS_PROVIDER` and `NETWORK_PROVIDER` to cover apps using `FusedLocationProviderClient`.

### Route Interpolation Logic
```kotlin
fun interpolateRoute(origin: LatLng, dest: LatLng, speedMps: Float): List<LatLng> {
    val totalDistance = origin.distanceTo(dest) // meters
    val steps = (totalDistance / speedMps).toInt() // 1 step per second
    return (0..steps).map { i ->
        val fraction = i.toDouble() / steps
        LatLng(
            origin.latitude + (dest.latitude - origin.latitude) * fraction,
            origin.longitude + (dest.longitude - origin.longitude) * fraction
        )
    }
}
```

Push each step from `GhostService` using a `Handler` + `postDelayed` loop at 1000ms intervals.

### Mock Location App Detection
```kotlin
fun isMockLocationAppSet(context: Context): Boolean {
    val appOps = context.getSystemService(Context.APP_OPS_SERVICE) as AppOpsManager
    val mode = appOps.checkOp(
        AppOpsManager.OPSTR_MOCK_LOCATION,
        Process.myUid(),
        context.packageName
    )
    return mode == AppOpsManager.MODE_ALLOWED
}
```

Show a setup dialog if this returns false, deep-linking to Developer Options.

---

## OSMDroid Setup

```kotlin
// build.gradle.kts
implementation("org.osmdroid:osmdroid-android:6.1.18")

// In Application class or MainActivity
Configuration.getInstance().apply {
    load(context, PreferenceManager.getDefaultSharedPreferences(context))
    userAgentValue = BuildConfig.APPLICATION_ID
}
```

Tile cache is stored locally — works offline after first load of a region.

---

## UI/UX Notes

- Dark theme by default (fits the "ghost" aesthetic, also easier on eyes at night)
- FAB or bottom bar for: Pin Mode, Route Mode, Favorites, Settings
- Active spoofing shows a persistent green indicator in the app bar
- Route progress shown as a line on the map that advances as the walk simulates
- Speed slider lives in a persistent bottom panel, accessible during active route

---

## Out of Scope (v1)

- Road-snapped routing (requires a routing API like OSRM or GraphHopper — add in v2)
- GPX import/export
- Joystick control (virtual d-pad for fine movement)
- Tasker/automation integration

---

## Developer Setup

1. Clone the repo
2. Open in Android Studio Hedgehog or later
3. No API keys needed
4. Enable Developer Options on device → set GhostWalk as Mock Location App
5. Run on device (emulator mock location behavior differs)

---

## Gemini Coding Guidelines

- Keep `GhostService` as the single source of truth for active spoofing state
- Never call `LocationManager` directly from UI layer — always go through `LocationRepository`
- Use `StateFlow` in `GhostViewModel` for UI state (active pin, route progress, speed)
- All coroutines scoped to `viewModelScope` or `serviceScope` — no fire-and-forget
- Favorites stored as JSON string in SharedPreferences (simple, no Room needed for v1)
- Comment non-obvious mock location API quirks inline
