# Sprint 3 — App Implementation and Definition

## Table of Contents
1. [Team Organization](#1-team-organization)
2. [Sprint 3 Business Questions (New)](#2-sprint-3-business-questions-new)
3. [Implemented Features List (Sprint 2 + Sprint 3)](#3-implemented-features-list-sprint-2--sprint-3)
4. [Eventual Connectivity Strategy](#4-eventual-connectivity-strategy)
5. [Concurrency / Multi-threading Strategy](#5-concurrency--multi-threading-strategy)
6. [Local Storage Strategy](#6-local-storage-strategy)
7. [Caching Strategy](#7-caching-strategy)
8. [Ethics Video](#8-ethics-video)

---

## 1. Team Organization

https://github.com/orgs/Grupo32-ISIS3510/projects/1

### 1.1 Subgroups by Platform

- **Kotlin/Android:** Gabriela, Jeronimo, Juan
- **Flutter/Android:** Jesed, Miguel, Felipe

### 1.2 Mirror Pairs (Cross-platform parity)

| Pair | Kotlin | Flutter |
|---|---|---|
| Pair A | Juan | Jesed |
| Pair B | Gabriela | Miguel |
| Pair C | Jeronimo | Felipe |

### 1.3 Work Distribution Rule

Each mirror pair implements the same 2 BQs in both platforms to keep feature parity and simplify Viva Voce defense.

---

## 2. Sprint 3 Business Questions (New)

> **Important:** All BQs below are different from Sprint 2 BQs.

### 2.1 Sprint 2 BQs (for traceability, not repeated)

- T1.1, T1.2, T2.1, T2.3, T3.1, T5.1

### 2.2 Sprint 3 BQs

| BQ ID | Business Question | Type | Pair | Kotlin Owner | Flutter Owner | Status |
|---|---|---|---|---|---|---|
| T2.2 | How much money has the user saved this month by consuming food before expiration? | T2 | Pair A | Juan | Jesed | DONE |
| T4.2 | Which food products or categories show the highest consumption frequency and repurchase rate across users? | T3 | Pair A | Juan | Jesed | DONE |
| T3.2 | What is the distribution of recipe recommendation impact on waste reduction by recipe type/category? | T3 | Pair B | Gabriela | Miguel | DONE |
| T4.1 | What behavioral patterns distinguish Passive vs Proactive users? | T4 | Pair B | Gabriela | Miguel | DONE |
| T3.3 | How does OCR expiration-date recognition accuracy vary by product category? | T3 | Pair C | Jeronimo | Felipe | Done|
| T3.5 | What is the abandonment rate distribution across food logging screens? | T3 | Pair C | Jeronimo | Felipe | Done|


---

## 3. Implemented Features List (Sprint 2 + Sprint 3)

### 3.1 Sprint 2 Features (Baseline)

| Feature | Kotlin | Flutter |
|---|---|---|
| **Authentication** | Done. Email/password login and registration via `LoginViewModel` and `LoginDataSource`. Token persisted in `SessionManager` (SharedPreferences) with a 55-minute TTL. `AuthInterceptor` injects the Bearer token on every protected request. | Done. Email/password login and registration via `AuthProvider` and `AuthServiceImpl`. Token persisted in `FlutterSecureStorage` (Keystore on Android, Keychain on iOS) under the `auth_token` key. `ApiClient.setToken()` injects the Bearer token on every protected request via the `Authorization` header. Logout clears the token and resets the `ApiClient` state. |
| **Sensor feature** | Done. Camera-based OCR receipt scanner (`ReceiptScanner.kt`) using ML Kit Text Recognition. Extracts product names, prices, and expiry dates, then auto-categorizes items into 10 food categories. GPS/location sensor used in `WeatherViewModel` via Google Play Services `fusedLocationClient`. | Done. Camera-based OCR receipt scanner (ReceiptScannerService — Facade pattern) using ML Kit Text Recognition via google_mlkit_text_recognition. Extracts product names, prices, and expiry dates through ReceiptParserService with regex-based parsing, then auto-categorizes items into 10 food categories. GPS/location sensor used in AddItemScreen via geolocator package for context-aware item tagging. Weather data fetched via WeatherCacheService with 1-hour TTL in SharedPreferences.|
| **Type 2 feature** | Done. Savings analytics dashboard (`HomeViewModel` + `SavingsAnalyticsResponse`) queries `GET /analytics/savings` for monthly `saved_cop` and `wasted_cop` amounts, displayed on the home screen with cached results. | Done. The `InventoryItem` data model directly maps the `daysRemaining` integer from the API response and utilizes convenience getters (such as `isExpiringSoon`, `isExpired`, and `totalValue`) to quickly evaluate item status and cost. To manage this data, the `InventoryProvider` fetches items nearing expiration via a dedicated API endpoint and supplies the results to the `DashboardScreen`. The UI then leverages this state to render a "Comer Primero" (Eat First) section, where users can filter inventory using category-based `ChoiceChips` and visually track the expiration urgency of each item through a `LinearProgressIndicator` Also, there is an initial implementation of Monthly Savings, but these section is not fetching from backend.|
| **Context-aware feature** | Done. `WeatherService` fetches real-time temperature and humidity from OpenWeatherMap API using the device's current GPS coordinates, then provides per-category storage recommendations (e.g., "Alta humedad (75%) -> guarda en lugar seco o nevera"). Results are cached for 24 hours to avoid redundant API calls. | Done. Flutter uses `WeatherService` together with the device location flow (`LocationService` / location permission handling) to fetch real-time weather data such as temperature and humidity from OpenWeatherMap. That context is then used by the context-aware recommendation layer, including `ContextAwareService`,`WeatherCacheService`, and `StorageRecommendationEngine`, to generate per-category storage advice for inventory items, such as recommending dry storage, refrigeration, or avoiding high humidity. Weather results are cached to reduce repeated API calls and keep the feature responsive. |
| **Smart feature** | Done. `ShelfLifePredictor`: rule-based shelf-life estimator covering 10 food categories across 3 storage types (refrigerado, congelado, ambiente). Calculates remaining shelf-life percentage and applies per-category safety margins (e.g., meat/fish: 0 days, canned goods: 30 days). | Smart Recipes (Strategy pattern): recipe suggestion engine that matches user inventory ingredients against a backend recipe database. Implements 3 interchangeable sorting strategies at runtime: by ingredient match count, by shortest prep time, and by expiry urgency (composite score). Only shows recipes with at least 1 matching ingredient. Uses cache-then-network for offline-first responsiveness.|
| **External service integration** | Done. OpenWeatherMap REST API for weather and humidity data. Firebase Cloud Messaging (FCM) for push notifications; `SecondServingMessagingService` registers the device token at `POST /notifications/token`. ML Kit for on-device OCR processing. | Done. Flutter integrates external services needed by the app experience: OpenWeatherMap through `WeatherService` for weather and humidity data, Firebase Cloud Messaging through `PushNotificationsService` and `NotificationsApiService` for push notifications and device-token sync, and ML Kit through `ReceiptScannerService` for OCR-based receipt processing. These integrations allow the app to combine backend communication, notifications, weather context, and on-device text recognition inside the Flutter workflow. |


### 3.2 Sprint 3 Improvements / New Implementations

| Feature | Kotlin | Flutter | Notes |
|---|---|---|---|
| Eventual connectivity coverage for all flows | Done. Local-first InventoryRepository reads Room first and only hits the network when the cache is stale (TTL 24 h) or forceRefresh is requested; on network failure it transparently returns cached data so the UI never goes blank. ExpirationCheckWorker (CoroutineWorker) returns Result.retry() on any exception so WorkManager applies exponential backoff automatically. New in Sprint 3: NetworkMonitor is a singleton built on ConnectivityManager.registerNetworkCallback (the API recommended by Conectivity 2.0 for Android N+, since the legacy BroadcastReceiver with CONNECTIVITY_ACTION is ignored when declared in the manifest), exposing a StateFlow of isOnline. A reusable OfflineBanner Composable is mounted on top of HomeScreen and InventoryScreen and uses AnimatedVisibility so the layout doesn't jump when connectivity changes. AnalyticsRepository posts notification_received and notification_opened events fire-and-forget against POST /analytics/events from a dedicated CoroutineScope with SupervisorJob and Dispatchers.IO; failures are logged silently and never block the UI. Permission ACCESS_NETWORK_STATE was added to AndroidManifest.xml; without it the network callbacks never fire. Durable Room queue plus Result.retry sync worker for telemetry is documented as planned next-iteration work in section 4. | The application implements a robust "eventual connectivity" architecture to ensure seamless offline functionality and resilient authentication. A singleton `ConnectivityService` monitors the network state, triggering a `ConnectivityProvider` to synchronize queued SQLite operations and batch-send telemetry upon reconnection, while the UI provides real-time feedback via an offline banner. Core features operate independently of the network: OCR processing runs entirely on-device via ML Kit, recipes utilize a cache-then-network strategy, and inventory actions return immediate sync statuses. Authentication is optimized through an optimistic UI approach, where the user session is instantly hydrated from `FlutterSecureStorage` and revalidated in the background, allowing direct app access without an internet connection. Furthermore, the system intelligently distinguishes between network errors (preserving the session) and 401 unauthorized responses (triggering a hard logout and wiping the SQLite cache), while utilizing an in-memory token cache to minimize expensive secure storage reads. | |
| New BQ implementation (6 total) | Done. T2.2 and T3.4 owned by Juan (Pair A); T3.2 and T4.1 by Gabriela (Pair B); T3.3 and T3.5 by Jeronimo (Pair C). Pair B implementation: T3.2 shows hand-drawn horizontal box plots, one per food category, displaying min, Q1, median, Q3 and max of monthly value_lost_cop observations from GET /analytics/waste; the box is drawn with Compose Canvas primitives (no chart library) and quantiles use linear interpolation in BoxPlotStats. Caveat: the backend aggregates by food category, not by recipe category as the BQ asks; closing that gap requires CQRS from recipe_interactions and inventory_events, planned for the next iteration. T4.1 shows a cluster diagram with three circular nodes (Passive, Neutral, Proactive) where the user's current cluster is highlighted; the Kotlin client only consumes GET /analytics/segment and the formula (proactive if open_rate ≥ 0.6 and recipes_cooked ≥ 3; passive if open_rate < 0.2 and recipes_cooked == 0) is computed server-side. Three logging hooks feed the formula: ExpirationNotifier and SecondServingMessagingService post notification_received after local and FCM notifications respectively, and MainActivity.onCreate posts notification_opened when the launching intent carries a notification extra. Recipe interactions are also logged via POST /recipes/{id}/interact (action viewed on detail open, cooked on cook button), which is what populates recipe_interactions for the formula. Both BQs are answered from the per-user perspective inside the app. The cross-cohort reading (e.g., what fraction of all users are Proactive, or how waste distributes across the entire user base) would require admin-level endpoints aggregating across users; those are not exposed by the AWS backend and are documented as planned work. | Done. T2.2 AddItemScreen captures unit_price (optional decimal input, validated ≥ 0). Marking an item as consumed (product_detail_context_page.dart → _handleConsume() → InventoryProvider.consumeItem) triggers AnalyticsProvider.loadMonthlySavings() automatically via the onInventoryMutated callback wired in main.dart. The dashboard reads "Ahorrado este mes" from the dedicated backend endpoint GET /analytics/savings?month=M&year=Y (Bearer token) and renders savings.savedCop in DashboardScreen._buildStatsCard, T3.4 Backend was adjust to respond this BQ; T3.2 and T4.1 by Miguel (Pair B); T3.3 and T3.5 by Felipe (Pair C). | |
| Concurrency strategy integrated | Done. Coroutines (`viewModelScope`, `Dispatchers.IO`, `Flow`, `StateFlow`) and `CoroutineWorker` via WorkManager. | Done. Concurrency strategy integrated with `async/await`, `Future.wait()`, and `unawaited()`: `AuthProvider` caches the token and revalidates in the background, `InventoryProvider` triggers dashboard refreshes without blocking the UI, `DashboardScreen` parallelizes dashboard loads, long lists use `ListView.builder` / `SliverList.builder`, and SQLite operations run as `Future`s with transactions to avoid jank on the main isolate.
 | |
| Local storage strategy integrated | Done. Room database (`FoodItemEntity` / `FoodItemDao`) and SharedPreferences for session, analytics cache, weather cache, and notification deduplication. | Done. SQLite via sqflite (AppDatabase Singleton / LocalInventoryService DAO) for structured inventory data and offline queue (pending_operations table). SharedPreferences for telemetry events, recipe cache, and weather cache. flutter_secure_storage (AES on Android, Keychain on iOS) for JWT token in AuthProvider. cached_network_image for recipe image disk cache.| |
| Caching strategy integrated | Done. Three-layer TTL cache: in-memory `StateFlow` -> `SavingsCache` (24 h) -> network. | Done. Context-aware weather cache uses `WeatherCacheService` / `WeatherSyncCacheService` with a 1-hour TTL before requesting fresh weather data. | |

---

## 4. Eventual Connectivity Strategy

> Required by Sprint 3 points 2 and 6.

### 4.1 Scenarios Managed — Kotlin/Android

- Offline while browsing or reading inventory items
- Network failure during savings analytics load on the home screen
- Network failure during user segment load (BQ T4.1 screen)
- Network failure during waste analytics load (BQ T3.2 screen)
- Network failure when creating a new inventory item (manual entry or OCR)
- Network failure when marking an item as consumed or discarded (PATCH /inventory/{id}/consume or /discard)
- Network failure when fetching recipe suggestions or recipe detail
- Network failure when posting `notification_received` / `notification_opened` events to the backend
- Temporary network loss during the background daily expiration check
- Live connectivity changes (airplane mode toggled while the app is in the foreground) detected via `ConnectivityManager.registerNetworkCallback`
- Reconnection with automatic re-sync triggered by the next user action

### 4.2 Strategy Design — Kotlin/Android

- **Local-first reads:** `InventoryRepository.getInventory()` always queries the local Room database first. A network call is issued only when the local cache is stale (older than 24 hours) or when `forceRefresh = true` is explicitly passed. If the network call fails, the cached Room data is returned transparently to the UI, so the user never sees an empty screen.

- **Write-through on connectivity:** `createInventoryItem()`, `consumeInventoryItem()` and `discardInventoryItem()` call the backend first, then persist the result to Room and call `SavingsCache.invalidate()` because `saved_cop` / `wasted_cop` change with every consume/discard. If the backend is unreachable the exception is caught and an `Error` UiState is emitted, allowing the user to retry manually.

- **Live connectivity awareness:** `data/NetworkMonitor.kt` is a singleton built on `ConnectivityManager.registerNetworkCallback`. The course document `Conectivity 2.0.pdf` recommends this API over the legacy `BroadcastReceiver` with `CONNECTIVITY_ACTION`, which Android N+ ignores when registered in the manifest. The monitor exposes a `StateFlow<Boolean> isOnline` collected by the UI via `collectAsStateWithLifecycle()`. Required permission: `ACCESS_NETWORK_STATE` (declared in `AndroidManifest.xml`).

- **Reusable offline banner:** `ui/components/OfflineBanner.kt` is mounted at the top of `HomeScreen` and `InventoryScreen`. It uses `AnimatedVisibility` with `expandVertically` / `shrinkVertically` so the layout doesn't jump when connectivity changes. Spanish copy: *"Sin conexión — algunos datos pueden no estar al día."*

- **Fire-and-forget event logging:** `data/AnalyticsRepository.kt` posts `notification_received` and `notification_opened` events to `POST /analytics/events` from a dedicated `CoroutineScope(SupervisorJob() + Dispatchers.IO)`. If the request fails the error is logged via `android.util.Log` and the user is never blocked. This is the *minimum-viable* offline strategy for telemetry; the durable Room queue + `Result.retry()` sync worker is documented as planned work for the next iteration.

- **Retry policy via WorkManager:** `ExpirationCheckWorker` (a `CoroutineWorker`) returns `Result.retry()` on any exception. WorkManager applies exponential backoff automatically and re-schedules the task once connectivity is restored.

- **Conflict resolution — Last-Write-Wins:** On a successful network sync, `InventoryRepository` executes an atomic `dao.deleteAllItems()` followed by `dao.insertAllItems(remote)` inside a Room transaction. This ensures the local state always mirrors the authoritative backend state.

- **User feedback states:** `InventoryUiState`, `HomeUiState`, `RecipesUiState`, `UserSegmentUiState`, `RecipeImpactUiState` and `ItemActionState` are sealed classes with `Loading`, `Success` and `Error` variants. The error branch distinguishes network-specific causes (`UnknownHostException`, `SocketTimeoutException`, `ConnectException`) from general exceptions and surfaces user-friendly Spanish messages (`InventoryViewModel.getUserFriendlyMessage`).

### 4.3 Behavior per Scenario

| Scenario | Expected App Behavior | Kotlin Evidence |
|---|---|---|
| Offline — read inventory | Last cached items are shown from Room; no empty screen, no crash | `InventoryRepository.getInventory()` returns `localItems` inside the `catch` block; `FoodItemDao.getAllItems()` returns `Flow<List<FoodItemEntity>>` |
| Offline — create item | Error UiState is emitted; user is prompted to retry | `InventoryViewModel` catches the network exception inside `viewModelScope.launch`; `addItemState` is set to `Error(message)` |
| Offline — consume / discard | Action is rejected with a friendly error dialog; the item stays in inventory | `InventoryViewModel.consumeItem` / `discardItem` set `_actionState` to `Error(message)`; `ItemDetailScreen` shows the error in an `AlertDialog` |
| Offline — recipe suggestions | `RecipeRepository` returns `Result.Error`; the screen shows an error state with retry | `RecipeRepository.getRecommendedRecipes()` wraps the call in try/catch and surfaces the exception message |
| Network failure on user segment (T4.1) | Screen shows error state with retry; the home teaser card is still tappable | `UserSegmentViewModel.loadSegment()` sets `_uiState` to `Error(message)` |
| Network failure on waste analytics (T3.2) | Screen shows error state with retry | `RecipeImpactViewModel.loadImpact()` sets `_uiState` to `Error(message)` |
| Network failure on analytics events | Logged silently to logcat; UI is never blocked | `AnalyticsRepository.logEvent()` catches exceptions inside `externalScope.launch` and only calls `Log.w(TAG, ...)` |
| Network failure on analytics | Home screen shows the last valid cached savings data | `HomeViewModel` checks `SavingsCache.isValid()` before any network call; stale cache is still served if the request fails |
| Background expiration check fails | Worker retries automatically with exponential backoff | `ExpirationCheckWorker.doWork()` returns `Result.retry()` in the `catch` block; worker is registered with `ExistingPeriodicWorkPolicy.KEEP` |
| Airplane mode toggled in foreground | Red banner appears within ~1 second; disappears automatically when connectivity returns | `NetworkMonitor.callback.onLost` / `onAvailable` recomputes `_isOnline`; `OfflineBanner` collects the `StateFlow` with `collectAsStateWithLifecycle()` |
| Reconnect | Next user action triggers a fresh fetch; banner disappears | `forceRefresh = true` path in `InventoryRepository`; `OfflineBanner` re-hides automatically when `isOnline` flips back to `true` |
| Permanent failure | Error state is displayed with a descriptive message; no crash | `InventoryViewModel.getUserFriendlyMessage()` traverses the exception cause chain and converts it to a readable string |

## 4.1 Scenarios Managed - Flutter

- Offline while browsing or loading recipe suggestions
- Offline while browsing inventory items on the home screen
- Network failure when saving scanned items from OCR (camera receipt scan)
- Network failure when manually creating an inventory item
- Network failure when recording telemetry events (scan, expiry accuracy, screen analytics)
- Offline while loading context-aware product storage recommendations
- Network, GPS, or Open-Meteo failure while fetching real-time weather for context-aware recommendations
- Firebase/FCM unavailable while obtaining or refreshing the device push token
- Backend unavailable while registering the device token or updating push notification preferences
- Notification tap received before the app route listener is attached
- Reconnection with automatic re-sync triggered by `ConnectivityProvider`, `ContextAwareService`, and push sync retry triggers

## 4.2 Strategy Design - Flutter

- **Local-first reads:** `InventoryProvider.loadItems()` always queries local SQLite via `LocalInventoryService` first. `RecipeProvider.loadSuggestions()` reads from `LocalRecipeCacheService` (SharedPreferences) first. `ContextAwareService.loadContextAwareState()` reads from `WeatherCacheService.readValidSnapshot()` (SharedPreferences) first. A network call is issued immediately after; if it succeeds, the local store/cache and UI are updated. If it fails, the UI keeps showing cached data - the user never sees an empty screen when cache exists.

- **Write-through on connectivity:** `InventoryProvider.addItem()` calls the backend first, then persists the returned object to SQLite via `LocalInventoryService.upsertItem()`. If the backend is unreachable, the operation is enqueued in the `pending_operations` table (SQLite) and the UI shows an orange snackbar: "Guardado localmente - se sincronizara cuando haya conexion". Returns `'synced'` or `'queued'` so the UI can distinguish both cases.

- **Context-aware cache and fallback:** `ContextAwareService.loadContextAwareState()` uses cached weather snapshots for personalized storage tips. If GPS, network, or Open-Meteo fails, it calls `WeatherSyncCacheService.markPending()` and then falls back to `WeatherCacheService.readAnySnapshot()`. If stale weather exists, recommendations remain personalized and the state is marked `isStale`; if no weather exists, `StorageRecommendationEngine.buildForWeather(null)` returns neutral conservation advice instead of blocking the screen.

- **External service integration - weather:** `WeatherService.fetchCurrentWeather()` calls `api.open-meteo.com/v1/forecast` with GPS latitude/longitude and requests `temperature_2m` plus `relative_humidity_2m`. Non-2xx responses or incomplete payloads throw `WeatherException`, so `ContextAwareService` can persist pending sync state and continue with cached or fallback recommendations.

- **External service integration - push notifications:** `PushNotificationsService.syncTokenIfPossible()` obtains the Firebase Cloud Messaging token with an 8-second timeout. `_registerTokenIfPossible()` then calls `NotificationsApiService.registerDevice()` and `NotificationsApiService.updatePreferences()` against the backend. If Firebase, auth, or backend fails, `PushSyncCacheService.markPending(token, error: ...)` persists the token, pending timestamp, and last error in SharedPreferences.

- **Retry policy via connectivity and app lifecycle triggers:** `ConnectivityService` (Singleton, `connectivity_plus`) emits a `Stream<bool>` on every network change. `ConnectivityProvider` listens to this stream; on any offline->online transition, it automatically executes `syncPendingOperations()` (FIFO replay from SQLite), `flushToBackend()` on all telemetry services, and `loadItems()` to refresh with backend data. `ContextAwareService` listens to `Connectivity.onConnectivityChanged` and runs `retryPendingSync()` when the device comes online. `PushNotificationsService` retries pending token registration during app startup, after authentication via `AuthProvider(onAuthenticated: _syncPushTokenAfterAuth)`, on FCM token refresh, and after foreground push reception.

- **Conflict resolution - Last-Write-Wins:** On a successful network sync, `InventoryProvider` executes `upsertAll(response.items)` on the local SQLite database, replacing stale local data with the authoritative backend state. Context-aware weather uses the newest successful `WeatherSnapshot` saved by `WeatherCacheService.saveSnapshot()`. Push notification registration is idempotent: the latest FCM token stored in `PushSyncCacheService` is replayed and then marked `synced`.

- **User feedback states:** `ConnectivityProvider` exposes `isOnline` and `isSyncing` to the UI. `_OfflineBanner` in `HomeScreen` shows a grey bar ("Sin conexion - los cambios se guardaran localmente") when offline, an orange bar with spinner ("Reconectado - sincronizando cambios...") when syncing, and disappears when online. `ScannedItemsReviewScreen` and `AddItemScreen` show context-aware snackbar messages distinguishing synced vs. queued items. `ProductDetailContextPage` shows context-aware recommendation messages such as cached weather, stale weather, or fallback conservation advice, and subscribes to `ContextAwareService.onSyncStatusChanged` to reload when weather sync becomes `synced`. `PushNotificationsService` exposes `onNotificationTap` and `consumePendingTapRoute()` so notification taps still navigate through `GoRouter` even if the tap arrives before listeners are attached.

## 4.3 Behavior per Scenario

| Scenario | Expected App Behavior | Flutter Evidence |
|---|---|---|
| Offline - read inventory | Last cached items are shown from SQLite; no empty screen, no crash | `InventoryProvider.loadItems()` reads from `LocalInventoryService.getAllItems()` inside the first `try` block; if network fails, `_items` retains local data |
| Offline - read recipes | Last cached suggestions shown from SharedPreferences; only recipes with `inventoryMatches > 0` displayed | `RecipeProvider.loadSuggestions()` reads from `LocalRecipeCacheService.getCachedSuggestions()` first; filters by `inventoryMatches > 0` |
| Offline - save scanned items (OCR) | Items enqueued locally; orange snackbar informs user | `InventoryProvider.addItem()` catches network exception, calls `LocalInventoryService.enqueuePendingOperation()`, returns `'queued'`; `ScannedItemsReviewScreen` shows "guardados localmente - se sincronizaran con conexion" |
| Offline - create item manually | Item enqueued locally; orange snackbar informs user | `AddItemScreen._save()` checks return value `'queued'` and shows orange SnackBar: "Guardado localmente - se sincronizara cuando haya conexion" |
| Offline - telemetry recording | Events saved to SharedPreferences, backend push fails silently | `ScanTelemetryService._saveLocally()`, `ExpiryTelemetryService._saveLocally()`, `ScreenAnalyticsService._saveLocally()` always persist first; `_tryPushToBackend()` catches exceptions silently |
| Offline - context-aware recommendations with fresh cache | Product detail shows cached weather-based storage recommendation; no empty state | `ContextAwareService.loadContextAwareState()` calls `WeatherCacheService.readValidSnapshot()` first and returns `fromCache: true`, `isStale: false` |
| Offline - context-aware recommendations with stale cache | Product detail remains usable, shows stale weather recommendations, and informs that it will update when connection returns | Catch block calls `WeatherSyncCacheService.markPending()`, then `WeatherCacheService.readAnySnapshot()` and returns `fromCache: true`, `isStale: true` |
| Offline - context-aware recommendations without cache | Product detail shows neutral conservation advice instead of crashing | `StorageRecommendationEngine.buildForWeather(null)` returns standard recommendations and `ContextAwareState` sets `usingFallback: true` |
| Weather API or GPS failure | Error is converted into pending sync and cache/fallback behavior | `WeatherService.fetchCurrentWeather()` throws `WeatherException` on non-2xx or incomplete Open-Meteo responses; `LocationService.getCurrentPosition()` throws `LocationException` on disabled/denied location; `ContextAwareService` catches both and calls `WeatherSyncCacheService.markPending()` |
| Firebase/FCM unavailable | App continues running; pending token sync is retried later | `PushNotificationsService.syncTokenIfPossible()` catches `getToken()` failures and calls `retryPendingSync()` |
| Backend unavailable while registering push token | FCM token is persisted locally with pending status and error details | `_registerTokenIfPossible()` catches backend errors and calls `PushSyncCacheService.markPending(token, error: error.toString())` |
| User logs in after push sync failed | Pending token registration is retried once the auth token exists | `AuthProvider(onAuthenticated: _syncPushTokenAfterAuth)` calls `PushNotificationsService.syncTokenIfPossible()` |
| FCM token refresh while app is active | New token is registered if possible; otherwise it is queued for retry | `FirebaseMessaging.onTokenRefresh.listen()` calls `_registerTokenIfPossible(token)` |
| Foreground push received with pending sync | App shows local notification and uses the network event to drain pending push registration | `FirebaseMessaging.onMessage.listen()` calls `LocalNotificationsService.showForegroundPushNotification()` and `unawaited(retryPendingSync())` |
| Notification tap before route listener is ready | Route is stored and consumed later so navigation is not lost | `_emitTapRoute()` stores `_pendingTapRoute`; `main.dart` calls `consumePendingTapRoute()` and routes with `_router.go(route)` |
| Reconnect | Automatic sync: pending CRUD replayed, telemetry flushed, inventory refreshed, context-aware weather refreshed, pending push registration retried | `ConnectivityProvider._syncAll()` calls `syncPendingOperations()`, then `Future.wait([flushPendingToBackend(), flushToBackend(), flushToBackend()])`, then `loadItems()`; `ContextAwareService.retryPendingSync()` refreshes weather; `PushNotificationsService.retryPendingSync()` replays pending FCM token |
| Permanent failure | Cached data remains visible; error message only if no cache exists | `RecipeProvider`: `_error` is set only `if (_suggestions.isEmpty)`; `InventoryProvider`: `_error` set only `if (_items.isEmpty)`; `ContextAwareService` returns stale weather or neutral fallback when live context fails |

---

## 5. Concurrency / Multi-threading Strategy

> Required: at least 1 strategy per mobile app.

### 5.1 Kotlin/Android

- **Strategy:** Kotlin Coroutines with structured concurrency (`viewModelScope`, `Dispatchers.IO`, `Dispatchers.Main`) combined with WorkManager `CoroutineWorker` for durable background tasks.

- **Where applied:**

| Component | Coroutine usage |
|---|---|
| `InventoryViewModel` | `viewModelScope.launch` wraps all repository calls (load, create, update, delete, search). `MutableStateFlow` + `asStateFlow()` exposes reactive UI state collected on the Main dispatcher. |
| `HomeViewModel` | `viewModelScope.launch` for savings analytics load. Three-branch cache decision runs on `Dispatchers.IO`. |
| `WeatherViewModel` | `kotlinx.coroutines.tasks.await()` suspends on the Play Services `fusedLocationClient` Task without blocking the main thread. |
| `InventoryRepository` | All public functions are `suspend` or return `Flow<T>`. `withContext(Dispatchers.IO)` is used for every network and disk I/O call. |
| `WeatherService` | `withContext(Dispatchers.IO)` isolates the OpenWeatherMap HTTP call from the caller's dispatcher. |
| `ReceiptScanner` | `suspend fun scanReceipt()` uses `kotlinx.coroutines.tasks.await()` on the ML Kit `InputImage` processing task. |
| `ExpirationCheckWorker` | Extends `CoroutineWorker`; `doWork()` is a `suspend` function executed off the main thread by WorkManager. |
| `AnalyticsRepository` | Owns its own `CoroutineScope(SupervisorJob() + Dispatchers.IO)`. `SupervisorJob` ensures that a failure logging one event does not cancel the scope or prevent later events from being posted. Each `logEvent()` call uses `externalScope.launch { ... }` and catches all exceptions internally so failures never propagate up to the UI. |
| `SecondServingApp` | Application-level `CoroutineScope(SupervisorJob() + Dispatchers.IO)` for startup tasks such as FCM token registration. Scope is cancelled in `onTerminate()`. |

- **Why needed:** Android enforces strict mode on the main thread and throws `NetworkOnMainThreadException` for any network or disk I/O performed on it. Structured concurrency also guarantees that all coroutines launched inside `viewModelScope` are cancelled automatically when the ViewModel is cleared, preventing memory leaks and dangling callbacks.

- **Result:** The UI thread is never blocked. All screens remain interactive during data loads and network requests. WorkManager ensures the daily expiration check survives process death and network interruptions without any manual scheduling logic.

### 5.2 Flutter / Dart

- **Strategy:** Single-isolate event loop con `async/await` + `Futures` para no-bloqueo cooperativo, `unawaited()` para fire-and-forget, `ChangeNotifier` (`Provider`) como capa reactiva sobre Futures, y virtualización de listas (`ListView.builder` / `SliverList.builder`) para diferir construcción de widgets fuera del frame.

- **Where applied:**

| Component | Async/concurrency usage |
|---|---|
| `AuthProvider` | Token cacheado en memoria (`_token`) tras primera lectura desde `FlutterSecureStorage` — evita tocar Keystore/Keychain (operación nativa bloqueante) en cada request. `checkAuth()` autentica desde cache y dispara `unawaited(_refreshUserInBackground())` para revalidar contra `getMe()` sin bloquear la UI. |
| `InventoryProvider` | Constructor acepta `Future<void> Function()? onInventoryMutated`; helper `_fireMutationHook()` lo invoca con `unawaited()` tras `consumeItem`/`discardItem` exitosos — el dashboard se refresca en background sin esperar. |
| `DashboardScreen` | `Future.wait([loadDashboard, loadMonthlySavings, loadExpiringItems, loadSuggestions])` paraleliza las 4 cargas en pull-to-refresh en lugar de encadenarlas con `await` secuencial. |
| `InventoryScreen` / `RecipesScreen` | `ListView.builder` y `SliverList.builder` virtualizan listas largas — los `ItemTile` se construyen sólo cuando entran al viewport, evitando jank al renderizar 500+ items. |
| `DashboardScreen` (cap defensivo) | Solicita máximo `_expiringDaysWindow` items "por vencer" en el endpoint en lugar de pedir todo el inventario y filtrar en cliente — reduce trabajo en el main isolate y tráfico de red. |
| `main.dart` | Inicializaciones costosas (`initializeDateFormatting`, `LocalNotificationsService.initialize`, `ConnectivityService.initialize`, `InventoryLocalDb.initialize`) se hacen `await` en `main()` antes de `runApp`, pero Firebase + push se difieren con `unawaited(_initializeFirebaseAndPush())` para no retrasar el primer frame. |
| `PushNotificationsService` | `syncTokenIfPossible()` se invoca con `unawaited()` desde el callback `onAuthenticated` del `AuthProvider` — el login no espera al registro de FCM. |
| `CachedInventoryService` | Operaciones SQLite (`db.replaceAll`, `db.upsert`, `db.deleteById`) son await-ables; `replaceAll` envuelve el batch en `db.transaction((txn) => ...)` para que la escritura masiva se procese atómicamente sin bloquear lecturas concurrentes. |

- **Why needed:** Flutter corre todo el código Dart de la app en un único isolate (el main isolate) que también drivea el render loop a 60–120 fps. Cualquier `await` libera el event loop para procesar frames, gestos e input pendientes; en cambio, trabajo síncrono largo (parsing JSON masivo, lecturas a Keystore, construcción eager de cientos de widgets) bloquea el frame y produce jank visible. No existe equivalente nativo a `Dispatchers.IO` — la disciplina es (1) envolver toda I/O en `Futures` del SDK que ya despachan al runtime nativo fuera del isolate, (2) usar `unawaited()` para tareas cuyo resultado no bloquea la UI, y (3) virtualizar todo lo que sea perezosamente construible.

- **Result:** El main isolate nunca se queda pegado en I/O. El login no espera a FCM, el consumo de un item no espera al refresco del dashboard, el pull-to-refresh corre 4 endpoints en paralelo y las listas largas hacen scroll fluido. La cache en memoria del token elimina ~10–50 ms de latencia nativa por cada request autenticado.

### 5.3 Evidence

- Kotlin: `viewModelScope.launch` in `HomeViewModel`, `InventoryViewModel`, `WeatherViewModel`; `CoroutineWorker.doWork()` in `ExpirationCheckWorker`; `kotlinx.coroutines.tasks.await()` in `ReceiptScanner` and `WeatherViewModel`; `withContext(Dispatchers.IO)` in `InventoryRepository` and `WeatherService`.
- Flutter: `_token` memory cache, `unawaited(_refreshUserInBackground())`, and `unawaited(_notifyAuthenticated())` in `AuthProvider`; `unawaited(hook())` in `InventoryProvider._fireMutationHook()`; `Future.wait([...])` and `_expiringDaysWindow` in `DashboardScreen`; `ListView.builder` / `SliverList.builder` in `InventoryScreen` and `RecipesScreen`; `unawaited(_initializeFirebaseAndPush())` and `unawaited(_connectivityService.dispose())` in `main.dart`; `unawaited(analytics.loadMonthlySavings())` in `product_detail_context_page.dart`; `db.transaction((txn) => ...)` and `batch.commit(noResult: true)` in `InventoryLocalDb.replaceAll()`.

---

## 6. Local Storage Strategy

> Required: at least 1 strategy per mobile app.

### 6.1 Kotlin/Android

- **Storage tech:** Room (SQLite ORM) for structured inventory data. SharedPreferences for lightweight key-value persistence covering session management, analytics caching, weather caching, and notification deduplication.

- **Stored entities:**

| Store | Technology | Contents |
|---|---|---|
| `second_serving_database` | Room | `FoodItemEntity`: id, name, category, quantity, purchaseDate, expiryDate, barcode, storageRecommendation, originalShelfLifeDays, createdAt, updatedAt |
| `user_session` | SharedPreferences | access_token, full_name, email, user_id, token_saved_at_ms |
| `savings_analytics_cache` | SharedPreferences | saved_cop, wasted_cop, period, cached_month, cached_year, cached_at_ms |
| `weather_cache` | SharedPreferences | cache_data (full JSON response), cache_time |
| `expiration_notifier_prefs` | SharedPreferences | notified_keys (StringSet for daily per-item deduplication) |

- **Persistence policy:**
  - Room data persists across app restarts and process death. It is the single source of truth for inventory state.
  - `FoodItemDao` exposes `Flow<List<FoodItemEntity>>` for all reactive read queries, so the UI updates automatically on any database change.
  - One-shot queries (e.g., `getExpiringSoonItemsOnce()`) use `Flow.first()` to collect a single emission without keeping the flow active inside the WorkManager context.
  - Available query filters: by category, by expiry status (fresh / expiring soon within 3 days / expired), and full-text search by name or barcode.
  - SharedPreferences entries carry explicit TTL timestamps that are validated at read time. Stale entries are ignored and overwritten on the next successful network response.

- **Sync integration:**
  - `InventoryRepository` keeps Room and the backend in sync by executing an atomic `deleteAllItems()` + `insertItems()` sequence on every successful network response.
  - Every inventory mutation (update, delete) calls `SavingsCache.invalidate()`, which sets `cached_at_ms = 0` and forces the next home-screen visit to re-fetch analytics from the backend.
  - `SessionManager.isSessionValid()` rejects API calls carrying expired tokens before they reach the network layer, forcing re-authentication.

### 6.2 Flutter/Android

- **Storage tech:** SQLite via `sqflite` (equivalent to Room on Android) for structured inventory data. `SharedPreferences` for lightweight key-value persistence covering telemetry events, weather caching, and notification deduplication. `flutter_secure_storage` (AES on Android, Keychain on iOS) for sensitive session tokens.
- **Stored entities:** 

| Store | Technology | Contents |
|-------|-----------|----------|
| `second_serving_database` | SQLite (`sqflite`) | `InventoryItem`: id, name, category, quantity, unit, unit_price, purchase_date, expiry_date, status, days_remaining, notes, created_at, synced |
| `pending_operations` | SQLite (`sqflite`) | id, operation, table_name, item_id, payload (JSON), created_at |
| `telemetry.scan_events` | SharedPreferences | List of JSON-encoded `ScanEvent`: timestamp, success, failure_reason, products_detected, duration_ms |
| `telemetry.expiry_accuracy` | SharedPreferences | List of JSON-encoded `ExpiryAccuracyEvent`: timestamp, category, ocr_detected_date, ocr_date, user_confirmed_date, accurate |
| `telemetry.screen_events` | SharedPreferences | List of JSON-encoded `ScreenEvent`: timestamp, screen_name, event_type, exit_reason, dwell_time_ms |
| `contextAware.weatherSnapshot` | SharedPreferences | cache_data (full JSON `WeatherSnapshot`), fetchedAt (TTL = 1 hour) |
| `auth_token` | flutter_secure_storage | JWT access_token (AES-encrypted on Android, Keychain on iOS) |

- **Persistence policy:** 
    - SQLite data persists across app restarts and process death. It is the single source of truth for inventory state on the Flutter client.
    - `LocalInventoryService` exposes query methods filtered by status (`active`), expiry date range, and individual item lookup by ID.
    - Available query filters: by expiry status (expiring within N days), by active status, and by item ID.
    - SharedPreferences entries for telemetry are append-only lists that are flushed to the backend via `flushToBackend()` / `flushPendingToBackend()` methods.
    - `WeatherCacheService` validates entries at read time against a 1-hour TTL (`_validFor = Duration(hours: 1)`). Stale entries are ignored and overwritten on the next successful network response.
    - All SharedPreferences writes use async operations internally (equivalent to `apply()` on Android), ensuring the main thread is never blocked.


- **Sync integration:** 
    - `InventoryProvider` keeps SQLite and the backend in sync by executing `upsertAll(response.items)` on every successful network response, replacing stale local data with fresh server data.
  - When a write operation (create, update, consume, discard, delete) fails due to network unavailability, it is enqueued in the `pending_operations` table with its full payload.
    - `syncPendingOperations()` iterates the queue in FIFO order, replaying each operation against the backend and removing it from the queue on success.
    - Every telemetry service (`ScanTelemetryService`, `ExpiryTelemetryService`, `ScreenAnalyticsService`) follows the same pattern: save locally first, attempt backend push, and expose a `flushToBackend()` method for batch retry.
    - `RecipeServiceWithFallback` implements "Network falling back to cache" — attempts the real backend first; on failure or empty response, falls back to mock data, ensuring the UI never shows blank content.

### 6.3 Evidence

- Kotlin Room schema: `AppDatabase.kt` (`@Database(entities = [FoodItemEntity::class], version = 1)`); `FoodItemDao.kt` with 8 query types and full CRUD operations.
- Kotlin SharedPreferences: keys and TTL logic verified in `SessionManager.kt`, `SavingsCache.kt`, `WeatherService.kt`, and `ExpirationNotifier.kt`.
- Flutter local DB snapshots/screenshots: 


- Flutter SQLite schema: `AppDatabase` (`lib/core/storage/app_database.dart`) with `openDatabase()`, version 1, two tables (`inventory_items` with 13 columns + 2 indexes, `pending_operations` with 5 columns).
- Flutter SQLite DAO: `LocalInventoryService` (`lib/features/inventory/services/local_inventory_service.dart`) with full CRUD operations, batch upsert, expiring items query, and offline queue management.
- Flutter SharedPreferences: keys and TTL logic verified in `ScanTelemetryService`, `ExpiryTelemetryService`, `ScreenAnalyticsService`, and `WeatherCacheService`.
- Flutter secure storage: token persistence in `AuthProvider` via `flutter_secure_storage`.
- Flutter InventoryProvider: "Cache then network" strategy implemented in `loadItems()` and `loadExpiringItems()` (`lib/features/inventory/providers/inventory_provider.dart`).


---

## 7. Caching Strategy

> Required: at least 1 strategy per mobile app.

### 7.1 Kotlin/Android

- **Cache targets:** Savings analytics (home dashboard), inventory list, weather and storage recommendations, authentication session token, expiration notification deduplication.

- **Policy:** TTL-based (Time-To-Live) with manual invalidation on write mutations. Three cache layers ordered by access cost:

| Layer | Store | TTL | Invalidation trigger |
|---|---|---|---|
| L1 — In-memory | `StateFlow` inside ViewModel | ViewModel lifetime | ViewModel cleared when screen is left |
| L2 — Persistent analytics | `SavingsCache` (SharedPreferences) | 24 hours | Any inventory mutation (update or delete) |
| L2 — Persistent weather | `WeatherService` (SharedPreferences) | 24 hours | TTL expiry only |
| L2 — Persistent inventory | Room `FoodItemEntity` | 24 hours (freshness check) | `forceRefresh = true` or TTL expiry |
| L2 — Auth token | `SessionManager` (SharedPreferences) | 55 minutes | Explicit logout or `clearSession()` |
| L3 — Network | Retrofit backend | N/A (source of truth) | Fetched only when all L2 layers are stale |

- **Cache decision logic in `HomeViewModel`:**
  1. If `_uiState` already holds a `Success` value **and** `SavingsCache.isValid()` returns true: return immediately with no network call and no loading spinner.
  2. If `_uiState` is empty **but** `SavingsCache.isValid()` returns true: populate the UI from the persistent cache instantly with no loading spinner.
  3. If the cache is expired, invalid, or `forceRefresh = true`: show the loading spinner, call `GET /analytics/savings`, and store the result in `SavingsCache`.

- **Cache decision logic in `InventoryRepository`:**
  - `FoodItemDao.getLatestUpdateTimestamp()` is compared against a 24-hour freshness window.
  - If the local data is fresh, the Room `Flow` is returned directly without a network call.
  - On a successful network response, an atomic `deleteAllItems()` + `insertItems()` replaces the local data.
  - On network failure, the existing Room `Flow` is returned as a fallback so the UI always has data to display.

- **Invalidation triggers:**
  - `InventoryRepository.updateInventoryItem()` and `deleteInventoryItem()` both call `SavingsCache.invalidate()` (sets `cached_at_ms = 0`), ensuring that the next home-screen visit re-fetches fresh analytics.
  - Weather cache is invalidated by TTL only, since weather data changes slowly enough that a 24-hour window is acceptable.
  - Monetary values in `SavingsCache` are stored as `String` rather than `Float` to avoid floating-point precision loss on COP currency amounts.

- **Impact:** The home screen loads instantly on repeat visits without any network round-trip. The inventory list is visible immediately from Room while a background refresh runs silently. A weather recommendation is served from disk in under 1 ms compared to approximately 300–800 ms for a live API call.

### 7.2 Flutter/Android

- **Cache target:** Context-aware weather snapshot and storage recommendation inputs: temperature, humidity, GPS coordinates, and `fetchedAt`, stored through `WeatherCacheService`.

  - **Policy:** TTL-based cache using `SharedPreferences`. `WeatherCacheService.readValidSnapshot()` returns cached weather only if it is less than **1 hour** old; otherwise, `ContextAwareService`
  requests fresh weather through `LocationService` + `WeatherService`.

  | Layer | Store | TTL | Invalidation trigger |
  |---|---|---|---|
  | L1 — In-memory UI state | `ContextAwareState` inside `ProductDetailContextPage` | Screen lifetime | Cleared when the page is disposed |
  | L2 — Persistent weather | `WeatherCacheService` (`SharedPreferences`, key `contextAware.weatherSnapshot`) | 1 hour | TTL expiry only |
  | L2 — Sync status | `WeatherSyncCacheService` (`SharedPreferences`) | Until next sync state update | `markSynced()`, `markPending()`, or `clear()` |
  | L3 — Network | `WeatherService` via Open-Meteo API | N/A | Used when no valid cached snapshot exists |

  - **Cache decision logic in `ContextAwareService`:**
    1. If `WeatherCacheService.readValidSnapshot()` returns a fresh snapshot, build recommendations immediately from cache.
    2. If cache is missing or expired, get GPS location through `LocationService`, fetch weather through `WeatherService`, save it with `saveSnapshot()`, and mark sync as completed.
    3. If network/location fails, call `WeatherSyncCacheService.markPending()` and fall back to `readAnySnapshot()` if any stale weather exists.
    4. When connectivity returns, `retryPendingSync()` refreshes the pending weather sync automatically.

  - **Invalidation triggers:** Weather cache is invalidated by TTL only. Sync metadata is updated when a fetch succeeds, fails, or is manually cleared.

  - **Impact:** Product detail recommendations load faster on repeat visits because recent weather is served from local storage. If the user is offline, the app can still show the last available
  weather-based recommendation instead of failing completely.

### 7.3 Evidence

- Kotlin: `SavingsCache.kt` (TTL logic, `isValid()`, `invalidate()`); `HomeViewModel.kt` (three-branch cache decision); `InventoryRepository.kt` (local-first with `getLatestUpdateTimestamp()` freshness check); `WeatherService.kt` (`getCachedWeatherIfFresh()`); `SessionManager.kt` (55-minute token TTL).
- Flutter: `WeatherCacheService` (`readValidSnapshot()`, `saveSnapshot()`, 1-hour TTL); `WeatherSyncCacheService` (`markSynced()`, `markPending()`, `clear()`); `ContextAwareService` (cache-first
  decision, stale fallback, connectivity retry); `ProductDetailContextPage` (`ContextAwareState` in-memory UI state); `WeatherService` (network weather fetch); `StorageRecommendationEngine` (weather-
  based storage advice).


## 8. Ethics video
https://youtu.be/Fjvwf3wUcHo