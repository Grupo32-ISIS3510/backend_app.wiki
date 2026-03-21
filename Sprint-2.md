# Sprint 2 — App Implementation Wiki
---

## Table of Contents

1. [Business Questions (BQs)](#1-business-questions)
2. [Analytics Pipeline](#2-analytics-pipeline)
3. [Architectural Design](#3-architectural-design)
4. [Implemented Features List](#4-implemented-features-list)
5. [Ethics video](#5-ethics-video)
6. [link al backlog](#6-link-backlog)

---

## 1. Business Questions

> This section is a mandatory gate for the Viva Voce. Every BQ listed here must be implemented in the analytics system.

The following 6 Business Questions were selected for Sprint 2 — two per team member (according to subgropu. All of them were part of the original Sprint 1 BQ list.

| ID | Business Question | Type |
|----|-------------------|------|
| T1.1 | What is the average response time of the expiry alert system after registering a product? | T1 — Telemetry |
| T1.2 | What is the crash rate when using camera-based food recognition? | T1 — Telemetry |
| T2.1 | How many days are left for each item in the inventory? | T2 — User Experience |
| T2.3 | What recipes are most recommended based on the current inventory? | T2 — User Experience |
| T3.1 | What is the weekly usage distribution per feature? | T3 — Feature Analysis |
| T5.1 | What is the optimal time to remind the user to consume an item based on their historical consumption rate? | T5 — Mixed Impact |

> **Note:** No BQs were changed from the Sprint 1 list. If any feedback was received and changes were made, a comment will be added here.

---

### BQ T1.1 — What is the average response time of the expiry alert system after registering a product?

**Type:** T1 — Telemetry  
**Tool:** APScheduler (BackgroundScheduler) + Firebase Admin SDK (FCM)

**Rationale:**  
If expiry alerts arrive too late, users may find their products already spoiled, eroding trust in the app's core value. Measuring the time between product registration and the first alert dispatch validates that the notification pipeline meets the <2s scheduling target defined in QS_1.

**Implementation:**

- When a product is created via `POST /api/v1/inventory`, `create_item()` persists the `InventoryItem` and atomically creates an `InventoryEvent(event_type="registered")` with `occurred_at = datetime.utcnow()`. This timestamp marks the registration moment.
- APScheduler runs `send_expiry_alerts()` on a fixed **1-hour interval** (`scheduler.add_job(..., "interval", hours=1)`), configured at app startup in `main.py`. The job opens its own DB session, queries all users with `push_enabled=True`, and for each user:
  1. Checks quiet hours (`quiet_hours_start` / `quiet_hours_end`) — skips the user if the current UTC hour falls within the do-not-disturb window.
  2. Queries active inventory items where `expiry_date <= today + days_before_expiry` (configurable per user via `NotificationPreference`, defaults to 3 days).
  3. Sends one FCM push notification per expiring item per active device token via `send_expiry_notification()`.
- The alert is **not immediate upon registration** — it fires when the scheduler next runs *and* the item is within the expiry threshold. Once an item enters the threshold window, worst-case latency is ~60 min (registered right after a scheduler tick), average ~30 min.
- QS_1 refers to the scheduling act itself (queueing the alert job), not the delivery — the job is always queued within milliseconds of server startup, and APScheduler's internal scheduling resolution is sub-second.

**How it feeds the analytics pipeline:**  
Response time is computed as `first_alert_dispatch_timestamp − InventoryEvent.occurred_at` for `registered` events whose items eventually trigger an alert. Since the scheduler runs hourly, this metric is bounded by the interval and can be validated by comparing `InventoryEvent.occurred_at` with the APScheduler job execution timestamp logged in server output.

---

### BQ T1.2 — What is the crash rate when using camera-based food recognition?

**Type:** T1 — Telemetry  
**Tool:** Google ML Kit (Text Recognition) + Flutter `image_picker`

**Rationale:**  
This question helps us identify stability issues in the camera-based food recognition module. Since OCR scanning of purchase receipts is a core feature — allowing users to bulk-add products to their digital pantry — any crash or failure during this flow directly impacts user trust and adoption. Monitoring the crash rate lets us prioritize bug fixes and ensure a smooth, reliable experience even when the device camera, permissions, or text recognition produce unexpected results.

**Implementation:**

- Camera access is implemented using the `image_picker` Flutter package. Permissions are requested at runtime via `permission_handler`, and the Android Manifest declares `<uses-permission android:name="android.permission.CAMERA" />`.
- Once the user captures a photo, the image is processed **locally on-device** using Google ML Kit's `TextRecognizer` (`google_mlkit_text_recognition`). No image data is sent to external servers.
- A custom `ReceiptScannerService` applies regex-based heuristics to extract product names, quantities, and prices from the raw OCR text. Each product is auto-categorized using keyword matching against known food categories (dairy, meat, vegetables, fruits, grains, etc.).
- Extracted products are presented in `ScannedItemsReviewScreen`, where the user can select, edit, or delete items before confirming the bulk-add to inventory.
- If OCR fails, returns no results, or camera permission is denied, the app immediately falls back to `AddItemScreen` (manual entry) without crashing, displaying a descriptive snackbar. This fallback occurs within less than 2 seconds as required by **QS_9**.
- Every stage of the pipeline (permission request → camera capture → text extraction → parsing) is wrapped in try-catch blocks, ensuring graceful degradation at any failure point.

**Parsing pipeline detail (Flutter):**

- `ReceiptScannerService.scan()` orchestrates: `requestCameraPermission()` → `takePhoto(imageQuality: 85, maxWidth: 1920)` → `extractText(File)` via ML Kit `TextRecognizer(script: latin)` → `parseReceipt(String)`.
- Noise filtering (`_isNoiseLine`): skips lines containing *total, subtotal, iva, nit, fecha, factura, dirección* or lines predominantly composed of digits/symbols.
- Price extraction: regex `\$?\s*([\d.,]+)\s*$` matches trailing currency values.
- Quantity extraction: patterns `xN`, `N kg`, `N un`, `N lb` at line start.
- Category inference (`_guessCategory`): keyword map — *leche/queso/yogur* → dairy, *pollo/carne/res* → meat, *manzana/banano* → fruits, *tomate/cebolla* → vegetables, *arroz/pan* → grains, *agua/jugo* → beverages.
- Data classes: `ScannedProduct` (name, quantity, unit, price, category, selected) and `ScanResult` with factory constructors `.ok(products, rawText)` / `.failure(errorMessage)`.
- Failure chain: permission denied → `'Permiso de cámara denegado'`; user cancels → `'Captura cancelada'`; no text detected → `'No se detectó texto'`; no products parsed → `'No se encontraron productos'`. Each returns a `ScanResult.failure()` — no exception propagates.

**How it feeds the analytics pipeline:**  
Every scan attempt generates an `ocr_scan_attempted` event. If parsing returns no results or an exception is caught, an `ocr_scan_failed` event is recorded. The crash rate is computed as `ocr_scan_failed / ocr_scan_attempted` over a rolling 7-day window via the analytics endpoint.

---

### BQ T2.1 — How many days are left for each item in the inventory?

**Type:** T2 — User Experience  
**Tool:** FastAPI backend (`@property` computed field) + Flutter/Android frontend (color-coded UI)

**Rationale:**  
Days-remaining is the single most actionable data point for preventing food waste. It drives the urgency indicators on the inventory screen, determines sorting order, feeds the recipe scoring algorithm, and defines the notification threshold. Without it, users would need to mentally calculate freshness from raw dates — a friction point that leads to forgotten products.

**Implementation:**

- `InventoryItem` defines a `@property days_remaining` that computes `(expiry_date − datetime.utcnow().date()).days` in real time — no stored column, always fresh.
- The `ItemResponse` Pydantic schema includes `days_remaining: int` (populated via `from_attributes = True`), so every `GET /api/v1/inventory` response carries both the raw `expiry_date` and the pre-computed integer.
- `get_items()` returns active items sorted by `expiry_date ASC` — most urgent items surface first.
- Mobile clients apply a three-tier color system: **green** (> 7 days), **yellow** (3–7 days), **red** (< 3 days). This is purely client-side rendering logic.
- The recipe suggestion engine in `recipes/service.py` uses `days_remaining <= 5` to identify "expiring" items and boost recipes that consume them, creating a direct link between T2.1 and T2.3.
- The notification module uses `NotificationPreference.days_before_expiry` (default 3) to determine when to start alerting, which depends on the same underlying `expiry_date` field.

**Flutter-side detail:**

- `InventoryItem` model includes `daysRemaining` (int) deserialized directly from the API response and convenience getters: `isExpiringSoon` (≤ 3 days), `isExpired` (< 0), `isActive`, `totalValue` (quantity × unitPrice).
- `InventoryProvider.loadExpiringItems(days: 5)` calls `GET /api/v1/inventory/expiring?days=5` and exposes the result to the UI. `DashboardScreen` uses this to render the "Comer Primero" section.
- The color system is applied with `ChoiceChip` filters (Todos, Carnes, Lácteos, Verduras, Frutas) and a `LinearProgressIndicator` reflecting the urgency of each item.

**How it feeds the analytics pipeline:**  
T2.1 is a **real-time computed field**, not an aggregated metric. It is answered on every inventory API call. No event storage is needed — the answer is always `expiry_date − today`.

---

### BQ T2.3 — Which recipes are recommended most often based on the user's current inventory?

**Type:** T2 — User Experience  
**Tool:** FastAPI backend (scoring algorithm) + Flutter frontend (Provider)

**Rationale:**  
This question evaluates how effectively the application leverages the user's existing pantry to suggest relevant recipes, directly reducing food waste and saving money. By analyzing which recipes are recommended most frequently, we validate that the scoring algorithm correctly prioritizes ingredients closest to expiring. This is the core smart feature of the app — turning raw inventory data into actionable meal suggestions — and its effectiveness is critical for user engagement and the overall value proposition of Second Serving.

**Implementation:**

- The backend exposes `GET /api/v1/recipes/suggestions?limit=10`, which runs a scoring algorithm comparing each recipe's ingredient list against the authenticated user's active inventory. Recipes are ranked by the number of matching ingredients, with additional weight given to recipes that use ingredients closest to their expiry date.
- The Flutter frontend consumes this endpoint through `RecipeServiceImpl`, which deserializes the JSON response into `RecipeSummary` objects. State management is handled via `RecipeProvider` (Provider package), notifying the UI on any data change.
- `RecipesScreen` displays a horizontal chip row of "expiring ingredient" tags at the top, followed by a scrollable list of `RecipeCard` widgets showing name, preparation time, servings, and number of inventory matches.
- Tapping "Ver receta" navigates to `RecipeDetailScreen`, calling `GET /api/v1/recipes/{id}` to display full ingredients, step-by-step instructions, and a prominent "Cocinar esta receta" button.
- "Cocinar esta receta" triggers `POST /api/v1/recipes/{id}/interact` with `{"action": "cooked"}`, instructing the backend to decrement the corresponding ingredient quantities in the user's inventory. The frontend then refreshes local state.
- Empty state: when no recipes match the current inventory, a friendly message encourages the user to add products first, rather than showing a blank screen.
- The database is seeded with 15 recipes across breakfast, lunch, and dinner categories using a diverse range of common ingredients, ensuring most users with a reasonably stocked pantry receive relevant suggestions.

**Frontend flow detail (Flutter):**

- `RecipeSummary.inventoryMatches` (int, computed server-side) drives the ranking on each `RecipeCard` — displayed as "X coincidencias con tu inventario".
- `RecipeProvider` exposes `markAsViewed(id)` and `markAsCooked(id)`, both calling `RecipeServiceImpl.interact(id, action)` → `POST /api/v1/recipes/{id}/interact`.
- `RecipeDetailScreen.initState()` fires `markAsViewed()` automatically. "Cocinar esta receta" shows a confirmation `AlertDialog` before invoking `markAsCooked()`.
- After cooking, `InventoryProvider.loadItems()` refreshes the inventory list to reflect the backend's automatic ingredient deduction.
- `DashboardScreen` pre-loads the top 3 suggestions via `RecipeProvider.loadSuggestions(limit: 3)` to populate the "Plan de hoy" section.

**How it feeds the analytics pipeline:**  
Every "Cocinar esta receta" action fires a `recipe_cooked` event linked to the recipe ID. The analytics service aggregates these events to compute which recipes are recommended and cooked most frequently, directly answering T2.3.

---

### BQ T3.1 — What is the weekly usage distribution per feature?

**Type:** T3 — Feature Analysis  
**Tool:** Mobile event instrumentation + Backend analytics aggregation

**Rationale:**  
Understanding which features users engage with — and when — helps the team prioritize development effort, identify underused flows, and validate that core journeys (adding items, scanning receipts, cooking recipes) are being adopted. A feature with zero weekly events is a feature that needs UX investigation or removal.

**Implementation:**

- Mobile clients instrument key user actions as named events with timestamps:
  - `screen_view` — each screen navigation
  - `item_added` — manual or OCR-based item creation
  - `item_consumed` / `item_discarded` — inventory state changes
  - `recipe_cooked` — user taps "Cocinar esta receta"
  - `notification_tapped` — user opens the app via a push notification
  - `ocr_scan_attempted` / `ocr_scan_failed` — receipt scanning attempts and failures
- Events are sent in batches (up to 100 per request) to `POST /api/v1/analytics/events` authenticated via JWT. Kotlin clients use Retrofit; Flutter clients use Dio.
- Server-side, `InventoryEvent` and `RecipeInteraction` tables **implicitly** capture feature usage: every consume, discard, and cook action records a timestamped row without requiring an extra client call.
- Weekly distribution is computed by grouping `analytics_events.event_name` (or `inventory_events.event_type`) by ISO week using `extract('isoyear', occurred_at)` and `extract('week', occurred_at)`, then counting occurrences per group.

**How it feeds the analytics pipeline:**  
Both `analytics_events` (explicit client telemetry) and `inventory_events` (implicit backend events) are aggregated by `(event_name, week)` to produce a distribution histogram — e.g., "Week 10: 42 item_added, 15 recipe_cooked, 8 ocr_scan_attempted". This directly answers T3.1.

---

### BQ T5.1 — What is the optimal time to remind the user to consume an item based on their historical consumption rate?

**Type:** T5 — Mixed Impact  
**Tool:** `InventoryEvent` consumption analysis + OpenWeatherMap context + `NotificationPreference`

**Rationale:**  
Generic alerts ("your item expires in 3 days") ignore individual habits. A user who typically consumes dairy within 2 days of purchase benefits from a reminder on day 1, not day 3. Computing per-category consumption rates allows the system to personalize when reminders fire, improving the odds that the user acts before the product spoils.

**Implementation:**

- Every `consumed` event in `InventoryEvent` records `occurred_at` (when the user consumed the item), linked to the item's `purchase_date` and `category`. The **consumption lead time** is `item.expiry_date − event.occurred_at`, representing how many days before expiry the user typically acts.
- The optimal reminder time per category is:
  ```
  AVG(item.expiry_date − consumed_event.occurred_at)
  GROUP BY (user_id, category)
  ```
  If a user's average dairy consumption lead time is 4 days, the system should remind them 4 days before expiry — not the default 3.
- `NotificationPreference.days_before_expiry` (default 3) serves as the current threshold. This value can be adjusted per user based on their historical consumption rate to personalize alert timing.
- On the mobile side, `geolocator` (Flutter) / `FusedLocationProviderClient` (Android) retrieves coordinates, and the OpenWeatherMap API provides current temperature and humidity. Storage recommendations adapt per item — e.g., dairy spoils faster in >30°C environments, so the effective shelf life shortens and the optimal reminder time shifts earlier. Weather data is cached for 1 hour.
- If location permission is denied, the app falls back to default storage tips without weather adjustment.

**How it feeds the analytics pipeline:**  
`inventory_events` with `event_type = "consumed"` provide the raw data. The consumption rate per `(user_id, category)` is the average delta between `purchase_date` and `occurred_at`, which inversely determines the optimal `days_before_expiry` reminder threshold.

---

## 2. Analytics Pipeline

> Diagram and description of the full analytics stack, showing how data flows from user actions to queryable metrics.

### 2.1 Pipeline Diagram

![Analytics pipeline diagram](https://github.com/user-attachments/assets/81364423-5e41-48e8-82ca-0e654543bfe5)

### 2.2 Pipeline Description

The pipeline is structured in five layers, following a **CQRS** approach — write operations (events) are fully separated from read operations (analytics queries).

**1. Data Sources**  
Data originates from two mobile clients (Kotlin/Android and Flutter/Android). The apps record user interaction events such as items added, consumed, or discarded, recipes viewed and cooked, and push notifications received or tapped. In parallel, the backend generates `InventoryEvent` records automatically whenever the inventory or recipe modules process a state change.

**2. Integration and Ingestion Layer**  
The FastAPI REST API exposes `POST /api/v1/analytics/events`. Mobile clients send batches of up to 100 events per request over HTTPS, authenticated with a JWT Bearer token — using Retrofit (Kotlin) and Dio (Flutter) respectively. Implicit events are captured server-side: consuming, discarding, or cooking a recipe automatically creates the corresponding `InventoryEvent` record via SQLAlchemy ORM, without requiring additional client calls.

**3. Storage Layer**  
All data is persisted in PostgreSQL 15 across two main tables:
- `analytics_events` — explicit user interaction events sent from the mobile app.
- `inventory_events` — transactional backend events following an immutable event-sourcing pattern.

Both tables use composite indexes (`user_id + event_name + occurred_at` and `user_id + event_type + occurred_at`) to optimize aggregation queries. All schema changes are managed via Alembic migrations.

**4. Processing Layer**  
`app/analytics/service.py` performs **read-only** aggregation queries (CQRS) over the stored events, computing:
- Monthly savings (money rescued vs. wasted)
- Waste trends by category and month
- Historical waste summary (most wasted category, most discarded item, no-waste streak)
- User behavior segment (proactive / neutral / passive) based on notification open rate and recipes cooked in the last 30 days

All processing is **on-demand** via SQL aggregate functions (`COUNT`, `SUM`, `GROUP BY`) — no separate batch job is required. APScheduler runs independently every hour to dispatch push notifications, querying expiring items and calling Firebase Admin SDK.

**5. Presentation Layer**  
Mobile apps consume processed metrics through dedicated endpoints:

| Endpoint | Data served |
|----------|-------------|
| `GET /api/v1/analytics/savings` | Monthly savings amount |
| `GET /api/v1/analytics/waste` | Waste trends by category |
| `GET /api/v1/analytics/summary` | Historical waste summary |
| `GET /api/v1/analytics/segment` | User behavior segment |
| `GET /api/v1/analytics/dashboard` | All metrics aggregated — minimizes round trips for the home screen |
| `GET /api/v1/analytics/events/summary` | Event breakdown for pipeline health monitoring |

**Flutter data models consumed by the Presentation Layer:**

| Model | Key fields |
|-------|------------|
| `DashboardResponse` | Aggregates `savings`, `wasteSummary`, `segment` — single network call for the home screen |
| `SavingsResponse` | `savedCop`, `wastedCop`, `savingsPercentage`, `period`, `totalManaged` |
| `WasteTrendItem` | `month`, `category`, `itemsDiscarded`, `valueLostCop` |
| `WasteSummary` | `totalConsumed`, `totalDiscarded`, `mostWastedCategory`, `mostDiscardedItem`, `noWasteStreakDays` |
| `UserSegment` | `segment` (proactive / neutral / passive), `recipesCookedLast30Days`, `openRate` |

`AnalyticsProvider` (ChangeNotifier) wraps the service calls with loading/error state management and exposes `dashboard`, `wasteTrends`, `isLoading`, and `error` for reactive UI consumption via `context.watch<AnalyticsProvider>()`.

### 2.3 Business Questions Answered by the Pipeline

| BQ | Where it is answered |
|----|----------------------|
| T1.1 | APScheduler job timestamp vs. item registration timestamp |
| T1.2 | `ocr_scan_failed / ocr_scan_attempted` over a rolling 7-day window |
| T2.1 | `inventory_items.expiry_date` — calculated client-side from backend data |
| T2.3 | Recipe scoring aggregated via `recipe_cooked` interaction events |
| T3.1 | `analytics_events` grouped by `event_name` and `week` |
| T5.1 | `inventory_events` consumption rate per category per user |

---

## 3. Architectural Design

### 3.1 Architectural Styles

The solution combines three architectural styles:

| Style | Where it applies | Rationale |
|-------|-----------------|-----------|
| **Layered / N-Tier** | Backend (FastAPI) + Mobile clients | Separates controllers, services, repositories, and models. Each layer has a single responsibility, enabling parallel work across 6 members with minimal conflicts and satisfying QS_6 (new features modifiable within one module). |
| **MVVM** | Mobile clients (Kotlin + Flutter) | ViewModel exposes `StateFlow`/`LiveData` (Android) or `ChangeNotifier`/Provider (Flutter) observed by the View. Survives screen rotation. Fully decouples UI rendering from business logic and data fetching. |
| **Offline-First** | Mobile inventory module | QS_2 requires the inventory to remain accessible without internet. Room (Kotlin) acts as local cache; the `sync` backend module uses Last-Write-Wins delta push/pull to reconcile changes when connectivity returns. |

---

### 3.2 Design Patterns

#### Backend Patterns

| Pattern | Category | Where Applied | Rationale |
|---------|----------|--------------|-----------|
| **Layered Architecture** | Architectural | Router → Service → ORM → DB | Single responsibility per layer. Isolates business logic from transport and persistence. |
| **Feature Modules** | Architectural | `auth/`, `inventory/`, `recipes/`, `analytics/`, `notifications/`, `sync/` — each with `models / schemas / service / router` | Domain isolation. Modifying one domain (e.g. adding OCR to inventory) does not affect other modules (QS_6). |
| **Dependency Injection** | Creational | `get_db()` and `get_current_user()` via FastAPI `Depends()` | Decouples session and auth from business services. Simplifies testing with mock dependencies. |
| **DTO / Schema Separation** | Structural | Pydantic schemas decouple the API contract from SQLAlchemy ORM models | API contract evolves independently of the DB schema. Prevents accidental exposure of internal fields. |
| **Event Sourcing (lightweight)** | Behavioral | `InventoryEvent` log records every consume/discard action immutably | Enables waste trend analytics and consumption rate calculation without losing historical data (feeds T3.1, T3.2, T5.1). |
| **CQRS** | Architectural | `analytics` module is read-only — never mutates state | Analytics queries cannot interfere with inventory writes. Read and write sides are independently optimizable. |
| **Singleton** | Creational | `get_settings()` via `@lru_cache` | Settings object created once per process. Avoids re-reading `.env` on every request. |
| **Last-Write-Wins (LWW)** | Behavioral | `sync` conflict resolution: `client_timestamp` vs `server_timestamp` | Deterministic conflict resolution without requiring user intervention. |
| **RFC 7807 Error Structure** | Structural | All error responses: `{status, code, message, details, timestamp}` | Consistent error format lets both mobile clients handle errors generically without per-endpoint parsing logic. |

---

#### Mobile Patterns

| Pattern | Category | Platform | Where Applied | Rationale |
|---------|----------|----------|--------------|-----------|
| **MVVM** | Architectural | Android | `ViewModel` + `StateFlow`/`LiveData` observed by Composables/Fragments | Survives configuration changes. UI is a pure function of ViewModel state. Directly testable without the Android framework. |
| **Repository** | Data access | Android | `InventoryRepository`, `RecipeRepository`, `AuthRepository` abstracting Retrofit + Room | Single source of truth. ViewModel is agnostic of whether data comes from network or local cache — enables offline-first (QS_2). |
| **DAO** | Data access | Android | `FoodItemDao`, `RecipeDao` (Room) | Abstracts SQLite access. Business logic is independent of persistence technology. |
| **Web Service Broker / Adapter** | Integration | Android | `RemoteDataSource` wrapping Retrofit | Adapts backend DTOs to domain models. Centralizes auth headers, retries, and error handling in one place. |
| **Observer** | Behavioral | Android | `StateFlow` / `LiveData` observed by UI | View reacts automatically to state changes without polling. Inventory list re-renders when data changes. |
| **Strategy** | Behavioral | Android | Shelf-life calculation per food category: `DairyStrategy`, `FruitsStrategy`, `VegetablesStrategy` | Adding a new food category does not modify existing strategy classes — open/closed principle, satisfies QS_6. |
| **MVVM** | Architectural | Flutter/Android | `ChangeNotifier` / Provider (`RecipeProvider`, `InventoryProvider`) observed by widgets | Same separation of concerns as Android. Widgets rebuild only when their observed state changes. |
| **Repository** | Data access | Flutter/Android | Repository classes abstracting Dio HTTP calls and local cache (Hive / SharedPreferences) | Widgets are agnostic to data source. Enables offline-first behavior and easy source swapping. |
| **Observer** | Behavioral | Flutter/Android | Provider `Consumer` / `watch` notifiers | Reactive widget rebuilds driven by state changes, not manual `setState` calls. |
| **Shared Client Singleton** | Creational | Both | `ApiClient` instance shared across all services | JWT set once via `setToken()` propagates to every service automatically — no manual token passing per request. |
| **Mock / Real Service Switch** | Structural | Both | `ApiConfig.useMock*` flags toggle `MockAuthService` vs `AuthServiceImpl`, etc. | Enables frontend development without backend dependency. Each module has its own toggle (`useMockAuth`, `useMockInventory`, `useMockRecipes`, `useMockAnalytics`). |

---

### 3.3 Architecture Diagram

<img width="569" height="593" alt="arquitectura drawio" src="https://github.com/user-attachments/assets/64982ee8-3092-4369-9ad8-88c714dcc0b5" />


### 3.4 Rationale

The **MVVM** pattern was chosen because it is the architecture recommended by Google for Android development and integrates naturally with Kotlin's `StateFlow` and Jetpack `ViewModel`. On Flutter, `ChangeNotifier` with Provider achieves the same separation with idiomatic Dart.

The **Repository** pattern centralizes data access decisions (local vs. remote), making the ViewModel completely unaware of the data source. This is what enables the offline-first capability (QS_2): the Repository serves Room/Hive data immediately and reconciles with the backend in the background.

The **DAO** pattern encapsulates all local persistence logic, keeping it independently testable. The **Web Service Broker / Adapter** isolates all HTTP concerns — auth headers, retries, error mapping — in a single place, so changes to the backend contract only require updating one class.

The **Strategy** pattern for shelf-life calculation ensures that adding a new food category (e.g. `FrozenStrategy`) does not require modifying any existing class, directly satisfying the open/closed principle and QS_6.

---

### 3.5 Quality Tactics

| Quality Scenario | Tactic | Implementation |
|-----------------|--------|---------------|
| QS_1 — Alert scheduled in <2s after registration | Performance: event-driven scheduling | APScheduler runs continuously; registering an item does not block alert scheduling. Alert is queued immediately on `POST /inventory`. |
| QS_2 — Inventory accessible offline | Availability: local cache + sync on reconnect | Room (Android) / Hive (Flutter) cache inventory locally. Sync module uses LWW delta push/pull on reconnect. |
| QS_3 — Data encrypted, auth required | Security: JWT + bcrypt + HTTPS | All endpoints guarded by `get_current_user()`. Passwords hashed with bcrypt. Tokens stored in EncryptedSharedPreferences / flutter_secure_storage. |
| QS_4 — Recipes load in <3s | Performance: pre-sorted query + DB indexes | Scoring query in `recipes/service.py` uses indexed `expiry_date` columns. Analytics indexes added in migration `b2c3d4e5f6a1`. |
| QS_6 — New OCR feature modifiable in one module | Maintainability: Feature Modules + Strategy pattern | OCR logic lives in `inventory/service.py`. Shelf-life strategies are isolated classes — adding a category doesn't touch existing code. |
| QS_9 — Scan failure → manual entry fallback in <2s | Resilience: graceful degradation | Try-catch wraps every OCR pipeline stage. On any failure, the app redirects to `AddItemScreen` with a snackbar, no crash. |
| QS_10 — Notifications retried if OS blocks | Reliability: retry queue | FCM handles delivery retries natively. APScheduler re-queries undelivered alerts on the next hourly run. |

### 3.6 Cross-Cutting: Authentication Flow (Flutter)

Authentication underpins every API call. The flow is:

1. **App launch** → `SplashScreen` calls `AuthProvider.checkAuth()` → reads JWT from `FlutterSecureStorage` → validates via `GET /api/v1/auth/me` → sets state to `authenticated` or `unauthenticated`.
2. **Login / Register** → `AuthServiceImpl` calls `POST /auth/login` or `/auth/register` → receives `AuthResponse` (accessToken + User) → `ApiClient.setToken(token)` → stores in `FlutterSecureStorage` → `notifyListeners()`.
3. **Authenticated requests** → `ApiClient._headers` appends `Authorization: Bearer $_token` to every HTTP call. All services share the same `ApiClient` instance, so a single `setToken()` propagates globally.
4. **Route protection** → `GoRouter` uses `AuthProvider` as `refreshListenable`. Unauthenticated access to protected routes → redirect to `/login`. Authenticated access to `/login` → redirect to `/home`.
5. **Error handling** → `ApiClient._handleResponse` throws `ApiException` on non-2xx. `ApiException.isUnauthorized` (401) can trigger session cleanup.
6. **Logout** → clears token from both `ApiClient` and `FlutterSecureStorage` → state changes to `unauthenticated` → GoRouter redirects to `/login`.

---

## 4. Implemented Features List

> This section is a mandatory gate for the Viva Voce. Every feature must be listed before the deadline.

### Coverage Matrix — Required Categories per Platform

| Category | Android | Flutter/Android |
|----------|---------|-------------|
| Sensor | Camera -- receipt scanning with OCR | Camera -- receipt scanning with OCR |
| Type 2 question | Inventory list with days-remaining indicator | Inventory list with days-remaining indicator |
| Context-aware | Storage recommendations based on weather/location | Storage recommendations based on weather/location |
| Smart feature | Recipe recommendations ranked by expiry urgency | Recipe recommendations ranked by expiry urgency |
| Authentication | User registration and login with JWT | User registration and login with JWT |
| External service | FCM push notification reception | FCM push notification reception |

---

### Android Features

| # | Feature | Category | BQ Answered | Description |
|---|---------|----------|-------------|-------------|
| 1 | User registration and login | Authentication | — | Register and login screens consuming `/auth/register` and `/auth/login`. JWT stored in EncryptedSharedPreferences. Auto-login on app launch. 401 responses trigger automatic redirect to login. |
| 2 | Inventory list with days-remaining indicator | Type 2 question | T2.1 | RecyclerView consuming `GET /inventory`. Days remaining calculated client-side. Color-coded urgency: green (>7d), yellow (3–7d), red (<3d). Refreshes on `onResume`. |
| 3 | Recipe recommendations screen | Smart feature | T2.3 | Ranked list from `GET /api/v1/recipes/suggestions`. "Cook this recipe" calls `POST /recipes/{id}/cook` to auto-consume ingredients. Empty state handled. |
| 4 | Storage recommendations based on weather | Context-aware | T5.1 | FusedLocationProviderClient + OpenWeatherMap API. Storage tip per inventory item adapts to current temperature and humidity. Weather result cached for 1 hour. |
| 5 | Receipt scanning with camera and OCR | Sensor | T1.2 | CameraX captures receipt photo. ML Kit `TextRecognizer` extracts products. Pre-fills bulk-add form via `ScannedItemsReviewScreen`. Falls back to `AddItemScreen` on failure within <2s (QS_9). |
| 6 | FCM push notification reception | External service | T1.1 | Firebase SDK integrated. FCM token registered via `POST /notifications/token` post-login. Handles foreground and background notifications. Tap deep-links to expiring items view. |
| 7 | Add inventory item (manual) | Supporting | T2.1 | Form with fields: name, category, quantity, purchase date, expiry date. Validates before `POST /inventory`. Also serves as OCR fallback. |
| 8 | Weekly feature usage event tracking | Analytics | T3.1 | Instruments: `screen_view`, `item_added`, `recipe_cooked`, `notification_tapped`, `ocr_scan_attempted`, `ocr_scan_failed`. Events sent to `POST /analytics/events`. |

### Android (Kotlin)
#### Functionality that uses at least one sensor in the phone
**Feature:** *Receipt scanning for bulk product registration using camera-based OCR*

**Explanation:** The app uses the phone's **camera sensor** to capture images of purchase receipts. The captured image is processed locally on-device using ML Kit's text recognition engine to extract product names, quantities, and prices. A custom parser filters noise, categorizes each detected product, and presents them in an editable review screen before saving to the pantry in bulk.

**Justification:** This directly uses the smartphone's camera hardware sensor to transform a physical receipt into structured digital data. The on-device ML Kit processes images without requiring an internet connection, converting unstructured text into actionable inventory entries — reducing manual data entry from minutes to seconds.

[Inserta aquí tus pantallazos del feature de cámara/OCR]

---

#### Functionality that answers type 2 questions
**Feature:** *Inventory list with days-remaining indicator (BQ T2.1)*

**Explanation:** The inventory screen consumes `GET /api/v1/inventory` and calculates days remaining client-side using `ChronoUnit.DAYS.between(today, expiryDate)`. Items are color-coded by urgency: green (>7 days), yellow (3–7 days), red (<3 days). The list refreshes automatically on screen resume via `LifecycleEventObserver`.

**Justification:** This directly answers BQ T2.1 — "How many days are left for each item in the inventory?" — by transforming raw expiry date data into a visual, actionable urgency system that helps users prioritize consumption and reduce waste.

![WhatsApp Image 2026-03-20 at 23 31 43](https://github.com/user-attachments/assets/db704195-dda9-4d95-a354-64c38b591266)
![WhatsApp Image 2026-03-20 at 23 31 43](https://github.com/user-attachments/assets/837bf965-89ce-46b3-b7d1-9af1c3125fef)
![WhatsApp Image 2026-03-20 at 23 31 43](https://github.com/user-attachments/assets/e0f5e89d-c7a4-45d0-b392-386dff7510e8)
![WhatsApp Image 2026-03-20 at 23 31 46](https://github.com/user-attachments/assets/635f1d50-4cb4-4b2b-8e13-2a2418859206)


---

#### Functionality that is context-aware
**Feature:** *Storage recommendations based on real-time weather and location (BQ T5.1)*

**Explanation:** The app uses `FusedLocationProviderClient` to obtain the device's current GPS coordinates, then calls the OpenWeatherMap API to fetch real-time temperature and humidity. A `WeatherService` generates personalized storage tips per inventory item based on current conditions (e.g., "🌡️ High temperature today — refrigerate Sandia to make it last longer"). Results are cached locally for 1 hour via `SharedPreferences` to avoid excessive API calls. If location permission is denied or the API fails, the feature degrades gracefully.

**Justification:** The feature is explicitly context-aware: the same item produces a different storage recommendation on a hot day vs. a cold or humid day. It combines two real-time context signals (the user's physical location and current weather) to provide personalized, actionable advice that static apps cannot offer.

![WhatsApp Image 2026-03-20 at 5 36 23 PM](https://github.com/user-attachments/assets/b83b59d5-f2f9-4d3a-bf28-efe066409e46)
![WhatsApp Image 2026-03-20 at 5 40 07 PM](https://github.com/user-attachments/assets/d44a5bfc-912a-42c0-b17d-c594b125e4f0)
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/207a9879-169d-48ca-85d6-f128ad998b54" />
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/31067a8a-867e-4451-944c-ade45b03d9b6" />



---

#### Functionality that uses external services
**Feature:** *FCM push notification reception (BQ T1.1)*

**Explanation:** Firebase Cloud Messaging is integrated via the Firebase Android SDK. On login, the app retrieves the FCM token via `FirebaseMessaging.getInstance().token` and registers it with the backend via `POST /api/v1/notifications/token`. A custom `SecondServingMessagingService` extends `FirebaseMessagingService` to handle both foreground (in-app notification channel) and background (system tray) notifications. Tapping a notification deep-links to the inventory screen. Token rotation is handled via `onNewToken()`.

**Justification:** This uses Firebase Cloud Messaging as a documented external service to deliver server-initiated push notifications. The backend's APScheduler sends hourly expiry alerts via FCM, the Android client receives and displays them regardless of whether the app is in the foreground or background, completing the full notification pipeline required by BQ T1.1.

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/f150d3b0-c818-4020-b669-3976f6a565ff" />
<img width="1080" height="2400" alt="Screenshot_20260320_202658" src="https://github.com/user-attachments/assets/76d46b5e-5a04-4ae6-b030-bbfb22f84242" />


---

#### Functionality that allows user authentication
**Feature:** *User registration and login with JWT*

**Explanation:** `LoginActivity` and its associated `LoginViewModel` consume `POST /auth/login` and `POST /auth/register` via Retrofit. The JWT token returned by the backend is stored securely in `SessionManager` (EncryptedSharedPreferences). An `AuthInterceptor` automatically attaches the `Authorization: Bearer {token}` header to every protected request. The app auto-navigates to `MainActivity` on successful login and redirects back to `LoginActivity` on 401 responses.

**Justification:** Authentication is the foundation of all other features — inventory, notifications, and weather recommendations all require a valid JWT. The implementation follows Android security best practices by storing tokens in EncryptedSharedPreferences and handling token expiry transparently via interceptor.

![WhatsApp Image 2026-03-20 at 23 31 47](https://github.com/user-attachments/assets/3435f6f8-9569-48cb-b577-71880348e4be)
![WhatsApp Image 2026-03-20 at 23 31 48](https://github.com/user-attachments/assets/1ab8a377-700d-48f9-aed4-507c2a2e0868)


---

### Flutter/Android Features

| # | Feature | Category | BQ Answered | Description |
|---|---------|----------|-------------|-------------|
| 1 | User registration and login | Authentication | — | Register and login screens consuming `/auth/register` and `/auth/login`. JWT stored in `flutter_secure_storage`. Auto-login on app launch. Dio interceptor handles 401s globally. |
| 2 | Inventory list with days-remaining indicator | Type 2 question | T2.1 | ListView consuming `GET /inventory`. Days remaining calculated via `DateTime.now()`. Color-coded urgency indicator. Refreshes via `AppLifecycleState` listener. |
| 3 | Recipe recommendations screen | Smart feature | T2.3 | `RecipesScreen` with expiring-ingredient chip row + ranked `RecipeCard` list from `GET /recipes/suggestions`. `RecipeDetailScreen` with "Cocinar esta receta" calling `POST /recipes/{id}/interact`. State managed by `RecipeProvider`. Empty state handled. |
| 4 | Storage recommendations based on weather | Context-aware | T5.1 | `geolocator` retrieves coordinates. OpenWeatherMap API fetches temperature and humidity. Weather-adapted storage tip displayed per item. Cached for 1 hour via `shared_preferences`. Graceful fallback if permission denied. |
| 5 | Receipt scanning with camera and OCR | Sensor | T1.2 | `image_picker` captures receipt. `google_mlkit_text_recognition` extracts text on-device. `ReceiptScannerService` parses products and auto-categorizes via keyword matching. `ScannedItemsReviewScreen` for confirmation before bulk `POST /inventory`. Falls back to `AddItemScreen` within <2s (QS_9). |
| 6 | FCM push notification reception | External service | T1.1 | `firebase_messaging` package. APNs configured for Android target. Permission requested at runtime. FCM token registered post-login. Foreground: `onMessage` stream. Background/terminated: `onMessageOpenedApp`. Tap deep-links to expiring items screen. |
| 7 | Add inventory item (manual) | Supporting | T2.1 | Reactive form with per-field validation. `POST /inventory` with JWT. SnackBar confirmation on success. Reachable from main nav and as OCR failure fallback. |
| 8 | Recipe impact on waste reduction tracking | Analytics | T3.2 | `recipe_cooked` events correlated with `item_consumed` vs `item_discarded` to compute waste reduction impact. Metric surfaced in dashboard to answer BQ T3.2. |
## Flutter
### Functionality that uses at least one sensor in the phone
**Feature 1:** *Receipt scanning for bulk product registration using camera-based OCR*

**Explanation:** The app uses the phone's **camera sensor** to capture images of purchase receipts. The captured image is then processed locally on the device using Google ML Kit's text recognition engine to extract product names, quantities, and prices. A custom parser analyzes the raw OCR output, filters out noise (store metadata, totals, dates), categorizes each detected product, and presents them in an editable review screen before saving to the user's digital pantry in bulk.

**Justification:** This directly uses the smartphone's camera hardware sensor to transform a physical receipt into structured digital data. The camera captures the image, the on-device ML Kit processes it without requiring an internet connection, and the custom parsing logic converts unstructured text into actionable inventory entries — reducing manual data entry from minutes to seconds and leveraging the device's native capabilities for a practical, real-world use case.

![WhatsApp Image 2026-03-20 at 12 07 49 PM(1)](https://github.com/user-attachments/assets/71f380a1-7517-4702-bd26-4f010b596955)
![WhatsApp Image 2026-03-20 at 12 07 49 PM(3)](https://github.com/user-attachments/assets/b8a38e98-7346-4e56-84a9-0d6cc9a32967)
![WhatsApp Image 2026-03-20 at 12 07 50 PM](https://github.com/user-attachments/assets/448b7683-1d74-4429-9351-df34520b7700)

### Functionality considered a smart feature

**Feature:** *Smart recipe suggestions based on current pantry inventory*

**Explanation:** The system analyzes the user's current pantry inventory and suggests recipes that prioritize ingredients closest to their expiry date. A backend scoring algorithm compares each recipe's ingredient list against the user's active inventory, ranks them by the number of matching ingredients, and gives additional weight to items about to expire. The frontend displays these ranked suggestions with matched ingredient counts, expiring ingredient chips, and a "Cook this recipe" action that automatically consumes the used ingredients from the digital pantry.

**Justification:** This is a data-driven smart feature that transforms raw inventory data (product names, quantities, expiry dates) into actionable meal recommendations. Rather than simply displaying stored information, the system applies an intelligent scoring algorithm to generate personalized suggestions that directly reduce food waste and help users save money — making decisions on behalf of the user based on the urgency and relevance of their available ingredients.

![WhatsApp Image 2026-03-20 at 12 07 48 PM](https://github.com/user-attachments/assets/5c98619d-085e-43be-a062-7be0d67b5931)
![WhatsApp Image 2026-03-20 at 12 07 48 PM(1)](https://github.com/user-attachments/assets/ea378ba5-4aee-4941-acd8-e2d22055e553)
![WhatsApp Image 2026-03-20 at 12 07 48 PM(2)](https://github.com/user-attachments/assets/0e4cc4e2-b98d-407c-ae73-a048a86f251b)
![WhatsApp Image 2026-03-20 at 12 07 49 PM](https://github.com/user-attachments/assets/7a0da8fa-bba5-4a82-b833-c46349fecfd4)

### Functionality that allows user authentication

Feature: User registration and login with JWT

Explanation: LoginActivity and its associated LoginViewModel consume POST /auth/login and POST /auth/register via Retrofit. The JWT token returned by the backend is stored securely in SessionManager (EncryptedSharedPreferences). An AuthInterceptor automatically attaches the Authorization: Bearer {token} header to every protected request. The app auto-navigates to MainActivity on successful login and redirects back to LoginActivity on 401 responses.

Justification: Authentication is the foundation of all other features — inventory, notifications, and weather recommendations all require a valid JWT. The implementation follows Android security best practices by storing tokens in EncryptedSharedPreferences and handling token expiry transparently via interceptor.


<img width="384" height="854" alt="Captura de pantalla 2026-03-20 232203" src="https://github.com/user-attachments/assets/91f82d14-9b86-441a-bf8d-20e8c5fe2e0a" />
<img width="380" height="858" alt="Captura de pantalla 2026-03-20 232258" src="https://github.com/user-attachments/assets/fc3eebfe-dbae-4527-bd1b-80f69d88ce6e" />

### Functionality that answers type 2 questions

Feature: Inventory list with days-remaining indicator (BQ T2.1)

Explanation: The inventory screen consumes GET /api/v1/inventory and calculates days remaining client-side using ChronoUnit.DAYS.between(today, expiryDate). Items are color-coded by urgency: green (>7 days), yellow (3–7 days), red (<3 days). The list refreshes automatically on screen resume via LifecycleEventObserver.

Justification: This directly answers BQ T2.1 — "How many days are left for each item in the inventory?" — by transforming raw expiry date data into a visual, actionable urgency system that helps users prioritize consumption and reduce waste.

![WhatsApp Image 2026-03-20 at 8 47 53 PM](https://github.com/user-attachments/assets/4d4ac595-1d71-4efe-a11d-8bf562272b74)
![WhatsApp Image 2026-03-20 at 8 47 53 PM(1)](https://github.com/user-attachments/assets/f68a1dad-7d28-4852-b95a-a68e716d3241)
![WhatsApp Image 2026-03-20 at 8 47 54 PM](https://github.com/user-attachments/assets/7bccf490-9521-4da8-ad77-8b7f78935334)
![WhatsApp Image 2026-03-20 at 8 47 54 PM(1)](https://github.com/user-attachments/assets/0b53cafe-b87c-471a-aadb-4f4fa9f502d4)

### Functionality considered a Context-aware

Feature: Context-aware storage recommendations based on local weather

Explanation: The app uses the phone’s location sensor (GPS/network location) to detect the user’s current city/coordinates and retrieve local weather conditions (temperature and humidity). With this context, the recommendation engine adjusts food storage guidance dynamically (e.g., refrigeration urgency, storage mode, and freshness risk), and displays personalized tips in the product detail view.

Justification: This feature directly leverages a native smartphone sensor (location) to produce real-time, context-dependent behavior. Instead of static rules, recommendations are adapted to the user’s environment, making guidance more accurate and actionable for reducing spoilage in real-world conditions.

<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/ff085435-3cb4-4daf-a4e6-b21108a11790" />
<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/059b16b2-f567-4cff-883e-48cf4a116841" />

### Functionality considered basic 
Feature: Add inventory item (manual) — Supporting

Explanation: The app provides a manual form to register items with name, category, quantity, unit, purchase date, expiry date, and location. Inputs are validated and sanitized, then persisted to the backend in real time. After saving, inventory/home views refresh to reflect the new item immediately.

Justification: This feature is classified as supporting because it does not require direct sensor input. Its role is to guarantee reliable data capture/editing when sensor-based flows are not used, ensuring continuity of the inventory workflow and backend consistency.

<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/8e004f86-eca7-48ed-a830-544040aa49cc" />
<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/dad1f345-3f07-429e-b3e3-7b48d3617f1d" />
<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/dbd9d3a9-d06c-451c-9382-e9f35c9daff2" />
<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/256db05c-1f61-42b9-807f-80f116401efe" />

### External service
Feature: FCM push notification reception (BQ T1.1)

Explanation: The app integrates Firebase Cloud Messaging (FCM) as an external service to receive expiry alerts. On startup/login, the client retrieves the device FCM token and synchronizes it with the backend (POST /api/v1/notifications/device). Notification preferences are also managed through backend APIs (e.g., days_before_expiry, push_enabled). The app then receives push messages in background/terminated states via the Firebase messaging pipeline, and supports foreground handling logic for in-app behavior.

Justification: This feature relies on a documented external service (Firebase Cloud Messaging) to deliver server-initiated notifications at scale. It enables real-time user alerts for expiring inventory items, independent of direct user interaction, and completes the end-to-end notification flow required by BQ T1.1 (token registration, backend targeting, and device delivery).

<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/7ae05cdb-29f7-4466-8e14-c33770548f06" />
<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/b2a15103-9b3f-4587-ba7a-1b4cd69ebd01" />



## 5. Ethics video

https://youtu.be/SvEBlKfQNyw

## 6. Link al backlog

https://github.com/orgs/Grupo32-ISIS3510/projects/1/views/1
---