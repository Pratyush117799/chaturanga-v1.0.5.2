# CHATURANGA ANDROID — v1.0 BUILD BLUEPRINT
### For: Pratyush117799/chaturanga-v1.0.5.2 → Kotlin Android App
### Prepared: May 2026

---

## CONTENTS

1. Architecture Overview
2. Tech Stack & Full Dependency List
3. Complete Folder & File Structure
4. Screen Map & Navigation Flow
5. JS ↔ Android Bridge Contract
6. LAN Tournament Server Architecture
7. Developer vs Vibe-Code Boundary
8. AI Model Recommendation
9. Vibe-Coding Prompts (13 ordered prompts)
10. Open Questions Before Coding Starts

---

## PART 1 — ARCHITECTURE OVERVIEW

### Core Pattern: Single-Activity, Hybrid Rendering

```
MainActivity (single activity)
    └── NavHost (Compose Navigation)
         ├── Native Compose screens (all menus, lobby, results, settings)
         └── GameScreen / LessonScreen / PuzzleScreen
               └── AndroidView { GameWebView }   ← WebView renders the board
```

### Why Hybrid (not pure native, not pure WebView)

The board engine is 2,000+ lines of battle-tested JS. Rewriting it in Kotlin would
introduce bugs and take weeks. The WebView hosts the board. Everything else — splash,
menus, mode select, lobby, result, settings — is native Compose for performance and
system integration (back gestures, haptics, notifications for the LAN service).

### Data Flow

```
User taps mode → ModeSelectScreen → GameViewModel.setConfig(GameConfig)
    → GameScreen loads GameWebView with config JSON injected as JS
    → JS engine runs the game
    → JS calls Android.gameOver() / Android.moveExecuted() etc. via JsBridge
    → JsBridge posts events to GameViewModel via StateFlow
    → GameScreen observes → navigates to ResultScreen or updates overlay
```

### LAN Tournament Flow

```
Host device:
  LanLobbyScreen → "Host Tournament"
  → LanServerService starts (Foreground Service)
      → ChaturangaWsServer (port 8765, java-websocket)
      → ChaturangaHttpServer (port 8080, NanoHTTPD) — serves web files
  → HostLobbyScreen shows QR code (encodes http://{localIP}:8080)
  → Host creates rooms → RoomManager tracks state
  → Match starts → sends game-start WS message to room members

Guest on Android app:
  JoinLobbyScreen → scans QR → extracts WS URL
  → LanClient (OkHttp WS) connects to host
  → RoomScreen shows room list → joins a room
  → GameScreen loads in lan_client mode (WebView connects to WS server)

Guest on browser:
  Opens QR URL in browser → NanoHTTPD serves index.html
  → ws-client.js connects to WS server on same device/port
  → Plays in browser
```

---

## PART 2 — TECH STACK & DEPENDENCIES

### gradle/libs.versions.toml

```toml
[versions]
agp                 = "8.5.2"
kotlin              = "2.0.21"
ksp                 = "2.0.21-1.0.25"
compose-bom         = "2024.09.03"
activity-compose    = "1.9.2"
navigation-compose  = "2.8.2"
hilt                = "2.51.1"
hilt-navigation     = "1.2.0"
lifecycle           = "2.8.6"
datastore           = "1.1.1"
okhttp              = "4.12.0"
java-websocket      = "1.5.7"
nanohttpd           = "2.3.1"
zxing-android       = "4.3.0"
coil                = "2.7.0"
kotlinx-json        = "1.7.3"
coroutines          = "1.9.0"
core-ktx            = "1.13.1"
splashscreen        = "1.0.1"
camera-x            = "1.3.4"
mlkit-barcode       = "17.3.0"

[libraries]
# AndroidX core
core-ktx                     = { module = "androidx.core:core-ktx",              version.ref = "core-ktx" }
splashscreen                 = { module = "androidx.core:core-splashscreen",      version.ref = "splashscreen" }
activity-compose             = { module = "androidx.activity:activity-compose",   version.ref = "activity-compose" }

# Compose BOM (pins all compose versions)
compose-bom                  = { module = "androidx.compose:compose-bom",         version.ref = "compose-bom" }
compose-ui                   = { module = "androidx.compose.ui:ui" }
compose-ui-tooling           = { module = "androidx.compose.ui:ui-tooling" }
compose-ui-tooling-preview   = { module = "androidx.compose.ui:ui-tooling-preview" }
compose-material3            = { module = "androidx.compose.material3:material3" }
compose-animation            = { module = "androidx.compose.animation:animation" }
compose-foundation           = { module = "androidx.compose.foundation:foundation" }

# Navigation
navigation-compose           = { module = "androidx.navigation:navigation-compose", version.ref = "navigation-compose" }

# Hilt DI
hilt-android                 = { module = "com.google.dagger:hilt-android",       version.ref = "hilt" }
hilt-compiler                = { module = "com.google.dagger:hilt-compiler",      version.ref = "hilt" }
hilt-navigation-compose      = { module = "androidx.hilt:hilt-navigation-compose", version.ref = "hilt-navigation" }

# Lifecycle / ViewModel
lifecycle-viewmodel-compose  = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycle" }
lifecycle-runtime-compose    = { module = "androidx.lifecycle:lifecycle-runtime-compose",   version.ref = "lifecycle" }

# DataStore
datastore-preferences        = { module = "androidx.datastore:datastore-preferences", version.ref = "datastore" }

# Networking — LAN client
okhttp                       = { module = "com.squareup.okhttp3:okhttp",          version.ref = "okhttp" }
okhttp-logging               = { module = "com.squareup.okhttp3:logging-interceptor", version.ref = "okhttp" }

# LAN server
java-websocket               = { module = "org.java-websocket:Java-WebSocket",    version.ref = "java-websocket" }
nanohttpd                    = { module = "org.nanohttpd:nanohttpd",              version.ref = "nanohttpd" }

# QR code scanning (CameraX + ML Kit)
camerax-core                 = { module = "androidx.camera:camera-core",          version.ref = "camera-x" }
camerax-camera2              = { module = "androidx.camera:camera-camera2",       version.ref = "camera-x" }
camerax-lifecycle            = { module = "androidx.camera:camera-lifecycle",     version.ref = "camera-x" }
camerax-view                 = { module = "androidx.camera:camera-view",          version.ref = "camera-x" }
mlkit-barcode                = { module = "com.google.mlkit:barcode-scanning",    version.ref = "mlkit-barcode" }

# QR code generation (ZXing core, no Android activity dep)
zxing-core                   = { module = "com.google.zxing:core",               version = "3.5.3" }

# Serialization
kotlinx-serialization-json   = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinx-json" }

# Coroutines
coroutines-android           = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines" }

# Image loading
coil                         = { module = "io.coil-kt:coil-compose",             version.ref = "coil" }

[plugins]
android-application          = { id = "com.android.application",                 version.ref = "agp" }
kotlin-android               = { id = "org.jetbrains.kotlin.android",            version.ref = "kotlin" }
kotlin-serialization         = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
kotlin-compose               = { id = "org.jetbrains.kotlin.plugin.compose",     version.ref = "kotlin" }
hilt                         = { id = "com.google.dagger.hilt.android",          version.ref = "hilt" }
ksp                          = { id = "com.google.devtools.ksp",                 version.ref = "ksp" }
```

### AndroidManifest.xml — Required Permissions

```xml
<!-- Standard -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!-- Camera for QR scan -->
<uses-permission android:name="android.permission.CAMERA" />
<!-- Foreground service for LAN server -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<!-- Android 14+ requires type declaration -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" />
<!-- Android 9+ wake lock for LAN server to stay alive -->
<uses-permission android:name="android.permission.WAKE_LOCK" />
<!-- Post notifications (for LAN server foreground notification, Android 13+) -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

---

## PART 3 — COMPLETE FOLDER & FILE STRUCTURE

```
chaturanga-android/
│
├── gradle/
│   ├── libs.versions.toml                     ← single source of truth for all deps
│   └── wrapper/
│       └── gradle-wrapper.properties
│
├── build.gradle.kts                           ← root: only plugins block
├── settings.gradle.kts                        ← app module, repo declarations
│
└── app/
    ├── build.gradle.kts                       ← compileSdk 35, minSdk 28, applicationId
    ├── proguard-rules.pro                     ← keep rules for java-websocket, nanohttpd
    │
    └── src/
        ├── main/
        │   │
        │   ├── AndroidManifest.xml
        │   │
        │   ├── assets/
        │   │   │
        │   │   ├── game/                      ← board engine, loaded by WebView
        │   │   │   ├── index.html             ← entry point for all game modes
        │   │   │   ├── engine/
        │   │   │   │   ├── board.js           ← Board class + getLegalMoves (from web repo)
        │   │   │   │   ├── ai.js              ← bot logic, ELO-based (from web repo)
        │   │   │   │   ├── dice.js            ← Pāśaka dice + piece mapping
        │   │   │   │   └── bridge.js          ← NEW: window.Android.* calls wrapper
        │   │   │   ├── modes/
        │   │   │   │   ├── hotseat.js         ← 2-player same-device mode
        │   │   │   │   ├── passplay.js        ← pass & play mode (screen-flip prompt)
        │   │   │   │   ├── vsbot.js           ← human vs bot, ELO configurable
        │   │   │   │   ├── puzzle.js          ← puzzle mode, goal-state solver
        │   │   │   │   └── lan_client.js      ← WS client mode for LAN matches
        │   │   │   ├── data/
        │   │   │   │   ├── puzzles.json       ← 20 curated puzzles with solutions
        │   │   │   │   └── lessons.json       ← lesson metadata + step definitions
        │   │   │   ├── css/
        │   │   │   │   ├── game.css           ← base styles (from web repo, CDN removed)
        │   │   │   │   └── android.css        ← NEW: mobile overrides (sq size, touch)
        │   │   │   └── fonts/                 ← SELF-HOSTED (no Google Fonts CDN)
        │   │   │       ├── Cinzel-Regular.woff2
        │   │   │       ├── Cinzel-SemiBold.woff2
        │   │   │       ├── Cinzel-Bold.woff2
        │   │   │       ├── CormorantGaramond-Regular.woff2
        │   │   │       ├── CormorantGaramond-Italic.woff2
        │   │   │       └── Outfit-Regular.woff2
        │   │   │
        │   │   └── web_server/                ← served to BROWSER clients over LAN
        │   │       ├── index.html             ← lobby page shown to browser guests
        │   │       ├── game.html              ← full game for browser (ws-client.js)
        │   │       ├── ws-client.js           ← existing WebSocket client (from web repo)
        │   │       ├── game.css
        │   │       └── fonts/                 ← same woff2 files (symlink or copy)
        │   │
        │   └── kotlin/com/pratyush/chaturanga/
        │       │
        │       ├── ChaturangaApp.kt           ← @HiltAndroidApp Application class
        │       ├── MainActivity.kt            ← single activity, @AndroidEntryPoint
        │       │
        │       ├── navigation/
        │       │   ├── Screen.kt              ← sealed class of all routes + args
        │       │   └── NavGraph.kt            ← NavHost, all composable() destinations
        │       │
        │       ├── ui/
        │       │   ├── theme/
        │       │   │   ├── Color.kt           ← Gold, Dark, Muted, Red, Blue constants
        │       │   │   ├── Type.kt            ← Cinzel (display), Outfit (body), Cormorant
        │       │   │   └── Theme.kt           ← ChaturangaTheme, always dark
        │       │   │
        │       │   ├── screens/
        │       │   │   ├── SplashScreen.kt
        │       │   │   ├── MainMenuScreen.kt
        │       │   │   ├── ModeSelectScreen.kt
        │       │   │   ├── GameScreen.kt      ← hosts GameWebView, back-press handling
        │       │   │   ├── ResultScreen.kt    ← native result overlay post-game
        │       │   │   ├── PuzzleMenuScreen.kt
        │       │   │   ├── PuzzleGameScreen.kt
        │       │   │   ├── LessonMenuScreen.kt
        │       │   │   ├── LessonScreen.kt
        │       │   │   ├── LanLobbyScreen.kt  ← entry: "Host" or "Join"
        │       │   │   ├── HostLobbyScreen.kt ← QR display, room management UI
        │       │   │   ├── JoinLobbyScreen.kt ← QR scan, manual IP fallback
        │       │   │   ├── RoomScreen.kt      ← waiting room before match starts
        │       │   │   └── SettingsScreen.kt
        │       │   │
        │       │   └── components/
        │       │       ├── ChaturangaButton.kt    ← primary gold gradient button
        │       │       ├── GhostButton.kt         ← bordered transparent button
        │       │       ├── ParchmentCard.kt       ← dark parchment surface card
        │       │       ├── GoldDivider.kt         ← ornamental ◆ divider
        │       │       ├── DharmaBar.kt           ← animated dharma progress bar
        │       │       ├── PlayerChip.kt          ← player colour dot + name badge
        │       │       ├── DiceView.kt            ← Unicode die face + spin animation
        │       │       ├── QrCodeDisplay.kt       ← renders QR bitmap in Compose
        │       │       ├── QrScannerView.kt       ← CameraX preview + ML Kit scanning
        │       │       └── BackPressHandler.kt    ← BackHandler + confirm dialog
        │       │
        │       ├── webview/
        │       │   ├── GameWebView.kt         ← AndroidView composable wrapping WebView
        │       │   ├── JsBridge.kt            ← @JavascriptInterface — JS calls Android
        │       │   ├── JsBridgeEvent.kt       ← sealed class of all inbound JS events
        │       │   └── WebViewConfig.kt       ← GameConfig serialised → JS injection
        │       │
        │       ├── viewmodel/
        │       │   ├── GameViewModel.kt       ← game state, bridge event handling
        │       │   ├── PuzzleViewModel.kt
        │       │   ├── LessonViewModel.kt
        │       │   └── LanViewModel.kt        ← room list, connection state
        │       │
        │       ├── model/
        │       │   ├── GameMode.kt            ← enum: HOT_SEAT, PASS_PLAY, VS_BOT, LAN
        │       │   ├── BotDifficulty.kt       ← enum: EASY(400), MEDIUM(600), HARD(900)
        │       │   ├── GameConfig.kt          ← @Serializable, passed into WebView
        │       │   ├── GameResult.kt          ← winner, turns, dharmaScore, captures
        │       │   ├── Puzzle.kt              ← @Serializable puzzle definition
        │       │   ├── Lesson.kt              ← @Serializable lesson + steps
        │       │   ├── LanRoom.kt             ← roomId, name, players, status
        │       │   └── Player.kt              ← id, name, colorIndex, isReady
        │       │
        │       ├── data/
        │       │   ├── PuzzleRepository.kt    ← loads puzzles.json from assets
        │       │   ├── LessonRepository.kt    ← loads lessons.json from assets
        │       │   └── PreferencesDataStore.kt ← settings, puzzle progress, theme
        │       │
        │       ├── lan/
        │       │   ├── LanServerService.kt    ← ⚠ DEVELOPER TASK: Foreground Service
        │       │   ├── ChaturangaWsServer.kt  ← ⚠ DEVELOPER TASK: java-websocket impl
        │       │   ├── ChaturangaHttpServer.kt ← ⚠ DEVELOPER TASK: NanoHTTPD impl
        │       │   ├── RoomManager.kt         ← ⚠ DEVELOPER TASK: thread-safe rooms
        │       │   ├── LanClient.kt           ← ⚠ DEVELOPER TASK: OkHttp WS client
        │       │   └── MessageProtocol.kt     ← @Serializable message types (scaffoldable)
        │       │
        │       └── utils/
        │           ├── HapticUtils.kt         ← vibrate on move, capture, game over
        │           ├── QrUtils.kt             ← ZXing QR generation as Bitmap
        │           ├── NetworkUtils.kt        ← get local WiFi IP address
        │           └── Extensions.kt          ← misc Kotlin extension functions
        │
        ├── test/
        │   ├── PuzzleRepositoryTest.kt
        │   ├── GameConfigSerializationTest.kt
        │   └── MessageProtocolTest.kt
        │
        └── androidTest/
            └── GameScreenTest.kt
```

---

## PART 4 — SCREEN MAP & NAVIGATION FLOW

```
Screen.kt sealed class routes:
  Splash
  MainMenu
  ModeSelect
  Game(mode: String, botDifficulty: String?, lanRoomId: String?)
  Result(winnerId: Int, turns: Int, dharmaScore: Int, captures: Int, mode: String)
  PuzzleMenu
  PuzzleGame(puzzleId: String)
  LessonMenu
  Lesson(lessonId: String)
  LanLobby
  HostLobby
  JoinLobby
  Room(roomId: String, isHost: Boolean)
  Settings


NAVIGATION MAP:

Splash (1.5s) ──────────────────────────────────────────────► MainMenu
                                                                    │
                    ┌───────────────────────────────────────────────┤
                    │                                               │
              ModeSelect                                       LanLobby
                    │                                          /        \
          ┌─────────┼──────────┐                      HostLobby      JoinLobby
          │         │          │                           │               │
       HOT_SEAT  PASS_PLAY  VS_BOT                    (QR shown)     (QR scanned)
          │         │          │                           └───────────────┘
          └─────────┴──────────┘                                   │
                    │                                           RoomScreen
                    ▼                                               │
              GameScreen ──────────────── (JS fires gameOver) ─────┤
                    │                                               │
                    └──────────────────────────────────────────► ResultScreen
                                                                    │
                    ┌───────────────────────────────────────────────┤
                    │                                               │
           PuzzleMenu ◄─── MainMenu                           MainMenu ◄┘
                │
           PuzzleGameScreen
                │
           (puzzle solved) → ResultScreen


LessonMenu ◄─── MainMenu
     │
LessonScreen (WebView, step-by-step)


Settings ◄─── MainMenu (gear icon)
```

### Back Press Rules

| Screen        | Back behaviour                                        |
|---------------|-------------------------------------------------------|
| MainMenu      | System exit (confirm dialog)                          |
| GameScreen    | Confirm dialog ("Forfeit game?") → MainMenu           |
| PuzzleGame    | Confirm dialog → PuzzleMenu                           |
| LessonScreen  | Navigate to LessonMenu (progress auto-saved)          |
| HostLobby     | Stops LanServerService → LanLobby                     |
| RoomScreen    | Leaves room via WS message → LanLobby                 |
| ResultScreen  | No back — only explicit buttons                       |

---

## PART 5 — JS ↔ ANDROID BRIDGE CONTRACT

This is the most critical technical contract in the project.
Both the JS files in `assets/game/` and `JsBridge.kt` must implement these exactly.

### JS → Android (JS calls Android)

Defined in `bridge.js`. The `Android` object is injected by `JsBridge.kt`.
All calls happen on a background thread — JsBridge must post to main thread.

```javascript
// bridge.js — wraps all Android.* calls with existence checks

window.ChaturangaBridge = {

  // Called when a Raja is captured and game ends
  // winnerId: 0 or 1 (player index)
  gameOver: (winnerId, winnerName, turnCount, dharmaScore, captures) => {
    if (window.Android) {
      Android.onGameOver(winnerId, winnerName, turnCount, dharmaScore, captures);
    }
  },

  // Called after every executed move
  moveExecuted: (fromSq, toSq, pieceType, capturedType) => {
    if (window.Android) Android.onMoveExecuted(fromSq, toSq, pieceType, capturedType ?? '');
  },

  // Called after dice is rolled
  diceRolled: (face, pieceName) => {
    if (window.Android) Android.onDiceRolled(face, pieceName);
  },

  // Called when pawn reaches final rank
  pawnPromoted: (square) => {
    if (window.Android) Android.onPawnPromoted(square);
  },

  // Called when a puzzle is solved
  puzzleSolved: (puzzleId, turnsUsed, hintsUsed) => {
    if (window.Android) Android.onPuzzleSolved(puzzleId, turnsUsed, hintsUsed);
  },

  // Called when a lesson step completes
  lessonStepComplete: (lessonId, stepIndex, totalSteps) => {
    if (window.Android) Android.onLessonStepComplete(lessonId, stepIndex, totalSteps);
  },

  // Called to request page title update (for pass-play prompt)
  requestPassDevice: (nextPlayerName) => {
    if (window.Android) Android.onRequestPassDevice(nextPlayerName);
  },

  // Called when game is ready (board rendered, waiting for roll)
  gameReady: () => {
    if (window.Android) Android.onGameReady();
  },

};
```

### Android → JS (Kotlin calls JavaScript)

Called via `webView.evaluateJavascript(...)` on the main thread.
Defined in `GameWebView.kt`.

```kotlin
// WebViewConfig injected ONCE after page load
webView.evaluateJavascript(
    "window.CHATURANGA_CONFIG = ${Json.encodeToString(config)};",
    null
)

// Then trigger mode init
webView.evaluateJavascript("initMode(window.CHATURANGA_CONFIG);", null)
```

### GameConfig.kt — the config object passed to JS

```kotlin
@Serializable
data class GameConfig(
    val mode: String,              // "hotseat" | "passplay" | "vsbot" | "puzzle" | "lesson" | "lan_client"
    val botDifficulty: Int = 600,  // ELO: 400 easy, 600 medium, 900 hard
    val puzzleId: String? = null,
    val lessonId: String? = null,
    val lanServerUrl: String? = null,  // "ws://192.168.1.5:8765" for LAN client
    val lanRoomId: String? = null,
    val lanPlayerId: String? = null,
    val playerNames: List<String> = listOf("Player 1", "Player 2"),
    val showHints: Boolean = true,
    val hapticEnabled: Boolean = true,
)
```

### JsBridgeEvent.kt — sealed class of inbound JS events

```kotlin
sealed class JsBridgeEvent {
    data class GameOver(
        val winnerId: Int,
        val winnerName: String,
        val turnCount: Int,
        val dharmaScore: Int,
        val captures: Int
    ) : JsBridgeEvent()

    data class MoveExecuted(
        val from: String,
        val to: String,
        val pieceType: String,
        val capturedType: String
    ) : JsBridgeEvent()

    data class DiceRolled(val face: Int, val pieceName: String) : JsBridgeEvent()
    data class PawnPromoted(val square: String) : JsBridgeEvent()
    data class PuzzleSolved(val puzzleId: String, val turnsUsed: Int, val hintsUsed: Int) : JsBridgeEvent()
    data class LessonStepComplete(val lessonId: String, val stepIndex: Int, val totalSteps: Int) : JsBridgeEvent()
    data class RequestPassDevice(val nextPlayerName: String) : JsBridgeEvent()
    object GameReady : JsBridgeEvent()
}
```

### JsBridge.kt — critical threading note

```
@JavascriptInterface methods run on a BACKGROUND THREAD.
They MUST post events to a SharedFlow on the Main dispatcher.
NEVER update UI directly from a @JavascriptInterface method.
NEVER hold a reference to Activity or Context inside JsBridge.
JsBridge receives a (event: JsBridgeEvent) -> Unit lambda and posts to it.
GameViewModel collects from the SharedFlow and updates state.
```

---

## PART 6 — LAN TOURNAMENT SERVER ARCHITECTURE

### ⚠ This entire section is DEVELOPER territory. Do not vibe-code these files.

### LanServerService.kt — Foreground Service

- Starts on "Host Tournament" button tap
- Creates a notification channel + persistent notification (required Android 9+)
- Starts `ChaturangaWsServer` and `ChaturangaHttpServer` in coroutine scopes
- Acquires a `WifiManager.WifiLock` to prevent WiFi sleep during tournament
- Exposes `serverUrl: StateFlow<String?>` (emits local IP once bound)
- Stops both servers in `onDestroy`
- `LanViewModel` binds to this service to observe state

### ChaturangaWsServer.kt — WebSocket Server (java-websocket)

Extends `org.java_websocket.server.WebSocketServer`.

```
Port: 8765
Max connections: 32 (16 players × 2 WebSocket connections each for reliability)
Message format: JSON, same protocol as existing server-ws.js

Message types handled (inbound from clients):
  player-join       → { type, playerName, reconnectToken? }
  room-create       → { type, roomName }
  room-join         → { type, roomId }
  room-leave        → { type, roomId }
  move-made         → { type, roomId, from, to, pieceType }
  dice-roll         → { type, roomId, face }
  game-ready        → { type, roomId }
  forfeit           → { type, roomId }

Message types sent (outbound to clients):
  welcome           → { type, playerId, reconnectToken }
  room-list         → { type, rooms: [ {id, name, players, status} ] }
  room-joined       → { type, roomId, roomName, players }
  player-joined     → { type, roomId, player }
  player-left       → { type, roomId, playerId }
  game-start        → { type, roomId, playerOrder, firstPlayer }
  move-broadcast    → { type, roomId, from, to, pieceType, playerId }
  dice-broadcast    → { type, roomId, face, playerId }
  game-over         → { type, roomId, winnerId, winnerName, turns }
  error             → { type, code, message }
  not-your-turn     → { type, roomId }
  ping              → { type } (every 30s keep-alive)
```

### RoomManager.kt — Thread-safe Room State

```
IMPORTANT: WebSocketServer callbacks run on multiple threads.
RoomManager MUST use ConcurrentHashMap and synchronized blocks.

Data structures:
  rooms: ConcurrentHashMap<String, LanRoom>
  playerConnections: ConcurrentHashMap<String, WebSocket>
  reconnectTokens: ConcurrentHashMap<String, String>   (token → playerId)

Room lifecycle:
  WAITING → host creates room, waiting for 2 players
  READY   → both players joined, waiting for game-start
  IN_GAME → game in progress
  DONE    → game finished, scores recorded

Max rooms: 8 (supports 16 players in 8 simultaneous 2-player games)
```

### ChaturangaHttpServer.kt — HTTP Server (NanoHTTPD)

Extends `fi.iki.elonen.NanoHTTPD`.

```
Port: 8080
Serves files from assets/web_server/public/
MIME type mapping: .html → text/html, .js → application/javascript, 
                   .css → text/css, .woff2 → font/woff2, .json → application/json

Special routes:
  GET /          → index.html (lobby page for browser guests)
  GET /game      → game.html
  GET /api/rooms → JSON list of open rooms (for browser lobby)
  GET /ws-url    → { url: "ws://192.168.x.x:8765" } (browser gets WS endpoint)
```

### LanClient.kt — OkHttp WebSocket Client (Android guest device)

```
Connects to: ws://{hostIp}:8765
Reconnect policy: exponential backoff, max 3 attempts, 2s/4s/8s delays
Events emitted to LanViewModel via SharedFlow<LanMessage>
Thread safety: all callbacks posted to Main dispatcher
```

### QR Code Content Format

```
The QR code encodes a URL that works for BOTH Android guests (deep link) and
browser guests (direct URL):

  chaturanga://join?host=192.168.1.5&ws=8765&http=8080

Android app: intercepts via deep link intent filter, extracts host IP
Browser: NanoHTTPD serves a redirect page that connects to WS
```

### MessageProtocol.kt — can be scaffolded but needs developer review

```kotlin
// All messages are @Serializable data classes
// Sealed class hierarchy for type-safe handling
// JSON key "type" is the discriminator
// Must match the string keys listed in ChaturangaWsServer above
```

---

## PART 7 — DEVELOPER VS VIBE-CODE BOUNDARY

### ⚠ REQUIRES A DEVELOPER — do not vibe-code these

| File | Why |
|------|-----|
| `LanServerService.kt` | Foreground service lifecycle, Android 9+ notification channels, Android 14+ `FOREGROUND_SERVICE_CONNECTED_DEVICE` permission, WifiLock acquisition, coroutine scope tied to service lifecycle |
| `ChaturangaWsServer.kt` | Multi-threaded WebSocket callbacks, concurrent connection handling, proper server shutdown without port hanging |
| `ChaturangaHttpServer.kt` | Correct MIME types for woff2/js/css from assets stream, proper stream closing to prevent memory leaks |
| `RoomManager.kt` | Thread safety is non-negotiable — race conditions here corrupt game state for all players in the tournament |
| `LanClient.kt` | OkHttp WebSocket lifecycle, reconnection with exponential backoff, distinguishing network errors from server errors |
| `JsBridge.kt` (partially) | The threading model — `@JavascriptInterface` runs on a background thread and the pattern of posting back to main thread is easy to get wrong, causing crashes or deadlocks |
| ProGuard rules | `java-websocket` and `NanoHTTPD` require specific keep rules or they silently break in release builds |
| Release signing config | Keystore management, signing configs in `build.gradle.kts` |
| WebView security settings | The combination of `setAllowFileAccessFromFileURLs(false)`, `setAllowUniversalAccessFromFileURLs(false)` while still allowing local asset access requires careful setup |

### ✅ VIBE-CODEABLE with good prompts

| File / Area | Notes |
|-------------|-------|
| All Compose screens | Pure UI — no threading, just state observation |
| `Theme.kt`, `Color.kt`, `Type.kt` | Direct translation from CSS variables |
| All `components/` | Stateless composables |
| `NavGraph.kt`, `Screen.kt` | Boilerplate navigation |
| `GameWebView.kt` (structure) | `AndroidView` wrapper + basic settings; developer reviews security flags |
| `GameViewModel.kt` | Collects from SharedFlow, exposes state |
| `PuzzleViewModel.kt`, `LessonViewModel.kt` | Simple state holders |
| `LanViewModel.kt` (UI state only) | Observes LanClient/LanServerService, no server logic |
| `PuzzleRepository.kt`, `LessonRepository.kt` | JSON parsing from assets |
| `PreferencesDataStore.kt` | Straightforward DataStore usage |
| `QrUtils.kt` | ZXing is well-documented |
| `NetworkUtils.kt` | Standard WifiManager API |
| `HapticUtils.kt` | One-liner vibration calls |
| `MessageProtocol.kt` | Data class scaffolding (developer adds the sealed class logic) |
| All model data classes | Pure Kotlin data classes |
| `bridge.js` | JS is simpler here than the game engine |
| `android.css` | CSS overrides for mobile square sizes |

---

## PART 8 — AI MODEL RECOMMENDATION

### Primary model: Claude Sonnet 4.6 (this model, in your existing Project)

**Why:** You already have the full web codebase as project context. Claude can read
`oracle.html`, `pasha.html` etc., extract the CSS variables, design tokens, piece symbols,
and colour palette, then mirror them precisely in Compose. It won't hallucinate
`--gold` values because it can see them in the source.

**Best for:**
- All Compose screens (theme, screens, components)
- WebViewConfig + GameConfig design
- bridge.js (has full context of the JS engine)
- Puzzle + lesson data models
- android.css mobile overrides

### Secondary model: Gemini 2.5 Pro (gemini.google.com)

**Why:** Google trains Gemini on the latest Android SDK docs. It handles
`build.gradle.kts` with version catalog, Hilt setup, CameraX + ML Kit integration,
and DataStore idioms more reliably than most models because these are Google APIs.

**Best for:**
- Gradle/build config (Prompt 1)
- Hilt DI module setup
- CameraX QR scanner composable
- DataStore preferences implementation

### Workflow recommendation

1. Use **Gemini 2.5 Pro** for Prompts 1 (bootstrap) and 12 (QR/Camera)
2. Use **Claude Sonnet 4.6** (here, with the web files as context) for all other prompts
3. For `JsBridge.kt` — write the structure with Claude, have a developer review threading

### Context to always include for Claude prompts

Paste these CSS variables at the top of every prompt so Claude matches the aesthetic:

```
--gold: #c9a84c
--gold2: #e8c96a
--gold3: #f5e4a0
--dark: #0a0802
--dark2: #14100a
--dark3: #1c1508
--border: rgba(201,168,76,.18)
--text: #f0e4c8
--muted: #8a7050
--red: #e74c3c (Player 1)
--blue: #60a5fa (Player 2)
Piece symbols: ♟ pawn, ♞ horse, ♝ elephant, ♜ rook, ♚ king
Piece names: Nara, Ashwa, Danti, Ratha, Raja
```

---

## PART 9 — VIBE-CODING PROMPTS

Prompts are ordered. Each must be executed in sequence because later prompts depend
on artefacts from earlier ones.

---

### PROMPT 1 — Project Bootstrap (use Gemini 2.5 Pro)

```
Create the complete Gradle build configuration for a new Android app called Chaturanga.

Specs:
- applicationId: com.pratyush.chaturanga
- Package name: com.pratyush.chaturanga
- compileSdk: 35, minSdk: 28, targetSdk: 35
- Language: Kotlin 2.0.21
- UI: Jetpack Compose with Material3
- DI: Hilt
- Build system: Gradle with Kotlin DSL (build.gradle.kts everywhere), version catalog (libs.versions.toml)

Produce these 3 files exactly:

FILE 1: gradle/libs.versions.toml
Include versions and library entries for:
  - compose-bom 2024.09.03, activity-compose 1.9.2, navigation-compose 2.8.2
  - hilt 2.51.1, hilt-navigation-compose 1.2.0
  - lifecycle-viewmodel-compose 2.8.6, lifecycle-runtime-compose 2.8.6
  - datastore-preferences 1.1.1
  - okhttp 4.12.0
  - java-websocket 1.5.7 (org.java-websocket:Java-WebSocket)
  - nanohttpd 2.3.1 (org.nanohttpd:nanohttpd)
  - zxing-core 3.5.3 (com.google.zxing:core — NOT zxing-android-embedded)
  - camerax-core, camerax-camera2, camerax-lifecycle, camerax-view all at 1.3.4
  - mlkit-barcode 17.3.0 (com.google.mlkit:barcode-scanning)
  - kotlinx-serialization-json 1.7.3
  - coroutines-android 1.9.0
  - core-ktx 1.13.1
  - core-splashscreen 1.0.1
  - agp 8.5.2, ksp 2.0.21-1.0.25
  Include plugin entries for: android-application, kotlin-android, kotlin-compose,
  kotlin-serialization, hilt, ksp

FILE 2: settings.gradle.kts
  - Include pluginManagement with all repos
  - Include dependencyResolutionManagement with google(), mavenCentral()
  - rootProject.name = "Chaturanga"
  - include(":app")

FILE 3: app/build.gradle.kts
  - Apply plugins: android-application, kotlin-android, kotlin-compose, 
    kotlin-serialization, hilt, ksp
  - compileSdk 35, minSdk 28, targetSdk 35
  - versionCode 1, versionName "1.0.0"
  - Enable Compose: buildFeatures { compose = true }
  - Enable assets in source sets
  - Add all dependencies from libs.versions.toml using the catalog aliases
  - Add kotlinOptions { jvmTarget = "1.8" }
  - Add packagingOptions to exclude duplicate META-INF files (needed for java-websocket)

Do NOT add a root build.gradle.kts dependency block. Root file only has plugins {}.
Output all 3 files with full content, no placeholders.
```

---

### PROMPT 2 — Theme System (use Claude, paste CSS vars as context)

```
Create the Jetpack Compose theme system for the Chaturanga app.
This is an ancient Indian chess game with a dark parchment + gold aesthetic.

The web version uses these exact CSS variables — match them precisely:
  --gold: #c9a84c        (primary gold)
  --gold2: #e8c96a       (lighter gold, used for titles)
  --gold3: #f5e4a0       (brightest gold highlight)
  --dark: #0a0802        (background)
  --dark2: #14100a       (surface / cards)
  --dark3: #1c1508       (elevated surface)
  --border: rgba(201,168,76,.18)  (dividers, card borders)
  --text: #f0e4c8        (primary text)
  --muted: #8a7050       (secondary text, labels)
  --red: #e74c3c         (Player 1 colour)
  --blue: #60a5fa        (Player 2 colour)
  --oracle: #7c3aed      (purple, for oracle/mystic elements)
  --oracle2: #a78bfa
  
Board light squares: #e8d5b0
Board dark squares: #a07848

Produce 3 files:

FILE 1: app/src/main/kotlin/com/pratyush/chaturanga/ui/theme/Color.kt
Define Compose Color constants for every variable above. Also define:
  PlayerColors = listOf(RedPlayer, BluePlayer)
  BoardLight, BoardDark

FILE 2: app/src/main/kotlin/com/pratyush/chaturanga/ui/theme/Type.kt
Font families used (these will be loaded from assets — define as ResourceFont):
  - Cinzel: weights Regular(400), SemiBold(600), Bold(700) → used for titles, buttons, piece names
  - Outfit: weights Light(300), Regular(400), Medium(500) → body text, labels
  - Cormorant Garamond: Regular + Italic → lore text, quotes, prophecy text

Define a Typography object with:
  displayLarge → Cinzel Bold 32sp (battle titles)
  displayMedium → Cinzel Bold 24sp (screen titles)
  displaySmall → Cinzel SemiBold 18sp (section headers)
  titleLarge → Cinzel SemiBold 16sp (card titles)
  titleMedium → Cinzel Regular 14sp (piece names)
  bodyLarge → Outfit Regular 16sp
  bodyMedium → Outfit Regular 14sp
  bodySmall → Outfit Light 12sp
  labelSmall → Outfit Regular 10sp (badges, chips)

FILE 3: app/src/main/kotlin/com/pratyush/chaturanga/ui/theme/Theme.kt
Define ChaturangaTheme composable:
  - Always dark (no light theme)
  - darkColorScheme() with:
    background = Dark, surface = Dark2, surfaceVariant = Dark3
    primary = Gold, onPrimary = Color(0xFF1A0E00)
    secondary = Gold2, onBackground = Text, onSurface = Text
  - Apply the Typography
  - StatusBar and NavigationBar should match the Dark background colour
  - Export all colours as named references (not just MaterialTheme.colorScheme) 
    so screens can use ChaturangaColors.Gold directly

Do NOT use Material You dynamic colours. Always use the exact hex values above.
```

---

### PROMPT 3 — Navigation (use Claude)

```
Create the navigation system for the Chaturanga Android app.
Package: com.pratyush.chaturanga

Produce 2 files:

FILE 1: navigation/Screen.kt
Define a sealed class Screen with these routes.
Use @Serializable for type-safe navigation (Navigation Compose 2.8+):

  object Splash : Screen()
  object MainMenu : Screen()
  object ModeSelect : Screen()
  object PuzzleMenu : Screen()
  object LessonMenu : Screen()
  object LanLobby : Screen()
  object HostLobby : Screen()
  object JoinLobby : Screen()
  object Settings : Screen()
  
  @Serializable data class Game(
    val mode: String,               // "hotseat" | "passplay" | "vsbot" | "lan_client"
    val botDifficulty: Int = 600,
    val lanServerUrl: String = "",
    val lanRoomId: String = ""
  ) : Screen()
  
  @Serializable data class PuzzleGame(val puzzleId: String) : Screen()
  @Serializable data class Lesson(val lessonId: String) : Screen()
  
  @Serializable data class Result(
    val winnerId: Int,
    val winnerName: String,
    val turnCount: Int,
    val dharmaScore: Int,
    val captures: Int,
    val mode: String
  ) : Screen()
  
  @Serializable data class Room(
    val roomId: String,
    val isHost: Boolean
  ) : Screen()

FILE 2: navigation/NavGraph.kt
Create NavHost with:
  - Start destination: Splash
  - composable<Screen.Splash> → SplashScreen, auto-navigates to MainMenu after 1500ms
  - composable<Screen.MainMenu> → MainMenuScreen
  - composable<Screen.ModeSelect> → ModeSelectScreen
  - composable<Screen.Game> → GameScreen, receives typed args
  - composable<Screen.Result> → ResultScreen, receives typed args
  - composable<Screen.PuzzleMenu> → PuzzleMenuScreen
  - composable<Screen.PuzzleGame> → PuzzleGameScreen, receives puzzleId
  - composable<Screen.LessonMenu> → LessonMenuScreen
  - composable<Screen.Lesson> → LessonScreen, receives lessonId
  - composable<Screen.LanLobby> → LanLobbyScreen
  - composable<Screen.HostLobby> → HostLobbyScreen
  - composable<Screen.JoinLobby> → JoinLobbyScreen
  - composable<Screen.Room> → RoomScreen, receives roomId + isHost
  - composable<Screen.Settings> → SettingsScreen
  - Use enterTransition / exitTransition with fadeIn/fadeOut (200ms)
    for all routes except Splash (no transition)

Placeholder composables are fine for screens not yet written (each just shows a Text).
Use Hilt's hiltViewModel() for all screen ViewModels.
```

---

### PROMPT 4 — Reusable Components (use Claude)

```
Create reusable Jetpack Compose components for the Chaturanga app.
Package: com.pratyush.chaturanga.ui.components

Design system:
  Gold = #c9a84c, Gold2 = #e8c96a
  Dark = #0a0802, Dark2 = #14100a, Dark3 = #1c1508
  Border = rgba(201,168,76, 0.18) → Color(0x2EC9A84C)
  Text = #f0e4c8, Muted = #8a7050
  Red (Player 1) = #e74c3c, Blue (Player 2) = #60a5fa
  Font: Cinzel for titles/buttons, Outfit for body

Produce these files:

FILE 1: ChaturangaButton.kt
Primary gold button with gradient background.
Parameters: text, onClick, modifier, enabled, isLoading (shows spinner when loading).
Style: gradient #c8960c → #7a5c08, cornerRadius 8dp, text in Cinzel SemiBold,
       dark text colour (0xFF1A0E00), elevation 0, hover/press darkens gradient slightly.
On disabled: opacity 0.4.

FILE 2: GhostButton.kt
Transparent button with gold border.
Parameters: text, onClick, modifier, enabled.
Style: transparent background, 1dp border in Gold, text in Outfit Regular in Gold/Muted.
On hover/press: border brightens to Gold2, background gets 8% gold tint.

FILE 3: ParchmentCard.kt
Dark parchment surface card with gold border.
Parameters: modifier, content: @Composable () -> Unit.
Style: background Dark2, border 1dp in Border colour, cornerRadius 10dp,
       optional inner padding 16dp.
Include a variant ParchmentCardOrnate that adds corner ✦ decorations (Text composable).

FILE 4: GoldDivider.kt
Ornamental horizontal divider.
Parameters: modifier.
Style: Row with a gradient line (transparent → Gold at 30% → transparent),
       a ◆ diamond Text in the centre in Gold at 40% alpha,
       symmetric gradient lines on both sides.

FILE 5: DharmaBar.kt
Animated horizontal progress bar showing dharma score.
Parameters: score: Int (0-100), modifier, animated: Boolean = true.
Style: Full-width bar, background at 6% white, fill colour Gold, height 6dp, 
       cornerRadius 3dp. When score < 40, fill colour is Red (dharma collapsed).
Animate width change with animateFloatAsState, 1500ms easing.
Show score label (e.g. "Dharma 67") in Cinzel at the right end.

FILE 6: PlayerChip.kt
Small player identifier badge.
Parameters: playerIndex: Int (0=Red, 1=Blue), name: String, 
            isActive: Boolean, modifier.
Style: Row with a coloured dot (8dp), player name in Outfit Medium,
       background tinted with player colour at 8% alpha,
       border 1dp at player colour 25% alpha.
When isActive: box-shadow effect using Modifier.shadow or outer border glow.

FILE 7: DiceView.kt
Displays a Unicode dice face with an optional spin animation.
Parameters: face: Int (0=🎲, 1-6=⚀⚁⚂⚃⚄⚅), isSpinning: Boolean, modifier.
Style: 32sp Text in Gold. When isSpinning, apply InfiniteTransition rotation animation.
Faces array: ["🎲","⚀","⚁","⚂","⚃","⚄","⚅"]

FILE 8: BackPressHandler.kt
A composable that intercepts back press and shows a confirmation dialog.
Parameters: title: String, message: String, confirmText: String, onConfirm: () -> Unit.
Use BackHandler to intercept. Show an AlertDialog styled with ParchmentCard aesthetic
(dark background, gold buttons). Only navigate back on confirm.
```

---

### PROMPT 5 — Splash + Main Menu Screens (use Claude)

```
Create the Splash and Main Menu screens for the Chaturanga Android app.
Package: com.pratyush.chaturanga.ui.screens

Design tokens:
  Gold=#c9a84c, Gold2=#e8c96a, Dark=#0a0802, Dark2=#14100a
  Text=#f0e4c8, Muted=#8a7050, Border=Color(0x2EC9A84C)
  Fonts: Cinzel (titles/nav), Outfit (body)
  
The aesthetic is ancient Indian chess — dark parchment, gold ornaments.
Piece symbols used in the app: ♟ Nara, ♞ Ashwa, ♝ Danti, ♜ Ratha, ♚ Raja.

FILE 1: SplashScreen.kt
  - Full-screen dark background (Dark)
  - Centred layout:
      1. ♚ Raja symbol in Gold, 64sp, with pulsing scale animation (scale 1→1.1, 2s cycle)
      2. "चतुरङ्ग" (Devanagari) in Cinzel 14sp, Gold at 60% alpha, letter-spacing 4
      3. "CHATURANGA" in Cinzel Bold 28sp, Gold2
      4. "Ancient Indian Chess" in Outfit Light 13sp, Muted
  - LaunchedEffect: after 1500ms, call onNavigateToMenu()
  - Parameters: onNavigateToMenu: () -> Unit

FILE 2: MainMenuScreen.kt
  - Parameters: onModeSelect, onPuzzles, onLessons, onLanLobby, onSettings
  - Layout (Column, centred, 24dp horizontal padding):
    TOP: Logo block (same as splash but smaller: ♚ 40sp, title 20sp)
    
    MENU CARDS (vertical list, 12dp gap between cards):
      Card 1: "⚔ Play" — subtitle "Hot Seat · Pass & Play · vs Bot"
              → onModeSelect()
      Card 2: "🧩 Puzzles" — subtitle "20 tactical challenges"
              → onPuzzles()
      Card 3: "📖 Lessons" — subtitle "Learn the ancient rules"
              → onLessons()
      Card 4: "🏟 Tournament" — subtitle "Local WiFi · up to 16 players"
              → onLanLobby()
    
    Each card is a ParchmentCard with:
      - Row: icon Text 24sp + Column(title Cinzel 15sp Gold, subtitle Outfit 12sp Muted)
      - Full width, clickable Modifier
      - Subtle right-pointing chevron (›) in Gold at 40% alpha

    BOTTOM: Row with Settings gear icon button (ghost, small) at bottom right

  - The entire screen should scroll if needed (LazyColumn or scrollable Column)
  - Animate cards entering: staggered slideInVertically + fadeIn, 80ms delay each card
```

---

### PROMPT 6 — Mode Select Screen (use Claude)

```
Create ModeSelectScreen for the Chaturanga Android app.
Package: com.pratyush.chaturanga.ui.screens

Parameters:
  onStartGame: (mode: String, botDifficulty: Int) -> Unit
  onBack: () -> Unit

Design tokens (same as previous prompts):
  Gold=#c9a84c, Gold2=#e8c96a, Dark2=#14100a, Text=#f0e4c8, Muted=#8a7050

The screen has 2 sections: PLAY MODE selection, then (if VS_BOT selected) DIFFICULTY.

SECTION 1 — Mode cards (3 options):

  Card: "⚔ Hot Seat"
    subtitle: "2 players, same device, alternate turns"
    mode: "hotseat"
    
  Card: "🤝 Pass & Play"  
    subtitle: "Pass the phone between players"
    note: "Screen-flip prompt between turns for privacy"
    mode: "passplay"
    
  Card: "🤖 vs Drona"
    subtitle: "Play against the ancient master"
    mode: "vsbot"

Each card is a ParchmentCard. Selected card has a brighter Gold2 border and
a subtle Gold tint on the background. Unselected cards have the default border.
Show a ✓ checkmark in Gold2 on the selected card (top-right corner).

SECTION 2 — Bot difficulty (only visible when "vs Drona" is selected):
Show as a horizontal segmented selector with 3 options:
  "Shishya" (Student) → ELO 400 → easy
  "Kshatriya" (Warrior) → ELO 600 → medium  
  "Drona" (Master) → ELO 900 → hard

Selected segment: Gold background, dark text.
Unselected: transparent, Gold border, muted text.
Include a small description text below: e.g., "Drona plays at near-perfect strength"

BOTTOM:
  ChaturangaButton "Begin Battle ⚔" — only enabled when a mode is selected
  GhostButton "← Back"

When "Begin Battle" is tapped:
  Call onStartGame(selectedMode, selectedDifficulty)
  
State management: use remember { mutableStateOf() } for selectedMode and selectedDifficulty.
Default selectedDifficulty = 600.
```

---

### PROMPT 7 — GameWebView + JsBridge (use Claude, share bridge contract from this doc)

```
Create the WebView infrastructure for the Chaturanga Android game board.
Package: com.pratyush.chaturanga.webview

This is the hybrid core of the app. The board renders in a WebView loading
assets/game/index.html. A JavaScript bridge connects the JS game engine to
Android native code.

FILE 1: JsBridgeEvent.kt
Sealed class with these events (exact match to the bridge.js contract):
  data class GameOver(winnerId: Int, winnerName: String, turnCount: Int, dharmaScore: Int, captures: Int)
  data class MoveExecuted(from: String, to: String, pieceType: String, capturedType: String)
  data class DiceRolled(face: Int, pieceName: String)
  data class PawnPromoted(square: String)
  data class PuzzleSolved(puzzleId: String, turnsUsed: Int, hintsUsed: Int)
  data class LessonStepComplete(lessonId: String, stepIndex: Int, totalSteps: Int)
  data class RequestPassDevice(nextPlayerName: String)
  object GameReady

FILE 2: JsBridge.kt
CRITICAL THREADING RULES — follow exactly:
  - Class constructor takes: onEvent: (JsBridgeEvent) -> Unit
  - Do NOT store Context, Activity, or View references
  - ALL @JavascriptInterface methods run on a background (JavaBridge) thread
  - Use Handler(Looper.getMainLooper()).post { onEvent(...) } to post back to main thread
  - Annotate each method with @JavascriptInterface

Methods (matching bridge.js):
  fun onGameOver(winnerId: Int, winnerName: String, turnCount: Int, dharmaScore: Int, captures: Int)
  fun onMoveExecuted(from: String, to: String, pieceType: String, capturedType: String)
  fun onDiceRolled(face: Int, pieceName: String)
  fun onPawnPromoted(square: String)
  fun onPuzzleSolved(puzzleId: String, turnsUsed: Int, hintsUsed: Int)
  fun onLessonStepComplete(lessonId: String, stepIndex: Int, totalSteps: Int)
  fun onRequestPassDevice(nextPlayerName: String)
  fun onGameReady()

FILE 3: WebViewConfig.kt
@Serializable data class GameConfig(
    val mode: String,
    val botDifficulty: Int = 600,
    val puzzleId: String? = null,
    val lessonId: String? = null,
    val lanServerUrl: String? = null,
    val lanRoomId: String? = null,
    val lanPlayerId: String? = null,
    val playerNames: List<String> = listOf("Player 1", "Player 2"),
    val showHints: Boolean = true,
)

FILE 4: GameWebView.kt
Composable function: GameWebView(config: GameConfig, onEvent: (JsBridgeEvent) -> Unit, modifier: Modifier)

Use AndroidView to create and hold a WebView.
WebView settings:
  settings.javaScriptEnabled = true
  settings.allowFileAccess = true            ← needed to load local assets
  settings.domStorageEnabled = true          ← needed for localStorage in JS
  settings.allowFileAccessFromFileURLs = false   ← security: no cross-file access
  settings.allowUniversalAccessFromFileURLs = false  ← security
  settings.loadWithOverviewMode = true
  settings.useWideViewPort = true
  settings.setSupportZoom(false)             ← disable pinch zoom on board
  settings.builtInZoomControls = false
  settings.displayZoomControls = false

Add the JsBridge: webView.addJavascriptInterface(JsBridge(onEvent), "Android")

WebViewClient: override onPageFinished to inject GameConfig and call initMode():
  webView.evaluateJavascript("window.CHATURANGA_CONFIG = ${Json.encodeToString(config)};", null)
  webView.evaluateJavascript("if(typeof initMode === 'function') initMode(window.CHATURANGA_CONFIG);", null)

Load URL: "file:///android_asset/game/index.html"

Use rememberUpdatedState for the config so it doesn't recreate WebView on recomposition.
Use DisposableEffect to call webView.destroy() when the composable leaves composition.
```

---

### PROMPT 8 — Game Screen + Result Screen (use Claude)

```
Create GameScreen and ResultScreen for the Chaturanga Android app.
Package: com.pratyush.chaturanga.ui.screens

Design tokens: Gold=#c9a84c, Gold2=#e8c96a, Dark=#0a0802, Dark2=#14100a,
               Text=#f0e4c8, Muted=#8a7050, Red=#e74c3c, Blue=#60a5fa

FILE 1: GameViewModel.kt
Package: com.pratyush.chaturanga.viewmodel
@HiltViewModel class.
State:
  val gameConfig: StateFlow<GameConfig?>
  val gameEvent: SharedFlow<JsBridgeEvent>  ← emits events from JsBridge
  val passDevicePrompt: StateFlow<String?>  ← non-null when pass-device needed
  
  fun setConfig(config: GameConfig)
  fun onBridgeEvent(event: JsBridgeEvent)   ← called by JsBridge callback

FILE 2: GameScreen.kt
Parameters: config: GameConfig, onGameOver: (GameResult) -> Unit, onBack: () -> Unit
ViewModel: GameViewModel (hiltViewModel())

Layout:
  Box (fillMaxSize, background Dark):
    GameWebView(
      config = config,
      onEvent = { event -> viewModel.onBridgeEvent(event) },
      modifier = Modifier.fillMaxSize()
    )
    
    // Pass-device overlay — shown when passDevicePrompt is non-null
    // Dark semi-transparent overlay with:
    //   ♚ symbol, "Pass to {playerName}" title, "Do not show until ready" subtitle
    //   ChaturangaButton "I am ready" → dismisses overlay, calls JS to resume
    
    // Back button (small, top-left, semi-transparent)
    // Tap → show BackPressHandler dialog "Forfeit this game?"
    
Collect gameEvent in LaunchedEffect:
  when (event) {
    is JsBridgeEvent.GameOver → onGameOver(GameResult(...))
    is JsBridgeEvent.RequestPassDevice → show pass-device overlay
    else → { /* haptic feedback for captures etc handled here */ }
  }

FILE 3: GameResult.kt (model)
Package: com.pratyush.chaturanga.model
data class GameResult(
    val winnerId: Int,
    val winnerName: String,
    val turnCount: Int,
    val dharmaScore: Int,
    val captures: Int,
    val mode: String
)

FILE 4: ResultScreen.kt
Parameters: result: GameResult, onPlayAgain: () -> Unit, onMainMenu: () -> Unit

Layout (Column, centred, scrollable):
  
  TOP SECTION:
    Trophy icon (🏆 or player colour dot based on winnerId)
    "{winnerName} Wins" in Cinzel Bold 28sp Gold2
    "{turnCount} turns · {captures} captures" in Outfit 14sp Muted

  DHARMA SECTION (ParchmentCard):
    "Dharma Verdict" label in 10sp uppercase Muted
    DharmaBar(score = result.dharmaScore, animated = true)
    Dharma score in Cinzel 14sp Gold

  MODE SUMMARY (ParchmentCard):
    Show mode-appropriate summary:
      HOT_SEAT: "Two warriors met on the Ashtāpada..."
      PASS_PLAY: "The device passed between players..."
      VS_BOT: "Drona was {defeated/victorious}..."
    Subtitle in Cormorant Garamond Italic 15sp, Gold at 70% alpha.

  BOTTOM BUTTONS:
    ChaturangaButton "Play Again" → onPlayAgain()
    GhostButton "Main Menu" → onMainMenu()

Animate entrance: entire result card slides up + fades in over 400ms.
```

---

### PROMPT 9 — Puzzle System (use Claude)

```
Create the complete puzzle system for the Chaturanga Android app.
Package: com.pratyush.chaturanga

The app ships with 20 puzzles. Puzzles are stored in assets/game/data/puzzles.json.
Each puzzle has a board position and a tactical goal. Players must find the winning sequence.

FILE 1: model/Puzzle.kt
@Serializable data class Puzzle(
    val id: String,                    // "p01" through "p20"
    val title: String,                 // e.g. "The Ashwa Fork"
    val titleSanskrit: String,         // e.g. "अश्व मुद्र"
    val difficulty: String,            // "beginner" | "intermediate" | "advanced"
    val category: String,              // "fork" | "back_rank" | "promotion" | "endgame" | "combination"
    val description: String,           // Drona's description of the challenge
    val boardState: Map<String, String>, // e.g. { "e4": "0:king", "d6": "1:rook" }
    val currentPlayer: Int,            // 0 or 1 (who moves first)
    val goalDescription: String,       // plain English: "Capture the enemy Raja in 2 moves"
    val hintText: String,              // one hint without giving it away
    val maxMoves: Int = 5              // move limit before puzzle fails
)

FILE 2: data/PuzzleRepository.kt
@Singleton class.
Inject: @ApplicationContext context: Context

  suspend fun getAllPuzzles(): List<Puzzle>
    → reads assets/game/data/puzzles.json, parses with kotlinx.serialization
    → caches result in memory after first load
    
  suspend fun getPuzzleById(id: String): Puzzle?
  
  fun getDifficultyGroups(): Map<String, List<Puzzle>>
    → returns { "beginner": [...], "intermediate": [...], "advanced": [...] }

FILE 3: viewmodel/PuzzleViewModel.kt
@HiltViewModel class.
State:
  val puzzles: StateFlow<List<Puzzle>> (loads on init)
  val selectedDifficulty: StateFlow<String?> (null = all)
  val completedPuzzleIds: StateFlow<Set<String>>  ← from DataStore
  val filteredPuzzles: StateFlow<List<Puzzle>>     ← derived from above two
  
  fun selectDifficulty(difficulty: String?)
  fun markPuzzleSolved(puzzleId: String)

FILE 4: screens/PuzzleMenuScreen.kt
Parameters: onPuzzleSelected: (Puzzle) -> Unit, onBack: () -> Unit
ViewModel: PuzzleViewModel

Layout:
  TOP: Back arrow + "Puzzles" title in Cinzel + total/solved count badge
  
  DIFFICULTY FILTER: Horizontal chip row: "All" | "Beginner" | "Intermediate" | "Advanced"
  Selected chip: Gold background, dark text.
  
  PUZZLE LIST (LazyColumn):
    Each item is a ParchmentCard row:
      - Solved indicator: ✓ in Gold (if completed) or numbered circle (if not)  
      - Title in Cinzel 14sp Gold
      - Sanskrit title in Outfit 11sp Muted italic
      - Category chip (small, colour-coded by category)
      - Difficulty indicator (dots: 1-3 filled Gold dots)
      - On click: onPuzzleSelected(puzzle)
    
  Unsolved puzzles appear before solved ones.

FILE 5: screens/PuzzleGameScreen.kt
Parameters: puzzle: Puzzle, onSolved: (puzzleId: String, turns: Int) -> Unit, onBack: () -> Unit
ViewModel: GameViewModel (hiltViewModel())

Layout (Column):
  HEADER (ParchmentCard, compact):
    Puzzle title + Sanskrit title
    "Goal: {puzzle.goalDescription}" in Outfit 12sp
    Move counter: "Move {current}/{max}"
    Hint button (small, ghost): tap reveals puzzle.hintText in a Snackbar
  
  GameWebView (weight 1f):
    config = GameConfig(
      mode = "puzzle",
      puzzleId = puzzle.id,
      showHints = true
    )
    onEvent → when PuzzleSolved → onSolved(puzzleId, turnsUsed)
    
  BOTTOM status bar: current game status text from JS (via bridge)

Collect PuzzleSolved event → show a success overlay:
  "Solved!" title, turns used, ChaturangaButton "Next Puzzle" or "Back to Puzzles"
```

---

### PROMPT 10 — Lesson System (use Claude)

```
Create the Lesson system for the Chaturanga Android app.
Package: com.pratyush.chaturanga

The app ships with 8 interactive lessons that teach Chaturanga rules step-by-step.
Each lesson has multiple steps shown in a WebView with guided board interaction.

FILE 1: model/Lesson.kt
@Serializable data class Lesson(
    val id: String,          // "l01" through "l08"
    val title: String,
    val titleSanskrit: String,
    val description: String, // Drona introduces the lesson
    val totalSteps: Int,
    val piecesFeatured: List<String>,  // e.g. ["horse", "elephant"]
    val estimatedMinutes: Int
)

Lesson list (hardcoded, 8 lessons):
  l01: "The Pieces" / "योद्धा" — Meet all 5 piece types (5 steps, 3 min)
  l02: "The Dice" / "पाशा" — How Pāśaka dice determines which piece moves (4 steps, 3 min)
  l03: "The Nara" / "नर" — Pawn moves, captures, and promotion (5 steps, 4 min)
  l04: "The Ashwa" / "अश्व" — Horse L-moves (4 steps, 3 min)
  l05: "The Danti" / "दन्ती" — Elephant diagonal jumps (4 steps, 3 min)
  l06: "The Ratha" / "रथ" — Rook slides (4 steps, 3 min)
  l07: "The Raja" / "राज" — King one-step moves, capturing the Raja to win (5 steps, 4 min)
  l08: "Full Game" / "युद्ध" — Play a supervised 4-turn demonstration game (6 steps, 5 min)

FILE 2: data/LessonRepository.kt
@Singleton. Returns the hardcoded list above.
  fun getAllLessons(): List<Lesson>
  fun getLessonById(id: String): Lesson?
  
FILE 3: viewmodel/LessonViewModel.kt
@HiltViewModel class.
State:
  val lessons: StateFlow<List<Lesson>>
  val completedLessonIds: StateFlow<Set<String>>
  val currentLessonProgress: StateFlow<Map<String, Int>>  ← lessonId → stepIndex
  
  fun markLessonComplete(lessonId: String)
  fun saveLessonProgress(lessonId: String, stepIndex: Int)

FILE 4: screens/LessonMenuScreen.kt
Parameters: onLessonSelected: (Lesson) -> Unit, onBack: () -> Unit
ViewModel: LessonViewModel

Layout:
  TOP: Back + "Lessons" title + "{completed}/8" progress in Gold
  
  PROGRESS BAR: thin full-width Gold bar showing overall lesson completion %
  
  LESSON LIST (LazyColumn):
    Each item is a ParchmentCard:
      Left: Lesson number circle (Gold outline if not done, filled Gold if done)
      Centre: Title (Cinzel 14sp) + Sanskrit (Outfit 11sp Muted) + "{n} steps · {m} min" label
      Right: piece symbols for the featured pieces (coloured by player 0 = Gold)
      
    Lessons unlock sequentially: l02 unlocks after l01 is complete, etc.
    Locked lessons show a 🔒 icon and reduced opacity (60%).
    
    Drona introduction quote above the list:
    "The Ashtāpada has no shortcuts. Begin with the first piece and work forward."
    — Cormorant Garamond Italic 14sp, Gold 60% alpha, centred

FILE 5: screens/LessonScreen.kt
Parameters: lesson: Lesson, onComplete: (lessonId: String) -> Unit, onBack: () -> Unit
ViewModel: GameViewModel (hiltViewModel())

Layout (Column):
  HEADER:
    Step progress indicator: "Step {current} of {total}" with filled pip indicators
    Lesson title
    
  GameWebView (weight 1f):
    config = GameConfig(mode = "lesson", lessonId = lesson.id)
    onEvent → LessonStepComplete: update step counter, save progress
    onEvent → GameOver (lesson complete): call onComplete()
    
  BOTTOM: Current step instruction text (populated via LessonStepComplete event's data)

When all steps complete:
  Show completion overlay: lesson title + "Lesson Complete" + next lesson button.
```

---

### PROMPT 11 — LAN Lobby UI Screens (use Claude)

```
Create the LAN Tournament lobby UI screens for Chaturanga Android.
Package: com.pratyush.chaturanga.ui.screens

IMPORTANT: These screens are UI-only. They observe state from LanViewModel.
Do NOT implement any server or WebSocket logic in these files.

Design tokens: Gold=#c9a84c, Gold2=#e8c96a, Dark=#0a0802, Dark2=#14100a,
               Text=#f0e4c8, Muted=#8a7050, Border=Color(0x2EC9A84C)

FILE 1: model/LanRoom.kt
data class LanRoom(
    val roomId: String,
    val name: String,
    val players: List<String>,  // player names
    val maxPlayers: Int = 2,
    val status: RoomStatus
)
enum class RoomStatus { WAITING, READY, IN_GAME, DONE }

FILE 2: viewmodel/LanViewModel.kt (stub — developer will fill logic)
@HiltViewModel class.
State:
  val isHosting: StateFlow<Boolean>
  val isConnected: StateFlow<Boolean>
  val localIpAddress: StateFlow<String?>
  val qrCodeBitmap: StateFlow<android.graphics.Bitmap?>
  val rooms: StateFlow<List<LanRoom>>
  val currentRoom: StateFlow<LanRoom?>
  val playerName: StateFlow<String>
  val connectionError: StateFlow<String?>

  fun startHosting()          // called by developer — starts LanServerService
  fun stopHosting()           // stops LanServerService
  fun connectToHost(url: String)  // called after QR scan
  fun setPlayerName(name: String)
  fun createRoom(name: String)
  fun joinRoom(roomId: String)
  fun leaveRoom()
  fun readyUp()

FILE 3: screens/LanLobbyScreen.kt
Parameters: onHost: () -> Unit, onJoin: () -> Unit, onBack: () -> Unit

Layout (centred column):
  🏟 icon 48sp, "Tournament" title Cinzel 24sp Gold2
  "Host a local WiFi tournament or join one in progress" subtitle Outfit 14sp Muted
  
  ParchmentCard (Host option):
    "🎯 Host Tournament"
    subtitle: "Create rooms and invite up to 16 players"
    "Your device becomes the server"
    → ChaturangaButton "Host" → onHost()
    
  ParchmentCard (Join option):
    "📱 Join Tournament"
    subtitle: "Scan the host's QR code to connect"
    → ChaturangaButton "Join" → onJoin()
    
  GoldDivider
  Small note: "Both Android and browser players can join the same tournament"
  in Outfit 11sp Muted italic, centred

FILE 4: screens/HostLobbyScreen.kt
Parameters: onRoomStarted: (roomId: String) -> Unit, onBack: () -> Unit
ViewModel: LanViewModel

Layout (Column):
  TOP BAR: "Hosting Tournament" title + green dot indicator
           Local IP shown: "192.168.x.x" in Outfit 12sp Muted
  
  QR CODE SECTION (ParchmentCard, centred):
    "Scan to join this tournament" label Outfit 12sp Muted
    QrCodeDisplay(bitmap = qrBitmap, size = 200dp)  ← QrCodeDisplay component
    "Or open {ipAddress}:8080 in any browser" in 11sp Muted

  CREATE ROOM SECTION:
    OutlinedTextField for room name (gold border, dark fill)
    ChaturangaButton "Create Room" → viewModel.createRoom(name)

  ROOMS LIST (LazyColumn):
    Header: "Active Rooms ({count})"
    Each room (ParchmentCard):
      Room name (Cinzel 14sp Gold) + status chip (WAITING=gold, IN_GAME=red, DONE=grey)
      Players: row of PlayerChip components
      If room is READY: ChaturangaButton "Start Match" → onRoomStarted(roomId)
    
  BOTTOM: GhostButton "Stop Hosting" → viewModel.stopHosting() + onBack()

FILE 5: screens/JoinLobbyScreen.kt
Parameters: onRoomJoined: (roomId: String) -> Unit, onBack: () -> Unit
ViewModel: LanViewModel

Layout (Column):
  "Join Tournament" title
  
  PLAYER NAME INPUT (shown first):
    OutlinedTextField "Your warrior name" → viewModel.setPlayerName()
  
  QR SCAN SECTION (ParchmentCard):
    "Scan the host's QR code"
    QrScannerView(
      onQrScanned = { url -> viewModel.connectToHost(url) },
      modifier = Modifier.fillMaxWidth().aspectRatio(1f)
    )
  
  MANUAL ENTRY (GoldDivider + text "or enter manually"):
    OutlinedTextField for IP address "192.168.x.x"
    GhostButton "Connect"
  
  CONNECTION STATE:
    When isConnected: show rooms list with LanRoom cards + "Join" buttons
    When connectionError non-null: show error text in red
    When connecting: CircularProgressIndicator in Gold

FILE 6: screens/RoomScreen.kt
Parameters: roomId: String, isHost: Boolean, onMatchStarted: (roomId: String) -> Unit, onBack: () -> Unit
ViewModel: LanViewModel

Layout (centred column):
  Room name in Cinzel 20sp Gold2 (from currentRoom)
  
  PLAYERS LIST (up to 2 for 2-player rooms):
    Each player: PlayerChip (large variant) + "Ready" / "Waiting" badge
    
  If isHost:
    ChaturangaButton "Start Match" (enabled only when all players are ready)
    
  If not isHost:
    ChaturangaButton "Ready Up" → viewModel.readyUp()
    Status: "Waiting for host to start..." (pulsing dots animation)
    
  "Waiting in {roomName}" subtitle, GoldDivider
  GhostButton "Leave Room" → viewModel.leaveRoom() + onBack()

  When match starts (observe currentRoom.status == IN_GAME):
    Auto-navigate: onMatchStarted(roomId)
```

---

### PROMPT 12 — QR Code + Network Utils (use Gemini 2.5 Pro)

```
Create QR code generation, scanning, and network utility code for Chaturanga Android.
minSdk: 28 (Android 9). Package: com.pratyush.chaturanga.

FILE 1: utils/QrUtils.kt
Dependencies available: com.google.zxing:core:3.5.3 (NO zxing-android-embedded, just core)

  fun generateQrBitmap(content: String, sizePx: Int = 512): android.graphics.Bitmap
    - Use ZXing BarcodeEncoder (com.google.zxing.qrcode.QRCodeWriter)
    - Encode content as QR_CODE format at sizePx × sizePx
    - Colour: dark modules = 0xFF1A0E00 (matches app dark background), 
              light modules = 0xFFC9A84C (gold — matches the app aesthetic)
    - Return as Bitmap.Config.ARGB_8888
    - Must be safe to call from a coroutine (no main thread required)

FILE 2: ui/components/QrCodeDisplay.kt
Composable: QrCodeDisplay(bitmap: Bitmap?, size: Dp = 200.dp, modifier: Modifier = Modifier)
  - If bitmap is null: show a pulsing Box placeholder (gold border, dark fill) with "Generating..." text
  - If bitmap is non-null: Image(bitmap.asImageBitmap(), contentScale = ContentScale.Fit)
  - Wrap in a ParchmentCard or Box with 8dp padding and gold border
  
FILE 3: ui/components/QrScannerView.kt
Composable: QrScannerView(onQrScanned: (String) -> Unit, modifier: Modifier = Modifier)
Use CameraX (camerax-core, camerax-camera2, camerax-lifecycle, camerax-view) and
ML Kit barcode scanning (com.google.mlkit:barcode-scanning 17.3.0).

  - Request CAMERA permission using rememberLauncherForActivityResult before showing preview
  - If permission denied: show a ParchmentCard with "Camera permission needed" + settings link
  - If permission granted: AndroidView { PreviewView } with ImageAnalysis for ML Kit
  - ML Kit BarcodeScanner with FORMAT_QR_CODE only
  - Once a QR is decoded: call onQrScanned(rawValue) ONCE (use a flag to prevent multiple calls)
  - Show a gold animated scan-line overlay on top of the preview (just a horizontal 2dp line
    animating top-to-bottom with InfiniteTransition)
  - After successful scan: brief green flash overlay + vibration feedback

FILE 4: utils/NetworkUtils.kt
  fun getLocalWifiIpAddress(context: Context): String?
    - Use WifiManager system service
    - Get dhcpInfo.ipAddress, convert int to dotted IP string
    - Return null if not connected to WiFi
    - Handles IPv4 only (sufficient for LAN play)
    
  fun isOnWifi(context: Context): Boolean
    - Check ConnectivityManager for TRANSPORT_WIFI
```

---

### PROMPT 13 — DataStore + Settings Screen (use Claude)

```
Create the DataStore preferences system and Settings screen for Chaturanga Android.
Package: com.pratyush.chaturanga

FILE 1: data/PreferencesDataStore.kt
@Singleton class, inject @ApplicationContext context: Context.
Use androidx.datastore:datastore-preferences.

Keys and defaults:
  PLAYER_1_NAME: String = "Player 1"
  PLAYER_2_NAME: String = "Player 2"
  BOT_DIFFICULTY: Int = 600          (400 / 600 / 900)
  HAPTIC_ENABLED: Boolean = true
  SHOW_HINTS: Boolean = true
  COMPLETED_PUZZLES: String = ""     (comma-separated puzzle IDs)
  COMPLETED_LESSONS: String = ""     (comma-separated lesson IDs)
  LESSON_PROGRESS: String = "{}"     (JSON: lessonId → stepIndex)

Expose:
  val preferences: Flow<ChaturangaPreferences>  ← data class combining all above
  
  suspend fun updatePlayerName(playerIndex: Int, name: String)
  suspend fun updateBotDifficulty(elo: Int)
  suspend fun updateHapticEnabled(enabled: Boolean)
  suspend fun updateShowHints(enabled: Boolean)
  suspend fun markPuzzleCompleted(puzzleId: String)
  suspend fun markLessonCompleted(lessonId: String)
  suspend fun saveLessonProgress(lessonId: String, stepIndex: Int)
  suspend fun getLessonProgress(lessonId: String): Int

FILE 2: model/ChaturangaPreferences.kt
data class ChaturangaPreferences(
    val player1Name: String = "Player 1",
    val player2Name: String = "Player 2",
    val botDifficulty: Int = 600,
    val hapticEnabled: Boolean = true,
    val showHints: Boolean = true,
    val completedPuzzleIds: Set<String> = emptySet(),
    val completedLessonIds: Set<String> = emptySet(),
    val lessonProgress: Map<String, Int> = emptyMap()
)

FILE 3: screens/SettingsScreen.kt
Parameters: onBack: () -> Unit
ViewModel: inject a SettingsViewModel that wraps PreferencesDataStore

Design: all settings in a scrollable Column. Each setting row is a ParchmentCard.

SECTION — Players:
  "Player 1 Name" OutlinedTextField (gold border) — updates on done/focus lost
  "Player 2 Name" OutlinedTextField

SECTION — Gameplay:
  "Bot Difficulty" — same 3-segment selector as ModeSelectScreen
    (Shishya 400 / Kshatriya 600 / Drona 900)
  "Show Move Hints" — Compose Switch styled with Gold thumb and track

SECTION — Device:
  "Haptic Feedback" — Switch

SECTION — Progress:
  "Puzzles Solved: {n}/20" (read-only)
  "Lessons Complete: {n}/8" (read-only)
  GhostButton "Reset All Progress" — shows confirmation AlertDialog before clearing

SECTION — About:
  "Chaturanga v1.0" in Outfit 12sp Muted
  "Based on the ancient Ashtāpada board game" italic Cormorant 13sp Gold 50% alpha

BOTTOM: GhostButton "← Back"
```

---

## PART 10 — OPEN QUESTIONS BEFORE CODING STARTS

These need your decision before the developer starts on the LAN server files.

**Q1 — Player count per room:** The architecture above supports 2 players per game room
(standard Chaturanga). Do you want to support 4-player Chaturanga rooms in v1 or only
2-player rooms with a tournament bracket of up to 16 players across 8 rooms?

**Q2 — Bot AI source:** The web `ai.js` has an ELO-based evaluator. Should `vsbot.js`
use this exact algorithm (copy from web repo), or do you want a cleaner implementation?
This matters for how bridge.js should call it.

**Q3 — Puzzle content:** The `puzzles.json` needs 20 actual tactical positions written
in Chaturanga board notation. Do you have these, or should we generate them as a separate
deliverable?

**Q4 — Deep link scheme:** The QR code uses `chaturanga://join?...` as a deep link.
This requires an `<intent-filter>` in the Manifest with the `chaturanga://` scheme.
Confirm the scheme name — or use HTTPS with a domain you own for better Android
compatibility (App Links require domain ownership verification).

**Q5 — Font licensing:** Cinzel (SIL OFL), Cormorant Garamond (SIL OFL), and Outfit
(SIL OFL) are all open licensed. Download the woff2 files from Google Fonts and place
them in `assets/game/fonts/` before building. Confirm this is done.

**Q6 — Minimum Android version for LAN:** `FOREGROUND_SERVICE_CONNECTED_DEVICE`
permission is required on Android 14+ (API 34+) for network-connected foreground
services. Your minSdk is 28, so the developer must add a conditional permission
declaration. Confirm the developer knows this.

---

## APPENDIX — Files That Need Modification in the Web Repo

Before the Android app can load the web files, these changes must be made to the
files from `chaturanga-v1.0.5.2/game/`:

| Change | File | Reason |
|--------|------|--------|
| Remove Google Fonts `<link>` tag | All HTML files | No CDN in offline WebView |
| Add `<link rel="stylesheet" href="fonts/fonts.css">` | index.html | Self-hosted fonts |
| Add `<script src="engine/bridge.js">` before mode scripts | index.html | Android bridge |
| Add `<link rel="stylesheet" href="css/android.css">` | index.html | Mobile layout fixes |
| Change `--sq: 52px` → `--sq: 44px` | android.css (new) | Smaller screens |
| Add `touch-action: none` to `.sq` | android.css (new) | Prevent scroll during moves |
| Replace `onclick=` with event listeners | game JS files | WebView JS bridge compat |
| Add `window.ChaturangaBridge.*` calls at end of `executeMove()` | board.js | Bridge events |
| Add `window.ChaturangaBridge.gameReady()` at end of `startGame()` | all mode files | Bridge events |
| Extract `initMode(config)` as the entry function | index.html | Called by Android after load |

---

*Blueprint version: 1.0 | App version target: Android v1.0.0 | May 2026*
```
