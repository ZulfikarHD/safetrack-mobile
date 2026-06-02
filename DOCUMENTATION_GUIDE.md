# 📚 SafeTrack Mobile - Codebase Documentation Guide

## Overview

Dokumen ini adalah panduan komprehensif untuk membuat dan mengelola dokumentasi codebase **SafeTrack Mobile** (aplikasi Flutter). Tujuannya memastikan setiap developer (termasuk diri sendiri di masa depan) dapat memahami, mengembangkan, dan maintain aplikasi dengan efisien: mengurangi onboarding time, mempercepat debugging, dan meminimalkan knowledge silos.

> Konteks: SafeTrack Mobile adalah **klien Flutter native** untuk backend `trip-monitor` (Laravel + Sanctum). Spesifikasi fitur (Epic/User Story) ada di [`mobile-phase-1-core-mvp.md`](mobile-phase-1-core-mvp.md). Panduan ini berfokus pada **cara mendokumentasikan kode**, bukan spesifikasi produk.

---

## 🚨 MANDATORY: Feature Documentation Requirements

> **⚠️ READ THIS FIRST - INCOMPLETE DOCUMENTATION = INCOMPLETE TASK**
>
> Setiap kali mengimplementasikan sebuah Epic/fitur (mis. `ME2`), **WAJIB** membuat SEMUA file yang relevan.
> JANGAN commit documentation jika ada file yang missing.

### ✅ MANDATORY Files untuk Setiap Feature

| # | File | Location | Status |
|---|------|----------|--------|
| 1 | **Feature Doc** | `docs/features/{role}/{CODE}-feature.md` | WAJIB |
| 2 | **Test Plan** | `docs/testing/{CODE}-test-plan.md` | WAJIB |
| 3 | **API Integration Doc** | `docs/api/{resource}.md` | WAJIB (jika fitur memanggil API) |
| 4 | **User Journeys** | `docs/guides/{feature}-user-journeys.md` | WAJIB (jika alur kompleks) |

> `{role}` = `employee` / `supervisor` / `admin`. `{CODE}` = kode Epic/Story dari backlog (mis. `ME2`, `MS-2.5.1`).

### ✅ MANDATORY Checklist Sebelum Commit Documentation

```
[ ] Feature doc dibuat (≤300 lines)
[ ] Test plan dibuat dengan QA checklist lengkap (manual + automated)
[ ] API integration doc dibuat (endpoint yang dikonsumsi + contoh request/response)
[ ] User journeys dibuat di guides/ (BUKAN di feature doc)
[ ] README.md & docs terkait di-update dengan referensi ke file baru
[ ] Cross-references antar dokumen sudah benar
[ ] Diagram (mermaid) ter-render dengan benar
```

### ✅ MANDATORY BUT ❌ DO NOT Include dalam Feature Doc

| Content | ❌ JANGAN di Feature Doc | ✅ TARUH di |
|---------|--------------------------|-------------|
| User journey / flow diagrams | ❌ | `docs/guides/{feature}-user-journeys.md` |
| Full Manual & QA test cases | ❌ | `docs/testing/{CODE}-test-plan.md` |
| Full daftar endpoint API | ❌ | `docs/api/{resource}.md` |
| Step-by-step manual tests | ❌ | `docs/testing/{CODE}-test-plan.md` |
| Skema DB lokal lengkap | ❌ | Reference ke `docs/architecture/LOCAL_DATABASE.md` |

### 📏 Size Limits untuk Feature Doc

| Metric | Maximum | Jika Exceeded |
|--------|---------|---------------|
| Total lines | **≤300 lines** | Split ke file lain |
| User Stories | **≤15 stories** | Group by phase/sprint |
| Endpoint table | **≤20 endpoints** | Summary only, detail di `docs/api/` |
| Edge Cases | **≤15 cases** | Prioritaskan yang kritis |
| Manual Testing | **≤10 checkboxes** | Full plan di `docs/testing/` |

### 📂 Complete File Structure Example

```
docs/
├── features/
│   └── employee/
│       └── ME2-speedometer-trip.md      # ≤300 lines, lean reference
│
├── api/
│   └── trips.md                          # Endpoint /api/trips yang dikonsumsi
│
├── testing/
│   └── ME2-speedometer-test-plan.md      # Full QA checklist
│
└── guides/
    └── trip-recording-user-journeys.md   # User journey diagrams
```

### 🔗 Cross-Reference Template

Setiap feature doc **WAJIB** memiliki section `Related Documentation`:

```markdown
## Related Documentation

- **API Integration:** [Trips API](../../api/trips.md)
- **Test Plan:** [ME2 Test Plan](../../testing/ME2-speedometer-test-plan.md)
- **User Journeys:** [Trip Recording Journeys](../../guides/trip-recording-user-journeys.md)
- **Backlog/Spec:** [mobile-phase-1-core-mvp.md](../../../mobile-phase-1-core-mvp.md) (Epic ME2)
```

---

## 📁 Recommended Folder Structure

```
flutter_application_1/
│
├── 📄 README.md                    # Project overview & quick start
├── 📄 CHANGELOG.md                 # Version history (optional)
├── 📄 mobile-phase-1-core-mvp.md   # Product backlog / Scrum (spesifikasi fitur)
│
├── 📁 docs/                        # Semua dokumentasi codebase
│   │
│   ├── 📁 architecture/            # Desain sistem & pattern
│   │   ├── ARCHITECTURE.md         # Layer overview (Presentation/State/Domain/Data)
│   │   ├── DATA_FLOW.md            # Alur data (termasuk offline-first & sync)
│   │   ├── STATE_MANAGEMENT.md     # Konvensi state (Provider/Riverpod)
│   │   └── LOCAL_DATABASE.md       # Skema DB lokal (drift/sqflite) + sync
│   │
│   ├── 📁 adr/                     # Architecture Decision Records
│   │   ├── README.md               # ADR index & template
│   │   ├── 001-state-management.md
│   │   ├── 002-offline-first-db.md
│   │   └── ...
│   │
│   ├── 📁 api/                     # Kontrak backend yang DIKONSUMSI app
│   │   ├── README.md               # Base URL, auth, konvensi error
│   │   ├── authentication.md
│   │   ├── trips.md
│   │   ├── statistics.md
│   │   └── ...
│   │
│   ├── 📁 features/                # Dokumentasi fitur per peran
│   │   ├── employee/
│   │   ├── supervisor/
│   │   └── admin/
│   │
│   ├── 📁 guides/                  # How-to & user journeys
│   │   ├── local-setup.md
│   │   ├── release-build.md
│   │   ├── debugging-gps.md
│   │   └── {feature}-user-journeys.md
│   │
│   └── 📁 testing/                 # Test plan / QA checklist
│       └── {CODE}-test-plan.md
│
└── 📁 lib/                         # Source code (Dart) + dartdoc inline
    ├── main.dart                   # Entry point
    ├── app.dart                    # MaterialApp.router + tema
    ├── core/                       # theme, router, constants, error, network
    ├── models/                     # Data model (User, Trip, SpeedSample, ...)
    ├── data/                       # repositories, datasource lokal (DB) & remote (API)
    ├── services/                   # Service domain (location, trip, sync, auth)
    ├── providers/                  # State (ChangeNotifier/Notifier)
    └── features/                   # UI per fitur (screens + widgets)
```

---

## 📋 Documentation Checklist

### Quick Reference: Apa yang Perlu Didokumentasikan?

| Document | Wajib? | Kapan Dibuat? | Kapan Diupdate? |
|----------|--------|---------------|-----------------|
| README.md | ✅ WAJIB | Awal project | Setiap ada perubahan setup/tech stack |
| ARCHITECTURE.md | ✅ WAJIB | Setelah struktur `lib/` jelas | Hanya jika ada perubahan pattern/layer |
| STATE_MANAGEMENT.md | ⚡ Recommended | Setelah pilih solusi state | Jika konvensi state berubah |
| DATA_FLOW.md | ⚡ Recommended | Setelah ada alur offline/sync | Jika flow berubah signifikan |
| LOCAL_DATABASE.md | ⚡ Recommended | Setelah skema DB lokal stabil | Setiap perubahan skema/migrasi |
| API Integration Docs | ✅ WAJIB | Per resource yang dikonsumsi | Setiap kontrak API berubah |
| ADRs | ⚡ Recommended | Setiap keputusan arsitektur | Tidak diupdate (immutable) |
| Feature Docs | 💡 Optional | Untuk fitur kompleks | Setiap fitur dimodifikasi |
| Inline (dartdoc) | ✅ WAJIB | Saat coding | Saat logic berubah |

---

# 📄 Document Templates & Guidelines

---

## 1. README.md

### ❓ Do I Need This?
> **SELALU YA.** Ini pintu masuk pertama ke project. Tanpa README yang baik, orang (termasuk kamu 6 bulan kemudian) tidak tahu cara menjalankan aplikasi.

### 🎯 Purpose
- Overview singkat tentang aplikasi
- Cara setup & menjalankan di environment baru
- "Landing page" repository

### 📝 Template

```markdown
# SafeTrack Mobile

Aplikasi Flutter untuk speed monitoring & perekaman trip (klien dari backend trip-monitor).

## Tech Stack
- **Framework**: Flutter (stable), Dart >= 3.12
- **Backend**: Laravel + Sanctum REST API
- **State**: Provider / Riverpod
- **HTTP**: dio
- **Local DB**: drift / sqflite

## Prerequisites
- Flutter SDK (stable)
- Android Studio + Android SDK
- JDK 17

## Quick Start
\`\`\`bash
git clone <repo-url>
cd flutter_application_1
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api
\`\`\`

## Project Structure
\`\`\`
lib/
├── core/        # theme, router, network, constants
├── models/      # data models
├── data/        # repositories + local/remote datasource
├── services/    # domain services
├── providers/   # state management
└── features/    # UI screens & widgets
\`\`\`

## Documentation
- [Architecture](./docs/architecture/ARCHITECTURE.md)
- [API Integration](./docs/api/README.md)
- [Backlog/Spec](./mobile-phase-1-core-mvp.md)
```

### 🔄 When to Update?
- [ ] Tech stack berubah (dependency major)
- [ ] Variabel konfigurasi baru (`--dart-define`) ditambahkan
- [ ] Cara setup/instalasi berubah
- [ ] Struktur `lib/` berubah signifikan
- [ ] Perintah/script baru ditambahkan

---

## 2. ARCHITECTURE.md

### ❓ Do I Need This?
> **YA.** Aplikasi Flutter ini punya banyak layer (UI, state, service, data) dan offline-first. Developer baru perlu tahu "di mana menaruh sesuatu".

### 🎯 Purpose
- Menjelaskan bagaimana aplikasi diorganisir
- Mendefinisikan rules antar layer
- Membantu developer memahami arah dependency

### 📝 Template

```markdown
# System Architecture - SafeTrack Mobile

## Overview

SafeTrack Mobile menggunakan **layered architecture (feature-first)** yang bertujuan
memisahkan UI, logika, dan data, yaitu: mudah diuji, offline-first yang andal, dan
mudah dipelihara.

## Architecture Diagram

\`\`\`mermaid
flowchart TB
    subgraph PRESENTATION["PRESENTATION LAYER"]
        P1["Screens & Widgets"]
        P2["Tugas: render UI, tangani input"]
        P3["Lokasi: lib/features/*/presentation"]
    end

    subgraph STATE["STATE LAYER"]
        S1["Providers / Notifiers"]
        S2["Tugas: state UI, panggil service"]
        S3["Lokasi: lib/providers/*"]
    end

    subgraph DOMAIN["SERVICE / DOMAIN LAYER"]
        D1["Services (location, trip, sync, auth)"]
        D2["Tugas: business rules, orkestrasi"]
        D3["Lokasi: lib/services/*"]
    end

    subgraph DATA["DATA LAYER"]
        R1["Repositories"]
        R2["Remote (dio API) + Local (DB)"]
        R3["Lokasi: lib/data/*"]
    end

    subgraph SOURCES["SOURCES"]
        API["Backend /api (Laravel)"]
        DB["Local DB (drift/sqflite)"]
    end

    PRESENTATION --> STATE
    STATE --> DOMAIN
    DOMAIN --> DATA
    DATA --> API
    DATA --> DB
\`\`\`

## Layer Rules

| Layer | Boleh Import | TIDAK Boleh Import | Catatan |
|-------|--------------|--------------------|---------|
| Widgets/Screens | Providers, Models, core | Repositories, dio langsung | UI tipis, tanpa business logic |
| Providers | Services, Models | Widgets, dio langsung | Hanya state + orkestrasi UI |
| Services | Repositories, Models | Providers, Widgets | Business logic utama |
| Repositories | Datasource (API/DB), Models | Services, Providers, Widgets | Akses data murni |
| Models | (none) | Semua layer lain | Struktur data sederhana |

## Folder Structure Explanation

| Folder | Tujuan | Contoh File |
|--------|--------|-------------|
| `lib/core/` | Tema, router, konstanta, network, error | `app_theme.dart`, `app_router.dart` |
| `lib/models/` | Model data | `trip.dart`, `user.dart` |
| `lib/data/` | Repository + datasource lokal/remote | `trip_repository.dart` |
| `lib/services/` | Service domain | `location_service.dart`, `sync_service.dart` |
| `lib/providers/` | State management | `auth_provider.dart`, `trip_provider.dart` |
| `lib/features/` | UI per fitur | `features/employee/speedometer_screen.dart` |

## Adding New Feature Checklist

1. [ ] Buat/update Model di `lib/models/`
2. [ ] Buat/extend Repository di `lib/data/` (remote + lokal)
3. [ ] Buat Service di `lib/services/` (jika ada business logic)
4. [ ] Buat Provider/Notifier di `lib/providers/`
5. [ ] Buat Screen/Widget di `lib/features/{role}/`
6. [ ] Daftarkan route di `lib/core/router/app_router.dart` (+ guard peran)
7. [ ] Update API integration doc & feature doc

## Cross-Cutting Concerns

### Error Handling
- Error API dipetakan ke pesan ramah di lapisan network (interceptor dio)
- Service melempar exception domain; Provider mengubahnya jadi state error
- UI menampilkan ErrorState konsisten (lihat design system)

### Auth
- Token Sanctum disimpan di `flutter_secure_storage`
- Interceptor menambahkan `Authorization: Bearer`, menangani 401 global

### Offline & Konektivitas
- Semua perekaman ditulis ke DB lokal lebih dulu (offline-first)
- `connectivity_plus` memicu sinkronisasi saat online (lihat DATA_FLOW.md)
```

### 🔄 When to Update?
- [ ] Layer baru ditambahkan
- [ ] Rules antar layer berubah
- [ ] Struktur folder `lib/` berubah
- [ ] Pattern baru diintroduce (mis. pindah Provider → Riverpod → buat ADR)

### ❓ When to Create NEW Architecture Doc?
> Buat dokumen BARU jika introduce pattern yang BERBEDA dari existing.
> Contoh: menambah background isolate kompleks → `BACKGROUND_TRACKING_ARCHITECTURE.md`.

---

## 3. STATE_MANAGEMENT.md

### ❓ Do I Need This?
> **YA, untuk aplikasi Flutter dengan banyak state lintas layar** (auth, trip aktif, sync). Skip jika app trivial.

### 🎯 Purpose
- Mendefinisikan solusi state yang dipakai dan konvensinya
- Menjelaskan kapan pakai state lokal (`setState`) vs global (Provider/Riverpod)

### 📝 Template

```markdown
# State Management - SafeTrack Mobile

## Solusi yang Dipakai
[Provider | Riverpod] - alasan singkat (lihat ADR-001).

## Konvensi
| Aspek | Aturan |
|-------|--------|
| State sementara 1 widget | `setState` lokal |
| State lintas layar | Provider/Notifier di `lib/providers/` |
| Akses service dari provider | Via constructor injection / repository |
| Penamaan | `XxxProvider` / `XxxNotifier`, state class `XxxState` |

## Daftar Provider Utama
| Provider | Tanggung Jawab | Sumber Data |
|----------|----------------|-------------|
| `AuthProvider` | User & peran, login/logout | AuthRepository |
| `TripProvider` | Trip aktif, kecepatan live, statistik | TripRepository, LocationService |
| `SyncProvider` | Antrian & status sinkronisasi | SyncService |

## Lifecycle & Disposal
- Provider yang memegang stream (lokasi) WAJIB `dispose()` listener
- Foreground service dihentikan saat trip berakhir
```

### 🔄 When to Update?
- [ ] Provider baru ditambahkan
- [ ] Solusi/pola state berubah

---

## 4. DATA_FLOW.md

### ❓ Do I Need This?
> **YA.** Aplikasi ini offline-first dengan sinkronisasi async — alur tidak linear dan punya side effects (DB lokal, antrian sync, foreground service).

### 🎯 Purpose
- Visualisasi alur data dari GPS hingga backend
- Memetakan side effect & operasi async (sync, notifikasi)

### 📝 Template

```markdown
# Data Flow - SafeTrack Mobile

## Standard Request Flow (online)

\`\`\`mermaid
flowchart TD
    A["Widget/Screen"] --> B["Provider"]
    B --> C["Service"]
    C --> D["Repository"]
    D --> E["Remote: dio -> /api"]
    D --> F["Local: DB"]
    E --> G["Response -> Model -> State -> UI"]
\`\`\`

## Trip Recording Flow (offline-first)

**Trigger:** Karyawan menekan "Mulai Perjalanan"
**Result:** Trip + speed logs terekam lokal, lalu tersinkron ke server

\`\`\`mermaid
flowchart TD
    Start["Mulai Perjalanan"] --> Local["Tulis trip ke DB lokal (pseudo-id)"]
    Local --> GPS["LocationService: stream kecepatan"]
    GPS --> Log["Tiap interval: simpan speed log lokal"]
    Log --> Violation{"speed > limit?"}
    Violation -->|Ya| Alert["Peringatan (suara/getar/visual)"]
    Violation -->|Tidak| Log
    End["Akhiri Perjalanan"] --> Complete["Tandai completed (lokal)"]
    Complete --> Queue["Masuk antrian sinkronisasi"]
\`\`\`

## Sync Flow (async)

**Triggered by:** Online kembali (connectivity_plus) atau "Sinkronkan" manual

\`\`\`mermaid
flowchart TD
    On["Online terdeteksi"] --> Check{"auto_sync_enabled & tidak ada trip aktif?"}
    Check -->|Ya| Post["POST /api/trips (+map pseudo-id ke id server)"]
    Post --> Logs["POST /api/trips/{id}/speed-logs (batch)"]
    Logs --> Mark["Update synced_at lokal + badge 'Tersinkronisasi'"]
    Check -->|Tidak| Wait["Tunda sampai syarat terpenuhi"]
\`\`\`

**Side Effects:**
- Foreground service start/stop mengikuti status trip
- Notifikasi lokal saat pelanggaran / peringatan auto-stop
- Toast hasil sinkronisasi

> Privasi: payload sync HANYA kecepatan + metrik turunan; TIDAK ADA koordinat.
```

### 🔄 When to Update?
- [ ] Alur fitur berubah
- [ ] Side effect / operasi async baru
- [ ] Strategi sync/retry berubah

---

## 5. LOCAL_DATABASE.md

### ❓ Do I Need This?
> **YA**, karena ada DB lokal untuk offline-first dengan relasi & status sync. Sertakan juga referensi skema backend yang dicerminkan.

### 🎯 Purpose
- Dokumentasi tabel lokal, kolom, relasi, dan status sinkronisasi
- Menjelaskan konvensi penamaan & kolom standar

### 📝 Template

```markdown
# Local Database - SafeTrack Mobile

## Overview

DB lokal memakai **[drift | sqflite]** untuk offline-first. Skema mencerminkan
entitas backend (trips, speed_logs) ditambah metadata sinkronisasi.

## Entity Relationship Diagram

\`\`\`mermaid
erDiagram
    trips ||--o{ speed_logs : "has many"
    sync_queue }o--|| trips : "references"

    trips {
        text local_id PK
        int server_id
        text status
        text shift_type
        text vehicle_type
        real total_distance
        real max_speed
        real average_speed
        int violation_count
        int duration_seconds
        text started_at
        text ended_at
        text synced_at
    }

    speed_logs {
        int id PK
        text trip_local_id FK
        real speed
        text recorded_at
        int is_violation
    }

    sync_queue {
        int id PK
        text trip_local_id FK
        text operation
        text status
        int retry_count
    }
\`\`\`

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Tabel | snake_case, plural | `trips`, `speed_logs` |
| Kolom | snake_case | `started_at`, `is_violation` |
| Primary key lokal | `local_id` (UUID) | - |
| Referensi server | `server_id` | - |
| Boolean | `is_` prefix | `is_violation` |
| Status sync | `pending|syncing|synced|failed` | - |

## Table Descriptions

### `trips`
Menyimpan trip yang dimulai di perangkat (sebelum/ sesudah tersinkron).

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| local_id | TEXT | NO | UUID lokal (pseudo-id) |
| server_id | INT | YES | id dari server setelah sync |
| status | TEXT | NO | in_progress / completed / auto_stopped |
| shift_type | TEXT | YES | non_shift / shift_pagi / shift_malam |
| vehicle_type | TEXT | YES | mobil / motor |
| synced_at | TEXT | YES | waktu terakhir tersinkron |

> 📌 Skema server (Laravel) bersifat sumber kebenaran; lihat repositori `trip-monitor`.
```

### 🔄 When to Update?
- [ ] Tabel/kolom lokal ditambah
- [ ] Strategi sync/status berubah
- [ ] Skema backend yang dicerminkan berubah

---

## 6. ADR (Architecture Decision Records)

### ❓ Do I Need This?
> **YA**, untuk keputusan yang bisa dipertanyakan di masa depan (state management, DB lokal, paket background tracking).

### 🎯 Purpose
- Mencatat KENAPA keputusan dibuat, bukan hanya APA
- Membantu onboarding & mencegah "kenapa pakai ini ya?"

### 📝 Template

```markdown
# ADR-[NUMBER]: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXX]

## Date
[YYYY-MM-DD]

## Context
[Situasi & masalah yang memicu keputusan.]

## Decision
[Keputusan yang diambil, jelas & konkret.]

## Alternatives Considered
### Alternative 1: [Name]
- Pros / Cons / Why rejected

## Consequences
### Positive / Negative / Risks

## References
- [Link relevan]
```

### 🔄 When to Update?
> **ADR TIDAK PERNAH DIUPDATE** (immutable). Jika keputusan berubah, buat ADR baru yang supersede.

### ❓ Contoh Kapan Perlu ADR? (konteks Flutter)

| Keputusan | Perlu ADR? | Alasan |
|-----------|------------|--------|
| Provider vs Riverpod vs Bloc | ✅ Ya | Memengaruhi semua fitur |
| drift vs sqflite vs Isar | ✅ Ya | Trade-off & migrasi |
| Paket background tracking | ✅ Ya | Berdampak baterai & reliabilitas |
| go_router vs Navigator 1.0 | ✅ Ya | Pola navigasi global |
| Pilih paket format tanggal | ❌ Tidak | Mudah diganti |

---

## 7. API Integration Documentation

### ❓ Do I Need This?
> **SELALU YA** untuk setiap resource backend yang dikonsumsi aplikasi. Ini kontrak antara app Flutter dan backend `trip-monitor`.

### 🎯 Purpose
- Mendokumentasikan endpoint yang DIPANGGIL app, format request/response, dan error
- Mencatat catatan integrasi (mis. satuan km/h, format `recorded_at`)

> Berbeda dengan API doc backend: di sini fokus pada **bagaimana app mengonsumsinya**.

### 📝 Template

```markdown
# API Integration: [Resource] (mis. Trips)

## Overview
Endpoint backend untuk [resource]. Base URL dari `API_BASE_URL` (prefix `/api`).

## Authentication
Header wajib (kecuali login):
\`\`\`
Authorization: Bearer <sanctum_token>
\`\`\`

---

## Endpoints yang Dikonsumsi

### Mulai Trip
**Endpoint:** `POST /api/trips`

**Request Body:**
\`\`\`json
{ "shift_type": "shift_pagi", "vehicle_type": "motor", "notes": "..." }
\`\`\`

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| shift_type | string | No | non_shift / shift_pagi / shift_malam |
| vehicle_type | string | No | mobil / motor |
| notes | string | No | max 1000 |

**Response:** `201 Created`
\`\`\`json
{ "id": 123, "status": "in_progress", "started_at": "2026-06-02 08:00:00" }
\`\`\`

**Error:** `422` jika sudah ada trip in_progress.

### Kirim Speed Logs (batch)
**Endpoint:** `POST /api/trips/{id}/speed-logs`
\`\`\`json
{ "speed_logs": [ { "speed": 72.5, "recorded_at": "2026-06-02 08:05:00" } ] }
\`\`\`
> Catatan: `speed` dalam **km/h**; `recorded_at` format `Y-m-d H:i:s`; server menentukan `is_violation`.

---

## Catatan Integrasi
- Satuan kecepatan: km/h (bukan m/s)
- Maks 1000 speed log per request
- Koordinat TIDAK dikirim

## Error Mapping (di app)
| HTTP | Penanganan App |
|------|----------------|
| 401 | Hapus token, arahkan ke login |
| 422 | Tampilkan pesan validasi |
| 5xx / timeout | Tampilkan error jaringan + retry |
```

### 🔄 When to Update?
- [ ] Endpoint baru dikonsumsi
- [ ] Request/response format berubah
- [ ] Aturan validasi/error berubah

> Daftar lengkap endpoint yang tersedia & gap backend ada di [`mobile-phase-1-core-mvp.md`](mobile-phase-1-core-mvp.md) (Ringkasan Dependency API).

---

## 8. Feature Documentation

### ❓ Do I Need This?
> **YA, jika** fitur punya business logic kompleks, melibatkan beberapa service/provider, atau punya edge case tidak obvious. **SKIP** untuk layar statis sederhana.

### 🎯 Purpose
- Dokumentasi requirement & rules
- Technical reference (di mana kode tinggal)
- Edge cases & panduan modifikasi

### 📝 Template Structure

```markdown
# Feature: [CODE] - [Feature Name]

> **Code:** [ME2] | **Priority:** [Critical/High/...] | **Status:** [Complete/In Progress/Planned]
> **Sprint:** [X-Y] | **Role:** [employee/supervisor/admin] | **Menu:** [lokasi di navigasi]

---

## Overview
[Nama fitur] bertujuan untuk [tujuan], yaitu: [benefit 1], [benefit 2].

## Business Requirements
### User Stories
| ID | As a | I want to | So that | Status |
|----|------|-----------|---------|--------|

### Business Rules
| Rule ID | Description | Implementation |
|---------|-------------|----------------|

## Technical Implementation
### Components Involved
| Layer | File | Responsibility |
|-------|------|----------------|
| Screen | `lib/features/employee/speedometer_screen.dart` | UI gauge & kontrol |
| Provider | `lib/providers/trip_provider.dart` | State trip & kecepatan |
| Service | `lib/services/location_service.dart` | Stream GPS -> kecepatan |
| Repository | `lib/data/trip_repository.dart` | Lokal + remote |
| Model | `lib/models/trip.dart` | Struktur data |

### Routes (go_router)
| Path | Screen | Guard |
|------|--------|-------|

### Local Data / API
> 📌 Lihat LOCAL_DATABASE.md & docs/api/{resource}.md.

## State & Permissions
[State yang dikelola, izin yang dibutuhkan: lokasi, background, notifikasi]

## Edge Cases & Handling
| Scenario | Expected Behavior | Implementation |

## Configuration
| Key | Type | Default | Description |
| speed_limit | int | 60 | dari /api/settings |

## Testing
### Quick Verification
- [ ] Mulai/akhiri trip
- [ ] Kecepatan tampil & zona warna benar
- [ ] Offline tetap merekam
> 📋 Full plan: [ME2 Test Plan](../../testing/ME2-...-test-plan.md)

## Related Documentation
- API / Test Plan / User Journeys / Backlog

## Changelog
| Version | Date | Changes |

---
*Last Updated: YYYY-MM-DD*
```

### 📋 Required Sections (Minimum)

| Section | Why |
|---------|-----|
| Overview | Context & scope |
| User Stories | Business requirements |
| Business Rules | Logic yang harus dipahami |
| Technical Implementation | Where things live (file Flutter) |
| State & Permissions | Izin GPS/notifikasi & state |
| Edge Cases | Perilaku non-obvious |

### 🔄 When to Update?
- [ ] Business rules berubah
- [ ] Kontrak API berubah
- [ ] Skema DB lokal berubah
- [ ] Edge case baru ditemukan
- [ ] Alur UI/UX berubah

### 🚫 STRICT: What Does NOT Belong in Feature Docs

> Feature doc harus LEAN & FOCUSED. Jangan jadikan "dump everything here".

| Content | Why NOT Here | Where It Should Go |
|---------|--------------|--------------------|
| User Journeys / Flow Diagrams | Terlalu verbose | `docs/guides/{feature}-user-journeys.md` |
| Full QA Test Plan | Test artifact | `docs/testing/{CODE}-test-plan.md` |
| Detail penuh endpoint | Feature doc = summary | `docs/api/{resource}.md` |
| Step-by-step manual test | Test artifact | `docs/testing/{CODE}-test-plan.md` |
| Skema DB lokal lengkap | Duplikasi | Reference `LOCAL_DATABASE.md` |
| Changelog history panjang | Tumbuh tak terbatas | `CHANGELOG.md` / git history |

### 🔴 Anti-Pattern Examples

**❌ BAD: User Journey dalam Feature Doc**
```markdown
## User Journeys
### Journey: Karyawan merekam trip
START: Beranda -> Speedometer -> pilih shift -> Mulai ... (50+ baris)
```

**✅ GOOD: Reference ke Guide**
```markdown
## Related Documentation
- **User Journeys**: [Trip Recording Journeys](../../guides/trip-recording-user-journeys.md)
```

### ✅ Feature Doc Checklist (Before Committing)
- [ ] Total lines ≤ 300?
- [ ] User stories ≤ 15?
- [ ] Endpoint hanya summary (detail di `docs/api/`)?
- [ ] Manual testing hanya brief checklist?
- [ ] Tidak ada user journey diagrams?
- [ ] Reference ke docs lain benar?

---

## 9. Inline Code Documentation (Dartdoc)

### ❓ Do I Need This?
> **SELALU YA** minimal untuk: fungsi dengan logic tidak obvious, algoritma (mis. smoothing kecepatan, haversine), business rule dalam kode, dan workaround.

### 🎯 Best Practices

#### Dartdoc untuk Public API (class, method)

```dart
/// Menghitung kecepatan ter-smoothing dari pembacaan GPS.
///
/// Alur:
/// 1. Konversi [raw] dari m/s ke km/h (x3.6).
/// 2. Abaikan pembacaan dengan akurasi buruk (> 25 m).
/// 3. Terapkan EMA agar nilai tidak berkedip antar pembacaan.
///
/// Mengembalikan kecepatan dalam km/h.
///
/// Contoh:
/// ```dart
/// final kmh = smoothSpeed(raw: 20.0, accuracy: 8.0);
/// ```
///
/// Melempar [GpsAccuracyException] jika akurasi tidak dapat diterima.
double smoothSpeed({required double raw, required double accuracy}) {
  // Implementasi
}
```

#### Inline Comments: Jelaskan WHY, bukan WHAT

```dart
// ✅ GOOD: jelaskan alasan
// Emulator Android mengakses host lewat 10.0.2.2, bukan localhost.
const fallbackHost = '10.0.2.2';

// ❌ BAD: komentar obvious
// set host
const fallbackHost = '10.0.2.2';

// ✅ GOOD: jelaskan business rule
// Pelanggaran memakai perbandingan strict (>) agar konsisten dengan backend.
final isViolation = speed > speedLimit;

// ✅ GOOD: jelaskan workaround
// HACK: paket X mengembalikan 0 saat GPS pertama kali fix.
// TODO: hapus setelah upgrade ke vY.
final speed = reading.speed <= 0 ? lastKnown : reading.speed;
```

> Gunakan `///` (dartdoc), bukan `//`, untuk dokumentasi class/method publik agar bisa dirender `dart doc`.

---

# 🔄 Decision Flowchart: Kapan Buat/Update Dokumentasi?

## Saat Membuat Fitur Baru

```mermaid
flowchart TD
    A["Fitur Baru"] --> B{"Memanggil API backend?"}
    B -->|Ya| C["Buat/update docs/api/{resource}.md"]
    B -->|Tidak| D{"Punya business logic kompleks?"}

    D -->|Ya| E["Buat docs/features/{role}/{CODE}-feature.md"]
    D -->|Tidak| F{"Ada keputusan arsitektur baru?"}

    F -->|Ya| G["Buat ADR baru di docs/adr/"]
    F -->|Tidak| H{"Tambah tabel/kolom DB lokal?"}

    H -->|Ya| I["Update LOCAL_DATABASE.md"]
    H -->|Tidak| J["Cukup dartdoc inline"]

    C --> D
    E --> F
    G --> H
```

## Saat Modifikasi Fitur Existing

```mermaid
flowchart TD
    A["Modifikasi Fitur"] --> B{"Kontrak API berubah?"}
    B -->|Ya| C["Update docs/api/"]
    B -->|Tidak| D{"Business rules berubah?"}

    D -->|Ya| E["Update feature docs"]
    D -->|Tidak| F{"Keputusan arsitektur berubah?"}

    F -->|Ya| G["Buat ADR baru (supersede)"]
    F -->|Tidak| H["Update dartdoc/komentar saja"]

    C --> D
    E --> F
```

---

# ✅ Quick Checklist: Apakah Codebase-ku Cukup Terdokumentasi?

## Minimum Viable Documentation
- [ ] README.md dengan quick start (setup environment baru)
- [ ] Struktur `lib/` jelas (atau ARCHITECTURE.md jika tidak obvious)
- [ ] API integration docs untuk semua resource yang dikonsumsi
- [ ] Dartdoc untuk logic kompleks

## Recommended (Project Sedang)
- [ ] Semua di atas, plus:
- [ ] ARCHITECTURE.md dengan layer diagram
- [ ] STATE_MANAGEMENT.md + LOCAL_DATABASE.md
- [ ] ADR untuk keputusan teknis utama

## Comprehensive (Tim / Project Besar)
- [ ] Semua di atas, plus:
- [ ] DATA_FLOW.md untuk alur offline/sync
- [ ] Feature documentation untuk fitur business-critical
- [ ] Test plan per fitur di `docs/testing/`
- [ ] CHANGELOG.md untuk version history

---

# 📚 Additional Resources

## Documentation Tools

| Tool | Purpose | URL |
|------|---------|-----|
| dart doc | Dokumentasi API Dart dari dartdoc | https://dart.dev/tools/dart-doc |
| Mermaid | Diagram dalam Markdown | https://mermaid.js.org |
| dbdiagram.io | Diagram database/ERD | https://dbdiagram.io |
| Flutter DevTools | Inspect widget, performance | https://docs.flutter.dev/tools/devtools |
| Excalidraw | Sketsa arsitektur cepat | https://excalidraw.com |

## References

- [Effective Dart: Documentation](https://dart.dev/effective-dart/documentation)
- [Flutter Architecture Guidance](https://docs.flutter.dev/app-architecture)
- [The Documentation System](https://documentation.divio.com/) - 4 tipe dokumentasi
- [ADR GitHub](https://adr.github.io/) - Architecture Decision Records

---

## Author

Dokumen ini adalah panduan internal SafeTrack Mobile untuk memastikan konsistensi dokumentasi selama pengembangan aplikasi Flutter.

Maintainer: Zulfikar Hidayatullah

Last Updated: 2026-06-02
