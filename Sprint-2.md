# Sprint 2 – App Implementation

---

## 1. Business Questions to Implement

<!-- Se llena después -->

---

## 2. Analytics Pipeline

### 2.1 Pipeline Diagram

<!-- Insertar diagrama -->

### 2.2 Pipeline Description

The analytics pipeline captures user interaction events from both mobile clients 
(Kotlin and Flutter), sends them to the backend via REST API, where they are stored 
and aggregated in PostgreSQL. The analytics module exposes dedicated endpoints 
(`/api/v1/analytics/`) that the mobile apps consume to display BQ answers in the UI.

**Stages:**
1. **Capture** – Mobile app records events (item added, consumed, discarded, recipe viewed)
2. **Transport** – Retrofit (Kotlin) / Dio (Flutter) send events to the backend over HTTPS
3. **Store** – Backend persists events in PostgreSQL via SQLAlchemy
4. **Aggregate** – Analytics service computes savings, waste trends, recipe effectiveness
5. **Consume** – Mobile apps query `/analytics/` endpoints and display results in views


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