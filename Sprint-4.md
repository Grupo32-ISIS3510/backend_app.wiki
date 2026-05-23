# Sprint 4 — App Implementation and Definition

## Table of Contents
1. [Team Organization](#1-team-organization)
2. [Sprint 4 Business Questions (New)](#2-sprint-4-business-questions-new)
3. [Implemented Features List (Sprint 2 + Sprint 3 + Sprint 4)](#3-implemented-features-list)
4. [Eventual Connectivity Strategy](#4-eventual-connectivity-strategy)
5. [Concurrency / Multi-threading Strategy](#5-concurrency--multi-threading-strategy)
6. [Local Storage Strategy](#6-local-storage-strategy)
7. [Caching Strategy](#7-caching-strategy)
8. [Micro-optimization](#8-micro-optimization)
9. [Ethics video](#9-ethics-video)
10. [Value Proposition](#10-value-proposition)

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

Each mirror pair implements the same BQ on both platforms to keep feature parity
and simplify Viva Voce defense.

---

## 2. Sprint 4 Business Questions (New)

> **Important:** All BQs below are different from Sprint 2 and Sprint 3 BQs.

### 2.1 Sprint 2 + Sprint 3 BQs (for traceability, not repeated)

Sprint 2: T1.1, T1.2, T2.1, T2.3, T3.1, T5.1  
Sprint 3: T2.2, T4.2 (Pair A) · T3.2, T4.1 · T3.6(Pair B) · T3.3, T3.5 (Pair C)

### 2.2 Sprint 4 BQs

| BQ ID | Business Question | Type | Pair | Kotlin Owner | Flutter Owner |
|---|---|---|---|---|---|
| T2.4 | What has been the monthly trend of value saved vs. value lost by the user over the last 3 months, and which food categories represent the greatest waste reduction opportunity? | T2 | Pair A | Juan | Jesed |
| T3.4 | What is the distribution of response times (in minutes/hours) to expiration alerts among users who take action? | T3 | Pair A | Juan | Jesed |
| T3.6 | How are the categories/main ingredients of the recipes that users mark as favorites distributed? | T3 | Pair B | Gabriela | Miguel |
| T3.1 | How is the weekly usage frequency distributed across different app features among active users? | T3 | Pair C | Jeronimo | Felipe | 

---

### 2.3 BQ Justifications

#### T2.4 — New Question (Sprint 4 addition to T2 type)

**Full question:** *"What has been the monthly trend of value saved vs. value lost
by the user over the last 3 months, and which food categories represent the greatest
waste reduction opportunity?"*

**Type:** T2 — Direct user experience improvement

**Why this is a T2 question:**  
T2 questions focus on improving the daily experience of individual users through
personalized, actionable data visible inside the app. T2.2 (Sprint 3) answered
*"how much did I save this month?"* as a single scalar. T2.4 extends that with
a temporal trend (last 3 months) and a category breakdown. Both serve the same
user motivation goal: reinforcing financial awareness and behavioral change.

**Why it was not in Sprint 1:**  
Sprint 1's T2 enumeration captured the most atomic form of each question within
scope constraints. The Sprint 1 solution description (1.2) explicitly states
*"monthly waste trends"* and *"types of food most frequently discarded"* as
platform features, but they were not broken out as a standalone BQ because the
temporal/category decomposition was considered implementation detail of T2.2
at that stage. Sprint 4 formalizes this dimension as a separate, measurable BQ.

**Why it is not a duplicate of T2.2:**  
T2.2 answers: scalar amount saved in the current calendar month.  
T2.4 answers: directional trend over 3 months + which categories drive the loss.  
These are complementary: T2.2 is a snapshot, T2.4 is a trend with root-cause analysis.

**Data source:** `GET /analytics/waste?months=3` (value_lost_cop grouped by month
and food category) + `GET /analytics/savings?month=M&year=Y` per month.

**Answered by:** SavingsDetailScreen (Kotlin) / equivalent screen (Flutter).

---

#### T3.4 — From Sprint 1 (first implementation in Sprint 4)

**Full question:** *"What is the distribution of response times (in minutes/hours)
to expiration alerts among users who take action?"*

**Type:** T3 — Features analysis

**Status in previous sprints:** Defined in Sprint 1, not implemented in Sprint 2
or Sprint 3. The backend started logging the required events (notification_received,
notification_opened, consumed, discarded) in Sprint 3.

**Why T3:** T3 questions analyze the *distribution* of a behavioral or performance
metric to inform a product decision. T3.4 produces a histogram of user response
times that directly informs *when* notifications should be sent (e.g., earlier
for categories where users take > 24h to act).

**Data source:** `GET /api/v1/analytics/alert-response-times?days=30`
(delta between notification_received/opened event and the subsequent consumed/discarded
inventory event, per user, grouped into time buckets).

**Answered by:** AlertResponseTimeCard in the web Dashboard.

---

#### T3.6 — New in Sprint 4

**Full question:** *"How are the categories / main ingredients of the recipes
that users mark as favorites distributed?"*

**Type:** T3 — Features analysis

**Status in previous sprints:** Introduced in Sprint 4 together with the new
*Favorite Recipes* feature. Not defined or implemented in Sprint 2 or Sprint 3 —
there was no "favorite" signal before this sprint, so the data did not exist.
Event collection (a row per favorited recipe, with its category and saved_at
timestamp) begins in Sprint 4.

**Why T3:** T3 questions analyze the *distribution* of a behavioral metric to
inform a product decision. T3.6 produces a per-category breakdown (a small
histogram) of the recipes users explicitly save, a direct signal of user
preference. It informs which recipe categories the recommendation engine should
prioritize — distinct from T2.3 (system-recommended recipes), T3.2 (waste-reduction
impact) and T5.2 (recipe-to-consumption conversion), because it measures *explicit
intent*, not algorithmic output or consumption.

**Data source**: Computed fully on-device from the local `favorite_recipes` table (no backend endpoint). The aggregation `SELECT category, COUNT(*) AS total FROM favorite_recipes GROUP BY category ORDER BY total DESC` runs in `FavoritesLocalDb.categoryDistribution()` (Flutter / sqflite) and is available via `FavoriteRecipeDao.categoryDistribution()` (Kotlin / Room, with an index `idx_fav_category` for the GROUP BY). On Kotlin the aggregation actually shown on screen is computed client-side from the favorites list with `state.favorites.groupingBy { it.category }.eachCount()` wrapped in `remember(state.favorites)` so it only recomputes when the favorites list changes (see micro-optimization 8). Because it reads only local storage, the question is answerable offline on both platforms.

**Answered by**: The `_BqInsightCard` widget inside `FavoritesScreen` (Flutter, Android & iOS) and the `CategoryDistributionChart` composable inside the Favoritos chip-tab of `RecipeScreen` (Kotlin/Android). Both render the dominant category plus a per-category horizontal bar chart with counts and percentages.


---

#### T3.1 — New in Sprint 4

**Full question:** *"How frequently do users interact with each of the app's main features during a typical week, and how is that usage distributed across the user base?"*

**Type:** T3 — Features analysis

**Status in previous sprints:** Introduced in Sprint 3 together with the new *Smart Shopping List* feature and the broader feature-set the app now exposes (Inventory, Receipt Scan, Recipes, Shopping List, Analytics, Notifications). Not defined or implemented in Sprint 2 — there was no per-feature usage signal before this sprint, so the data did not exist. Event collection (one row per feature interaction, with its `feature` id and `timestamp`) begins in Sprint 3.

**Why T3:** T3 questions analyze the *distribution* of a behavioral metric to inform a product decision. T3.1 produces a per-feature weekly histogram of how many distinct users invoke each feature and how concentrated that usage is (the `1 / 2-5 / 6-10 / 11+` buckets), a direct signal of feature adoption and engagement. It informs which features deserve more investment or onboarding effort — distinct from T3.3 (OCR expiration-date recognition accuracy, which measures *quality* of a single feature) and T3.5 (abandonment-rate distribution, which measures *churn*), because T3.1 measures *active engagement intensity* per feature, not output quality nor user retention.

**Data source:** Events are produced on-device by `FeatureUsageTelemetryService.recordFeatureUse(featureId)` at the entry point of each feature (`inventory`, `scan_receipt`, `recipes`, `shopping_list`, `analytics`, `notifications` — see `FeatureIds`). Each event is persisted locally in `SharedPreferences` under the key `telemetry.feature_usage` and pushed opportunistically to the backend endpoint `POST /api/v1/telemetry/feature-events` (single) or `/feature-events/batch` (flushed by `ConnectivityProvider` on reconnect). The backend stores them in the `feature_usage_events` table and aggregates them with `get_feature_usage_stats()`, which groups by `(user_id, feature)` over the current week and bucketizes the per-user counts into `1`, `2-5`, `6-10`, `11+`. Because every event is also kept locally, the question is partially answerable offline through `getLocalCountsLastDays(days: 7)`.

**Answered by:** The `FeatureUsageCard` widget inside the dashboard project (`Dashboard_Mov`), rendering for each tracked feature: total uses in the week, number of active users, average uses per user, and a horizontal bar chart with the distribution of users across the four usage-frequency buckets.

---

## 3. Implemented Features List

### 3.1 Sprint 2 Features (Baseline)
Feature | Kotlin | Flutter
-- | -- | --
Authentication | Done. Email/password login and registration via LoginViewModel and LoginDataSource. Token persisted in SessionManager (SharedPreferences) with a 55-minute TTL. AuthInterceptor injects the Bearer token on every protected request. | Done. Email/password login and registration via AuthProvider and AuthServiceImpl. Token persisted in FlutterSecureStorage (Keystore on Android, Keychain on iOS) under the auth_token key. ApiClient.setToken() injects the Bearer token on every protected request via the Authorization header. Logout clears the token and resets the ApiClient state.
Sensor feature | Done. Camera-based OCR receipt scanner (ReceiptScanner.kt)  using ML Kit Text Recognition. Extracts product names, prices, and  expiry dates, then auto-categorizes items into 10 food categories.  GPS/location sensor used in WeatherViewModel via Google Play Services fusedLocationClient. | Done. Camera-based OCR receipt scanner (ReceiptScannerService —  Facade pattern) using ML Kit Text Recognition via  google_mlkit_text_recognition. Extracts product names, prices, and  expiry dates through ReceiptParserService with regex-based parsing, then  auto-categorizes items into 10 food categories. GPS/location sensor  used in AddItemScreen via geolocator package for context-aware item  tagging. Weather data fetched via WeatherCacheService with 1-hour TTL in  SharedPreferences.
Type 2 feature | Done. Savings analytics dashboard (HomeViewModel + SavingsAnalyticsResponse) queries GET /analytics/savings for monthly saved_cop and wasted_cop amounts, displayed on the home screen with cached results. | Done. The InventoryItem data model directly maps the daysRemaining integer from the API response and utilizes convenience getters (such as isExpiringSoon, isExpired, and totalValue) to quickly evaluate item status and cost. To manage this data, the InventoryProvider fetches items nearing expiration via a dedicated API endpoint and supplies the results to the DashboardScreen.  The UI then leverages this state to render a "Comer Primero" (Eat  First) section, where users can filter inventory using category-based ChoiceChips and visually track the expiration urgency of each item through a LinearProgressIndicator Also, there is an initial implementation of Monthly Savings, but these section is not fetching from backend.
Context-aware feature | Done. WeatherService fetches real-time temperature and  humidity from OpenWeatherMap API using the device's current GPS  coordinates, then provides per-category storage recommendations (e.g.,  "Alta humedad (75%) -> guarda en lugar seco o nevera"). Results are  cached for 24 hours to avoid redundant API calls. | Done. Flutter uses WeatherService together with the device location flow (LocationService  / location permission handling) to fetch real-time weather data such as  temperature and humidity from OpenWeatherMap. That context is then used  by the context-aware recommendation layer, including ContextAwareService,WeatherCacheService, and StorageRecommendationEngine,  to generate per-category storage advice for inventory items, such as  recommending dry storage, refrigeration, or avoiding high humidity.  Weather results are cached to reduce repeated API calls and keep the  feature responsive.
Smart feature | Done. ShelfLifePredictor: rule-based shelf-life  estimator covering 10 food categories across 3 storage types  (refrigerado, congelado, ambiente). Calculates remaining shelf-life  percentage and applies per-category safety margins (e.g., meat/fish: 0  days, canned goods: 30 days). | Smart Recipes (Strategy pattern): recipe suggestion engine that  matches user inventory ingredients against a backend recipe database.  Implements 3 interchangeable sorting strategies at runtime: by  ingredient match count, by shortest prep time, and by expiry urgency  (composite score). Only shows recipes with at least 1 matching  ingredient. Uses cache-then-network for offline-first responsiveness.
External service integration | Done. OpenWeatherMap REST API for weather and humidity data. Firebase Cloud Messaging (FCM) for push notifications; SecondServingMessagingService registers the device token at POST /notifications/token. ML Kit for on-device OCR processing. | Done. Flutter integrates external services needed by the app experience: OpenWeatherMap through WeatherService for weather and humidity data, Firebase Cloud Messaging through PushNotificationsService and NotificationsApiService for push notifications and device-token sync, and ML Kit through ReceiptScannerService  for OCR-based receipt processing. These integrations allow the app to  combine backend communication, notifications, weather context, and  on-device text recognition inside the Flutter workflow.


### 3.2 Sprint 3 Features

Feature | Kotlin | Flutter | 
-- | -- | -- |
Eventual connectivity coverage for all flows | Done. Local-first InventoryRepository reads Room first and only hits  the network when the cache is stale (TTL 24 h) or forceRefresh is  requested; on network failure it transparently returns cached data so  the UI never goes blank. ExpirationCheckWorker (CoroutineWorker) returns  Result.retry() on any exception so WorkManager applies exponential  backoff automatically. New in Sprint 3: NetworkMonitor is a singleton  built on ConnectivityManager.registerNetworkCallback (the API  recommended by Conectivity 2.0 for Android N+, since the legacy  BroadcastReceiver with CONNECTIVITY_ACTION is ignored when declared in  the manifest), exposing a StateFlow of isOnline. A reusable  OfflineBanner Composable is mounted on top of HomeScreen and  InventoryScreen and uses AnimatedVisibility so the layout doesn't jump  when connectivity changes. AnalyticsRepository posts  notification_received and notification_opened events fire-and-forget  against POST /analytics/events from a dedicated CoroutineScope with  SupervisorJob and Dispatchers.IO; failures are logged silently and never  block the UI. Permission ACCESS_NETWORK_STATE was added to  AndroidManifest.xml; without it the network callbacks never fire.  Durable Room queue plus Result.retry sync worker for telemetry is  documented as planned next-iteration work in section 4. | The application implements a robust "eventual connectivity"  architecture to ensure seamless offline functionality and resilient  authentication. A singleton ConnectivityService monitors the network state, triggering a ConnectivityProvider  to synchronize queued SQLite operations and batch-send telemetry upon  reconnection, while the UI provides real-time feedback via an offline  banner. Core features operate independently of the network: OCR  processing runs entirely on-device via ML Kit, recipes utilize a  cache-then-network strategy, and inventory actions return immediate sync  statuses. Authentication is optimized through an optimistic UI  approach, where the user session is instantly hydrated from FlutterSecureStorage  and revalidated in the background, allowing direct app access without  an internet connection. Furthermore, the system intelligently  distinguishes between network errors (preserving the session) and 401  unauthorized responses (triggering a hard logout and wiping the SQLite  cache), while utilizing an in-memory token cache to minimize expensive  secure storage reads. |  
New BQ implementation (6 total) | Done. T2.2 and T3.4 owned by Juan (Pair A); T3.2 and T4.1 by  Gabriela (Pair B); T3.3 and T3.5 by Jeronimo (Pair C). Pair B  implementation: T3.2 shows hand-drawn horizontal box plots, one per food  category, displaying min, Q1, median, Q3 and max of monthly  value_lost_cop observations from GET /analytics/waste; the box is drawn  with Compose Canvas primitives (no chart library) and quantiles use  linear interpolation in BoxPlotStats. Caveat: the backend aggregates by  food category, not by recipe category as the BQ asks; closing that gap  requires CQRS from recipe_interactions and inventory_events, planned for  the next iteration. T4.1 shows a cluster diagram with three circular  nodes (Passive, Neutral, Proactive) where the user's current cluster is  highlighted; the Kotlin client only consumes GET /analytics/segment and  the formula (proactive if open_rate ≥ 0.6 and recipes_cooked ≥ 3;  passive if open_rate < 0.2 and recipes_cooked == 0) is computed  server-side. Three logging hooks feed the formula: ExpirationNotifier  and SecondServingMessagingService post notification_received after local  and FCM notifications respectively, and MainActivity.onCreate posts  notification_opened when the launching intent carries a notification  extra. Recipe interactions are also logged via POST  /recipes/{id}/interact (action viewed on detail open, cooked on cook  button), which is what populates recipe_interactions for the formula.  Both BQs are answered from the per-user perspective inside the app. The  cross-cohort reading (e.g., what fraction of all users are Proactive, or  how waste distributes across the entire user base) would require  admin-level endpoints aggregating across users; those are not exposed by  the AWS backend and are documented as planned work. | Done. T2.2 AddItemScreen captures unit_price (optional decimal  input, validated ≥ 0). Marking an item as consumed  (product_detail_context_page.dart → _handleConsume() →  InventoryProvider.consumeItem) triggers  AnalyticsProvider.loadMonthlySavings() automatically via the  onInventoryMutated callback wired in main.dart. The dashboard reads  "Ahorrado este mes" from the dedicated backend endpoint GET  /analytics/savings?month=M&year=Y (Bearer token) and renders  savings.savedCop in DashboardScreen._buildStatsCard, T3.4 Backend was  adjust to respond this BQ; T3.2 and T4.1 by Miguel (Pair B); T3.3 and  T3.5 by Felipe (Pair C). |  
Concurrency strategy integrated | Done. Coroutines (viewModelScope, Dispatchers.IO, Flow, StateFlow) and CoroutineWorker via WorkManager. | Done. Concurrency strategy integrated with async/await, Future.wait(), and unawaited(): AuthProvider caches the token and revalidates in the background, InventoryProvider triggers dashboard refreshes without blocking the UI, DashboardScreen parallelizes dashboard loads, long lists use ListView.builder / SliverList.builder, and SQLite operations run as Futures with transactions to avoid jank on the main isolate. 
Local storage strategy integrated | Done. Room database (FoodItemEntity / FoodItemDao) and SharedPreferences for session, analytics cache, weather cache, and notification deduplication. | Done. SQLite via sqflite (AppDatabase Singleton /  LocalInventoryService DAO) for structured inventory data and offline  queue (pending_operations table). SharedPreferences for telemetry  events, recipe cache, and weather cache. flutter_secure_storage (AES on  Android, Keychain on iOS) for JWT token in AuthProvider.  cached_network_image for recipe image disk cache. |  
Caching strategy integrated | Done. Three-layer TTL cache: in-memory StateFlow -> SavingsCache (24 h) -> network. | Done. Context-aware weather cache uses WeatherCacheService / WeatherSyncCacheService with a 1-hour TTL before requesting fresh weather data.


### 3.3 Sprint 4 New Implementations

| Feature | Kotlin | Flutter | Dashboard | Notes |
|---|---|---|---|---|
| **SavingsDetailScreen — BQ T2.4** | Done. Clickable savings card on HomeScreen opens SavingsDetailScreen. Calls GET /analytics/savings and GET /analytics/waste in parallel (async/awaitAll). Shows 3-month trend and top waste categories. WasteCache (SharedPreferences, 24h TTL) + OfflineBanner. |  Done. Clickable savings card on HomeScreen opens SavingsDetailScreen. Calls GET /analytics/savings and GET /analytics/waste in parallel (async/awaitAll). Shows 3-month trend and top waste categories. WasteCache (SharedPreferences, 24h TTL) + OfflineBanner. | — | Answers T2.4 |
| **AlertResponseTimeCard — BQ T3.4** | — | — | Done. New card in DashboardGrid showing avg/p50/p95 response time from notification to consume/discard. Histogram with Recharts BarChart. | Answers T3.4 |
| **FavoritesScreen — BQ T3.6** | Done. New "Favoritos" chip-filter inside `RecipeScreen` that swaps between recipe suggestions ("Todas") and the user's favorites ("Favoritos"). Room v3 → v5 with `FavoriteRecipeEntity` + `FavoriteRecipeDao` (schema mirrored 1-to-1 with Miguel's sqflite table), plus 2 Kotlin-only columns `ingredients_json` + `instructions` for progressive cache of the detail (Gson serializer, no new dep). `FavoriteRecipeRepository` is local-only — favorites never hit the network. `FavoritesViewModel` exposes `combine(favorites, favoriteIds)` as a single `StateFlow<FavoritesUiState>` consumed by `FavoritesSection`. BQ T3.6 chart drawn with `CategoryDistributionChart` (Box-based bars + combo category emojis aligned with Miguel's `RecipeCategory` enum) and memoized via `remember(state.favorites)`. Heart toggle wired in `RecipeDetailScreen` TopAppBar and in each `RecipeCard` of the suggestions list. Favorites are cleared in `performLogout`. Cache-first detail loading in `RecipeViewModel.loadRecipeDetail`: emits the cached `Recipe` immediately if id is in the favorites table, then refreshes from `/recipes/{id}` and updates the cache via `updateCachedDetail` for offline reading next time. | Done. New FavoritesScreen ("Mis favoritas") reached via a ❤️ icon in the RecipesScreen app bar (Flutter uses a dedicated screen instead of Kotlin's chip-filter). Local storage with SQLite via sqflite: FavoritesLocalDb singleton on a dedicated favorites.db, table favorite_recipes (id, name, category, prep_time, servings, image_url, inventory_matches, saved_at), with FavoriteRecipe.toRow/fromRow mappers and fromSummary/fromDetail factories. FavoritesLocalDb is local-only — favorites never hit the network. FavoritesProvider (MVVM ViewModel, ChangeNotifier) keeps an in-memory Set<String> of ids for O(1) heart lookups and exposes favorites, categoryBreakdown and topCategory, consumed by FavoritesScreen via context.watch. BQ T3.6 answered by the _BqInsightCard widget: per-category bars (LinearProgressIndicator) with counts + percentages and RecipeCategory emojis; the distribution is computed in SQL with GROUP BY category in FavoritesLocalDb.categoryDistribution(). Heart toggle wired in RecipeDetailScreen's SliverAppBar actions (_buildFavoriteToggle). Favorites are cleared on logout via onLogout in main.dart (FavoritesLocalDb.clear() + FavoritesProvider.reset()). Eventual connectivity strategy (local-first): FavoritesProvider is connectivity-aware (injected ConnectivityService), shows an offline banner and reconciles via load() on reconnect. Cache-then-network detail loading in RecipeProvider.loadRecipeDetail: reads the local SharedPreferences cache first, then refreshes from backend, clearing stale detail and showing an "unavailable offline" state when a recipe isn't cached. | Done. New dashboard card visualizing the favorite-recipe category distribution (BQ T3.6). | Answers T3.6 |
| **SmartShoppingListScreen — BQ T3.1** | Done. Local-first shopping list accessible from a shortcut card on the HomeScreen. Persists to Room database (`shopping_list_items` table) with offline queue support (`pending_operations` table enqueuing `SHOPPING_ADD`, `SHOPPING_TOGGLE`, and `SHOPPING_CLEAR` operations). Includes intelligent suggestions via `ShoppingSuggestionsEngine` utilizing `ConsumptionCache` and base suggestions with a 5-minute TTL cache. Tracks feature usage via `FeatureUsageTelemetryService.recordFeatureUse("shopping_list")`. Includes a 40-character input limit with real-time validation and button disabling, along with overdraw fixes (transparent layout containers) for the profile and shopping interfaces.| Done. Local-first shopping list accessible from a shortcut card on the HomeScreen. Persists to SQLite (shopping_list_items) with an offline queue (pending_operations) flushed by ConnectivityProvider on reconnect. Includes intelligent suggestions (ShoppingSuggestionsService) sourced from consumed inventory and missing recipe ingredients, with an in-memory cache (5 min TTL + content-hash invalidation). Tracks feature usage via FeatureUsageTelemetryService.recordFeatureUse(FeatureIds.shoppingList).| Done. New FeatureUsageCard in DashboardGrid showing total uses, active users, avg uses/user and a horizontal Recharts BarChart with the 1 / 2-5 / 6-10 / 11+ distribution per feature for the current week.| Answers T3.1 |

### 3.4 Sprint 4 Views (Deliverable requirement 5)

> **PDF requirement (5):** *"Implement X views in total (these views have to be different from the ones implemented in Sprint 2). If you are a group of X, you should implement X views in total; each of you must implement one. — In total means that views in platform a + b = X."*

**Team size = 6** (3 mirror pairs of 2 members each, see 1.2) → **X = 6 views**.

Six new views were implemented in Sprint 4 (3 in Kotlin + 3 in Flutter), **one per team member**, all different from Sprint 2 views and all kept in feature parity per mirror pair:

| # | New View | Platform | Owner | Pair | BQ Answered | Entry Point |
|---|---|---|---|---|---|---|
| 1 | `SavingsDetailScreen` | Kotlin | Juan | Pair A | T2.4 | Tap on the monthly-savings card in `HomeScreen` |
| 2 | `SavingsDetailScreen` | Flutter | Jesed | Pair A | T2.4 | Tap on the monthly-savings card in `DashboardScreen` |
| 3 | `FavoritesSection` (chip-filter view inside `RecipeScreen`) | Kotlin | Gabriela | Pair B | T3.6 | "Favoritos" chip in `RecipeScreen` |
| 4 | `FavoritesScreen` ("Mis favoritas") | Flutter | Miguel | Pair B | T3.6 | ❤️ icon in `RecipesScreen` app bar |
| 5 | `SmartShoppingListScreen` | Kotlin | Jeronimo | Pair C | T3.1 | Shortcut card on `HomeScreen` |
| 6 | `SmartShoppingListScreen` | Flutter | Felipe | Pair C | T3.1 | Shortcut card on `HomeScreen` |

**Total: 3 Kotlin + 3 Flutter = 6 views** (one per team member, matching the team size required by the PDF).

**Note on view #3 (Kotlin `FavoritesSection`).** Pair B chose different navigation patterns deliberately: Flutter ships a dedicated `FavoritesScreen` (separate route), Kotlin uses an internal chip-filter inside `RecipeScreen` that swaps its content between the suggestions list and the favorites list. Both implementations contain the same UI components (favorites list, BQ T3.6 `CategoryDistributionChart`, heart-toggle), the same ViewModel surface (`FavoritesViewModel` / `FavoritesProvider`), and the same Room/SQLite-backed local storage — they only differ in the navigation surface that exposes them.

**Dashboard surfaces (not counted as mobile views).** `AlertResponseTimeCard` (BQ T3.4), `FeatureUsageCard` (BQ T3.1) and the favorites-category-distribution card live in the **web dashboard**, not in either mobile app, so they are tracked under 3.3's "Dashboard" column rather than this view list.

**Coverage of PDF 4 sub-requirements (multi-threading / local storage / caching / eventual connectivity) across the 6 views:**

| Sub-requirement | Where it is implemented in Sprint 4 |
|---|---|
| 4.a Multi-threading / concurrency (≥1 new feature, both platforms) | `SavingsDetailScreen` — Kotlin: `async { } + awaitAll()`; Flutter: `Future.wait([...])` (see 5) |
| 4.b Local storage (≥1 new feature, both platforms) | `SmartShoppingListScreen` — Kotlin: Room `shopping_list_items` + `pending_operations`; Flutter: SQLite `shopping_list_items` + `pending_operations` (see 6). Also `FavoritesScreen`/`Section` — Room `favorite_recipes` (Kotlin); SQLite `favorites.db` (Flutter). |
| 4.c Caching (≥1 new feature, can be one platform for groups of 5+) | Kotlin: `WasteCache` (24h TTL, SharedPreferences) + `ConsumptionCache` (5 min TTL); Flutter: `ShoppingSuggestionsService` (5 min TTL + content-hash invalidation) + `WasteCache` (24h TTL) (see 7). |
| 4.d Eventual connectivity (every new functionality) | All 6 views carry an explicit eventual-connectivity strategy documented in 4 (Scenarios + Strategy Design + Behavior tables, per platform). |

---

## 4. Eventual Connectivity Strategy

> Required by Sprint 4.

### 4.1 Scenarios Managed — Kotlin/Android (Sprint 4 additions)

- Network failure during SavingsDetailScreen load (waste trend + savings parallel calls)
- Offline while navigating to SavingsDetailScreen (serve WasteCache data)
- Heart-toggle a recipe in `RecipeScreen` or `RecipeDetailScreen` while offline (no network call ever made)
- Open the Favoritos chip-tab while offline (BQ chart + favorites list rendered from Room, no spinner, no error)
- Open a favorited recipe's detail while offline (ingredients and instructions served from local cache if the recipe was ever opened online)
- App killed and reopened while still offline (favorites and their cached detail survive process death)
- Logout while offline (favorites cleared locally without network round-trip)

### 4.2 Strategy Design — Kotlin/Android (Sprint 4 additions)

The Favorites feature uses a **local-only + progressive detail cache** strategy:

1. **Local-only writes.** Every mutation (`toggle`, `remove`, `clear`) goes through `FavoriteRecipeRepository` → `FavoriteRecipeDao` (Room). No backend round-trip — the network is irrelevant for this feature.
2. **Reactive UI.** The DAO exposes `Flow<List<FavoriteRecipeEntity>>` and `Flow<List<String>>` (ids). `FavoritesViewModel.observeAll()` combines them into a single `StateFlow<FavoritesUiState>`. Compose re-renders automatically when the user toggles a heart, with no manual refresh.
3. **Cache-first detail loading.** `RecipeViewModel.loadRecipeDetail(id)`:
   - Step 1: emit `favoriteRepository.getFavoriteAsRecipe(id)` if the id is in `favorite_recipes` (instant — no spinner).
   - Step 2: try `GET /recipes/{id}`.
   - Step 3 success: overwrite state with the fresh `Recipe` and call `updateCachedDetail` to refresh `ingredients_json` + `instructions` for next time.
   - Step 3 failure: keep what step 1 emitted; if there was no cache, fall back to the lightweight `Recipe` passed in.
4. **Logout cleanup.** `MainActivity.performLogout` calls `favoritesViewModel.clearAll()` before clearing the session — prevents leaking favorites between accounts on the same device.

> **Trade-off** Favorites do not sync to backend in this sprint. Reinstalling the app or switching device loses them. A future iteration could enqueue `favorite_added` events through a `PendingOperationEntity` (same pattern as inventory writes) and drain them on reconnect.


### 4.3 Behavior per Scenario

| Scenario | Expected App Behavior | Kotlin Evidence |
|---|---|---|
| Offline — open SavingsDetailScreen | Last cached waste trend shown from WasteCache; OfflineBanner visible | `SavingsDetailViewModel` checks WasteCache before network call; OfflineBanner collects `NetworkMonitor.isOnline` |
| Network failure on parallel load | Error state shown with retry button; banner visible | `async { } + awaitAll()` wrapped in try/catch; `_uiState` set to `Error(message)` |
| Reconnect | User taps retry; fresh data fetched; cache updated | Retry button calls `loadData(forceRefresh = true)` |
| Heart toggle (online or offline) | Heart fills/empties instantly; persists across restarts | `FavoriteRecipeRepository.toggle()` is a Room transaction; no network call |
| Open Favoritos chip-tab offline | BQ chart + favorites list rendered from Room; OfflineBanner visible | `FavoritesViewModel` consumes `Flow` from the DAO; banner driven by `NetworkMonitor.isOnline` |
| Open a cached favorite's detail offline | Ingredients and instructions visible from the last time the recipe was opened online | `RecipeViewModel.loadRecipeDetail` emits `getFavoriteAsRecipe()` before attempting the network; network failure is silently swallowed |
| Open a favorite that was never opened online | Lightweight recipe (name, category, prep time) without ingredients | Empty cache + `getRecipeDetail` fails → state stays with the minimal `Recipe` from the list |
| Logout offline | `favorite_recipes` table cleared locally | `FavoriteRecipeRepository.clear()` invoked from `performLogout` |



### 4.4 Scenarios Managed — Flutter (Sprint 4 additions)
- Add an item to the shopping list while offline (manual entry or from a suggestion)
- Toggle an item as purchased / un-purchased while offline
- Remove an item / clear all purchased items while offline
- App killed and reopened while still offline (pending mutations must survive)
- Recovery from offline → online (queue must drain automatically, no user action required)
- Feature usage events recorded while offline (BQ T3.1 telemetry)
- Open `SavingsDetailScreen` for the first time while offline (no cached snapshot exists yet)
- Open `SavingsDetailScreen` offline after having visited it before within the last 24h (fresh cache)
- Open `SavingsDetailScreen` offline with an expired cache (snapshot older than 24h)
- Network failure during the fetch of either of the two parallel analytics endpoints (`/analytics/savings` or `/analytics/waste`)
- Reconnection while the screen is on top (transition offline → online must refresh the snapshot automatically)
- Pull-to-refresh / explicit retry triggered by the user from the UI
- Toggle a recipe as favorite / un-heart it while offline
- Open `FavoritesScreen` ("Mis favoritas") while offline (list + BQ T3.6 chart from local DB)
- App killed and reopened while offline (favorites must survive)
- Recovery from offline → online while on `FavoritesScreen` (view reconciles automatically, no user action)
- Open a recipe detail while offline that was previously cached (must render from cache)
- Open a recipe detail while offline that was never opened before (must show an explicit "unavailable" state, never another recipe's stale data)
- Logout (cached analytics snapshot and favorites must be wiped together with the rest of local data)


### 4.5 Strategy Design — Flutter (Sprint 4 additions)
The Smart Shopping List follows the **local-first + offline queue** pattern already established for the Inventory module, extended end-to-end to a new feature:
1. **Local-first writes.** Every mutation in `ShoppingListProvider` (`addManual`, `addFromSuggestion`, `togglePurchased`, `remove`, `clearPurchased`) is persisted to SQLite (`shopping_list_items`) by `LocalShoppingListService.upsert` / `.delete` **before** the UI is notified. The user never blocks on the network.
2. **Offline queue.** Right after each local write, the same provider calls `LocalShoppingListService.enqueuePendingOperation(operation, itemId, payload)` which inserts a row in the shared `pending_operations` table with `table_name = 'shopping_list_items'`, the operation type (`create | update | delete`), the item id and the JSON payload.
3. **Connectivity monitoring.** `ConnectivityService` (singleton, backed by `connectivity_plus`) emits a boolean stream consumed by `ConnectivityProvider`. The UI listens to `isOnline` to render `_OfflineBanner`.
4. **Automatic flush on reconnect.** When `ConnectivityProvider._onChanged` detects a transition `offline → online`, it triggers `_syncAll()`, which (a) replays the queue against the backend through `InventoryProvider.syncPendingOperations` and (b) flushes the per-feature telemetry buffers in parallel (including `FeatureUsageTelemetryService.flushToBackend()` for BQ T3.1).
5. **Idempotent backend.** Item ids are generated on-device (`sl_<timestamp>`) and used as the primary key both in SQLite and in the FastAPI/PostgreSQL backend, so re-sending a queued op is safe if the device loses connectivity mid-flush.

`SavingsDetailScreen` reuses the **local-first read + persistent cache + reconnect-refresh** pattern already in place for the Inventory and Recipes modules, specialized for an analytics view that must merge two parallel backend calls into a single visible snapshot:

1. **Three-layer cache.** `SavingsDetailProvider` keeps the snapshot in three layers:
   - L1 — in-memory `SavingsDetailSnapshot?` inside the `ChangeNotifier` (instant on widget rebuild).
   - L2 — persistent `WasteCache` (SharedPreferences, key `analytics.savingsDetailSnapshot.<months>`, TTL `Duration(hours: 24)`).
   - L3 — network: two parallel REST calls (`/analytics/savings` + `/analytics/waste?months=N`) merged into one snapshot object.

2. **Local-first render.** On `load(months: N)`, the provider publishes whatever it already has (L1, then L2 if fresh) **before** hitting the network. The user never sees an empty screen — the last valid snapshot is shown immediately and then upgraded to fresh data when/if the network responds.

3. **Parallel fetch + write-through cache.** When the network call runs, both endpoints are fired concurrently with `Future.wait([...])` so the round-trip cost is `max(savings, waste)` rather than the sum. On success the merged `SavingsDetailSnapshot` is written through to L2 via `WasteCache.save(...)`, so subsequent cold starts are instant.

4. **Stale fallback on failure.** If the network call throws (no connectivity, timeout, server error, …), the `catch` branch calls `WasteCache.readAny(...)` — which **ignores the 24h TTL** — to look for any previously saved snapshot. If either the current in-memory snapshot or a stale L2 snapshot exists, the UI is kept in `success` state with `isFromCache = true`. The `error` state with `'No hay conexión y no hay datos guardados.'` is surfaced only when there is genuinely nothing to show.

5. **Reconnection-triggered refresh.** The provider subscribes to `ConnectivityService.onStatusChange` in its constructor; on any emission of `true` (offline → online) it calls `load(months: _lastMonths)` automatically, replacing cached data with fresh data without any user interaction.

6. **Manual refresh & retry.** The screen wraps its content in a `RefreshIndicator` (pull-to-refresh) and exposes an in-screen retry button on the error state — both call the same `load()` method, reusing the L3 path.

7. **Cache lifecycle tied to auth.** `WasteCache.clear()` is invoked from `main.dart`'s `onLogout` callback alongside `InventoryLocalDb.clear()` and `FavoritesLocalDb.clear()`, so analytics from a previous account never leak into a new session.

The **Favorite Recipes** feature follows a **pure local-first** variant of the pattern: because favorites are an explicit user preference with the device as the single source of truth, the feature has **no backend dependency and therefore needs no offline queue** — every operation already succeeds offline:

1. **Local-only persistence.** Every mutation in `FavoritesProvider` (`toggle`, `remove`) is written to SQLite (`favorite_recipes` in the dedicated `favorites.db`) by `FavoritesLocalDb.add` / `.remove` **before** the UI is notified. `FavoritesLocalDb` never hits the network, so add/un-heart and the BQ T3.6 category distribution work identically online and offline.
2. **Connectivity-aware ViewModel.** `FavoritesProvider` receives an injected `ConnectivityService`, caches `isOnline`, and subscribes to `onStatusChange`. The UI reads `isOnline` to render `_OfflineLocalBanner`, so the user always knows the data state.
3. **Reconcile on reconnect.** When the stream emits a transition `offline → online`, `FavoritesProvider._onConnectivityChanged` calls `load()` automatically, re-reading from the local store — the natural extension point for a future backend sync.
4. **Cache lifecycle tied to auth.** `FavoritesLocalDb.clear()` and `FavoritesProvider.reset()` are invoked from `main.dart`'s `onLogout` callback alongside `InventoryLocalDb.clear()`, so favorites from a previous account never leak into a new session.

The **recipe detail** reuses the **cache-then-network** pattern already in place for Recipes, hardened for offline correctness:

1. **Cache-first read.** `RecipeProvider.loadRecipeDetail(id)` first publishes the cached detail from `LocalRecipeCacheService.getCachedDetail(id)` (SharedPreferences), then refreshes from the backend and writes through to the cache on success.
2. **No stale cross-recipe leak.** The provider clears `_selectedRecipe` at the start of every load, so if the requested recipe is not cached and the network fails offline, the screen never falls back to a *different* recipe's data.
3. **Explicit unavailable state.** When a detail is neither cached nor reachable, `RecipeDetailScreen._buildUnavailableState` shows *"Receta no disponible sin conexión"* with a *Reintentar* button instead of an infinite spinner or misleading data.


### 4.6 Behavior per Scenario
| Scenario | Expected App Behavior | Flutter Evidence |
|---|---|---|
| Offline — open ShoppingListScreen | List is rendered from SQLite immediately; `_OfflineBanner` visible at the top | `ShoppingListProvider.load()` calls `LocalShoppingListService.getAll()` (SQLite); banner driven by `ConnectivityProvider.isOnline` |
| Offline — add / toggle / remove an item | Item appears/changes in the UI instantly; mutation persists across app restarts | Provider writes via `_local.upsert` / `_local.delete` and enqueues with `_local.enqueuePendingOperation(...)` into `pending_operations` |
| Offline — record a feature use (open inventory, scan, recipes, shopping list…) | Event stored locally; no error surfaced to the user | `FeatureUsageTelemetryService._saveLocally(event)` persists to `SharedPreferences` under `telemetry.feature_usage`; the parallel `_tryPushToBackend` fails silently and is logged |
| App killed and reopened while offline | Pending shopping-list mutations and feature-usage events are still there | Both `shopping_list_items` (SQLite) and `pending_operations` (SQLite) + `SharedPreferences` survive process death |
| Reconnect (offline → online) | Queue drains in background; telemetry batches are flushed; offline banner disappears | `ConnectivityProvider._onChanged` → `_syncAll()` runs `InventoryProvider.syncPendingOperations` and `Future.wait([... _featureUsage.flushToBackend()])`; `flushToBackend()` POSTs to `/api/v1/telemetry/feature-events/batch` and clears `SharedPreferences` |
| Manual retry from UI | User can force a sync without waiting for OS connectivity event | `ConnectivityProvider.forceSync()` exposed for explicit retry buttons |
| Offline — first time opening SavingsDetailScreen (no L2 cache) | Brief loading state, then the error view: *"No hay conexión y no hay datos guardados."* with a *Reintentar* button | `SavingsDetailProvider.load()`: `_cache.read()` returns null → `_status = loading`; `Future.wait([...])` throws; the `catch` branch finds no `_snapshot` and `readAny()` returns null → `_status = error` with that exact message |
| Offline — opening SavingsDetailScreen with a fresh cache (<24h) | Full screen rendered from `SharedPreferences` instantly; no error surfaced; `isFromCache = true` | `_cache.read(months: months)` enforces `_validFor = Duration(hours: 24)`; on hit the provider sets `_servedFromCache = true` and `_status = success` *before* attempting the network |
| Offline — opening SavingsDetailScreen with a stale cache (>24h) | TTL rejects the cache; network fails; provider falls back to `readAny()` (TTL-ignoring) and renders the stale snapshot with `isFromCache = true` | `_cache.read` returns null after the 24h check; the `catch` block then calls `_cache.readAny(...)` and, if non-null, publishes it as `success` rather than `error` |
| Network failure for either of the two parallel analytics calls | The whole snapshot is treated atomically and falls back to cache as above | `Future.wait([_service.getSavings(...), _service.getWasteTrends(...)])` is all-or-nothing — any rejection lands in the single `catch` block |
| Reconnect (offline → online) while SavingsDetailScreen is open | Connectivity stream emits `true`; provider calls `load(months: _lastMonths)` automatically; cached data is swapped for fresh data and `_servedFromCache` flips back to `false` | `_connectivitySub = connectivityService?.onStatusChange.listen((online) { if (online) load(months: _lastMonths); });` in the provider's constructor |
| Pull-to-refresh from the UI | Same parallel fetch is triggered; on success the cache is refreshed via `_cache.save(fresh)`, on failure the cache-fallback path applies | `SavingsDetailScreen` wraps its body in `RefreshIndicator(onRefresh: () => provider.load(months: 3))` |
| Tap on the savings card from the dashboard while online | Navigates to `SavingsDetailScreen`; first `load()` hits L1/L2 → renders immediately → upgrades with L3 fresh data | `dashboard_screen.dart`: the savings card is wrapped in `InkWell(onTap: () => Navigator.push(... SavingsDetailScreen()))`; `initState` of the screen calls `provider.load(months: 3)` |
| Offline — open FavoritesScreen | Favorites list + BQ T3.6 chart render from SQLite immediately; local-first banner shown at the top | `FavoritesProvider.load()` reads `FavoritesLocalDb.getAll()` + `.categoryDistribution()` (SQLite); banner driven by `FavoritesProvider.isOnline` |
| Offline — toggle / un-heart a recipe | Heart flips instantly and persists across app restarts; no network needed | `FavoritesProvider.toggle()` writes via `FavoritesLocalDb.add`/`.remove` then `load()`; `FavoritesLocalDb` is local-only |
| App killed and reopened while offline (favorites) | Favorites are still there | `favorite_recipes` table in `favorites.db` (SQLite) survives process death |
| Reconnect (offline → online) on FavoritesScreen | Banner disappears; the view reconciles automatically | `FavoritesProvider._onConnectivityChanged` (subscribed to `ConnectivityService.onStatusChange`) calls `load()` on the offline → online transition |
| Offline — open a recipe detail previously cached | Detail renders from the local cache | `RecipeProvider.loadRecipeDetail` reads `LocalRecipeCacheService.getCachedDetail(id)` (SharedPreferences) before hitting the network |
| Offline — open a recipe detail never opened before | Explicit *"Receta no disponible sin conexión"* with a *Reintentar* button; never shows another recipe's stale data | `loadRecipeDetail` clears `_selectedRecipe` first; cache miss + network failure → `RecipeDetailScreen._buildUnavailableState` |
| Logout | Persistent analytics snapshot, inventory and favorites local DBs are all wiped | `main.dart`'s `onLogout` runs `await _wasteCache.clear();`, `InventoryLocalDb.instance.clear()`, `FavoritesLocalDb.instance.clear()` + `_favoritesProvider.reset()` |
---

## 5. Concurrency / Multi-threading Strategy

### 5.1 Kotlin/Android (Sprint 4 additions)

- **New pattern:** `async { } + awaitAll()` in `SavingsDetailViewModel.loadData()`
  launches two independent network calls in parallel:
  `val savingsDeferred = async { repo.getSavings(month, year) }`
  `val wasteDeferred   = async { repo.getWasteTrend(months = 3) }`
  `val (savings, waste) = awaitAll(savingsDeferred, wasteDeferred)`
  This reduces total load time vs. sequential `await` calls.

- **Smart Shopping List loading:** Suggestions loading utilizes Kotlin Coroutines on `viewModelScope.launch` with `withContext(Dispatchers.IO)` in `ShoppingSuggestionsEngine` to compute recommendations from the local inventory and consumption cache without blocking the main UI thread.

- **Optimistic UI persistence:** Database inserts, toggles, and clearing actions in `ShoppingRepository` are dispatched on a dedicated background `CoroutineScope(SupervisorJob() + Dispatchers.IO)` to ensure instant UI response times.

- **Pair B — Reactive favorites with `combine` over two Room `Flow`s (Gabriela):** `FavoritesViewModel.observeAll()` merges **two independent reactive sources** — `repository.observeFavorites()` (the full row list rendered by `FavoritesSection`) and `repository.observeFavoriteIds()` (the id set used for O(1) heart lookups inside every `RecipeCard`) — into a single `StateFlow<FavoritesUiState>` consumed by the UI. Doing this inside one `viewModelScope.launch { combine(...).collect { ... } }` block avoids the flicker that would appear if list and id-set arrived as two separate state flows on different coroutine ticks. All write operations (`toggle`, `remove`, `clearAll`) launch their own coroutine on `viewModelScope` and the `suspend` DAO calls inside `FavoriteRecipeRepository` are dispatched by Room onto its own background executor — the UI thread is never blocked.

  ```kotlin
  // app/.../ui/favorites/FavoritesViewModel.kt
  private fun observeAll() {
      viewModelScope.launch {
          combine(
              repository.observeFavorites(),
              repository.observeFavoriteIds()
          ) { favorites, ids ->
              FavoritesUiState(
                  favorites    = favorites.map { it.toUi() },
                  favoriteIds  = ids,
                  isLoading    = false,
                  isEmpty      = favorites.isEmpty()
              )
          }.collect { state -> _uiState.value = state }
      }
  }
  ```

- **Pair B — Cache-then-network detail loading (Gabriela):** `RecipeViewModel.loadRecipeDetail(id)` runs an instant local read (`favoriteRepository.getFavoriteAsRecipe(id)` — a `suspend` Room call dispatched onto Room's own background executor) **before** the Retrofit network call. If the recipe is already in the favorites cache the screen renders immediately with no spinner; the network call then refreshes the data and `updateCachedDetail()` writes the new `ingredients_json` / `instructions` back to Room — all chained on `viewModelScope`, so the main thread is never blocked.

### 5.2 Flutter/Dart (Sprint 4 additions)

- **New pattern:** `Future.wait([...])` in `SavingsDetailProvider.load()` fires the two independent backend calls (BQ T2.4) in parallel and waits for both before continuing:
  ```dart
  final results = await Future.wait([
    _service.getSavings(month: now.month, year: now.year),
    _service.getWasteTrends(months: months),
  ]);
  final savings = results[0] as SavingsResponse;
  final trends  = results[1] as List<WasteTrendItem>;
  ```
  Dart equivalent of the `async { } + awaitAll()` from 5.1: the TTFB of the savings-detail screen becomes `max(t_savings, t_waste)` instead of the sum of the two round-trips.

- **Concurrent stale-while-revalidate.** Before firing `Future.wait`, the provider reads the persistent cache (`WasteCache.read` on `SharedPreferences`, 24 h TTL) and publishes the snapshot via `notifyListeners()` so the UI paints immediately. The network fetch runs in parallel and, when it resolves, it replaces the snapshot and notifies again. The UI never blocks waiting for the network.

- **Stream listener for eventual connectivity.** In the constructor, the provider subscribes to `ConnectivityService.onStatusChange` (a deduplicated `Stream<bool>`) and, on an offline→online transition, automatically retries `load()` with no user action:
  ```dart
  _connectivitySub = connectivityService?.onStatusChange.listen((online) {
    if (online) load(months: _lastMonths);
  });
  ```
  The subscription is released in `dispose()` to avoid listener leaks.

- **3-layer cache (L1 memory → L2 SharedPreferences → L3 network in parallel)** centralized in the same provider, reusing the `WeatherCacheService` contract. L1 avoids IO if the screen is reopened within the same session; L2 serves cold data without hitting the network; L3 runs the parallel fetch described above and revalidates both layers (`_cache.save(fresh)`).

### 5.3 Evidence

**Kotlin/Android (Sprint 4 additions)**

| Feature | Concurrency pattern | File(s) |
|---|---|---|
| Savings detail (BQ T2.4) — parallel fetch (Pair A) | `async { } + awaitAll()` over `getSavings` + `getWasteTrend` inside `viewModelScope` | `app/src/main/java/com/app/secondserving/ui/savings/SavingsDetailViewModel.kt` → `loadData()` |
| Favorites — reactive merge of two Room `Flow`s (Pair B) | `viewModelScope.launch { combine(observeFavorites(), observeFavoriteIds()).collect { ... } }` published as a single `StateFlow<FavoritesUiState>` | `app/src/main/java/com/app/secondserving/ui/favorites/FavoritesViewModel.kt` → `observeAll()` |
| Favorites — write coroutines (Pair B) | `viewModelScope.launch { repository.toggle / remove / clear }` — Room dispatches the suspending DAO on its own background executor; UI thread never blocks | `app/src/main/java/com/app/secondserving/data/repository/FavoriteRecipeRepository.kt` + `FavoritesViewModel.toggle / remove / clearAll` |
| Recipe detail — cache-then-network (Pair B) | Local Room read on `viewModelScope`, then network refresh + write-through via `updateCachedDetail` — all on the same coroutine, no main-thread IO | `app/src/main/java/com/app/secondserving/ui/recipes/RecipeViewModel.kt` → `loadRecipeDetail(id)` |
| Smart shopping list — IO-bound suggestion compute (Pair C) | `viewModelScope.launch { withContext(Dispatchers.IO) { ... } }` inside `ShoppingSuggestionsEngine.getSuggestions()` (TTL 5 min, in-memory) | `app/src/main/java/com/app/secondserving/shopping/ShoppingSuggestionsEngine.kt` → `getSuggestions(forceRefresh)` |
| Smart shopping list — optimistic persistence (Pair C) | Dedicated background `CoroutineScope(SupervisorJob() + Dispatchers.IO)` for Room inserts / toggles / clears | `app/src/main/java/com/app/secondserving/ui/shopping/SmartShoppingListViewModel.kt` + repository |

**Flutter (Sprint 4 additions)**

| Feature | Concurrency pattern | File(s) |
|---|---|---|
| Savings detail (BQ T2.4) — parallel fetch | `Future.wait` over `getSavings` + `getWasteTrends` | `flutter_frontend/lib/features/analytics/providers/savings_detail_provider.dart` → `load()` |
| Savings detail — persistent cache with TTL | `SharedPreferences` keyed by `months`, 24 h, TTL-less read for offline fallback (`readAny`) | `flutter_frontend/lib/features/analytics/data/waste_cache.dart` → `WasteCache.read / readAny / save / invalidate / clear` |
| Savings detail — re-sync on connectivity | Subscription to the `Stream<bool>` `ConnectivityService.onStatusChange`, automatic reload on coming back online | `flutter_frontend/lib/features/analytics/providers/savings_detail_provider.dart` → constructor + `dispose()` |
| Provider wiring at startup | Injection via `ChangeNotifierProvider.value` and cache cleanup on logout | `flutter_frontend/lib/main.dart` → `_SecondServingAppState.initState` / `onLogout` |
| UI entry point from the dashboard | Tap on the savings card opens `SavingsDetailScreen` (non-blocking load) | `flutter_frontend/lib/features/home/screens/dashboard_screen.dart` |
---

## 6. Local Storage Strategy

### 6.1 Kotlin/Android (Sprint 4 additions)

| Store | Technology | Contents | TTL |
|---|---|---|---|
| `waste_trend_cache` | SharedPreferences | waste trend JSON (month, category, value_lost_cop), cached_months, cached_at_ms | 24 hours |
| `favorite_recipes` table | Room (SQLite) — `AppDatabase` v4→v5 | Per-favorite row: `id`, `name`, `category`, `prep_time_minutes`, `servings`, `image_url`, `inventory_matches`, `saved_at` (epoch ms), `ingredients_json` (Gson-serialized `List<RecipeIngredient>`, nullable), `instructions` (nullable). Index `idx_fav_category` on `category`. | Persistent (no TTL) — only cleared on logout or when the user un-hearts a recipe |
  | `shopping_list_items` table | Room (SQLite) | `id` (UUID), `name`, `isPurchased`, `addedAt` | Persistent (no TTL) — cleared on logout or when items are manually deleted |
  | `pending_operations` table | Room (SQLite) | `id`, `type` (`SHOPPING_ADD`, etc.), `itemId`, `data` | Persistent until synchronized with backend |


### 6.2 Flutter/Android (Sprint 4 additions)
- **Dedicated SQLite store for favorites.** The new **Favorite Recipes** feature persists each favorite as a row in its own database `favorites.db`, managed by the `FavoritesLocalDb` singleton (`sqflite`). The schema mirrors what the UI needs to render the list offline, plus a `saved_at` timestamp and an index on `category` to make the BQ T3.6 aggregation cheap:

  ```dart
  CREATE TABLE favorite_recipes (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    category TEXT NOT NULL,
    prep_time_minutes INTEGER,
    servings INTEGER NOT NULL DEFAULT 1,
    image_url TEXT,
    inventory_matches INTEGER NOT NULL DEFAULT 0,
    saved_at INTEGER NOT NULL
  );
  CREATE INDEX idx_fav_category ON favorite_recipes(category);
  ```

  Unlike Kotlin's Room table, this one does **not** store `ingredients_json` / `instructions`: the recipe detail is served from the existing recipe cache, so favorites stay minimal and never duplicate the detail payload.

- **Local-first writes.** Every mutation in `FavoritesProvider` (`toggle`, `remove`) is written to SQLite **before** the UI is notified, so the heart flips instantly and survives app restarts with no network involved:

  ```dart
  Future<bool> toggle(FavoriteRecipe recipe) async {
    final wasFavorite = _favoriteIds.contains(recipe.id);
    if (wasFavorite) {
      await _db.remove(recipe.id);   // FavoritesLocalDb → SQLite
    } else {
      await _db.add(recipe);
    }
    await load();                     // re-read source of truth
    return !wasFavorite;
  }
  ```

- **In-memory index for O(1) lookups.** On every `load()` the provider rebuilds a `Set<String>` of favorited ids (`_favoriteIds`) so the heart buttons in the recipes list and detail can answer `isFavorite(id)` without touching the database on each `build()`.

- **BQ T3.6 computed in SQL.** The category distribution that powers the favorites insight chart is aggregated directly in SQLite with a `GROUP BY`, not in Dart, so the work scales with the DB engine:

  ```dart
  SELECT category, COUNT(*) AS total
  FROM favorite_recipes
  GROUP BY category
  ORDER BY total DESC;
  ```

- **Notification preferences as key-value.** The new notification-settings screen persists the user's alert configuration in `SharedPreferences` (no DB needed for two scalar values), read on open and written on every change:

  ```dart
  await store.setBool('notif.push_enabled', prefs.pushEnabled);
  await store.setInt('notif.days_before_expiry', prefs.daysBeforeExpiry);
  ```

- **Lifecycle tied to startup and auth.** `FavoritesLocalDb.instance.initialize()` runs inside the startup `Future.wait([...])` in `main()` (so the DB is ready before the first frame), and on logout `FavoritesLocalDb.clear()` + `FavoritesProvider.reset()` are called from the `onLogout` callback alongside `InventoryLocalDb.clear()`, so favorites from a previous account never leak into a new session.

| Store | Technology | Contents | TTL |
|---|---|---|---|
| `favorite_recipes` table | SQLite (`sqflite`) — dedicated `favorites.db` via `FavoritesLocalDb` (schema v1) | Per-favorite row: `id`, `name`, `category`, `prep_time_minutes`, `servings`, `image_url`, `inventory_matches`, `saved_at` (epoch ms). Index `idx_fav_category` on `category`. (Recipe detail is served from the existing recipe cache, so no `ingredients_json`/`instructions` columns.) | Persistent (no TTL) — only cleared on logout or when the user un-hearts a recipe |
| Notification preferences | SharedPreferences | `notif.push_enabled` (bool), `notif.days_before_expiry` (int) | Persistent (no TTL) — user-configurable |


### 6.3 Evidence

| Feature | Storage mechanism | File(s) |
|---|---|---|
| Favorite recipes — local store (schema, CRUD, BQ T3.6 aggregation) | SQLite (`sqflite`), dedicated `favorites.db`, table `favorite_recipes`, index `idx_fav_category`; `GROUP BY category` for the distribution | `flutter_frontend/lib/features/favorites/data/favorites_local_db.dart` → `FavoritesLocalDb.initialize / getAll / getFavoriteIds / add / remove / categoryDistribution / clear` |
| Favorite recipes — local-first read/write ViewModel | Writes to SQLite before notifying; in-memory `Set<String>` of ids for O(1) heart lookups; connectivity-aware | `flutter_frontend/lib/features/favorites/providers/favorites_provider.dart` → `load / toggle / remove / reset` |
| Favorites — row mapping model | `toRow` / `fromRow` SQLite serialization + `fromSummary` / `fromDetail` factories | `flutter_frontend/lib/features/favorites/models/favorite_recipe.dart` |
| Favorites — DB init at startup & cleanup on logout | `FavoritesLocalDb.initialize()` inside the startup `Future.wait`; `clear()` + provider `reset()` on logout | `flutter_frontend/lib/main.dart` → `main()` / `_SecondServingAppState` `onLogout` |
| Notification preferences — persistent key-value | `SharedPreferences` keys `notif.push_enabled` (bool) and `notif.days_before_expiry` (int) | `flutter_frontend/lib/features/notifications/presentation/notification_settings_screen.dart` → `_load / _save` |
| UI entry points (Favorites) | ❤️ icon in the recipes app bar opens `FavoritesScreen`; heart toggle wired in the detail screen | `flutter_frontend/lib/features/recipes/screens/recipes_screen.dart` + `flutter_frontend/lib/features/recipes/screens/recipe_detail_screen.dart` → `_buildFavoriteToggle` |
---

---

## 7. Caching Strategy

### 7.1 Kotlin/Android (Sprint 4 additions)

- **New cache:** `WasteCache` (SharedPreferences) for SavingsDetailScreen waste trend data.
- **Policy:** TTL 24h. Invalidated when user consumes/discards a food item
  (same trigger as SavingsCache.invalidate()).
- **Decision logic in SavingsDetailViewModel:**
  1. If StateFlow already holds Success + WasteCache.isValid() → return immediately
  2. If StateFlow empty but WasteCache.isValid() → populate from cache, no spinner
  3. If cache stale or forceRefresh → show spinner, fetch in parallel, store in cache
- **New cache: Progressive recipe-detail cache** (reusing the `favorite_recipes` table) for offline reading of ingredients and instructions.
- **Policy:** no explicit TTL — the cache is overwritten every time `GET /recipes/{id}` returns successfully. Invalidation is automatic via implicit CASCADE: deleting the row (un-heart, `clear()` on logout) deletes the cache with it.
- **Why piggyback on the favorites table** instead of a dedicated cache table:
  - We only want to cache recipes the user marked as favorites (not every recipe viewed).
  - Avoids a second migration.
  - Free invalidation on un-heart — no separate cleanup logic.
- **Shopping Suggestions Cache (Pair C):** In-memory cache within `ShoppingSuggestionsEngine` storing the top intelligent suggestions (based on frequently consumed items minus current inventory). Implements a 5-minute TTL (`TTL_MS = 5 * 60 * 1000L`) to avoid excessive recomputations, with explicit programmatic invalidation (`invalidateCache()`) triggered on any shopping list mutation.

- **Decision logic in `RecipeViewModel.loadRecipeDetail(id)`:**

  i. If `favoriteRepository.getFavoriteAsRecipe(id)` returns non-null → emit that version immediately (no spinner, no network wait).

  ii. In parallel, try `GET /recipes/{id}`.

  iii. If the network responds, overwrite state with the fresh version and call `updateCachedDetail(recipe)` (no-op if the id is not a favorite).

  iv. If the network fails, keep the state from step (i) — or fall back to the lightweight `Recipe` from the list if there was no cache.

**Cache layers — Sprint 4 Kotlin (consolidated view):**

| Cache | Layer | Store | TTL | Invalidation trigger |
|---|---|---|---|---|
| Savings (BQ T2.4) | L1 — in-memory | `StateFlow` in `SavingsDetailViewModel` | View lifetime | View destroyed |
| Savings (BQ T2.4) | L2 — persistent | `SavingsCache` / `WasteCache` (`SharedPreferences`) | 24 h | `invalidate()` on consume/discard; `clear()` on logout |
| Savings (BQ T2.4) | L3 — network | `AnalyticsRepository.getSavings / getWasteTrend` | n/a | Always source of truth |
| Recipe detail (BQ T3.6) | L1 — progressive | `favorite_recipes` row (`ingredients_json` + `instructions`) | none | CASCADE on un-heart / `clear()` on logout |
| Recipe detail (BQ T3.6) | L2 — network | `GET /recipes/{id}` | n/a | Refreshed on every detail open (write-through to L1 via `updateCachedDetail`) |
| Shopping suggestions (BQ T3.1) | L1 — in-memory | `ShoppingSuggestionsEngine.cachedSuggestions` | 5 min (`TTL_MS = 5 * 60 * 1000L`) | TTL expiry, `invalidateCache()` after every shopping-list mutation, `forceRefresh = true` |
| Shopping suggestions (BQ T3.1) | L0 — source counters | `ConsumptionCache` (`SharedPreferences`, `consumption_cache`) | persistent | Counters incremented on every inventory mutation; cleared on logout |

**Code snippets — key TTL / invalidation logic:**

```kotlin
// app/.../data/WasteCache.kt — 24h TTL keyed by months horizon
class WasteCache(context: Context) {
    companion object {
        private const val TTL_MS = 24L * 60 * 60 * 1000   // 24 horas
        private const val KEY_MONTHS    = "cached_months"
        private const val KEY_CACHED_AT = "cached_at_ms"
    }

    fun get(months: Int): List<WasteAnalyticsItem>? {
        val cachedMonths = prefs.getInt(KEY_MONTHS, -1)
        val cachedAt     = prefs.getLong(KEY_CACHED_AT, 0L)
        if (cachedMonths != months) return null                              // diff horizon → miss
        if (System.currentTimeMillis() - cachedAt > TTL_MS) return null      // TTL expired → miss
        // ... deserialize JSON, return List<WasteAnalyticsItem>
    }

    fun invalidate() = prefs.edit { putLong(KEY_CACHED_AT, 0L) }             // consume / discard
    fun clear()      = prefs.edit { clear() }                                 // logout
}
```

```kotlin
// app/.../shopping/ShoppingSuggestionsEngine.kt — 5-min in-memory TTL, computed on Dispatchers.IO
private var cachedSuggestions: List<String> = emptyList()
private var lastComputedTime: Long = 0
private val TTL_MS = 5 * 60 * 1000L

suspend fun getSuggestions(forceRefresh: Boolean = false): List<String> = withContext(Dispatchers.IO) {
    val now = System.currentTimeMillis()
    if (!forceRefresh
        && (now - lastComputedTime) < TTL_MS
        && cachedSuggestions.isNotEmpty()
    ) {
        return@withContext cachedSuggestions       // hit
    }
    // ... recompute from InventoryRepository + ConsumptionCache, then:
    cachedSuggestions = allSuggestions.take(15).map { /* capitalize */ }
    lastComputedTime  = now
    cachedSuggestions
}

fun invalidateCache() {                            // called on every shopping-list mutation
    lastComputedTime  = 0
    cachedSuggestions = emptyList()
}
```

```kotlin
// app/.../data/repository/FavoriteRecipeRepository.kt — progressive recipe-detail cache
// Step 1: instant local read (returns null if the recipe is not a favorite)
suspend fun getFavoriteAsRecipe(id: String): Recipe? { /* read from Room, deserialize ingredients */ }

// Step 2: fire-and-forget write-through after a successful network detail call.
// No-op if id is not a favorite — so RecipeViewModel can call it unconditionally.
suspend fun updateCachedDetail(recipe: Recipe) {
    val id = recipe.id ?: return
    if (!dao.isFavorite(id)) return
    dao.updateCachedDetail(
        id              = id,
        ingredientsJson = serializeIngredients(recipe.ingredients),
        instructions    = recipe.instructions
    )
}
```

### 7.2 Flutter (Sprint 4 additions)

- **Cache target:** Shopping list suggestions output: a deduplicated list of `ShoppingSuggestion` objects derived from the active inventory, recently consumed items, the ingredients of nearby recipes, and the current shopping list.

  - **Policy:** TTL-based in-memory cache with **content-hash invalidation**. `ShoppingSuggestionsService.generate()` hashes its four input collections; if the hash matches the last computation **and** the cached entry is younger than 5 minutes, the memoized result is returned without recomputing. Otherwise the engine recomputes and stores a new entry. The cache is **explicitly invalidated** by `ShoppingListProvider` on every mutation (`addManual`, `addFromSuggestion`, `togglePurchased`, `remove`, `clearPurchased`).

  | Layer | Store | TTL | Invalidation trigger |
  |---|---|---|---|
  | L1 — In-memory UI state | `_currentSuggestions` inside `ShoppingListProvider` | Screen lifetime | Cleared when the provider is disposed |
  | L2 — In-memory memoization | `_cache` (`_CacheEntry`) inside `ShoppingSuggestionsService` | 5 minutes (`defaultTtl`) | TTL expiry, content-hash mismatch, or explicit `invalidateCache()` |
  | L2 — Source data | `shopping_list_items` (SQLite via `LocalShoppingListService`) | Persistent | Local-first writes + offline queue (`pending_operations`) |
  | L3 — Network | Backend AWS (`/api/v1/shopping-list/*`) | N/A | Used only as the sync sink when connectivity returns |

  - **Cache decision logic in `ShoppingSuggestionsService.generate()`:**
    a. Compute hash `H` over `(inventory ids+quantities, recently-consumed ids+names, recipe ids, current-list ids+purchased flags)`.
    b. If `_cache != null` AND not expired (`now − createdAt ≤ 5 min`) AND `_cache.inputsHash == H`, increment `cacheHits++` and return the memoized list.
    c. Otherwise increment `cacheMisses++`, call `_compute(...)` (the actual deduplication + per-source iteration), and store the new entry with `createdAt = now` and `inputsHash = H`.
    d. When the user mutates the list, the provider calls `_suggestions.invalidateCache()` so the next `refreshSuggestions` always reflects the latest local state — even before the offline queue is drained to the backend.

  - **Invalidation triggers:** The suggestions cache is invalidated by (1) TTL expiry (5 min), (2) content-hash mismatch (inventory, recipes or the list itself changed), or (3) explicit `invalidateCache()` from `ShoppingListProvider` after every write. The cache lives in memory only, so it is naturally cleared on cold start — no stale cross-session state can survive.

  - **Impact:** Opening the shopping list, pulling to refresh, or returning from background no longer triggers a recomputation of suggestions when nothing has changed: the second call onwards is served from memory in O(1). When the user is offline, the same cached suggestions are still shown (the engine reads only local data), so the feature remains fully usable without connectivity. Cache effectiveness is observable through `cacheHits` / `cacheMisses` counters exposed by the service.

### 7.3 Evidence

**Kotlin/Android (Sprint 4 additions)**

| Cache | Policy | File(s) |
|---|---|---|
| Savings analytics (BQ T2.2 / Sprint 3 — reused by T2.4) — Pair A | SharedPreferences `savings_analytics_cache`, TTL 24 h, keyed by `(month, year)`; `invalidate()` on every `consume`/`discard`; `clear()` on logout | `app/src/main/java/com/app/secondserving/data/SavingsCache.kt` → `get / put / invalidate / clear / isValid` |
| Waste trend (BQ T2.4) — Pair A | SharedPreferences `waste_trend_cache`, TTL 24 h, keyed by `months`; Gson-serialized `List<WasteAnalyticsItem>`; same invalidation triggers as `SavingsCache` | `app/src/main/java/com/app/secondserving/data/WasteCache.kt` → `get(months) / put / invalidate / clear / isValid(months)` |
| Progressive recipe-detail cache (BQ T3.6) — Pair B | Piggybacked on the `favorite_recipes` Room table (columns `ingredients_json` + `instructions`); no TTL — overwritten on every successful `GET /recipes/{id}`; CASCADE-invalidated on un-heart / logout | `app/src/main/java/com/app/secondserving/data/repository/FavoriteRecipeRepository.kt` → `getFavoriteAsRecipe(id) / updateCachedDetail(recipe)` · `app/src/main/java/com/app/secondserving/ui/recipes/RecipeViewModel.kt` → `loadRecipeDetail(id)` (cache-first then network) |
| Consumption stats (feeds BQ T3.1) — Pair C | SharedPreferences `consumption_cache`, no TTL — append-only `added_<cat>` / `consumed_<cat>` counters incremented on every inventory mutation; cleared on logout | `app/src/main/java/com/app/secondserving/data/ConsumptionCache.kt` → `incrementAdded / incrementConsumed / getStats / clear` |
| Shopping suggestions (BQ T3.1) — Pair C | In-memory cache inside `ShoppingSuggestionsEngine`, TTL 5 min (`TTL_MS = 5 * 60 * 1000L`), `forceRefresh` override, explicit `invalidateCache()` on every list mutation; compute dispatched on `Dispatchers.IO` | `app/src/main/java/com/app/secondserving/shopping/ShoppingSuggestionsEngine.kt` → `getSuggestions(forceRefresh) / invalidateCache()` |

**Flutter (Sprint 3 cache still used in Sprint 4)**

- `ShoppingSuggestionsService.dart` (`generate()` with hit/miss decision, `_compute()`, `invalidateCache()`, `cacheHits` / `cacheMisses`, `_computeInputsHash()`, 5-minute `defaultTtl`); `ShoppingListProvider.dart` (calls `_suggestions.invalidateCache()` on `addManual`, `addFromSuggestion`, `togglePurchased`, `remove`, `clearPurchased`); `LocalShoppingListService.dart` (SQLite source of truth for the cache inputs, `getAll()`, `upsert()`, `enqueuePendingOperation()`); `AppDatabase.dart` (`shopping_list_items` table at `_dbVersion = 2`).


## 8. Micro-optimization

### Kotlin

#### PPoF #1 — Recomposition reduction on FavoritesSection (Gabriela / Pair B)

**Category:** Excessive recompositions in a LazyColumn under frequent state changes (toggling favorites, switching chip filter, OfflineBanner animations).

**Hypothesis.** The Favoritos LazyColumn could be re-rendering every visible row whenever the parent recomposed (chip switch, favorite toggle, `isOnline` change). Without `key=` on `items()`, Compose cannot preserve identity across compositions. In addition, the BQ chart aggregation (`groupingBy { it.category }.eachCount()`) was being recomputed on every parent recomposition.

**Tooling.** Compose Compiler Metrics enabled via the `composeCompiler { reportsDestination / metricsDestination }` extension in `app/build.gradle.kts` (Kotlin 2.0+ syntax). Generates two files per build: `app_debug-composables.txt` and `app_debug-classes.txt`. Snapshots saved as `_BEFORE.txt` and `_AFTER.txt` in `app/build/compose_reports/`. Layout Inspector with "Show Recomposition Counts" used to validate at runtime.

**BEFORE — type stability** (excerpt from `app_debug-classes_BEFORE.txt`):

| Type | Stability | Note |
|------|-----------|------|
| `FavoriteRecipeUi` | stable (with `<runtime stability> = Stable` marker) | Auto-inferred by the compiler — all fields are primitive / `String`. The runtime marker indicates Compose added a dynamic check. |
| `FavoritesUiState` | unstable | `List<FavoriteRecipeUi>` and `Set<String>` are unstable in Compose by default. |

**BEFORE — Composable skippability:**

| Composable | Status | Notable param |
|------------|--------|---------------|
| `FavoriteListItem` | restartable skippable | `onRemove: Function0<Unit>` (inline lambda in `items()`) |
| `FavoritesContent` | restartable skippable | `unstable favorites: List<FavoriteRecipeUi>` |
| `CategoryDistributionChart` | restartable skippable | `unstable distribution: List<FavoriteCategoryCount>` |

**Changes applied (4 surgical edits, scoped to 2 files):**

1. `@Immutable` annotation on `FavoriteRecipeUi` — declares explicitly what the compiler was already inferring, protecting against future refactors.
2. `key = { it.recipeId }` and `contentType = { "favorite_row" }` on the LazyColumn's `items()` call.
3. BQ aggregation wrapped in `remember(state.favorites) { … }` — only recomputes when the list reference changes (i.e., when the Room `Flow` emits).
4. `FavoriteListItem` signature changed from `onRemove: () -> Unit` to `onRemove: (String) -> Unit`. The parent now passes a single stable hoisted reference instead of creating `{ onRemove(fav.recipeId) }` on every iteration.

**Example diff (representative):**

```kotlin
// BEFORE
items(favorites) { fav ->
    FavoriteListItem(fav = fav, onRemove = { onRemove(fav.recipeId) })
}

val distribution = state.favorites
    .groupingBy { it.category }
    .eachCount()
    .map { (cat, count) -> FavoriteCategoryCount(cat, count) }
    .sortedByDescending { it.total }

// AFTER
items(
    items = favorites,
    key = { it.recipeId },
    contentType = { "favorite_row" }
) { fav ->
    FavoriteListItem(fav = fav, onRemove = onRemove)
}

val distribution = remember(state.favorites) {
    state.favorites
        .groupingBy { it.category }
        .eachCount()
        .map { (cat, count) -> FavoriteCategoryCount(cat, count) }
        .sortedByDescending { it.total }
}
```
**AFTER — delta observable in compose_reports:**

| Type / Composable | Before | After |
|-------------------|--------|-------|
| `FavoriteRecipeUi` | stable + `<runtime stability> = Stable` marker | stable (no marker — declared via `@Immutable`) |
| `FavoriteListItem.onRemove` | `Function0<Unit>` (inline lambda) | `Function1<String, Unit>` (hoisted lambda) |
| Skippability of the rest | restartable skippable | restartable skippable (preserved) |

**Honest interpretation.** The Compose Compiler had already correctly inferred the stability of `FavoriteRecipeUi` (all fields are stable types), so the delta in `compose_reports` is small — the `@Immutable` annotation only removes the runtime stability check. The **real win is at runtime**, observable in Layout Inspector → "Show Recomposition Counts":

- `key=` preserves identity: when toggling a favorite in the middle of the list, only that row recomposes, not all of them.
- `contentType=` enables type-based recycling in `LazyListLayout`.
- `remember(state.favorites)` avoids recomputing the aggregation on every parent recomposition.

**Profiling tool evidence — Layout Inspector runtime counts.** Captured on a Xiaomi Nothing A001T (API 36) with Android Studio Meerkat 2024.3 (embedded Layout Inspector + "Show Recomposition Counts"). Same test script executed BEFORE and AFTER the four changes; APK rebuilt and reinstalled between runs.

| Component | BEFORE | AFTER |
|---|---|---|
| `FavoritesContent` | count 6, skips 0 | count 8, skips 0 |
| `LazyColumn` | count 6, skips 5 (83% skip ratio) | count 8, skips 7 (**87.5% skip ratio**) |
| `BqInsightCard` | count 5, skips 0 | count 7, **skips 1** |
| `CategoryDistributionChart` | count 5 | count 7 |
| `FavoriteListItem` (representative row) | count 3, skips 3 | count 5 |

Total recompositions are slightly higher in AFTER because the test script involved one extra scroll cycle in that run; what matters is the **skip ratio rising** on `LazyColumn` (83% → 87.5%) and the **emergence of skips on `BqInsightCard`** (0 → 1), confirming `remember(state.favorites)` is preventing the BQ aggregation from re-running on every parent recomposition. Screenshots committed in the `kotlin_frontend` repo at `docs/sprint4/`:

**BEFORE:**

![before_favoritos_recomp](https://github.com/user-attachments/assets/5f855a34-3d12-40fa-819d-2084bc45a71e)

**AFTER:**

![after_favoritos_recomp](https://github.com/user-attachments/assets/68f24237-f13e-4391-bd0d-b691a1bdaae4)


**Test script** (same device, same actions, before and after):

1. Cold start + login.
2. Mark 4–6 recipes as favorites (varying categories).
3. Activate the "Favoritos" chip.
4. Scroll the list end-to-end.
5. Toggle a favorite in the middle of the list, then re-mark it.
6. Capture the "Recompositions" column from Layout Inspector.

**Honest conclusions:**

- Declarative annotations (`@Immutable`) did not move the needle because the compiler already inferred correctly — but they document the contract.
- The measurable wins are at runtime, not in the static report. This is the class lesson: measure before and after, do not assume.
- The `composeCompiler` block is left in `build.gradle.kts` for future iterations (harmless at runtime).

#### PPoF checklist mapping (Kotlin)

| Pitfall (class notes) | Status in this exercise |
|-----------------------|-------------------------|
| #1 Excessive recompositions | Root cause — addressed with `key=`, `contentType=`, `remember(...)` |
| #2 Heavy build()/composition | Not relevant (Compose builds are cheap when skippable) |
| #3 Object allocation in hot paths | Reduced via hoisted lambdas (no per-row closure) |
| #4 Overdraw | Out of scope for this PPoF — addressed by **PPoF #2 (Juan / Pair A)** below |
| #5 Large lists without recycling | LazyColumn already uses lazy layout; reinforced with `contentType=` |

#### PPoF #2 — Overdraw reduction on root Scaffold + InventoryCard (Juan / Pair A)

**Category:** PPoF #4 — Overdraw on a list-heavy screen (`InventoryScreen`) and, transitively, across every destination that shared the root `Scaffold` (Home, Despensa, Recetas, Perfil).

**Hypothesis.** Two stacked causes produced 4–5 layers of overdraw (Debug GPU Overdraw → light red / dark red) on the inventory cards:

1. The root `Scaffold` in `MainActivity.kt` did not set `containerColor` explicitly, so Compose used the Material3 default (`colorScheme.background`, opaque). Every destination therefore inherited an extra solid layer under whatever it painted itself.
2. Inside `InventoryScreen.kt`, the `InventoryCard` composable used a Material3 `Card` + an inner `Surface` for the urgency badge + `Modifier.background()` for the hero zone, on top of an outer `Column` with `.background(BackgroundColor)`. Each of those is a separate paint pass.

**Tooling.** Developer Options → **Debug GPU Overdraw** (color coding: 1× transparent, 2× blue, 3× green, 4× light red, 5+× dark red). Snapshots taken on the same device, same data, same screens, before and after each change. Three target screens captured: `HomeScreen` (grid-wide overdraw), `InventoryScreen` "Mi Despensa" (the worst red), and `SavingsDetailScreen` (kept as control — must not change).

**Code smell #1 — `MainActivity.kt` (root Scaffold).** No explicit `containerColor`, so M3 fell back to the opaque default and painted it under every destination.

```kotlin
// BEFORE
Scaffold(
    modifier = Modifier.fillMaxSize(),
    bottomBar = { NavigationBar(containerColor = Color.White) { /* ... */ } }
) { innerPadding -> /* ... */ }

// AFTER
Scaffold(
    modifier = Modifier.fillMaxSize(),
    bottomBar = { NavigationBar(containerColor = Color.White) { /* ... */ } },
    containerColor = Color.Transparent
) { innerPadding -> /* ... */ }
```

**Code smell #2 — `InventoryScreen.kt` outer Column background.** The screen-level `Column` was painting its own opaque background on top of the (now transparent) Scaffold, re-introducing the very layer the Scaffold fix had just removed:

```kotlin
// BEFORE
Column(
    modifier = Modifier
        .fillMaxSize()
        .background(BackgroundColor)   // redundant after the Scaffold fix
        .padding(16.dp)
)

// AFTER
Column(
    modifier = Modifier
        .fillMaxSize()
        .padding(16.dp)
)
```

The `BackgroundColor` constant was the only consumer of that color, so it was removed too (dead code cleanup).

**Code smell #3 — `InventoryCard` redundant layers.** Material3 `Card` already paints a background; on top of that the composable was stacking another `Modifier.background()` for the hero zone and a `Surface` for the urgency badge. Each of those introduces an extra `RenderObject` and an extra paint pass.

```kotlin
// BEFORE — InventoryCard (simplified)
Card(
    modifier = Modifier
        .fillMaxWidth()
        .clickable(onClick = onClick),
    colors = CardDefaults.cardColors(containerColor = CardColor),
    shape = RoundedCornerShape(16.dp)
) {
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(130.dp)
            .background(Color(0xFFF0F0F0))   // hero: stacks on top of Card
    ) {
        Text(emoji, fontSize = 32.sp, modifier = Modifier.align(Alignment.Center))
        Surface(
            color = urgencyColor,             // badge: a full Surface for a chip
            shape = RoundedCornerShape(12.dp),
            modifier = Modifier.align(Alignment.TopEnd).padding(8.dp)
        ) {
            Text(daysLabel, color = Color.White, /* ... */)
        }
    }
    Column(modifier = Modifier.padding(10.dp)) { /* name, quantity, progress, tip */ }
}

// AFTER — InventoryCard (simplified)
Column(
    modifier = Modifier
        .fillMaxWidth()
        .clip(RoundedCornerShape(16.dp))
        .clickable(
            interactionSource = remember { MutableInteractionSource() },
            indication = null,
            onClick = onClick
        )
) {
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(130.dp)
            .drawBehind { drawRect(color = Color(0xFFF0F0F0)) }   // hero: 1 paint, no Card/Surface
    ) {
        Text(emoji, fontSize = 32.sp, modifier = Modifier.align(Alignment.Center))
        Box(
            modifier = Modifier
                .align(Alignment.TopEnd)
                .padding(8.dp)
                .drawBehind {
                    drawRoundRect(
                        color = urgencyColor,
                        cornerRadius = CornerRadius(12.dp.toPx())   // badge: drawn directly
                    )
                }
                .padding(horizontal = 8.dp, vertical = 4.dp)
        ) {
            Text(daysLabel, color = Color.White, /* ... */)
        }
    }
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .drawBehind { drawRect(color = CardColor) }             // content: 1 paint, no Card
            .padding(10.dp)
    ) { /* name, quantity, progress, tip */ }
}
```

**Why this works (techniques from class).**

- `containerColor = Color.Transparent` on the root `Scaffold` lets every destination inherit the window's solid background directly — one layer instead of two.
- `Modifier.drawBehind { drawRect(...) }` paints onto the **parent's** canvas without introducing a new `RenderObject` (which is what `Card` / `Surface` / `Modifier.background()` do).
- `Modifier.clip(RoundedCornerShape(16.dp))` performs corner masking on a single layer — no extra `Surface` needed just to round corners.

**Profiling tool evidence — Debug GPU Overdraw layer counts.** Captured on the same device, same data, same Debug GPU Overdraw setting, before and after the changes.

| Screen / region | BEFORE | AFTER |
|---|---|---|
| HomeScreen — savings card area | 3–4× (light red) | 1–2× (transparent / blue) |
| InventoryScreen — `InventoryCard` (hero + content) | 4–5× (light red → dark red on the badge) | 2–3× (blue / green) |
| InventoryScreen — empty area between cards | 2–3× | 1× (transparent) |
| SavingsDetailScreen (control) | 1–2× | 1–2× (unchanged — as expected) |

**BEFORE:**

<img width="240" height="500" alt="image" src="https://github.com/user-attachments/assets/eb554941-9a18-495e-b315-4ad2978b699f" />
<img width="240" height="500" alt="image" src="https://github.com/user-attachments/assets/2cfcabe4-f5ba-479f-9f25-ff6d55d63952" />
<img width="240" height="500" alt="image" src="https://github.com/user-attachments/assets/81370d41-0652-458a-8d12-8d9649bd972c" />


**AFTER:**


<img width="240" height="500" alt="image" src="https://github.com/user-attachments/assets/56986427-dae1-414b-901b-c62be7385a5c" />
<img width="240" height="500" alt="image" src="https://github.com/user-attachments/assets/791d2805-2cc3-4331-bcdd-8054fd645a90" />
<img width="240" height="500" alt="image" src="https://github.com/user-attachments/assets/7a950c5a-8825-4aeb-844c-9ebb58a6eb17" />


**Honest conclusions.**

- The fix is two-staged but **complementary**: the root-`Scaffold` change alone removed one layer everywhere, but the inventory cards still showed red because the per-card layering was the dominant cost. Refactoring `InventoryCard` to `drawBehind` closed the second gap.
- The control screen (`SavingsDetailScreen`) did not change, which validates that the optimization is targeted and not a side-effect of theming.
- Some residual overdraw remains (BottomBar shadow, ripple indications, the gradient header on Home). Those are intentionally out of scope — chasing them further would require redesigning components owned by other pairs, with diminishing returns.
- Trade-off of `drawBehind`: we lose Material3's automatic elevation shadow on the card. The result is a flatter card, which matches the existing Compose / Material You direction and the rest of the screen's flat aesthetic — judged acceptable for this iteration.

#### PPoF checklist mapping (Kotlin — overdraw, PPoF #2)

| Pitfall (class notes) | Status in this exercise |
|-----------------------|-------------------------|
| #1 Excessive recompositions | Out of scope for this PPoF — covered by **PPoF #1 (Gabriela / Pair B)** above |
| #2 Heavy `build()`/composition | Not relevant — change is a paint-time optimization, not a composition-time one |
| #3 Object allocation in hot paths | Not relevant — `drawBehind` lambdas are stable closures, no per-frame allocations |
| **#4 Overdraw** | **Root cause — fixed in this PR (root Scaffold + `InventoryCard`)** |
| #5 Large lists without recycling | Already addressed — `LazyVerticalGrid` lazy layout preserved; only the per-card painting changed |



### Flutter

#### PPoF #1 — dashboard_screen.dart excessive rebuild

##### Diagnosis (BEFORE)

App launched with `flutter run --profile` and inspected with Flutter DevTools → Performance tab.

##### Evidence captured
<img width="1904" height="829" alt="Captura de pantalla 2026-05-22 145900" src="https://github.com/user-attachments/assets/8d72a0a1-2c0a-45d6-94ed-6ba81792f83d" />
<img width="1904" height="848" alt="Captura de pantalla 2026-05-22 145926" src="https://github.com/user-attachments/assets/f52f32dd-0fe8-4740-a205-fa24864ccff4" />
<img width="1908" height="566" alt="Captura de pantalla 2026-05-22 145938" src="https://github.com/user-attachments/assets/2075b96c-7569-468d-82f7-d8656151ecad" />
<img width="1914" height="934" alt="Captura de pantalla 2026-05-22 145952" src="https://github.com/user-attachments/assets/411b1761-2290-4201-b808-eedfc46e5e1b" />



| Indicator | Value |
|---|---|
| Average FPS | **52 FPS** |
| Build phase | 7.9 ms |
| Paint phase | **16.1 ms** |
| Raster phase | **19.9 ms** |
| DevTools warnings | `UI Jank Detected` + `Raster Jank Detected` |
| Rebuild Stats (selected frame) | `0` for every widget |

##### Interpretation

- The **Build phase was not the bottleneck** → excessive rebuilds (PPoF #1) was **discarded** as the root cause.
- The bottleneck was clearly on the **paint/raster side**, which points directly to **PPoF #4: Overdraw** — the GPU is repainting too many overlapping opaque layers per frame.

##### Code smell found

The dashboard used the same anti-pattern repeated in 4 places:

```dart
Container(
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(16),
    boxShadow: [
      BoxShadow(
        color: Colors.black.withValues(alpha: 0.06),
        blurRadius: 16,
        offset: const Offset(0, 4),
      ),
    ],
  ),
  child: ...,
)
```

Each `BoxShadow` with `blurRadius` forces the GPU to perform a `saveLayer` + Gaussian blur, which is expensive and scales with the painted area. With several of these stacked on top of a gradient background and a `RefreshIndicator`, the raster thread was missing the 16 ms budget per frame.

##### Micro-optimization applied

All changes were made in `lib/features/home/screens/dashboard_screen.dart`.

| # | Location | Before | After | Rationale |
|---|---|---|---|---|
| 1 | `_buildStatsCard` (savings / CO₂ card) | `Container + BoxDecoration + boxShadow blur:16` | `Material + elevation:2` | Native compositor shadows instead of GPU blur |
| 2 | `_ExpiringItemCard` (× N items in carousel) | `Container + BoxDecoration + boxShadow blur:10` | `RepaintBoundary` + `Material + elevation:2` + `DecoratedBox` for the badge | Isolate repaint per card + cheaper shadow + flatter hierarchy |
| 3 | "Plan de hoy" recipe card | `Container + BoxDecoration + boxShadow blur:12` | `Material + elevation:2` | Same rationale as #1 |
| 4 | Empty-state container ("No hay plan") | `Container + BoxDecoration` (redundant) | Plain `Material` | Remove a redundant render layer |

##### Why this works (techniques from class)

- **Material elevation** uses native Skia shadow primitives instead of a `saveLayer` + Gaussian blur → much cheaper for the GPU.
- **`RepaintBoundary`** isolates each card in its own layer: scrolling or animating one card does not invalidate the others.
- **`DecoratedBox + Padding`** instead of `Container` removes one `RenderObject` from the tree → flatter hierarchy, shorter layout/paint walk.

##### Example diff (representative)

```dart
// BEFORE
Container(
  padding: const EdgeInsets.symmetric(vertical: 20, horizontal: 24),
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(20),
    boxShadow: [
      BoxShadow(
        color: Colors.black.withValues(alpha: 0.06),
        blurRadius: 16,
        offset: const Offset(0, 4),
      ),
    ],
  ),
  child: Row(...),
)

// AFTER
Material(
  color: Colors.white,
  elevation: 2,
  shadowColor: Colors.black.withValues(alpha: 0.12),
  borderRadius: BorderRadius.circular(20),
  child: Padding(
    padding: const EdgeInsets.symmetric(vertical: 20, horizontal: 24),
    child: Row(...),
  ),
)
```

##### Results (AFTER)

Same device, same scenario (scroll up/down on the dashboard for ~3 seconds), same DevTools setup.

<img width="1886" height="789" alt="Captura de pantalla 2026-05-22 151048" src="https://github.com/user-attachments/assets/bb3b56a9-7efd-4ecf-a3ea-e6fe287571e4" />
<img width="1918" height="660" alt="Captura de pantalla 2026-05-22 151110" src="https://github.com/user-attachments/assets/b9653836-d80e-416d-9eeb-016e91fae606" />
<img width="1915" height="554" alt="Captura de pantalla 2026-05-22 151120" src="https://github.com/user-attachments/assets/7643403f-19cf-4694-9fed-3622564227ad" />
<img width="1902" height="549" alt="Captura de pantalla 2026-05-22 151129" src="https://github.com/user-attachments/assets/92c98dee-dc47-49f7-8236-1b60207e2909" />


| Metric | BEFORE | AFTER | Δ |
|---|---|---|---|
| Average FPS | 52 | **57** | **+9.6 %** |
| Build phase | 7.9 ms | **1.4 ms** | **−82 %** |
| Paint + Raster | 16.1 + 19.9 ms | **20.2 ms** (combined) | **≈ −44 %** |
| `UI Jank Detected` | Yes | **No** | Removed |
| `Raster Jank Detected` | Yes | Yes (reduced) | Partially resolved |
| `_ExpiringItemCard` rebuilds on selected frame | n/a | **0 / 24 instances** | `RepaintBoundary` working |

##### Honest conclusions

- The micro-optimization **achieved a measurable improvement** with a minimal, surgical change (only one file touched).
- The **UI thread bottleneck disappeared** (UI Jank gone, Build down 82 %).
- A **residual Raster Jank** remains, caused by other overdraw sources we deliberately left out of scope (background gradient, `RefreshIndicator`, image layers). This confirms the lesson from class: *micro-optimizations have a real but bounded impact; always measure before and after, and keep iterating only where the data justifies it*.

##### PPoF checklist mapping (Flutter — dashboard)

| Pitfall (class notes) | Status in this exercise |
|---|---|
| #1 Excessive rebuilds | Discarded by Rebuild Stats evidence |
| #2 Heavy `build()` methods | Not relevant (build = 1.4 ms after) |
| #3 Object allocation in hot paths | Already addressed with `const` constructors |
| **#4 Overdraw** | **Root cause — fixed in this PR** |
| #5 Large lists without recycling | Already using `ListView.builder` |



#### PPoF #2 — Sequential `await` calls during startup (Jesed)

**Category:** Startup latency · UI / first frame

**Location:** `lib/main.dart`, `main()` (lines 48–57)

**Problem:** `main()` ran six initializations **sequentially** before `runApp()`
(`SystemChrome.setPreferredOrientations`, `initializeDateFormatting`,
`LocalNotificationsService.initialize`, `ConnectivityService.initialize`,
`InventoryLocalDb.initialize`, `FavoritesLocalDb.initialize`). Because each one was
`await`-ed one after another, their I/O times **added up**, delaying the first
visible frame.

**Fix:** the six `await` calls were replaced by a single `await Future.wait([...])`,
running the initializations **in parallel**. They are independent of each other, so
their I/O waits (SQLite database open, plugin platform channels, locale loading)
overlap. They are kept **before `runApp()`** on purpose, because `initState()` of
`SecondServingApp` depends on them being ready (notification stream subscription,
`ConnectivityProvider`, and `InventoryLocalDb` access — whose `_required` getter
throws a `StateError` if the DB is not initialized). Deferring them after `runApp()`
would have risked race conditions; parallelizing preserves the same ordering
guarantees and behavior.

```dart
// BEFORE (sequential)                          // AFTER (parallel)
await SystemChrome.setPreferredOrientations();   await Future.wait([
await initializeDateFormatting('es', null);        SystemChrome.setPreferredOrientations([DeviceOrientation.portraitUp]),
await LocalNotificationsService...initialize();    initializeDateFormatting('es', null),
await _connectivityService.initialize();           LocalNotificationsService.instance.initialize(),
await InventoryLocalDb.instance.initialize();      _connectivityService.initialize(),
await FavoritesLocalDb.instance.initialize();      InventoryLocalDb.instance.initialize(),
                                                   FavoritesLocalDb.instance.initialize(),
                                                 ]);
```

**Profiling methodology:** `flutter run --profile --trace-startup` → reads
`build/start_up_info.json`. Profile mode, **cold start**, 3 runs, median reported.

**Metrics — BEFORE (median of 3 runs)**

| Metric | Median |
|---|---|
| `timeToFrameworkInitMicros` | 645.28 ms |
| `timeToFirstFrameRasterizedMicros` | 775.22 ms |
| `timeToFirstFrameMicros` | 432.16 ms |

**Metrics — AFTER (median of 3 runs)**

| Metric | Median |
|---|---|
| `timeToFrameworkInitMicros` | 517.25 ms |
| `timeToFirstFrameRasterizedMicros` | 626.02 ms |
| `timeToFirstFrameMicros` | 360.71 ms |

**Comparison (medians)**

| Metric | Before | After | Improvement |
|---|---|---|---|
| `timeToFrameworkInitMicros` | 645.28 ms | 517.25 ms | **−128.03 ms (−19.8 %)** |
| `timeToFirstFrameRasterizedMicros` | 775.22 ms | 626.02 ms | **−149.20 ms (−19.2 %)** |
| `timeToFirstFrameMicros` | 432.16 ms | 360.71 ms | −71.45 ms (−16.5 %) |

**Conclusions of this micro-optimization:**
- **Framework init dropped ~20 %** (645 → 517 ms) — this is the phase where the six
  `await` calls lived; overlapping their I/O waits shortens the pre-`runApp()` window.
- **Time to pixels on screen dropped ~19 %** (775 → 626 ms), so the init improvement
  translates into a faster perceived startup.
- The gain (~19–20 %) is smaller than the theoretical sum of the six times because
  part of the work is CPU-bound (serialized on the single isolate) and one operation
  dominates the `Future.wait`; even so, the ~130–150 ms cut is consistent across runs.
- **No regressions:** all initializations still complete before `runApp()`, preserving
  the `initState()` dependencies. `flutter analyze` → *No issues found*.

#### PPoF #3 — Excessive rebuilds + per-frame recomputation in RecipesScreen (Miguel)

**Category:** UI / rebuilds · Compute in providers

**Location:** `lib/features/recipes/screens/recipes_screen.dart`, `_buildIngredientChips()`
· `lib/features/inventory/providers/inventory_provider.dart`

**Problem:** `_buildIngredientChips()` read the inventory with
`context.watch<InventoryProvider>().expiringItems`, so the widget **rebuilt on any**
notification from the provider (not just changes to the expiring list). On top of that,
it recomputed `map → toSet → take → toList` **on every `build()`**, allocating
intermediate `List`/`Set` objects each frame. This wastes CPU and adds GC pressure,
showing up as occasional jank on the recipes screen.

**Fix:** `context.watch` was replaced by `context.select`, which listens **only** to a
**memoized getter** `topExpiringIngredientNames` added to `InventoryProvider`. The getter
caches the computed `List<String>` and recomputes **only when the underlying
`_expiringItems` reference changes** (identity check). Result: (1) `select` filters out
irrelevant provider notifications → fewer rebuilds; (2) the `map/toSet/take/toList`
pipeline no longer runs on every frame → no per-frame allocations.

```dart
// BEFORE — recipes_screen.dart
final inventoryItems = context.watch<InventoryProvider>().expiringItems;
final ingredients = inventoryItems
    .map((item) => item.name)
    .toSet()
    .take(8)
    .toList();

// AFTER — recipes_screen.dart
final ingredients = context.select<InventoryProvider, List<String>>(
  (p) => p.topExpiringIngredientNames,
);

// AFTER — inventory_provider.dart (memoized getter)
List<String>? _cachedChipNames;
List<InventoryItem>? _lastExpiringRef;

List<String> get topExpiringIngredientNames {
  if (identical(_lastExpiringRef, _expiringItems) && _cachedChipNames != null) {
    return _cachedChipNames!;
  }
  _lastExpiringRef = _expiringItems;
  _cachedChipNames = _expiringItems.map((i) => i.name).toSet().take(8).toList();
  return _cachedChipNames!;
}
```
Profiling methodology: flutter drive --driver=test_driver/integration_test.dart --target=integration_test/recipes_perf_test.dart --profile --no-dds →
binding.watchPerformance writes build/integration_response_data.json. Profile mode,
scroll scenario (5 flings on the recipes list), 3 runs, median reported. Rebuild count
cross-checked in DevTools (debug) with Track Widget Builds.

Metrics — BEFORE (median of 3 runs)

| Metric | Median |
|---|---|
| `average_frame_build_time_millis` | 1.364 ms |
| `90th_percentile_frame_build_time_millis` | 2.441 ms |
| `99th_percentile_frame_build_time_millis` | 14.839 ms |
| `missed_frame_build_budget_count` | 1 |

Metrics — AFTER (median of 3 runs)


| Metric | Median |
|---|---|
| `average_frame_build_time_millis` | 1.291 ms |
| `90th_percentile_frame_build_time_millis` | 2.229 ms |
| `99th_percentile_frame_build_time_millis` | 11.063 ms |
| `missed_frame_build_budget_count` | 0 |

Comparison (medians)


| Metric | Before | After | Improvement |
|---|---|---|---|
| `average_frame_build_time_millis` | 1.364 ms | 1.291 ms | −0.073 ms (−5.4 %) |
| `90th_percentile_frame_build_time_millis` | 2.441 ms | 2.229 ms | −0.212 ms (−8.7 %) |
| `99th_percentile_frame_build_time_millis` | 14.839 ms | 11.063 ms | **−3.776 ms (−25.4 %)** |
| `missed_frame_build_budget_count` | 1 | 0 | **−1 janky frame** |

Conclusions of this micro-optimization:

The worst frames improved the most: the 99th-percentile build time dropped ~25 % (14.84 → 11.06 ms) and janky frames went 1 → 0 — exactly the frames where the per-frame recompute and extra rebuilds used to cost the most.
Average build time was already low (~1.3 ms, far under the 16 ms budget), so its change is small (~5 %): a pure-scroll scenario rarely triggers an InventoryProvider change, which is the case the select switch mainly protects against.
The qualitative win is in rebuilds: with context.select + the memoized getter, _buildIngredientChips no longer rebuilds on unrelated provider notifications nor reallocates List/Set every frame, cutting CPU work and GC pressure (verified with Track Widget Builds).
No regressions: behavior and chips are identical. flutter analyze → No issues found.

## 9. Ethics video

https://youtu.be/JFhaAfB3Evc

## 10. Value Proposition

**SecondServing turns a household chore — keeping track of what food you have and when it expires — into a measurable reduction of money and resources thrown out.** The product positions itself between a passive shopping list and a heavyweight meal-planner: it requires no manual data entry (OCR receipt scanning fills the inventory), no recipe browsing (the engine suggests dishes from what is already in the fridge), and no spreadsheets (the monthly savings card translates behavior into pesos saved).

### Anchored in implemented features

- **Sprint 2 baseline:** OCR receipt scanning (ML Kit), weather-aware storage recommendations (OpenWeatherMap + GPS), shelf-life prediction across 10 food categories × 3 storage modes, expiration notifications (Firebase Cloud Messaging).
- **Sprint 3:** Smart Shopping List generated from consumed inventory + missing recipe ingredients, user clustering (Proactive / Neutral / Passive) from notification + cooking behavior, monthly savings card on Home.
- **Sprint 4:** 3-month savings trend with category breakdown (BQ T2.4), Favorite Recipes with on-device category distribution (BQ T3.6), per-feature weekly usage histogram (BQ T3.1), notification response-time distribution (BQ T3.4) to fine-tune when alerts fire.

### Anchored in implemented BQs

The business questions are not analytics for their own sake — they close the product loop:

- **T2.4** answers *"is my behavior actually changing?"* with a 3-month trend; if waste keeps rising, the recommendation engine retunes priorities.
- **T3.6** answers *"which kinds of recipes do users actually save?"* — the explicit-intent signal that improves recommendation ranking, distinct from algorithmic suggestions (T2.3) and consumption (T5.2).
- **T3.4** answers *"when do users actually act on an expiration alert?"* — drives the notification scheduler to fire earlier for categories where users hesitate more than 24h.
- **T3.1** answers *"which features are sticky?"* — directly informs which surfaces deserve investment in the next iteration and which can be deprecated.

### Proposed revenue model

A freemium model with two paid layers:

1. **Premium individual** (subscription, COP $X/month): unlimited inventory history beyond 90 days, AI-generated weekly menus from the user's current pantry, multi-household sync (couples or roommates sharing a fridge), and customizable expiration-alert windows per category.
2. **B2B insights** (anonymized + aggregated): category-level waste-reduction and favorite-category data sold to grocery retailers and food brands as a demand signal — *built on the same backend pipelines that already serve T2.4 and T3.6, so no additional data collection is required*.

Both tiers respect the privacy commitments already encoded in the implementation: favorites, inventory and feature-usage telemetry are local-first; only aggregated and explicitly-consented metrics ever leave the device.

### Data collected

Local-first by design. Per-device storage covers: inventory events (consumed, discarded, unit prices), notification interactions (received / opened), recipe interactions (viewed / cooked), favorite category distribution, per-feature usage timestamps, and city-level geolocation (only for weather context — never raw coordinates persisted). The backend stores only the subset required for the analytics endpoints (`/analytics/savings`, `/analytics/waste`, `/analytics/segment`, `/api/v1/telemetry/feature-events`) — never raw inventory items or the user's full grocery history.

### Why the value proposition holds together

The features (Sprint 2 + 3 + 4), the BQs (which measure whether the features are working), the revenue model (which monetizes both the user experience and the aggregated signal), and the data layer (which respects the user) are not four independent pieces — they form a single loop:

> *Sensors and OCR populate the inventory → smart suggestions surface what to cook → users heart-toggle favorites → the favorites signal both improves their next recommendation (B2C value) and aggregates into a demand signal for retailers (B2B value) → the savings trend tells the user the loop is working → the user keeps using the app.*

Each Sprint 4 deliverable (T2.4 trend, T3.6 favorites distribution, T3.1 usage histogram, T3.4 alert latency) plugs into a specific point of that loop.