# Sprint 3 — App Implementation and Definition

## Table of Contents
1. [Team Organization](#1-team-organization)
2. [Sprint 3 Business Questions (New)](#2-sprint-3-business-questions-new)
3. [Implemented Features List (Sprint 2 + Sprint 3)](#3-implemented-features-list-sprint-2--sprint-3)
4. [Eventual Connectivity Strategy](#4-eventual-connectivity-strategy)
5. [Concurrency / Multi-threading Strategy](#5-concurrency--multi-threading-strategy)
6. [Local Storage Strategy](#6-local-storage-strategy)
7. [Caching Strategy](#7-caching-strategy)

---

## 1. Team Organization

### 1.1 Subgroups by Platform

- **Kotlin/Android:** Gabriela, Jerónimo, Juan
- **Flutter/Android:** Jessed, Miguel, Felipe

### 1.2 Mirror Pairs (Cross-platform parity)

| Pair | Kotlin | Flutter |
|---|---|---|
| Pair A | Gabriela | Jessed |
| Pair B | Jerónimo | Miguel |
| Pair C | Juan | Felipe |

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
| T2.2 | How much money has the user saved this month by consuming food before expiration? | T2 | Pair A | Gabriela | Jessed | TODO |
| T3.4 | What is the distribution of response times to expiration alerts among users who take action? | T3 | Pair A | Gabriela | Jessed | TODO |
| T3.2 | What is the distribution of recipe recommendation impact on waste reduction by recipe type/category? | T3 | Pair B | Jerónimo | Miguel | TODO |
| T4.1 | What behavioral patterns distinguish Passive vs Proactive users? | T4 | Pair B | Jerónimo | Miguel | TODO |
| T3.3 | How does OCR expiration-date recognition accuracy vary by product category? | T3 | Pair C | Juan | Felipe | TODO |
| T3.5 | What is the abandonment rate distribution across food logging screens? | T3 | Pair C | Juan | Felipe | TODO |

### 2.3 Per-member BQ Contribution

- **Gabriela:** T2.2, T3.4 (Kotlin)
- **Jessed:** T2.2, T3.4 (Flutter)
- **Jerónimo:** T3.2, T4.1 (Kotlin)
- **Miguel:** T3.2, T4.1 (Flutter)
- **Juan:** T3.3, T3.5 (Kotlin)
- **Felipe:** T3.3, T3.5 (Flutter)

---

## 3. Implemented Features List (Sprint 2 + Sprint 3)

### 3.1 Sprint 2 Features (Baseline)

- [ ] Authentication
- [ ] Sensor feature
- [ ] Type 2 feature
- [ ] Context-aware feature
- [ ] Smart feature
- [ ] External service integration
- [ ] Analytics pipeline endpoints/events

> Add links/screenshots/evidence for each feature.

### 3.2 Sprint 3 Improvements / New Implementations

| Feature | Kotlin | Flutter | Notes |
|---|---|---|---|
| Eventual connectivity coverage for all flows | TODO | TODO | |
| New BQ implementation (6 total) | TODO | TODO | |
| Concurrency strategy integrated | TODO | TODO | |
| Local storage strategy integrated | TODO | TODO | |
| Caching strategy integrated | TODO | TODO | |

---

## 4. Eventual Connectivity Strategy

> Required by Sprint 3 points 2 and 6.

### 4.1 Scenarios Managed

- Offline while creating/editing inventory items
- Offline while marking items consumed/discarded
- Offline during recipe interaction (“cook recipe”)
- Temporary network loss while syncing events/BQ telemetry
- Reconnection conflict handling

### 4.2 Strategy Design

- **Queue-based pending operations:** TODO
- **Retry policy (backoff):** TODO
- **Conflict resolution rule:** TODO (e.g., Last-Write-Wins + timestamps)
- **User feedback states:** TODO (pending/synced/failed)

### 4.3 Behavior per Scenario

| Scenario | Expected App Behavior | Kotlin Evidence | Flutter Evidence |
|---|---|---|---|
| Offline create item | Save locally + mark pending sync | TODO | TODO |
| Offline consume/discard | Apply local state + enqueue event | TODO | TODO |
| Reconnect | Automatic sync + reconciliation | TODO | TODO |
| Permanent failure | Error state + manual retry option | TODO | TODO |

---

## 5. Concurrency / Multi-threading Strategy

> Required: at least 1 strategy per mobile app.

### 5.1 Kotlin/Android

- **Strategy:** TODO (Coroutines + Dispatchers.IO / WorkManager / etc.)
- **Where applied:** TODO
- **Why needed:** TODO
- **Result:** TODO (UI responsiveness, no blocking, throughput metrics)

### 5.2 Flutter/Android

- **Strategy:** TODO (Isolates / compute / async pipeline / background tasks)
- **Where applied:** TODO
- **Why needed:** TODO
- **Result:** TODO

### 5.3 Evidence

- Profiling screenshots/logs: TODO
- Before/after behavior: TODO

---

## 6. Local Storage Strategy

> Required: at least 1 strategy per mobile app.

### 6.1 Kotlin/Android

- **Storage tech:** TODO (Room/DataStore/etc.)
- **Stored entities:** TODO
- **Persistence policy:** TODO
- **Sync integration:** TODO

### 6.2 Flutter/Android

- **Storage tech:** TODO (Hive/SharedPreferences/Sqflite/etc.)
- **Stored entities:** TODO
- **Persistence policy:** TODO
- **Sync integration:** TODO

### 6.3 Evidence

- Local DB snapshots/screenshots: TODO
- Offline persistence test cases: TODO

---

## 7. Caching Strategy

> Required: at least 1 strategy per mobile app.

### 7.1 Kotlin/Android

- **Cache target:** TODO (inventory/dashboard/recipes/weather/etc.)
- **Policy:** TODO (TTL / stale-while-revalidate / manual invalidation)
- **Invalidation triggers:** TODO
- **Impact:** TODO (latency/network usage)

### 7.2 Flutter/Android

- **Cache target:** TODO
- **Policy:** TODO
- **Invalidation triggers:** TODO
- **Impact:** TODO

### 7.3 Evidence

- Response-time comparison (cached vs non-cached): TODO
- Cache hit/miss logs: TODO
