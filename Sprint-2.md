# Sprint 2 – App Implementation

---

## 1. Business Questions to Implement

## BQ T1.2: What is the crash rate of the application when the user attempts to use camera-based food recognition?

**Type:** 1

**Tool:** Google ML Kit (Text Recognition) + Flutter image_picker

**Rationale:**

This question helps us identify stability issues in the camera-based food recognition module. Since OCR scanning of purchase receipts is a core feature of the app — allowing users to bulk-add products to their digital pantry — any crash or failure during this flow directly impacts user trust and adoption. Monitoring the crash rate lets us prioritize bug fixes and ensure a smooth, reliable experience even when the device camera, permissions, or text recognition produce unexpected results.

### Implementation:

- The camera module is implemented using the `image_picker` Flutter package, which handles camera access and photo capture on Android. Camera permissions are requested at runtime using the `permission_handler` package, and the Android Manifest declares `<uses-permission android:name="android.permission.CAMERA" />`.

- Once the user captures a photo of their purchase receipt, the image is processed locally on the device using Google ML Kit's `TextRecognizer` (`google_mlkit_text_recognition` package). This extracts raw text from the receipt image without sending any data to external servers.

- A custom receipt parser (`ReceiptScannerService`) applies regex-based heuristics to identify product names, quantities, and prices from the raw OCR text. Each detected product is categorized automatically using keyword matching against known food categories (dairy, meat, vegetables, fruits, grains, etc.).

- The extracted products are presented in a review screen (`ScannedItemsReviewScreen`) where the user can select, edit, or delete items before confirming. This pre-filled bulk-add form satisfies the requirement of user confirmation before saving to inventory.

- If the OCR fails, returns no results, or the camera permission is denied, the app immediately falls back to the manual entry form (`AddItemScreen`) without crashing, showing a descriptive snackbar message. This fallback occurs within less than 2 seconds as required by QS_9.

- Error handling wraps every stage of the pipeline (permission request → camera capture → text extraction → parsing) with try-catch blocks, ensuring that any failure at any point gracefully returns the user to manual entry rather than causing an application crash.


## BQ T2.3: Which recipes are recommended most often based on the user's current inventory?

**Type:** 4

**Tool:** FastAPI backend (scoring algorithm) + Flutter frontend (Provider)

**Rationale:**

This question allows us to evaluate how effectively the application leverages the user's existing pantry to suggest relevant recipes, directly reducing food waste and saving money. By analyzing which recipes are recommended most frequently, we can validate that the scoring algorithm correctly prioritizes ingredients that are close to expiring. This is a core "smart feature" of the app — turning raw inventory data into actionable meal suggestions — and its effectiveness is critical for user engagement and the overall value proposition of Second Serving.

### Implementation:

- The backend exposes `GET /api/v1/recipes/suggestions?limit=10`, which runs a scoring algorithm that compares each recipe's ingredient list against the authenticated user's active inventory. Recipes are ranked by the number of matching ingredients, with additional priority given to recipes that use ingredients closest to their expiry date.

- The Flutter frontend consumes this endpoint through `RecipeServiceImpl`, which calls the API and deserializes the JSON response into `RecipeSummary` objects. State management is handled via `RecipeProvider` (using the Provider package), which stores the suggestions list and notifies the UI of any changes.

- The recipes screen (`RecipesScreen`) displays a horizontal row of "expiring ingredient" chips at the top, giving the user a quick visual of which pantry items are driving the recommendations. Below, a vertically scrollable list of `RecipeCard` widgets shows each suggestion with its name, preparation time, servings, and the number of inventory matches.

- Tapping "Ver receta" navigates to `RecipeDetailScreen`, which calls `GET /api/v1/recipes/{id}` and displays the full ingredient list, step-by-step preparation instructions, and a prominent "Cocinar esta receta" button.

- The "Cocinar esta receta" button triggers `POST /api/v1/recipes/{id}/interact` with `{"action": "cooked"}`, which tells the backend to consume the corresponding ingredients from the user's inventory. After confirmation, the frontend refreshes the local inventory state to reflect the updated quantities.

- An empty state is handled gracefully: when no recipes match the current inventory, the screen displays a friendly message encouraging the user to add products to their pantry first, rather than showing a blank screen.

- The 15 seed recipes in the database cover multiple categories (breakfast, lunch, dinner) and a diverse range of common ingredients, ensuring that most users with a reasonably stocked pantry will receive at least a few relevant suggestions.
---

## 2. Analytics Pipeline

### 2.1 Pipeline Diagram

![analytics](https://github.com/user-attachments/assets/81364423-5e41-48e8-82ca-0e654543bfe5)

### 2.2 Pipeline Description

## Pipeline Description

1. **Data Sources**: The analytics pipeline begins with data from two mobile clients (Kotlin and Flutter). The mobile apps record user interaction events such as items added to the pantry, items consumed or discarded, recipes viewed, and push notifications received or opened. Additionally, the backend generates inventory events (registered, consumed, discarded, expired) through the inventory module whenever a user interacts with their pantry.

2. **Integration and Ingestion Layer**: In this layer we have the FastAPI REST API, which exposes the endpoint `POST /api/v1/analytics/events`. The mobile clients use Retrofit (Kotlin) and Dio (Flutter) to send batches of up to 100 events per request over HTTPS, authenticated with a JWT Bearer token. The backend also captures implicit events through the inventory and recipe modules — when a user consumes, discards, or cooks a recipe, the corresponding `InventoryEvent` records are created automatically via SQLAlchemy ORM.

3. **Storage Layer**: All data is persisted in a PostgreSQL database. The pipeline uses two main tables: `analytics_events` (explicit user interaction events from the mobile app) and `inventory_events` (transactional events generated by the backend using an event-sourcing pattern). Both tables are indexed with composite indexes (`user_id + event_name + occurred_at` and `user_id + event_type + occurred_at`) to optimize aggregation queries. Alembic manages all database migrations.

4. **Processing Layer**: The analytics service (`app/analytics/service.py`) performs read-only aggregation queries (CQRS pattern) over the stored events. It computes: monthly savings (money rescued vs. wasted), waste trends by category and month, a historical waste summary (most wasted category, most discarded item, no-waste streak), and a user behavior segment (proactive/neutral/passive) based on notification open rate and recipes cooked in the last 30 days. All processing happens on-demand via SQL aggregate functions (`COUNT`, `SUM`, `GROUP BY`) — no separate batch job is needed.

5. **Presentation Layer**: The mobile apps consume the processed data through dedicated REST endpoints: `GET /api/v1/analytics/savings`, `/waste`, `/summary`, `/segment`, and `/dashboard`. The `/dashboard` endpoint aggregates all metrics into a single JSON response, minimizing round trips for the home screen. The apps parse these responses and render them as charts, cards, and summary views in the UI. Additionally, the `GET /api/v1/analytics/events/summary` endpoint provides a breakdown of captured events for monitoring pipeline health.


---

## 3. Architectural Design
### 3.1 Architecture Style

The solution combines three architectural styles:
| Style | Where it applies | Rationale |
|---|---|---|
| **Layered / N-Tier** | Backend (FastAPI) | Separates controllers, services, repositories and models. Enables parallel work across 6 members with minimal conflicts. |
| **MVVM** | Mobile clients (Kotlin + Flutter) | ViewModel exposes `StateFlow`/`LiveData` observed by the View. Survives screen rotation. Decouples UI from business logic. |
| **Offline-First** | Mobile inventory module | QS_2 requires inventory to work without internet. Room (Kotlin) acts as local cache; data syncs when connection returns. |
### 3.2 Design Patterns
| Pattern | Category | Where it applies | Rationale |
|---|---|---|---|
| **MVVM** | Architectural | All screens (Kotlin + Flutter) | Reactive UI without coupling View to data logic |
| **Repository** | Data access | `InventoryRepository`, `RecipeRepository`, `AuthRepository` | Single source of truth; ViewModel doesn't know if data comes from Room or Retrofit |
| **DAO** | Data access | `FoodItemDao`, `RecipeDao` (Room) | Abstracts SQLite access; business logic is agnostic of persistence technology |
| **Web Service Broker / Adapter** | Integration | `RemoteDataSource` wrapping Retrofit | Adapts backend DTOs to domain models; centralizes auth headers, retries and error handling |
| **Observer** | Behavioral | `StateFlow` / `LiveData` | View reacts automatically to state changes without polling |
| **Strategy** | Behavioral | Shelf life calculation per food category | `DairyStrategy`, `FruitsStrategy`, `VegetablesStrategy` – adding a category doesn't modify existing code (QS_6) |
### 3.3 Architecture Diagram
<!-- Insertar diagrama aquí: View → ViewModel → Repository → (Room | RemoteDataSource → Retrofit → Backend) -->
### 3.4 Rationale
The MVVM pattern was chosen because it is the architecture recommended by Google for 
Android development and naturally integrates with Kotlin's `StateFlow` and Jetpack 
`ViewModel`. The Repository pattern was added to centralize data access decisions 
(local vs. remote), making the ViewModel completely unaware of the data source. 
The DAO pattern ensures that local persistence logic is encapsulated and testable 
independently. The Web Service Broker adapts external API responses to internal 
domain models, isolating all HTTP concerns in one place.


---

## 4. List of Implemented Features

<!-- Se llena después -->