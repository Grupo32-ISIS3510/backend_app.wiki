# Sprint 2 – App Implementation

---

## 1. Business Questions to Implement

<!-- Se llena después -->

---

## 2. Analytics Pipeline

### 2.1 Pipeline Diagram

<!-- Insertar diagrama -->

### 2.2 Pipeline Description

The analytics pipeline collects user interaction events from both 
mobile platforms (Kotlin/Android and Flutter), sends them to the 
backend, processes them through an analytics engine, and stores 
the results to answer the defined business questions.

**Stages:**
1. **Capture** – Mobile app logs user events (item added, recipe viewed, 
   alert dismissed, item consumed/discarded).
2. **Transport** – Events sent to backend via REST API (authenticated 
   with Auth0 token).
3. **Process** – Backend aggregates and computes metrics 
   (days remaining, savings, recipe match score).
4. **Store** – Results persisted in database, queryable per user.
5. **Consume** – Mobile app queries processed data to answer BQs 
   and render views.

---

## 3. Architectural Design

<!-- Se llena después -->

---

## 4. List of Implemented Features

<!-- Se llena después -->