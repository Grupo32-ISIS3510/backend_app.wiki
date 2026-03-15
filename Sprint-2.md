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

<!-- Se llena después -->

---

## 4. List of Implemented Features

<!-- Se llena después -->