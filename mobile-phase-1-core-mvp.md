# Phase 1: Core MVP - Aplikasi Mobile (Flutter)
## SafeTrack - Speed Monitoring System

**Timeline:** 3-4 Bulan (14 Sprints)  
**Sprint Duration:** 1 Minggu  
**Platform:** Flutter (Android-first, iOS-ready dari basis kode yang sama)  
**Backend:** Laravel + Sanctum (REST API `trip-monitor` yang sudah ada)  
**Team Size Recommendation:** 2 Flutter Devs, 1 Backend Dev (untuk gap API), 1 QA, 1 Product Owner (shared)

---

## Konteks Produk

SafeTrack Mobile adalah **klien mobile native** untuk sistem pemantauan kepatuhan kecepatan yang sudah berjalan di backend `trip-monitor` (Laravel + Inertia/Vue PWA). Aplikasi mobile menggantikan ketergantungan pada PWA untuk skenario di lapangan: karyawan merekam perjalanan (trip) saat berangkat/pulang kerja menggunakan **GPS perangkat**, sementara supervisor dan admin memantau kepatuhan kecepatan.

Tujuan utama Phase 1:

- Memberi karyawan **speedometer real-time** dan **perekam trip** yang andal, termasuk **saat tanpa sinyal** dan **saat layar mati / aplikasi di background**.
- Memberi supervisor/admin **paritas fitur** dengan web (dashboard monitoring, semua trip, leaderboard pelanggaran, manajemen karyawan, pengaturan) dalam genggaman.
- Menjaga **prinsip privasi** backend: hanya metrik kecepatan + jarak turunan yang disimpan, **koordinat GPS tidak pernah dikirim/disimpan** ke server.

> **Catatan Penting (GPS vs Internet):** GPS bekerja dari satelit dan **tidak membutuhkan sinyal seluler/internet**. Karena itu perekaman trip dan kecepatan **selalu** bisa berjalan offline. Koneksi internet hanya dibutuhkan untuk **sinkronisasi** data yang sudah terekam ke backend (lihat EPIC ME3).

---

## Peran Pengguna (Roles)

| Role (DB) | Label UI | Ringkasan Akses di Mobile |
|-----------|----------|---------------------------|
| `employee` | Karyawan | Speedometer, mulai/akhiri trip, riwayat & statistik pribadi, profil |
| `superuser` | Supervisor | Semua kemampuan karyawan + dashboard monitoring, semua trip, Peringkat, manajemen karyawan, pengaturan |
| `admin` | Admin | Semua kemampuan supervisor + area admin (pengaturan sistem, placeholder dashboard admin) |

> Catatan: di kode backend peran "supervisor" diimplementasikan sebagai `superuser` (hasil migrasi rename). Dokumen ini memakai label UI **Supervisor** namun nilai role pada API tetap `superuser`.

---

## Prinsip Desain & Teknis (Modern Design)

Dokumen ini adalah spesifikasi fitur; desain visual dieksekusi terpisah, tetapi seluruh story tunduk pada prinsip berikut:

- **Modern, bersih, mobile-first:** Material 3, mendukung **light & dark mode**, tipografi dan spacing konsisten via design tokens, komponen reusable (gauge, kartu statistik, badge status sync).
- **Speedometer sebagai pusat:** gauge kecepatan besar dan mudah dibaca sekilas saat berkendara, zona warna (hijau/kuning/merah) terhadap `speed_limit`.
- **Offline-first by default:** state aplikasi tidak pernah "mengunci" pengguna karena tidak ada sinyal.
- **Hemat baterai & aman saat berkendara:** interaksi minimal saat trip berjalan, dukungan layar-mati via foreground service.
- **Aksesibilitas:** target sentuh besar, kontras memadai, dukungan teks skala besar.
- **Zona waktu:** semua tampilan waktu menggunakan **WIB (Asia/Jakarta)**.

**Acuan Tech Stack (rekomendasi, dapat disesuaikan saat implementasi):**

| Kebutuhan | Paket/Pendekatan |
|-----------|------------------|
| State management | Provider / Riverpod |
| Navigasi + guard peran | go_router |
| HTTP + interceptor token | dio |
| Penyimpanan token aman | flutter_secure_storage |
| GPS & kecepatan | geolocator |
| Izin runtime | permission_handler |
| DB lokal (offline) | drift / sqflite (atau Isar) |
| Tracking background | flutter_foreground_task |
| Notifikasi lokal | flutter_local_notifications |
| Konektivitas | connectivity_plus |
| Grafik | fl_chart |
| Format tanggal/angka (WIB) | intl |

---

## Konvensi Penomoran

- **Epic:** `ME#` (Mobile Epic), contoh `ME2`.
- **User Story:** `MS-<epic>.<fitur>.<story>`, contoh `MS-2.1.1`.
- **Story Points:** skala Fibonacci (1, 2, 3, 5, 8, 13).
- **Priority:** Critical / High / Medium / Low.

---

## Product Backlog Overview

### Epic Summary

| Epic ID | Epic Name | Priority | Story Points | Sprints |
|---------|-----------|----------|--------------|---------|
| ME10 | Fondasi Aplikasi & Design System | Critical | 42 | 1-3 |
| ME1 | Autentikasi & Onboarding | Critical | 29 | 1-2 |
| ME2 | Speedometer & Perekaman Trip Real-time | Critical | 68 | 2-5 |
| ME3 | Offline-First & Sinkronisasi | Critical | 47 | 5-7 |
| ME4 | Riwayat Trip & Statistik (Employee) | High | 39 | 7-8 |
| ME5 | Monitoring Supervisor (Superuser) | Critical | 52 | 8-10 |
| ME6 | Manajemen Karyawan (Superuser/Admin) | High | 26 | 10-11 |
| ME7 | Pengaturan & Admin | High | 21 | 11 |
| ME8 | Profil & Akun | Medium | 16 | 11-12 |
| ME9 | Notifikasi & Peringatan (Native) | High | 21 | 12 |
| ME11 | Non-Functional & Hardening | Critical | 34 | 12-14 |

**Total Estimated:** ~395 Story Points

> Urutan epic di atas mengikuti prioritas teknis (fondasi lebih dulu). Penjadwalan rinci ada di bagian **Sprint Planning Overview**.

---

## EPIC ME1: Autentikasi & Onboarding

### ME1.1 - Login (NPK atau Email)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-1.1.1 | Sebagai **karyawan**, saya ingin **login menggunakan NPK atau email + kata sandi** agar **bisa masuk ke aplikasi SafeTrack** | 5 | Critical | 1 |
| MS-1.1.2 | Sebagai **pengguna**, saya ingin **melihat pesan error yang jelas saat kredensial salah** agar **tahu cara memperbaikinya** | 2 | Critical | 1 |
| MS-1.1.3 | Sebagai **pengguna dengan akun nonaktif**, saya ingin **diberi tahu bahwa akun saya nonaktif** agar **tahu harus menghubungi admin** | 2 | High | 1 |
| MS-1.1.4 | Sebagai **pengguna**, saya ingin **tombol show/hide kata sandi dan validasi input inline** agar **mengurangi salah ketik** | 2 | Medium | 1 |

**Acceptance Criteria - MS-1.1.1:**
```gherkin
Feature: Login via NPK/Email

Scenario: Login berhasil dengan NPK
  Given saya berada di halaman login SafeTrack
  When saya mengisi "Identifier" dengan NPK "00001"
  And saya mengisi "Kata Sandi" dengan kata sandi yang benar
  And saya menekan "Masuk"
  Then aplikasi memanggil "POST /api/auth/login" dengan field { identifier, password }
  And token Bearer dan data user diterima dan disimpan
  And saya diarahkan ke halaman utama sesuai peran saya

Scenario: Login berhasil dengan email
  Given saya berada di halaman login
  When saya mengisi "Identifier" dengan "budi@tripmonitor.local"
  And saya mengisi kata sandi yang benar
  And saya menekan "Masuk"
  Then login berhasil dan token tersimpan

Scenario: Identifier dikenali sebagai email atau NPK
  Given saya mengetik identifier
  When identifier mengandung "@"
  Then diperlakukan sebagai email
  When identifier tidak mengandung "@"
  Then diperlakukan sebagai NPK
```

**Acceptance Criteria - MS-1.1.2:**
```gherkin
Feature: Error Handling Login

Scenario: Kredensial salah
  Given saya di halaman login
  When saya memasukkan NPK/email atau kata sandi yang salah
  And saya menekan "Masuk"
  Then muncul pesan "NPK atau email dan kata sandi tidak cocok."
  And kata sandi dikosongkan otomatis
  And saya tetap di halaman login

Scenario: Tidak ada koneksi internet saat login
  Given perangkat tidak terhubung internet
  When saya menekan "Masuk"
  Then muncul pesan "Tidak ada koneksi internet. Periksa jaringan Anda."
  And tombol "Masuk" kembali aktif (tidak loading selamanya)
```

**Acceptance Criteria - MS-1.1.3:**
```gherkin
Feature: Akun Nonaktif

Scenario: Login dengan akun is_active = false
  Given akun saya telah dinonaktifkan (is_active = false)
  When saya login dengan kredensial benar
  Then login ditolak
  And muncul pesan "Akun Anda nonaktif. Hubungi admin Anda."
```

> **Catatan Teknis ME1.1:** Endpoint `POST /api/auth/login` menerima `{ identifier, password }` dan mengembalikan `{ token, user }`. Token disimpan via `flutter_secure_storage`, bukan SharedPreferences. Field `identifier` mengikuti logika backend: mengandung `@` => email, selain itu => NPK.

---

### ME1.2 - Manajemen Sesi & Token

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-1.2.1 | Sebagai **pengguna**, saya ingin **tetap login setelah menutup aplikasi** agar **tidak perlu login berulang kali** | 3 | Critical | 1 |
| MS-1.2.2 | Sebagai **pengguna**, saya ingin **token saya disimpan secara aman** agar **kredensial tidak bocor** | 3 | Critical | 1 |
| MS-1.2.3 | Sebagai **pengguna**, saya ingin **otomatis diarahkan ke login jika token kedaluwarsa/401** agar **sesi tetap aman** | 3 | High | 2 |
| MS-1.2.4 | Sebagai **pengguna**, saya ingin **bisa logout** agar **mengakhiri sesi di perangkat** | 2 | Critical | 2 |

**Acceptance Criteria - MS-1.2.1:**
```gherkin
Feature: Persistensi Sesi

Scenario: Auto-login saat membuka aplikasi
  Given saya pernah login dan token masih valid
  When saya membuka kembali aplikasi
  Then splash screen memverifikasi token via "GET /api/auth/me"
  And saya langsung masuk ke halaman utama sesuai peran tanpa login ulang

Scenario: Token tidak ada
  Given tidak ada token tersimpan
  When saya membuka aplikasi
  Then saya diarahkan ke halaman login
```

**Acceptance Criteria - MS-1.2.3:**
```gherkin
Feature: Penanganan Token Kedaluwarsa

Scenario: Respons 401 dari API
  Given saya sedang menggunakan aplikasi dengan token kedaluwarsa
  When sebuah request API mengembalikan status 401
  Then interceptor menghapus token tersimpan
  And saya diarahkan ke halaman login dengan pesan "Sesi berakhir, silakan login kembali."
```

**Acceptance Criteria - MS-1.2.4:**
```gherkin
Feature: Logout

Scenario: Logout dari aplikasi
  Given saya sedang login
  When saya menekan "Keluar" lalu mengonfirmasi
  Then aplikasi memanggil "POST /api/auth/logout"
  And token dihapus dari secure storage
  And saya diarahkan ke halaman login

Scenario: Logout saat offline
  Given saya offline
  When saya menekan "Keluar"
  Then token lokal tetap dihapus
  And saya diarahkan ke login meski panggilan logout server gagal
```

> **Catatan Teknis ME1.2:** Interceptor `dio` menambahkan header `Authorization: Bearer <token>` pada setiap request dan menangani 401 secara global. Backend saat ini: `POST /api/auth/logout` mengembalikan redirect web (bukan JSON murni) - mobile cukup memperlakukan status sukses/timeout sebagai "logout selesai" dan tetap menghapus token lokal. **Dependency API:** idealnya endpoint logout mengembalikan respons JSON 200; diflag untuk penyesuaian backend kecil.

---

### ME1.3 - Routing Berdasarkan Peran

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-1.3.1 | Sebagai **karyawan**, saya ingin **diarahkan ke beranda karyawan setelah login** agar **langsung bisa merekam trip** | 2 | Critical | 2 |
| MS-1.3.2 | Sebagai **supervisor/admin**, saya ingin **diarahkan ke dashboard monitoring setelah login** agar **langsung melihat kepatuhan tim** | 3 | Critical | 2 |
| MS-1.3.3 | Sebagai **pengguna**, saya ingin **tidak bisa mengakses halaman di luar peran saya** agar **keamanan terjaga** | 3 | Critical | 2 |

**Acceptance Criteria - MS-1.3.1 & MS-1.3.2:**
```gherkin
Feature: Landing Berdasarkan Peran

Scenario Outline: Redirect setelah login sukses
  Given saya login dengan peran "<role>"
  Then saya diarahkan ke "<landing>"

  Examples:
    | role      | landing                  |
    | employee  | Beranda Karyawan         |
    | superuser | Dashboard Supervisor     |
    | admin     | Dashboard Supervisor     |
```

**Acceptance Criteria - MS-1.3.3:**
```gherkin
Feature: Guard Akses Berdasarkan Peran

Scenario: Karyawan mencoba mengakses rute supervisor
  Given saya login sebagai "employee"
  When saya mencoba membuka rute dashboard supervisor (mis. via deep link)
  Then go_router mengalihkan saya kembali ke beranda karyawan
  And tidak ada data supervisor yang dimuat
```

> **Catatan Teknis ME1.3:** Navigasi memakai `go_router` dengan `redirect` global yang membaca peran dari `AuthProvider`. Item menu/tab dirender kondisional berdasarkan peran (lihat ME10).

---

### ME1.4 - Onboarding Izin (First Run)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-1.4.1 | Sebagai **karyawan baru**, saya ingin **layar onboarding singkat yang menjelaskan izin lokasi & notifikasi** agar **paham mengapa izin dibutuhkan** | 3 | High | 2 |
| MS-1.4.2 | Sebagai **pengguna**, saya ingin **diminta izin lokasi (termasuk background) dan notifikasi pada saat yang tepat** agar **fitur inti berfungsi** | 3 | Critical | 2 |

**Acceptance Criteria - MS-1.4.2:**
```gherkin
Feature: Permintaan Izin

Scenario: Meminta izin lokasi sebelum memulai trip pertama
  Given saya akan memulai trip untuk pertama kalinya
  When izin lokasi belum diberikan
  Then aplikasi menampilkan penjelasan singkat lalu meminta izin lokasi
  And jika diperlukan, meminta izin lokasi background untuk perekaman saat layar mati

Scenario: Izin ditolak permanen
  Given saya menolak izin lokasi secara permanen
  When saya membuka speedometer
  Then muncul panduan untuk mengaktifkan izin via Pengaturan perangkat
  And tombol "Buka Pengaturan" tersedia
```

> **Catatan Teknis ME1.4:** Izin diminta secara kontekstual (just-in-time), bukan semua di awal. Lokasi background dan foreground service dibahas di ME2.5 dan ME11.

---

## EPIC ME2: Speedometer & Perekaman Trip Real-time

> Ini adalah jantung aplikasi. Loop inti: GPS -> kecepatan -> log tiap `speed_log_interval` (default 5 detik) -> deteksi pelanggaran jika `speed > speed_limit` -> auto-stop saat inaktivitas -> akhiri trip -> backend menjalankan analisis trip mencurigakan.

### ME2.1 - Speedometer Real-time (GPS)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.1.1 | Sebagai **karyawan**, saya ingin **melihat kecepatan saya saat ini dalam km/h pada gauge besar** agar **mudah dibaca sekilas saat berkendara** | 8 | Critical | 2 |
| MS-2.1.2 | Sebagai **karyawan**, saya ingin **gauge berubah warna (hijau/kuning/merah) relatif terhadap batas kecepatan** agar **langsung tahu status kepatuhan** | 5 | Critical | 3 |
| MS-2.1.3 | Sebagai **karyawan**, saya ingin **indikator akurasi/kualitas sinyal GPS** agar **tahu jika pembacaan kurang akurat** | 3 | High | 3 |
| MS-2.1.4 | Sebagai **karyawan**, saya ingin **toggle unit km/h dan mph** agar **sesuai preferensi** | 2 | Low | 3 |

**Acceptance Criteria - MS-2.1.1:**
```gherkin
Feature: Speedometer Real-time

Scenario: Menampilkan kecepatan dari GPS
  Given izin lokasi sudah diberikan dan GPS aktif
  When perangkat bergerak
  Then gauge menampilkan kecepatan saat ini dalam km/h
  And nilai diperbarui mengikuti stream lokasi (mendekati real-time)
  And nilai dihaluskan (smoothing) agar tidak berkedip drastis antar pembacaan

Scenario: Kecepatan dihitung tanpa data seluler
  Given perangkat tidak memiliki sinyal seluler/internet
  And GPS aktif
  When perangkat bergerak
  Then kecepatan tetap tampil normal (GPS tidak butuh internet)
```

**Acceptance Criteria - MS-2.1.2:**
```gherkin
Feature: Zona Warna Gauge

Scenario Outline: Warna berdasarkan batas kecepatan
  Given speed_limit = 60 km/h
  When kecepatan saat ini = <speed>
  Then zona gauge berwarna "<zona>"

  Examples:
    | speed | zona   |
    | 35    | hijau  |
    | 55    | kuning |
    | 61    | merah  |
```

**Acceptance Criteria - MS-2.1.3:**
```gherkin
Feature: Kualitas Sinyal GPS

Scenario: Sinyal GPS buruk
  Given akurasi GPS di atas ambang yang dapat diterima (mis. > 25 m)
  When pembacaan diterima
  Then ditandai sebagai akurasi rendah dan tidak dipakai untuk log kecepatan
  And indikator "Sinyal GPS lemah" ditampilkan

Scenario: GPS tidak tersedia
  Given layanan lokasi mati
  When saya membuka speedometer
  Then muncul pesan "Sinyal GPS tidak tersedia. Aktifkan lokasi untuk merekam trip."
```

> **Catatan Teknis ME2.1:** Kecepatan utama dari `Position.speed` (m/s) dikonversi ke km/h (x3.6). Sebagai fallback, hitung kecepatan via jarak haversine antar titik berturut-turut. Terapkan smoothing (mis. EMA) dan abaikan pembacaan dengan akurasi buruk, selaras dengan perilaku PWA. Koordinat **tidak** disimpan/dikirim.

---

### ME2.2 - Memulai Trip (Shift, Kendaraan, Catatan)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.2.1 | Sebagai **karyawan**, saya ingin **menekan "Mulai Perjalanan"** agar **trip mulai direkam** | 5 | Critical | 3 |
| MS-2.2.2 | Sebagai **karyawan**, saya ingin **memilih jenis shift (Non Shift / Shift Pagi / Shift Malam) dan kendaraan (Mobil / Motor) saat memulai** agar **data trip terkategori** | 3 | Critical | 3 |
| MS-2.2.3 | Sebagai **karyawan**, saya ingin **menambahkan catatan opsional** agar **bisa mencatat konteks perjalanan** | 2 | Medium | 3 |
| MS-2.2.4 | Sebagai **karyawan**, saya ingin **dicegah memulai trip kedua saat satu trip masih berjalan** agar **data tetap konsisten** | 3 | Critical | 3 |

**Acceptance Criteria - MS-2.2.1 & MS-2.2.2:**
```gherkin
Feature: Memulai Trip

Scenario: Mulai trip dengan shift dan kendaraan
  Given saya di halaman speedometer dan tidak ada trip aktif
  When saya memilih Shift "Shift Pagi" dan Kendaraan "Motor"
  And saya menekan "Mulai Perjalanan"
  Then trip baru dibuat dengan status "in_progress"
  And shift_type = "shift_pagi" dan vehicle_type = "motor" tersimpan pada trip
  And timer durasi mulai berjalan
  And perekaman log kecepatan dimulai

Scenario: Nilai shift dan kendaraan valid
  Then shift_type hanya boleh: non_shift, shift_pagi, shift_malam
  And vehicle_type hanya boleh: mobil, motor
```

**Acceptance Criteria - MS-2.2.4:**
```gherkin
Feature: Satu Trip Aktif

Scenario: Mencoba memulai trip kedua (online)
  Given saya sudah punya trip "in_progress"
  When saya menekan "Mulai Perjalanan"
  Then permintaan ditolak (server mengembalikan 422)
  And muncul pesan "Anda masih memiliki perjalanan yang berjalan. Akhiri dulu sebelum memulai yang baru."

Scenario: Aturan satu trip aktif berlaku juga offline
  Given saya punya trip aktif yang belum tersinkron
  When saya mencoba memulai trip baru
  Then aplikasi mencegahnya secara lokal dengan pesan yang sama
```

**Acceptance Criteria - MS-2.2.3:**
```gherkin
Feature: Catatan Trip

Scenario: Menambahkan catatan
  Given saya akan memulai/mengakhiri trip
  When saya mengisi catatan
  Then catatan maksimal 1000 karakter
  And jika melebihi, muncul error inline "Catatan maksimal 1000 karakter"
```

> **Catatan Teknis ME2.2:** `POST /api/trips` menerima `{ notes?, shift_type?, vehicle_type? }`. Saat offline, trip dibuat lokal dengan pseudo-id dan ditandai belum tersinkron (lihat ME3). Aturan "satu trip aktif" divalidasi server (422) dan juga dipertahankan secara lokal.

---

### ME2.3 - Logging Kecepatan & Statistik Live

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.3.1 | Sebagai **karyawan**, saya ingin **kecepatan saya dicatat berkala otomatis** agar **terbentuk riwayat kecepatan untuk trip** | 5 | Critical | 4 |
| MS-2.3.2 | Sebagai **karyawan**, saya ingin **melihat kecepatan maksimum, rata-rata, jarak tempuh, dan durasi secara live** agar **memahami perjalanan saya** | 5 | High | 4 |

**Acceptance Criteria - MS-2.3.1:**
```gherkin
Feature: Logging Kecepatan

Scenario: Mencatat kecepatan tiap interval
  Given trip sedang "in_progress"
  And speed_log_interval = 5 detik
  When trip berjalan
  Then sebuah speed log direkam tiap 5 detik berisi { speed (km/h), recorded_at }
  And log ditandai is_violation jika speed > speed_limit

Scenario: Tidak mencatat saat tidak ada trip aktif
  Given tidak ada trip "in_progress"
  Then tidak ada speed log yang direkam
```

**Acceptance Criteria - MS-2.3.2:**
```gherkin
Feature: Statistik Live

Scenario: Statistik diperbarui selama trip
  Given trip sedang berjalan
  Then "Kecepatan Maks" menampilkan kecepatan tertinggi sejauh ini
  And "Rata-rata" menampilkan rata-rata kecepatan
  And "Jarak" bertambah berdasarkan kecepatan x waktu (km)
  And "Durasi" menghitung sejak waktu mulai (WIB)
```

> **Catatan Teknis ME2.3:** Jarak turunan per log = `(speed_kmh x interval_detik) / 3600` km, dijumlahkan; konsisten dengan `TripService` backend. Speed log disimpan lokal dulu lalu dikirim massal ke `POST /api/trips/{id}/speed-logs` (lihat ME3). Satuan pada API adalah **km/h** dengan `recorded_at` format `Y-m-d H:i:s`.

---

### ME2.4 - Peringatan Pelanggaran Kecepatan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.4.1 | Sebagai **karyawan**, saya ingin **mendapat peringatan (suara, getar, visual) saat melebihi batas** agar **segera memperlambat** | 5 | Critical | 4 |
| MS-2.4.2 | Sebagai **karyawan**, saya ingin **peringatan tidak spam (ada cooldown)** agar **tidak mengganggu** | 3 | High | 4 |
| MS-2.4.3 | Sebagai **karyawan/admin**, saya ingin **bisa menyalakan/mematikan peringatan pelanggaran** agar **sesuai kebutuhan** | 2 | Medium | 4 |

**Acceptance Criteria - MS-2.4.1 & MS-2.4.2:**
```gherkin
Feature: Peringatan Pelanggaran

Scenario: Melebihi batas kecepatan
  Given speed_limit = 60 km/h dan violation_alerts_enabled = true
  When kecepatan saya melebihi 60 km/h
  Then perangkat memberi getaran
  And bunyi peringatan singkat diputar
  And gauge berkedip merah

Scenario: Cooldown peringatan
  Given saya baru saja mendapat peringatan pelanggaran
  When saya masih di atas batas
  Then peringatan berikutnya tidak diputar sebelum 10 detik berlalu

Scenario: Peringatan dinonaktifkan
  Given violation_alerts_enabled = false
  When saya melebihi batas
  Then tidak ada suara/getar, namun gauge tetap menampilkan zona merah
```

> **Catatan Teknis ME2.4:** Definisi pelanggaran identik backend: `speed > speed_limit` (strict). Cooldown default 10 detik. Pengaturan `violation_alerts_enabled` bersifat client-side (lihat ME7). Peringatan harus tetap berfungsi saat aplikasi di background (lihat ME2.5 & ME9).

---

### ME2.5 - Tracking Background / Layar Mati

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.5.1 | Sebagai **karyawan**, saya ingin **trip tetap terekam saat layar mati atau aplikasi di background** agar **data perjalanan lengkap selama berkendara** | 8 | Critical | 5 |
| MS-2.5.2 | Sebagai **karyawan**, saya ingin **notifikasi persisten yang menunjukkan trip sedang berjalan** agar **tahu perekaman aktif dan bisa kembali cepat** | 3 | High | 5 |

**Acceptance Criteria - MS-2.5.1:**
```gherkin
Feature: Perekaman Background

Scenario: Layar dimatikan saat trip berjalan
  Given trip sedang "in_progress"
  When saya mematikan layar atau berpindah aplikasi
  Then foreground service tetap merekam kecepatan dan log pada interval yang sama
  And peringatan pelanggaran tetap berfungsi
  When saya membuka kembali aplikasi
  Then statistik live mencerminkan data yang terekam selama background

Scenario: Aplikasi dibunuh sistem saat trip berjalan
  Given trip aktif sedang berjalan dengan foreground service
  When sistem mencoba menghentikan proses
  Then foreground service mempertahankan perekaman selama mungkin
  And data yang sudah terekam tersimpan di DB lokal (tidak hilang)
```

**Acceptance Criteria - MS-2.5.2:**
```gherkin
Feature: Notifikasi Trip Berjalan

Scenario: Notifikasi persisten selama trip
  Given trip sedang berjalan
  Then ada notifikasi persisten "SafeTrack merekam perjalanan Anda"
  And menampilkan durasi/kecepatan ringkas
  And menekan notifikasi membuka layar speedometer
```

> **Catatan Teknis ME2.5:** Memakai `flutter_foreground_task` (Android foreground service) + izin `ACCESS_BACKGROUND_LOCATION` dan `FOREGROUND_SERVICE_LOCATION`. Perekaman background hanya aktif selama ada trip berjalan, lalu dihentikan saat trip berakhir demi hemat baterai (lihat ME11). Ini keunggulan native dibanding PWA.

---

### ME2.6 - Auto-stop karena Inaktivitas

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.6.1 | Sebagai **karyawan**, saya ingin **trip otomatis berhenti jika saya diam terlalu lama** agar **trip tidak berjalan tanpa sengaja** | 5 | High | 5 |
| MS-2.6.2 | Sebagai **karyawan**, saya ingin **peringatan beberapa menit sebelum auto-stop** agar **bisa membatalkan jika masih bergerak** | 3 | Medium | 5 |

**Acceptance Criteria - MS-2.6.1 & MS-2.6.2:**
```gherkin
Feature: Auto-stop Inaktivitas

Scenario: Diam melewati ambang durasi
  Given trip "in_progress" dan auto_stop_duration = 1800 detik
  When kecepatan tetap <= 5 km/h secara terus-menerus selama 1800 detik
  Then trip otomatis diakhiri dan ditandai "auto_stopped"

Scenario: Peringatan sebelum auto-stop
  Given saya hampir mencapai ambang inaktivitas
  When tersisa 5 menit sebelum auto-stop
  Then muncul peringatan "Perjalanan akan dihentikan otomatis karena tidak ada pergerakan"
  And jika saya bergerak kembali (> 5 km/h), hitungan auto-stop direset
```

> **Catatan Teknis ME2.6:** Ambang dari setting `auto_stop_duration` (default 1800 dtk). Status hasil = `auto_stopped`. Pemeriksaan inaktivitas berjalan periodik (mis. tiap 10 detik). Backend juga punya command `trips:cleanup-stuck` untuk trip yang nyangkut > 24 jam sebagai jaring pengaman.

---

### ME2.7 - Mengakhiri Trip & Ringkasan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-2.7.1 | Sebagai **karyawan**, saya ingin **menekan "Akhiri Perjalanan"** agar **trip selesai dan statistik final dihitung** | 5 | Critical | 5 |
| MS-2.7.2 | Sebagai **karyawan**, saya ingin **melihat ringkasan trip (durasi, jarak, kecepatan maks/rata-rata, jumlah pelanggaran)** agar **mengevaluasi perjalanan saya** | 3 | High | 5 |

**Acceptance Criteria - MS-2.7.1 & MS-2.7.2:**
```gherkin
Feature: Akhiri Trip

Scenario: Mengakhiri trip yang berjalan
  Given trip sedang "in_progress"
  When saya menekan "Akhiri Perjalanan" dan mengonfirmasi
  Then aplikasi memanggil "PUT /api/trips/{id}" untuk menandai "completed"
  And statistik final dihitung: total_distance, max_speed, average_speed, violation_count, duration_seconds
  And layar ringkasan trip ditampilkan
  And foreground service perekaman dihentikan

Scenario: Mengakhiri trip saat offline
  Given trip berjalan dan saya offline
  When saya menekan "Akhiri Perjalanan"
  Then trip ditandai "completed" secara lokal
  And dimasukkan ke antrian sinkronisasi (lihat ME3)
  And ringkasan tetap tampil dari data lokal
```

> **Catatan Teknis ME2.7:** Saat trip diakhiri (setelah tersinkron), backend menjalankan `TripAnalysisService` untuk menandai trip mencurigakan (mis. `SHORT_DURATION`, `LOW_DISTANCE`, `EXCESSIVE_TRIPS`, `NO_SPEED_LOGS`). Hasil flag ini ditampilkan di sisi supervisor (ME5), bukan menghalangi karyawan.

---

## EPIC ME3: Offline-First & Sinkronisasi

> Prinsip: perekaman **selalu** berjalan lokal; jaringan hanya untuk sinkronisasi. Tidak boleh ada kondisi di mana hilangnya sinyal menghentikan perekaman trip atau menghilangkan data.

### ME3.1 - Penyimpanan Lokal (DB)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-3.1.1 | Sebagai **karyawan**, saya ingin **trip dan log kecepatan disimpan di DB lokal perangkat** agar **data aman meski tanpa internet** | 8 | Critical | 5 |
| MS-3.1.2 | Sebagai **karyawan**, saya ingin **data lokal tetap ada setelah aplikasi ditutup/dibuka** agar **tidak kehilangan trip yang belum tersinkron** | 3 | Critical | 6 |

**Acceptance Criteria - MS-3.1.1:**
```gherkin
Feature: Penyimpanan Lokal

Scenario: Menyimpan trip dan speed log lokal
  Given trip sedang berjalan
  Then setiap speed log ditulis ke tabel lokal "speed_logs"
  And metadata trip ditulis ke tabel lokal "trips"
  And tiap entri menyimpan status sinkronisasi (belum/sedang/sudah/gagal)

Scenario: Data bertahan setelah restart
  Given saya memiliki trip lokal yang belum tersinkron
  When aplikasi ditutup dan dibuka kembali
  Then trip dan speed log tersebut masih ada beserta status sync-nya
```

> **Catatan Teknis ME3.1:** DB lokal memakai `drift`/`sqflite` dengan tabel `trips`, `speed_logs`, dan `sync_queue`. Skema mengikuti kolom backend: trips (`started_at, ended_at, status, total_distance, max_speed, average_speed, violation_count, duration_seconds, notes, shift_type, vehicle_type, synced_at`), speed_logs (`speed, recorded_at, is_violation`). Mirip pendekatan IndexedDB pada PWA, namun lebih andal.

---

### ME3.2 - Perekaman Offline Penuh

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-3.2.1 | Sebagai **karyawan**, saya ingin **memulai, merekam, dan mengakhiri trip tanpa koneksi internet** agar **tetap bisa kerja di area tanpa sinyal** | 8 | Critical | 6 |
| MS-3.2.2 | Sebagai **karyawan**, saya ingin **trip offline mendapat id sementara (pseudo-id) lalu dipetakan ke id server saat sinkron** agar **tidak ada duplikasi/konflik** | 5 | Critical | 6 |

**Acceptance Criteria - MS-3.2.1 & MS-3.2.2:**
```gherkin
Feature: Trip Offline Penuh

Scenario: Siklus trip lengkap saat offline
  Given perangkat tidak terhubung internet
  When saya menekan "Mulai Perjalanan"
  Then trip dibuat lokal dengan pseudo-id dan status "in_progress"
  And speed log direkam lokal selama perjalanan
  When saya menekan "Akhiri Perjalanan"
  Then trip ditandai "completed" lokal dan masuk antrian sinkronisasi

Scenario: Pemetaan pseudo-id ke id server
  Given trip offline dengan pseudo-id "local-123"
  When koneksi kembali dan sinkronisasi berjalan
  Then server membuat trip dan mengembalikan id asli
  And referensi lokal diperbarui ke id server
  And speed log trip itu dikirim ke "POST /api/trips/{idServer}/speed-logs"
```

> **Catatan Teknis ME3.2:** Pseudo-id memakai UUID lokal. Saat sync, urutan operasi: (1) `POST /api/trips` untuk membuat/menandai trip, (2) mapping id, (3) kirim speed_logs massal, (4) `PUT /api/trips/{id}` untuk menandai selesai bila diperlukan. Idempotensi dijaga lewat flag status di `sync_queue`.

---

### ME3.3 - Antrian Sinkronisasi & Sinkron Manual

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-3.3.1 | Sebagai **karyawan**, saya ingin **melihat antrian sinkronisasi (berapa trip menunggu)** agar **tahu data yang belum terkirim** | 3 | High | 6 |
| MS-3.3.2 | Sebagai **karyawan**, saya ingin **menekan "Sinkronkan" untuk mengunggah data manual** agar **bisa memastikan data terkirim saat ada sinyal** | 3 | High | 6 |
| MS-3.3.3 | Sebagai **karyawan**, saya ingin **speed log dikirim secara batch** agar **hemat data dan efisien** | 3 | Medium | 7 |

**Acceptance Criteria - MS-3.3.1 & MS-3.3.2:**
```gherkin
Feature: Sinkronisasi Manual

Scenario: Melihat antrian sinkronisasi
  Given ada 2 trip yang belum tersinkron
  Then badge "Menunggu Sync" menampilkan jumlah 2 di menu Riwayat
  And membuka "Antrian Sinkronisasi" menampilkan daftar trip beserta statusnya

Scenario: Sinkron manual saat online
  Given saya online dan ada trip di antrian
  When saya menekan "Sinkronkan Sekarang"
  Then trip dan speed log diunggah
  And status berubah dari "Menunggu Sync" -> "Sedang Sync" -> "Tersinkronisasi"
  And muncul toast "Sinkronisasi berhasil!"

Scenario: Sinkron manual saat offline
  Given saya offline
  When saya menekan "Sinkronkan Sekarang"
  Then muncul pesan "Tidak ada koneksi. Akan disinkronkan otomatis saat online."
```

> **Catatan Teknis ME3.3:** Batch speed log ~10 entri (sekitar 50 detik data) sebelum dikirim, selaras dengan PWA. Endpoint `POST /api/trips/{id}/speed-logs` menerima array (maks 1000). Label status (ID): *Menunggu Sync*, *Sedang Sync*, *Tersinkronisasi*, *Gagal*.

---

### ME3.4 - Auto Background Sync, Retry & Konektivitas

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-3.4.1 | Sebagai **karyawan**, saya ingin **data tersinkron otomatis saat koneksi kembali** agar **tidak perlu sinkron manual** | 5 | High | 7 |
| MS-3.4.2 | Sebagai **karyawan**, saya ingin **sinkronisasi mencoba ulang dengan jeda bertahap saat gagal** agar **tahan terhadap koneksi tidak stabil** | 3 | High | 7 |
| MS-3.4.3 | Sebagai **karyawan**, saya ingin **sinkronisasi tidak mengganggu perekaman trip yang sedang berjalan** agar **tidak terjadi race condition** | 3 | Medium | 7 |

**Acceptance Criteria - MS-3.4.1 & MS-3.4.2:**
```gherkin
Feature: Auto Sync & Retry

Scenario: Koneksi kembali
  Given ada data di antrian dan auto_sync_enabled = true
  When perangkat berubah dari offline menjadi online
  Then sinkronisasi otomatis dipicu (dengan debounce singkat)

Scenario: Retry dengan backoff saat gagal
  Given sebuah unggahan gagal karena jaringan
  Then sistem mencoba ulang hingga 3 kali dengan jeda bertahap (mis. 5s -> 15s -> 45s)
  And jika tetap gagal, status menjadi "Gagal" dan bisa dicoba lagi manual
```

**Acceptance Criteria - MS-3.4.3:**
```gherkin
Feature: Sync Tidak Mengganggu Trip Aktif

Scenario: Menunda sync saat trip berjalan
  Given sebuah trip sedang "in_progress"
  When auto sync hendak berjalan
  Then sinkronisasi trip aktif ditunda sampai trip selesai
  And trip lama yang sudah selesai tetap boleh disinkronkan
```

> **Catatan Teknis ME3.4:** Memakai `connectivity_plus` untuk mendeteksi perubahan jaringan; hormati toggle `auto_sync_enabled`. Pertimbangkan melewati jaringan sangat lambat. Sinkronisasi berjalan di luar jalur perekaman live untuk menghindari konflik.

---

### ME3.5 - Indikator Status Sinkronisasi

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-3.5.1 | Sebagai **karyawan**, saya ingin **setiap trip menampilkan badge status sinkronisasi** agar **tahu trip mana yang sudah/belum terkirim** | 2 | Medium | 7 |

**Acceptance Criteria - MS-3.5.1:**
```gherkin
Feature: Badge Status Sync

Scenario Outline: Menampilkan status pada item trip
  Given sebuah trip dengan status sync "<status>"
  Then item trip menampilkan badge "<label>"

  Examples:
    | status         | label             |
    | pending        | Menunggu Sync     |
    | syncing        | Sedang Sync       |
    | synced         | Tersinkronisasi   |
    | failed         | Gagal             |
```

> **Catatan Teknis ME3.5:** Status sync diturunkan dari kolom `synced_at` + entri `sync_queue`. Badge memakai warna konsisten design system (ME10).

---

### Cross-Impact Analysis - ME3

| Area Terdampak | Dampak | Data/Acuan |
|----------------|--------|------------|
| ME2 (Perekaman) | Semua trip & speed log ditulis lokal lebih dulu; perekaman tidak bergantung jaringan | tabel lokal `trips`, `speed_logs` |
| ME4 (Riwayat & Statistik) | Riwayat menampilkan gabungan data lokal (belum sync) + data server; statistik bisa berbeda sementara hingga sinkron | `synced_at`, badge status |
| ME5 (Monitoring Supervisor) | Supervisor hanya melihat trip yang **sudah** tersinkron ke server; ada potensi jeda tampil | `GET /api/trips`, `GET /api/dashboard/overview` |
| ME2.7 (Analisis Trip) | `TripAnalysisService` baru berjalan setelah trip tersinkron dan diakhiri di server | `is_suspicious`, `suspicious_reasons` |
| ME9 (Notifikasi) | Hasil sync memunculkan toast sukses/gagal | label status sync |

> **Catatan Teknis ME3 (umum):** Target keandalan sinkronisasi > 98% (selaras KPI backend). Konflik "satu trip aktif" harus dijaga lintas mode (offline/online). Tidak ada koordinat GPS yang ikut disinkronkan - hanya kecepatan + metrik turunan.

---

## EPIC ME4: Riwayat Trip & Statistik (Employee)

### ME4.1 - Daftar Riwayat Perjalanan (My Trips)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-4.1.1 | Sebagai **karyawan**, saya ingin **melihat daftar perjalanan saya** agar **bisa meninjau riwayat berkendara** | 5 | High | 7 |
| MS-4.1.2 | Sebagai **karyawan**, saya ingin **memfilter trip berdasarkan status, rentang tanggal, jenis kendaraan, dan shift** agar **menemukan trip tertentu lebih cepat** | 3 | High | 7 |
| MS-4.1.3 | Sebagai **karyawan**, saya ingin **daftar trip dimuat bertahap (pagination/infinite scroll)** agar **performa tetap baik** | 3 | Medium | 8 |

**Acceptance Criteria - MS-4.1.1 & MS-4.1.2:**
```gherkin
Feature: Daftar Riwayat Perjalanan

Scenario: Menampilkan riwayat trip saya
  Given saya seorang karyawan
  When saya membuka "Riwayat Perjalanan"
  Then saya melihat trip milik saya saja, terbaru di atas
  And tiap item menampilkan tanggal (WIB), durasi, jarak, kecepatan maks, jumlah pelanggaran, status, dan badge sync

Scenario: Memfilter trip
  Given saya di halaman riwayat
  When saya memilih filter Status "Selesai", Kendaraan "Motor", Shift "Shift Pagi"
  And memilih rentang tanggal
  Then daftar hanya menampilkan trip yang cocok dengan filter
  And kombinasi filter dapat direset

Scenario: Riwayat menggabungkan data lokal & server
  Given saya punya trip lokal yang belum tersinkron
  When saya membuka riwayat
  Then trip lokal tetap muncul dengan badge "Menunggu Sync"
```

> **Catatan Teknis ME4.1:** `GET /api/trips` (karyawan hanya melihat miliknya) mendukung filter `status`, rentang tanggal, `vehicle_type`, `shift_type`, pagination default 20/halaman. Daftar menyatukan data server + data lokal yang belum tersinkron.

---

### ME4.2 - Detail Trip & Grafik Kecepatan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-4.2.1 | Sebagai **karyawan**, saya ingin **melihat detail satu trip beserta grafik kecepatan dari waktu ke waktu** agar **memahami pola berkendara saya** | 5 | High | 8 |
| MS-4.2.2 | Sebagai **karyawan**, saya ingin **titik pelanggaran ditandai pada grafik dan garis batas kecepatan ditampilkan** agar **tahu kapan saya melebihi batas** | 3 | Medium | 8 |

**Acceptance Criteria - MS-4.2.1 & MS-4.2.2:**
```gherkin
Feature: Detail Trip

Scenario: Membuka detail trip
  Given saya menekan sebuah trip di riwayat
  Then aplikasi memuat detail via "GET /api/trips/{id}" termasuk speed_logs
  And menampilkan ringkasan: durasi, jarak, kecepatan maks/rata-rata, jumlah pelanggaran, shift, kendaraan, catatan
  And menampilkan grafik kecepatan terhadap waktu

Scenario: Penanda pelanggaran pada grafik
  Given trip memiliki beberapa speed log dengan is_violation = true
  Then titik-titik tersebut ditandai berbeda pada grafik
  And garis referensi batas kecepatan (speed_limit) ditampilkan
```

> **Catatan Teknis ME4.2:** Grafik memakai `fl_chart`. Untuk trip lokal yang belum tersinkron, detail diambil dari DB lokal. Koordinat tidak tersedia (privasi), jadi tidak ada peta rute - hanya grafik kecepatan-waktu.

---

### ME4.3 - Statistik Pribadi

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-4.3.1 | Sebagai **karyawan**, saya ingin **melihat statistik pribadi per periode (minggu/bulan/tahun/kustom)** agar **memantau perkembangan kepatuhan saya** | 5 | High | 8 |
| MS-4.3.2 | Sebagai **karyawan**, saya ingin **ringkasan jumlah trip, total jarak, kecepatan rata-rata/maks, jumlah pelanggaran, serta jumlah trip motor vs mobil** agar **punya gambaran menyeluruh** | 3 | Medium | 8 |
| MS-4.3.3 | Sebagai **karyawan**, saya ingin **grafik tren kecepatan & pelanggaran dari waktu ke waktu** agar **melihat apakah saya membaik** | 3 | Medium | 8 |

**Acceptance Criteria - MS-4.3.1, MS-4.3.2 & MS-4.3.3:**
```gherkin
Feature: Statistik Pribadi

Scenario: Melihat statistik per periode
  Given saya membuka "Statistik"
  When saya memilih periode "Bulan"
  Then aplikasi memanggil "GET /api/statistics/my-stats" dengan parameter periode
  And menampilkan: total trip, total jarak (km), kecepatan rata-rata, kecepatan maks, jumlah pelanggaran, motor_count, mobil_count, dan speed_limit acuan

Scenario: Periode kustom
  Given saya memilih "Kustom"
  When saya memilih tanggal mulai dan akhir
  Then statistik dihitung untuk rentang tersebut

Scenario: Grafik tren
  Then ada grafik kecepatan rata-rata dari waktu ke waktu
  And grafik kecepatan maks dari waktu ke waktu
  And grafik pelanggaran dari waktu ke waktu dengan garis acuan batas kecepatan
```

> **Catatan Teknis ME4.3:** `GET /api/statistics/my-stats` mendukung periode `week|month|year|custom` + rentang tanggal. Label periode dalam Bahasa Indonesia (mis. nama bulan), zona waktu WIB. Statistik mengikuti data server (trip yang sudah tersinkron).

---

## EPIC ME5: Monitoring Supervisor (Superuser)

> Akses: `superuser` dan `admin`. Semua endpoint pada epic ini menolak peran `employee`.

### ME5.1 - Dashboard Monitoring

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-5.1.1 | Sebagai **supervisor**, saya ingin **melihat ringkasan hari ini (total trip, jumlah pelanggaran)** agar **memantau kepatuhan tim secara cepat** | 5 | Critical | 8 |
| MS-5.1.2 | Sebagai **supervisor**, saya ingin **mengubah rentang waktu (hari ini/minggu/bulan) dengan tren naik/turun vs periode sebelumnya** agar **memahami arah perkembangan** | 5 | Critical | 8 |
| MS-5.1.3 | Sebagai **supervisor**, saya ingin **melihat kecepatan rata-rata serta perbandingan rata-rata Mobil vs Motor** agar **menilai pola per jenis kendaraan** | 3 | High | 9 |
| MS-5.1.4 | Sebagai **supervisor**, saya ingin **melihat 5 pelanggar teratas pada periode** agar **fokus pada karyawan berisiko** | 3 | High | 9 |

**Acceptance Criteria - MS-5.1.1 & MS-5.1.2:**
```gherkin
Feature: Dashboard Monitoring

Scenario: Ringkasan dashboard
  Given saya login sebagai supervisor
  When saya membuka Dashboard
  Then aplikasi memanggil "GET /api/dashboard/overview?date_range=today"
  And menampilkan total_trips dan violations_count untuk periode
  And menampilkan tren (% perubahan) dibanding periode sebelumnya

Scenario: Mengubah rentang waktu
  Given saya di Dashboard
  When saya memilih "Minggu" lalu "Bulan"
  Then data dimuat ulang sesuai date_range = week / month
  And kartu metrik dan tren ikut diperbarui
```

**Acceptance Criteria - MS-5.1.3 & MS-5.1.4:**
```gherkin
Feature: Metrik Tambahan Dashboard

Scenario: Rata-rata per kendaraan
  Then ditampilkan average_speed keseluruhan
  And average_speed_mobil dan average_speed_motor

Scenario: Top pelanggar
  Then ditampilkan hingga 5 pelanggar teratas berdasarkan jumlah pelanggaran pada periode
```

> **Catatan Teknis ME5.1:** `GET /api/dashboard/overview?date_range=today|week|month` mengembalikan `today_summary`, tren (`trips_change`, `violations_change`), `active_trips`, `top_violators`, `average_speed`, `average_speed_mobil/motor`, `employee_summary`, `recent_alerts`. Hasil di-cache server ~5 menit per rentang. Mobile menampilkan waktu cache/last-updated.

---

### ME5.2 - Trip Aktif Live & Peringatan Terbaru

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-5.2.1 | Sebagai **supervisor**, saya ingin **melihat daftar trip yang sedang berjalan beserta durasinya** agar **tahu siapa yang sedang di perjalanan** | 5 | High | 9 |
| MS-5.2.2 | Sebagai **supervisor**, saya ingin **melihat peringatan terbaru (trip dengan banyak pelanggaran dalam 1 jam terakhir)** agar **bisa merespons cepat** | 3 | High | 9 |
| MS-5.2.3 | Sebagai **supervisor**, saya ingin **menarik untuk menyegarkan (pull-to-refresh) data dashboard** agar **mendapat data terbaru** | 2 | Medium | 9 |

**Acceptance Criteria - MS-5.2.1 & MS-5.2.2:**
```gherkin
Feature: Trip Aktif & Peringatan

Scenario: Daftar trip aktif
  Given ada beberapa trip berstatus "in_progress"
  When saya membuka Dashboard
  Then daftar "Trip Aktif" menampilkan nama karyawan dan durasi berjalan

Scenario: Peringatan terbaru
  Given ada trip dalam 1 jam terakhir dengan violation_count >= 5
  Then bagian "Peringatan Terbaru" menampilkan maksimal 5 trip tersebut
  And menekan item membuka detail trip terkait
```

> **Catatan Teknis ME5.2:** `active_trips` dan `recent_alerts` (ambang >= 5 pelanggaran dalam 1 jam) berasal dari `dashboard/overview`. Karena backend belum push real-time, mobile memakai pull-to-refresh + polling ringan saat layar dashboard aktif. Push notification real-time diflag sebagai enhancement (lihat ME9 & Roadmap).

---

### ME5.3 - Semua Trip (Browse, Filter, Detail)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-5.3.1 | Sebagai **supervisor**, saya ingin **melihat semua trip seluruh karyawan** agar **bisa mengaudit perjalanan** | 5 | Critical | 9 |
| MS-5.3.2 | Sebagai **supervisor**, saya ingin **memfilter berdasarkan karyawan, hanya pelanggaran, shift, kendaraan, status, dan tanggal** agar **investigasi lebih terarah** | 5 | High | 10 |
| MS-5.3.3 | Sebagai **supervisor**, saya ingin **membuka detail trip karyawan mana pun (termasuk grafik kecepatan)** agar **menelaah perjalanan tertentu** | 3 | High | 10 |
| MS-5.3.4 | Sebagai **supervisor**, saya ingin **melihat penanda "Trip Mencurigakan" beserta alasannya** agar **mendeteksi kemungkinan kecurangan** | 3 | Medium | 10 |

**Acceptance Criteria - MS-5.3.1 & MS-5.3.2:**
```gherkin
Feature: Semua Trip

Scenario: Melihat semua trip
  Given saya supervisor
  When saya membuka "Semua Trip"
  Then aplikasi memanggil "GET /api/trips" (tanpa batasan pemilik) dengan pagination
  And menampilkan trip seluruh karyawan

Scenario: Filter lanjutan
  When saya memfilter user_id tertentu dan mengaktifkan "Hanya Pelanggaran"
  And memilih shift, kendaraan, status, dan rentang tanggal
  Then daftar hanya menampilkan trip yang cocok
```

**Acceptance Criteria - MS-5.3.4:**
```gherkin
Feature: Penanda Trip Mencurigakan

Scenario: Menampilkan flag mencurigakan
  Given sebuah trip memiliki is_suspicious = true
  Then item/detail trip menampilkan badge "Mencurigakan"
  And menampilkan daftar alasan (mis. "Jarak tempuh sangat rendah", "Terlalu banyak trip dalam satu hari")
```

> **Catatan Teknis ME5.3:** `GET /api/trips` untuk supervisor/admin mendukung `user_id`, `violations_only`, filter shift/kendaraan/status/tanggal. Field `is_suspicious` + `suspicious_reasons` di-set server saat trip diakhiri. **Dependency API:** ekspor CSV saat ini hanya rute web (`/superuser/trips/export`); untuk mobile, ekspor diflag sebagai opsional (mis. share via endpoint JSON->file) atau ditunda.

---

### ME5.4 - Peringkat Pelanggaran (Leaderboard)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-5.4.1 | Sebagai **supervisor**, saya ingin **melihat Peringkat karyawan berdasarkan jumlah pelanggaran** agar **mengidentifikasi yang perlu pembinaan** | 5 | High | 10 |
| MS-5.4.2 | Sebagai **supervisor**, saya ingin **melihat metrik per karyawan (jumlah pelanggaran, total trip, tingkat pelanggaran, rata-rata jarak)** agar **penilaian lebih adil** | 3 | Medium | 10 |

**Acceptance Criteria - MS-5.4.1 & MS-5.4.2:**
```gherkin
Feature: Peringkat Pelanggaran

Scenario: Melihat Peringkat
  Given saya supervisor
  When saya membuka "Peringkat"
  Then daftar diurutkan berdasarkan total pelanggaran (terbanyak di atas) untuk rentang default 30 hari terakhir
  And tiap baris menampilkan violation_count, total_trips, violation_rate, dan rata-rata jarak
```

> **Catatan Teknis ME5.4:** Data leaderganking ("Peringkat") berasal dari layanan dashboard backend (rentang default 30 hari). Bersifat internal. **Dependency API:** jika belum ada endpoint JSON khusus leaderboard, diflag agar backend mengekspos `GET /api/dashboard/leaderboard` atau menambahkan ke payload overview.

---

### Cross-Impact Analysis - ME5

| Area Terdampak | Dampak | Data/Acuan |
|----------------|--------|------------|
| ME3 (Sinkronisasi) | Supervisor hanya melihat trip yang sudah tersinkron; trip offline karyawan belum tampil | `synced_at` |
| ME2.7 (Analisis Trip) | Penanda mencurigakan bergantung pada analisis server saat trip diakhiri | `is_suspicious`, `suspicious_reasons` |
| ME6 (Manajemen Karyawan) | Filter per karyawan memakai daftar user yang sama | `GET /api/trips?user_id=` |
| ME9 (Notifikasi) | Peringatan dashboard idealnya juga dikirim sebagai notifikasi (enhancement) | `recent_alerts` |

---

## EPIC ME6: Manajemen Karyawan (Superuser/Admin)

> Akses: `superuser` dan `admin`. Aturan kunci: pengguna **tidak boleh** mengubah atau menonaktifkan akunnya sendiri lewat menu manajemen.

### ME6.1 - Daftar Karyawan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-6.1.1 | Sebagai **supervisor**, saya ingin **melihat daftar karyawan** agar **mengelola akun pengguna** | 5 | High | 10 |
| MS-6.1.2 | Sebagai **supervisor**, saya ingin **mencari berdasarkan nama/email/NPK dan memfilter peran serta status aktif/nonaktif** agar **menemukan akun dengan cepat** | 3 | Medium | 11 |

**Acceptance Criteria - MS-6.1.1 & MS-6.1.2:**
```gherkin
Feature: Daftar Karyawan

Scenario: Menampilkan daftar karyawan
  Given saya supervisor
  When saya membuka "Karyawan"
  Then saya melihat daftar pengguna dengan nama, NPK, email, peran, dan status aktif
  And daftar dipaginasi

Scenario: Cari dan filter
  When saya mengetik kata kunci pencarian
  And memilih filter peran "employee" serta status "Aktif"
  Then daftar menampilkan hasil yang cocok
```

---

### ME6.2 - Tambah Karyawan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-6.2.1 | Sebagai **supervisor**, saya ingin **menambah akun karyawan baru (nama, email, NPK, peran, kata sandi, status)** agar **karyawan bisa mulai memakai aplikasi** | 5 | High | 11 |

**Acceptance Criteria - MS-6.2.1:**
```gherkin
Feature: Tambah Karyawan

Scenario: Membuat akun baru
  Given saya supervisor di halaman "Karyawan"
  When saya menekan "Tambah" dan mengisi nama, email, NPK, peran, kata sandi, dan status aktif
  And menekan "Simpan"
  Then akun baru dibuat
  And muncul di daftar karyawan

Scenario: Validasi input
  When email tidak valid atau sudah dipakai
  Then muncul error yang sesuai
  When kata sandi kurang dari 8 karakter
  Then muncul error "Kata sandi minimal 8 karakter"
```

---

### ME6.3 - Edit Karyawan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-6.3.1 | Sebagai **supervisor**, saya ingin **mengubah data karyawan (kecuali akun saya sendiri)** agar **menjaga data tetap akurat** | 5 | High | 11 |

**Acceptance Criteria - MS-6.3.1:**
```gherkin
Feature: Edit Karyawan

Scenario: Mengubah data karyawan lain
  Given saya supervisor
  When saya memilih karyawan lain dan mengubah datanya
  And menekan "Simpan"
  Then perubahan tersimpan

Scenario: Tidak bisa mengedit akun sendiri dari menu manajemen
  Given saya melihat akun saya sendiri di daftar
  Then opsi edit/nonaktifkan untuk akun saya dinonaktifkan
  And panduan mengarahkan ke menu "Profil" untuk perubahan akun sendiri
```

---

### ME6.4 - Nonaktifkan Karyawan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-6.4.1 | Sebagai **supervisor**, saya ingin **menonaktifkan akun karyawan (soft, bukan hapus)** agar **mencabut akses tanpa kehilangan data historis** | 3 | High | 11 |

**Acceptance Criteria - MS-6.4.1:**
```gherkin
Feature: Nonaktifkan Karyawan

Scenario: Menonaktifkan karyawan
  Given saya supervisor
  When saya menonaktifkan seorang karyawan dan mengonfirmasi
  Then is_active akun tersebut menjadi false
  And karyawan itu tidak bisa login lagi
  And data trip historisnya tetap ada

Scenario: Tidak bisa menonaktifkan diri sendiri
  When saya mencoba menonaktifkan akun saya sendiri
  Then aksi ditolak dengan pesan yang jelas
```

> **Catatan Teknis ME6 (PENTING - Dependency API):** Saat ini operasi CRUD karyawan **hanya tersedia sebagai rute web Inertia** (`GET/POST/PUT/DELETE /superuser/employees...`), **belum ada endpoint `/api`-nya**. Agar ME6 berfungsi di mobile, backend perlu mengekspos endpoint API setara (mis. `GET/POST/PUT/DELETE /api/users` dengan policy `superuser/admin`, soft-deactivate via `is_active`, larangan ubah/nonaktifkan diri sendiri). Ini diflag sebagai **prasyarat backend** untuk epic ini. Jika belum siap, ME6 dapat dijadwalkan ulang ke akhir Phase 1 atau dipindah ke Phase 1.5.

---

## EPIC ME7: Pengaturan & Admin

### ME7.1 - Melihat Pengaturan

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-7.1.1 | Sebagai **karyawan**, saya ingin **aplikasi mengetahui batas kecepatan (speed_limit) yang berlaku** agar **gauge dan deteksi pelanggaran akurat** | 3 | Critical | 11 |
| MS-7.1.2 | Sebagai **supervisor/admin**, saya ingin **melihat seluruh pengaturan aplikasi** agar **paham konfigurasi yang berlaku** | 2 | Medium | 11 |

**Acceptance Criteria - MS-7.1.1:**
```gherkin
Feature: Membaca Pengaturan

Scenario: Mengambil batas kecepatan saat membuka speedometer
  Given saya seorang karyawan
  When aplikasi memuat speedometer
  Then aplikasi memanggil "GET /api/settings"
  And memakai speed_limit, auto_stop_duration, dan speed_log_interval untuk perekaman

Scenario: Pengaturan tersimpan untuk mode offline
  Given saya pernah memuat pengaturan
  When saya offline
  Then aplikasi memakai nilai pengaturan terakhir yang di-cache
```

> **Catatan Teknis ME7.1:** `GET /api/settings` dapat diakses semua role. Nilai di-cache lokal agar perekaman tetap akurat saat offline. Nilai default: `speed_limit=60`, `auto_stop_duration=1800`, `speed_log_interval=5`.

---

### ME7.2 - Mengubah Pengaturan (Superuser/Admin)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-7.2.1 | Sebagai **supervisor/admin**, saya ingin **mengubah batas kecepatan, durasi auto-stop, dan interval log** agar **kebijakan sesuai kebutuhan operasional** | 5 | High | 11 |
| MS-7.2.2 | Sebagai **supervisor/admin**, saya ingin **validasi nilai pengaturan** agar **tidak ada konfigurasi tidak masuk akal** | 3 | Medium | 11 |

**Acceptance Criteria - MS-7.2.1 & MS-7.2.2:**
```gherkin
Feature: Mengubah Pengaturan

Scenario: Memperbarui batas kecepatan
  Given saya supervisor/admin di halaman "Pengaturan"
  When saya mengubah speed_limit menjadi 80
  And menekan "Simpan"
  Then aplikasi memanggil "PUT /api/settings"
  And nilai baru berlaku untuk perekaman berikutnya

Scenario: Validasi rentang nilai
  When speed_limit di luar 1-200
  Then muncul error validasi
  When auto_stop_duration di luar 60-7200 detik
  Then muncul error validasi
  When speed_log_interval di luar 1-60 detik
  Then muncul error validasi

Scenario: Karyawan tidak bisa mengubah pengaturan
  Given saya seorang karyawan
  Then kontrol pengubahan pengaturan tidak tersedia/di-disable
```

> **Catatan Teknis ME7.2:** `PUT /api/settings` dibatasi policy `superuser/admin`. Server hanya mengizinkan kunci: `speed_limit`, `auto_stop_duration`, `speed_log_interval`. Rentang validasi mengikuti backend.

---

### ME7.3 - Preferensi Klien (Toggle Lokal)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-7.3.1 | Sebagai **karyawan**, saya ingin **menyalakan/mematikan peringatan pelanggaran dan sinkronisasi otomatis** agar **sesuai preferensi saya** | 3 | Medium | 11 |
| MS-7.3.2 | Sebagai **pengguna**, saya ingin **memilih tema terang/gelap dan unit kecepatan** agar **kenyamanan penggunaan** | 2 | Low | 11 |

**Acceptance Criteria - MS-7.3.1:**
```gherkin
Feature: Preferensi Klien

Scenario: Toggle peringatan & auto-sync
  Given saya di "Pengaturan"
  When saya mematikan "Peringatan Pelanggaran" (violation_alerts_enabled)
  Then peringatan suara/getar dinonaktifkan pada perekaman berikutnya
  When saya mematikan "Sinkronisasi Otomatis" (auto_sync_enabled)
  Then aplikasi hanya menyinkronkan secara manual
```

> **Catatan Teknis ME7.3:** `violation_alerts_enabled` dan `auto_sync_enabled` bersifat **client-side** (disimpan lokal, mis. SharedPreferences), tidak termasuk kunci yang diperbarui via `PUT /api/settings`. Tema & unit juga preferensi lokal.

---

### ME7.4 - Area Admin

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-7.4.1 | Sebagai **admin**, saya ingin **area admin khusus (placeholder untuk fitur sistem mendatang)** agar **ada tempat untuk audit/log di masa depan** | 3 | Low | 11 |

**Acceptance Criteria - MS-7.4.1:**
```gherkin
Feature: Area Admin

Scenario: Akses area admin
  Given saya login sebagai admin
  Then saya memiliki akses ke area admin
  And area menampilkan placeholder dengan tautan ke Dashboard supervisor
  And menyediakan ruang untuk fitur mendatang (log sistem, audit trail)

Scenario: Non-admin tidak melihat area admin
  Given saya bukan admin
  Then menu area admin tidak ditampilkan
```

> **Catatan Teknis ME7.4:** Dashboard admin di backend masih placeholder. Mobile mengikuti: sediakan kerangka navigasi admin yang aman secara peran, siap diisi fitur Phase 2.

---

## EPIC ME8: Profil & Akun

### ME8.1 - Melihat & Mengubah Profil

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-8.1.1 | Sebagai **pengguna**, saya ingin **melihat profil saya (nama, email, NPK, divisi, departemen, seksi, peran)** agar **memastikan data benar** | 3 | Medium | 11 |
| MS-8.1.2 | Sebagai **pengguna**, saya ingin **mengubah data profil yang diizinkan (mis. nama, email)** agar **data tetap akurat** | 5 | Medium | 12 |

**Acceptance Criteria - MS-8.1.1 & MS-8.1.2:**
```gherkin
Feature: Profil

Scenario: Melihat profil
  Given saya login
  When saya membuka "Profil"
  Then saya melihat nama, email, NPK, divisi, departemen, seksi, dan peran saya

Scenario: Mengubah profil
  Given saya di halaman "Profil"
  When saya mengubah nama/email dan menekan "Simpan"
  Then perubahan tersimpan via endpoint profil
  And muncul konfirmasi "Profil berhasil diperbarui"

Scenario: Validasi email
  When saya memasukkan email tidak valid atau sudah dipakai
  Then muncul error yang sesuai dan perubahan tidak tersimpan
```

> **Catatan Teknis ME8.1:** Field profil mengikuti kolom user: `name`, `npk`, `divisi`, `departement` (ejaan sesuai DB), `section`, `email`, `role`. **Dependency API:** profil saat ini dilayani rute web (`GET/PUT /profile`). Untuk mobile diperlukan endpoint `/api` setara (mis. `GET/PUT /api/profile`) - diflag sebagai prasyarat. Beberapa field (NPK, peran) mungkin read-only bagi pengguna biasa.

---

### ME8.2 - Mengubah Kata Sandi

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-8.2.1 | Sebagai **pengguna**, saya ingin **mengubah kata sandi saya** agar **menjaga keamanan akun** | 5 | High | 12 |

**Acceptance Criteria - MS-8.2.1:**
```gherkin
Feature: Ubah Kata Sandi

Scenario: Mengganti kata sandi
  Given saya di "Ubah Kata Sandi"
  When saya mengisi kata sandi lama, kata sandi baru, dan konfirmasi
  And menekan "Simpan"
  Then kata sandi diperbarui
  And muncul konfirmasi "Kata sandi berhasil diubah"

Scenario: Validasi kata sandi
  When kata sandi lama salah
  Then muncul error "Kata sandi lama tidak cocok"
  When kata sandi baru < 8 karakter atau tidak sama dengan konfirmasi
  Then muncul error yang sesuai
```

> **Catatan Teknis ME8.2:** Saat ini dilayani rute web (`PUT /profile/password`). Diperlukan endpoint `/api` setara untuk mobile - diflag sebagai prasyarat backend.

---

## EPIC ME9: Notifikasi & Peringatan (Native)

### ME9.1 - Notifikasi Lokal

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-9.1.1 | Sebagai **karyawan**, saya ingin **notifikasi saat melebihi batas kecepatan walau aplikasi di background** agar **tetap waspada** | 5 | High | 12 |
| MS-9.1.2 | Sebagai **karyawan**, saya ingin **notifikasi peringatan sebelum trip dihentikan otomatis** agar **bisa membatalkan jika masih berkendara** | 3 | Medium | 12 |
| MS-9.1.3 | Sebagai **karyawan**, saya ingin **notifikasi persisten selama trip berjalan** agar **tahu perekaman aktif** | 2 | Medium | 12 |

**Acceptance Criteria - MS-9.1.1 & MS-9.1.2:**
```gherkin
Feature: Notifikasi Lokal

Scenario: Notifikasi pelanggaran di background
  Given trip berjalan dan aplikasi di background
  And violation_alerts_enabled = true
  When kecepatan melebihi batas
  Then muncul notifikasi lokal "Anda melebihi batas kecepatan (xx km/h)"
  And menghormati cooldown agar tidak spam

Scenario: Notifikasi peringatan auto-stop
  Given trip akan auto-stop dalam 5 menit karena inaktivitas
  Then muncul notifikasi "Perjalanan akan dihentikan otomatis karena tidak ada pergerakan"
```

> **Catatan Teknis ME9.1:** Memakai `flutter_local_notifications` dengan channel terpisah (pelanggaran, status trip). Notifikasi persisten trip terkait foreground service di ME2.5.

---

### ME9.2 - Izin & Pengaturan Notifikasi

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-9.2.1 | Sebagai **pengguna**, saya ingin **dimintai izin notifikasi pada saat yang relevan** agar **paham manfaatnya** | 3 | Medium | 12 |
| MS-9.2.2 | Sebagai **pengguna**, saya ingin **mengatur jenis notifikasi yang aktif** agar **tidak terganggu** | 3 | Low | 12 |

**Acceptance Criteria - MS-9.2.1:**
```gherkin
Feature: Izin Notifikasi

Scenario: Meminta izin notifikasi (Android 13+)
  Given perangkat Android 13+ dan izin notifikasi belum diberikan
  When fitur notifikasi pertama kali dibutuhkan
  Then aplikasi meminta izin POST_NOTIFICATIONS
  And jika ditolak, peringatan visual/getar tetap berfungsi di dalam aplikasi
```

> **Catatan Teknis ME9.2:** Android 13+ memerlukan izin `POST_NOTIFICATIONS`. Jika izin ditolak, fallback ke peringatan in-app (gauge merah + getar saat foreground).

---

### ME9.3 - Notifikasi In-App (Toast/Snackbar)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-9.3.1 | Sebagai **pengguna**, saya ingin **umpan balik in-app untuk sinkronisasi, error, dan aksi sukses** agar **selalu paham status sistem** | 2 | Medium | 12 |

**Acceptance Criteria - MS-9.3.1:**
```gherkin
Feature: Notifikasi In-App

Scenario: Toast hasil sinkronisasi
  When sinkronisasi selesai
  Then muncul toast "Sinkronisasi berhasil!" atau pesan error yang jelas bila gagal
```

> **Catatan Teknis ME9.3:** Toast/snackbar konsisten dengan design system (ME10). Untuk error jaringan gunakan bahasa yang ramah dan actionable.

---

### ME9.4 - Push Notifications (Future)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-9.4.1 | Sebagai **supervisor**, saya ingin **notifikasi push real-time saat ada pelanggaran serius** agar **bisa merespons segera** | 3 | Low | (Phase 2) |

**Acceptance Criteria - MS-9.4.1:**
```gherkin
Feature: Push Notifications (Roadmap)

Scenario: Push pelanggaran ke supervisor
  Given backend mendukung push (mis. FCM) - BELUM tersedia
  When seorang karyawan memicu peringatan serius (>= ambang)
  Then supervisor menerima notifikasi push
```

> **Catatan Teknis ME9.4:** Push real-time **belum didukung backend** (tidak ada FCM/endpoint device token). Diflag sebagai **Phase 2**. Di Phase 1, monitoring supervisor mengandalkan pull-to-refresh + `recent_alerts` (ME5.2).

---

## EPIC ME10: Fondasi Aplikasi & Design System Modern

> Epic fondasi yang dikerjakan paling awal dan berjalan paralel dengan epic lain (Sprint 1-3). Menjadi prasyarat teknis bagi seluruh fitur.

### ME10.1 - Design System Modern

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-10.1.1 | Sebagai **developer**, saya ingin **design tokens (warna, tipografi, spacing, radius) dan tema Material 3** agar **UI konsisten dan modern** | 5 | Critical | 1 |
| MS-10.1.2 | Sebagai **pengguna**, saya ingin **dukungan mode terang & gelap** agar **nyaman di berbagai kondisi cahaya (mis. malam hari saat shift malam)** | 3 | High | 1 |
| MS-10.1.3 | Sebagai **developer**, saya ingin **pustaka komponen reusable (kartu statistik, badge status, gauge, tombol, empty/error state)** agar **pengembangan cepat dan seragam** | 5 | High | 2 |

**Acceptance Criteria - MS-10.1.1, MS-10.1.2 & MS-10.1.3:**
```gherkin
Feature: Design System

Scenario: Tema konsisten di seluruh aplikasi
  Given design tokens didefinisikan terpusat
  Then seluruh layar memakai warna, tipografi, dan spacing dari tokens

Scenario: Mode gelap
  Given perangkat dalam mode gelap (atau pengguna memilih gelap)
  Then aplikasi menampilkan tema gelap dengan kontras memadai

Scenario: Komponen reusable
  Then tersedia komponen: SpeedGauge, StatCard, SyncBadge, PrimaryButton, EmptyState, ErrorState, LoadingState
```

> **Catatan Teknis ME10.1:** Material 3, `ColorScheme.fromSeed`. Warna tema mengacu identitas SafeTrack (mis. aksen cyan `#06b6d4` seperti PWA). Komponen didokumentasikan agar mudah dipakai ulang.

---

### ME10.2 - Navigasi & Shell Aplikasi

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-10.2.1 | Sebagai **developer**, saya ingin **routing terpusat (go_router) dengan guard berdasarkan peran & status auth** agar **navigasi aman dan terprediksi** | 5 | Critical | 2 |
| MS-10.2.2 | Sebagai **pengguna**, saya ingin **navigasi (bottom navigation/drawer) yang berbeda sesuai peran** agar **hanya melihat menu yang relevan** | 5 | High | 2 |
| MS-10.2.3 | Sebagai **pengguna**, saya ingin **splash screen yang memeriksa sesi** agar **transisi masuk aplikasi mulus** | 2 | Medium | 1 |

**Acceptance Criteria - MS-10.2.1 & MS-10.2.2:**
```gherkin
Feature: Navigasi & Guard

Scenario: Guard auth & peran
  Given saya belum login
  When saya mencoba membuka rute terproteksi
  Then saya dialihkan ke login
  Given saya login dengan peran tertentu
  Then menu navigasi hanya menampilkan item yang diizinkan untuk peran itu

Scenario: Shell per peran
  Given saya karyawan
  Then bottom navigation menampilkan: Speedometer, Riwayat, Statistik, Profil
  Given saya supervisor/admin
  Then navigasi menampilkan: Dashboard, Semua Trip, Peringkat, Karyawan, Pengaturan, Profil
```

> **Catatan Teknis ME10.2:** `go_router` dengan `redirect` membaca `AuthProvider`. Shell berbeda per peran (ShellRoute). Mendukung deep link aman (tetap melewati guard).

---

### ME10.3 - Konfigurasi API & Environment

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-10.3.1 | Sebagai **developer**, saya ingin **lapisan API terpusat (dio) dengan base URL per environment, interceptor token, dan penanganan error seragam** agar **integrasi backend rapi** | 5 | Critical | 1 |
| MS-10.3.2 | Sebagai **developer**, saya ingin **konfigurasi environment (dev/staging/prod) untuk base URL** agar **mudah berpindah server** | 3 | Medium | 1 |

**Acceptance Criteria - MS-10.3.1:**
```gherkin
Feature: Lapisan API

Scenario: Interceptor token & error
  Given lapisan API terpusat
  Then setiap request menyertakan Authorization Bearer bila ada token
  And error dipetakan ke pesan ramah (401 -> sesi berakhir, 422 -> validasi, 5xx -> server, timeout -> jaringan)

Scenario: Base URL per environment
  Then base URL diambil dari konfigurasi environment, bukan hardcode tersebar
```

> **Catatan Teknis ME10.3:** Semua endpoint memakai prefix `/api`. Definisikan model request/response (DTO) untuk auth, trips, speed-logs, statistics, dashboard, settings. Pertimbangkan retry ringan untuk GET idempotent.

---

### ME10.4 - Setup Android (Identitas & Izin)

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-10.4.1 | Sebagai **developer**, saya ingin **mengubah nama aplikasi menjadi "SafeTrack", application id yang benar, dan ikon** agar **aplikasi siap rilis** | 3 | High | 1 |
| MS-10.4.2 | Sebagai **developer**, saya ingin **mendeklarasikan izin yang dibutuhkan (INTERNET, lokasi, lokasi background, foreground service, notifikasi)** agar **fitur inti berfungsi** | 3 | Critical | 1 |

**Acceptance Criteria - MS-10.4.1 & MS-10.4.2:**
```gherkin
Feature: Setup Android

Scenario: Identitas aplikasi
  Then android:label = "SafeTrack"
  And applicationId/namespace diganti dari "com.example.flutter_application_1" menjadi id final (mis. "id.safetrack.mobile")

Scenario: Izin dideklarasikan
  Then AndroidManifest mendeklarasikan: INTERNET, ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION, ACCESS_BACKGROUND_LOCATION, FOREGROUND_SERVICE, FOREGROUND_SERVICE_LOCATION, POST_NOTIFICATIONS
```

> **Catatan Teknis ME10.4:** Lihat `android/app/src/main/AndroidManifest.xml` dan `android/app/build.gradle.kts`. `minSdk` mengikuti `flutter.minSdkVersion` (>=21, cukup untuk geolocator); periksa kebutuhan minimal untuk foreground service & background location. iOS menyusul (basis kode sama).

---

### ME10.5 - Arsitektur State, Konektivitas & Penanganan Error

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-10.5.1 | Sebagai **developer**, saya ingin **arsitektur state management yang jelas (provider/service/repository)** agar **kode mudah diuji & dipelihara** | 3 | High | 2 |
| MS-10.5.2 | Sebagai **pengguna**, saya ingin **indikator status koneksi (online/offline) di seluruh aplikasi** agar **paham mode operasi saat ini** | 3 | Medium | 3 |
| MS-10.5.3 | Sebagai **pengguna**, saya ingin **state loading/empty/error yang konsisten di setiap layar data** agar **pengalaman seragam** | 2 | Medium | 3 |

**Acceptance Criteria - MS-10.5.2 & MS-10.5.3:**
```gherkin
Feature: Konektivitas & State UI

Scenario: Indikator offline
  Given perangkat kehilangan koneksi
  Then banner/ikon "Offline" muncul
  And aksi yang butuh jaringan memberi umpan balik yang sesuai

Scenario: State data konsisten
  Given sebuah layar memuat data
  Then menampilkan loading saat memuat, empty state saat kosong, dan error state dengan tombol "Coba Lagi" saat gagal
```

> **Catatan Teknis ME10.5:** Pola repository memisahkan sumber data lokal (DB) dan remote (API) - penting untuk offline-first (ME3). `connectivity_plus` untuk status koneksi global.

---

## EPIC ME11: Non-Functional & Hardening

### ME11.1 - Optimasi GPS & Baterai

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-11.1.1 | Sebagai **karyawan**, saya ingin **perekaman GPS hemat baterai** agar **HP tidak boros saat perjalanan panjang** | 5 | High | 12 |
| MS-11.1.2 | Sebagai **karyawan**, saya ingin **GPS & foreground service berhenti otomatis saat tidak ada trip** agar **tidak ada konsumsi daya tersembunyi** | 3 | High | 13 |

**Acceptance Criteria - MS-11.1.1 & MS-11.1.2:**
```gherkin
Feature: Efisiensi Baterai

Scenario: GPS aktif hanya saat dibutuhkan
  Given tidak ada trip berjalan
  Then stream lokasi dan foreground service tidak aktif
  Given trip dimulai
  Then GPS aktif dengan setelan akurasi/jeda yang seimbang

Scenario: Berhenti otomatis setelah trip
  Given trip diakhiri atau auto-stopped
  Then foreground service dihentikan dan resource lokasi dilepas
```

> **Catatan Teknis ME11.1:** Setel `LocationSettings` (akurasi & distanceFilter) seimbang. Hentikan listener dengan benar. Uji konsumsi baterai pada trip 30-60 menit.

---

### ME11.2 - Keamanan & Privasi

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-11.2.1 | Sebagai **pengguna**, saya ingin **token & data sensitif disimpan aman** agar **akun saya terlindungi** | 3 | Critical | 13 |
| MS-11.2.2 | Sebagai **pemilik sistem**, saya ingin **batasan akses berbasis peran ditegakkan di UI dan dependensi pada penegakan server** agar **tidak ada kebocoran data lintas peran** | 5 | Critical | 13 |
| MS-11.2.3 | Sebagai **pemilik sistem**, saya ingin **memastikan koordinat GPS tidak pernah dikirim/disimpan** agar **prinsip privasi terjaga** | 2 | Critical | 13 |

**Acceptance Criteria - MS-11.2.x:**
```gherkin
Feature: Keamanan & Privasi

Scenario: Penyimpanan aman
  Then token disimpan via flutter_secure_storage (Keystore Android)
  And tidak ada kredensial yang ditulis ke log

Scenario: Penegakan peran
  Given seorang karyawan
  Then UI tidak menampilkan menu/aksi supervisor/admin
  And request ke endpoint terbatas tetap ditolak server (defense in depth)

Scenario: Privasi koordinat
  When trip direkam dan disinkronkan
  Then payload hanya berisi kecepatan + metrik turunan
  And tidak ada latitude/longitude yang dikirim atau disimpan
```

> **Catatan Teknis ME11.2:** RBAC di UI hanyalah lapisan UX; otoritas tetap di server (policy `TripPolicy`, `UserPolicy`, `SettingPolicy`). Audit kode untuk memastikan tidak ada koordinat yang ikut terkirim.

---

### ME11.3 - Performa & Stabilitas

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-11.3.1 | Sebagai **pengguna**, saya ingin **aplikasi mulus (gauge update tanpa lag, daftar besar tetap responsif)** agar **nyaman dipakai** | 5 | High | 13 |
| MS-11.3.2 | Sebagai **pengguna**, saya ingin **aplikasi stabil tanpa crash pada skenario offline/online** agar **bisa diandalkan** | 3 | High | 14 |

**Acceptance Criteria - MS-11.3.x:**
```gherkin
Feature: Performa & Stabilitas

Scenario: UI responsif
  Then update gauge tidak menyebabkan jank (target 60 fps pada perangkat menengah)
  And daftar trip besar memakai pagination/virtualisasi

Scenario: Stabil saat transisi jaringan
  Given perpindahan online <-> offline berulang selama trip
  Then aplikasi tidak crash dan data tetap konsisten
```

---

### ME11.4 - Testing & QA

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-11.4.1 | Sebagai **developer**, saya ingin **unit & widget test untuk logika inti (perhitungan kecepatan/jarak, deteksi pelanggaran, sync queue)** agar **regresi cepat terdeteksi** | 5 | High | 14 |
| MS-11.4.2 | Sebagai **QA**, saya ingin **uji integrasi alur kritis (login, rekam trip offline lalu sync, monitoring)** agar **kualitas terjaga** | 3 | High | 14 |

**Acceptance Criteria - MS-11.4.x:**
```gherkin
Feature: Testing

Scenario: Cakupan logika inti
  Then ada test untuk konversi & smoothing kecepatan, perhitungan jarak, penentuan pelanggaran, dan antrian sinkronisasi

Scenario: Uji alur end-to-end kritis
  Then alur "login -> mulai trip offline -> rekam -> akhiri -> sync -> tampil di supervisor" diuji
```

---

### ME11.5 - UAT & Rilis

| ID | User Story | Story Points | Priority | Sprint |
|----|------------|--------------|----------|--------|
| MS-11.5.1 | Sebagai **product owner**, saya ingin **UAT terstruktur per peran** agar **fitur sesuai kebutuhan sebelum rilis** | 3 | High | 14 |
| MS-11.5.2 | Sebagai **developer**, saya ingin **konfigurasi signing rilis dan build APK/AAB** agar **aplikasi bisa didistribusikan** | 3 | High | 14 |

**Acceptance Criteria - MS-11.5.x:**
```gherkin
Feature: UAT & Rilis

Scenario: UAT per peran
  Then karyawan, supervisor, dan admin menelusuri seluruh alur masing-masing
  And bug Critical/High diselesaikan sebelum rilis

Scenario: Build rilis
  Given signing config rilis sudah disiapkan (bukan debug key)
  When menjalankan build rilis
  Then menghasilkan APK/AAB yang dapat diinstal/diunggah
```

> **Catatan Teknis ME11.5:** Ganti signing debug pada `android/app/build.gradle.kts` dengan signing rilis. iOS membutuhkan macOS + Xcode untuk build/sign (basis kode Dart tetap sama, dijadwalkan terpisah).

---

## Sprint Planning Overview

> Fondasi (ME10) dikerjakan paling awal dan paralel. Backend perlu menyiapkan endpoint `/api` yang masih kurang (CRUD karyawan, profil, password, logout JSON, leaderboard) sebelum sprint terkait dimulai.

### Sprint 1-2: Fondasi & Autentikasi (ME10 + ME1)
```
Sprint 1 (Minggu 1):
├── MS-10.1.1: Design tokens + tema Material 3
├── MS-10.1.2: Mode terang/gelap
├── MS-10.2.3: Splash + cek sesi
├── MS-10.3.1: Lapisan API (dio) + interceptor token
├── MS-10.3.2: Konfigurasi environment base URL
├── MS-10.4.1: Identitas Android (nama/app id/ikon)
├── MS-10.4.2: Deklarasi izin Android
├── MS-1.1.1: Login NPK/email
└── MS-1.2.2: Penyimpanan token aman

Sprint 2 (Minggu 2):
├── MS-10.1.3: Komponen reusable
├── MS-10.2.1: go_router + guard peran/auth
├── MS-10.2.2: Navigasi per peran (shell)
├── MS-10.5.1: Arsitektur state (provider/repository)
├── MS-1.1.2 / MS-1.1.3 / MS-1.1.4: Error login, akun nonaktif, validasi
├── MS-1.2.1 / MS-1.2.3 / MS-1.2.4: Auto-login, handle 401, logout
├── MS-1.3.1 / MS-1.3.2 / MS-1.3.3: Routing per peran + guard
└── MS-1.4.1 / MS-1.4.2: Onboarding izin
```

### Sprint 2-5: Speedometer & Perekaman Trip (ME2)
```
Sprint 3 (Minggu 3):
├── MS-2.1.1: Speedometer real-time (gauge)
├── MS-2.1.2: Zona warna gauge
├── MS-2.1.3: Indikator kualitas GPS
├── MS-2.1.4: Toggle unit km/h - mph
├── MS-2.2.1 / MS-2.2.2: Mulai trip + shift/kendaraan
├── MS-2.2.3 / MS-2.2.4: Catatan + aturan satu trip aktif
├── MS-10.5.2: Indikator konektivitas
└── MS-10.5.3: State loading/empty/error

Sprint 4 (Minggu 4):
├── MS-2.3.1: Logging kecepatan berkala
├── MS-2.3.2: Statistik live (maks/rata/jarak/durasi)
├── MS-2.4.1: Peringatan pelanggaran (suara/getar/visual)
├── MS-2.4.2: Cooldown peringatan
└── MS-2.4.3: Toggle peringatan

Sprint 5 (Minggu 5):
├── MS-2.5.1: Tracking background / layar mati (foreground service)
├── MS-2.5.2: Notifikasi persisten trip
├── MS-2.6.1: Auto-stop inaktivitas
├── MS-2.6.2: Peringatan sebelum auto-stop
├── MS-2.7.1: Akhiri trip + statistik final
├── MS-2.7.2: Ringkasan trip
└── MS-3.1.1: DB lokal (mulai, prasyarat offline)
```

### Sprint 5-7: Offline-First & Sinkronisasi (ME3)
```
Sprint 6 (Minggu 6):
├── MS-3.1.2: Persistensi data lokal lintas restart
├── MS-3.2.1: Perekaman offline penuh
├── MS-3.2.2: Pseudo-id -> id server
├── MS-3.3.1: Tampilan antrian sinkronisasi
└── MS-3.3.2: Sinkron manual (Sinkronkan Sekarang)

Sprint 7 (Minggu 7):
├── MS-3.3.3: Pengiriman speed log batch
├── MS-3.4.1: Auto background sync saat online kembali
├── MS-3.4.2: Retry + backoff
├── MS-3.4.3: Skip sync saat trip aktif
├── MS-3.5.1: Badge status sync
└── MS-4.1.1: Daftar Riwayat Perjalanan (mulai ME4)
```

### Sprint 7-8: Riwayat & Statistik Karyawan (ME4)
```
Sprint 8 (Minggu 8):
├── MS-4.1.2: Filter riwayat (status/tanggal/kendaraan/shift)
├── MS-4.1.3: Pagination/infinite scroll
├── MS-4.2.1: Detail trip + grafik kecepatan
├── MS-4.2.2: Penanda pelanggaran + garis batas
├── MS-4.3.1: Statistik per periode
├── MS-4.3.2: Ringkasan statistik (motor/mobil dll)
├── MS-4.3.3: Grafik tren
├── MS-5.1.1: Ringkasan dashboard (mulai ME5)
└── MS-5.1.2: Rentang waktu + tren
```

### Sprint 8-10: Monitoring Supervisor (ME5)
```
Sprint 9 (Minggu 9):
├── MS-5.1.3: Rata-rata per kendaraan
├── MS-5.1.4: Top pelanggar
├── MS-5.2.1: Trip aktif live
├── MS-5.2.2: Peringatan terbaru
├── MS-5.2.3: Pull-to-refresh
└── MS-5.3.1: Semua trip

Sprint 10 (Minggu 10):
├── MS-5.3.2: Filter lanjutan semua trip
├── MS-5.3.3: Detail trip karyawan mana pun
├── MS-5.3.4: Penanda trip mencurigakan
├── MS-5.4.1: Peringkat pelanggaran
├── MS-5.4.2: Metrik per karyawan
└── MS-6.1.1: Daftar karyawan (mulai ME6)
```

### Sprint 10-11: Manajemen Karyawan & Pengaturan (ME6 + ME7)
```
Sprint 11 (Minggu 11):
├── MS-6.1.2: Cari & filter karyawan
├── MS-6.2.1: Tambah karyawan
├── MS-6.3.1: Edit karyawan (bukan diri sendiri)
├── MS-6.4.1: Nonaktifkan karyawan
├── MS-7.1.1 / MS-7.1.2: Baca pengaturan (speed_limit dll)
├── MS-7.2.1 / MS-7.2.2: Ubah pengaturan + validasi
├── MS-7.3.1 / MS-7.3.2: Preferensi klien (toggle, tema, unit)
├── MS-7.4.1: Area admin (placeholder)
└── MS-8.1.1: Lihat profil (mulai ME8)
```

### Sprint 11-12: Profil & Notifikasi (ME8 + ME9)
```
Sprint 12 (Minggu 12):
├── MS-8.1.2: Ubah profil
├── MS-8.2.1: Ubah kata sandi
├── MS-9.1.1: Notifikasi pelanggaran (background)
├── MS-9.1.2: Notifikasi peringatan auto-stop
├── MS-9.1.3: Notifikasi persisten trip
├── MS-9.2.1 / MS-9.2.2: Izin & pengaturan notifikasi
├── MS-9.3.1: Notifikasi in-app (toast)
└── MS-11.1.1: Optimasi GPS hemat baterai (mulai ME11)
```

### Sprint 13-14: Hardening, Testing, UAT & Rilis (ME11)
```
Sprint 13 (Minggu 13):
├── MS-11.1.2: Stop GPS/service otomatis saat idle
├── MS-11.2.1: Penyimpanan aman
├── MS-11.2.2: Penegakan RBAC di UI
├── MS-11.2.3: Audit privasi koordinat
└── MS-11.3.1: Optimasi performa UI

Sprint 14 (Minggu 14):
├── MS-11.3.2: Stabilitas transisi jaringan
├── MS-11.4.1: Unit & widget test logika inti
├── MS-11.4.2: Uji integrasi alur kritis
├── MS-11.5.1: UAT per peran
├── MS-11.5.2: Signing rilis + build APK/AAB
├── Perbaikan bug Critical & High
└── Audit keamanan akhir & deployment
```

> **Catatan Penjadwalan:** MS-9.4.1 (push notifications) dikeluarkan dari Phase 1 (Phase 2). ME6 dan sebagian ME8 bergantung pada penambahan endpoint API backend; jika belum siap, geser ke akhir Phase 1 atau Phase 1.5 tanpa menghambat alur inti (ME1-ME5).

---

## Ringkasan Dependency API Backend

Endpoint berikut sudah tersedia dan menjadi kontrak utama aplikasi mobile:

| Endpoint | Kegunaan | Status |
|----------|----------|--------|
| `POST /api/auth/login` | Login NPK/email -> token | Tersedia |
| `GET /api/auth/me` | Verifikasi sesi / data user | Tersedia |
| `POST /api/auth/logout` | Logout | Tersedia (respons redirect web) |
| `GET /api/trips` | Daftar trip (own / semua untuk supervisor) | Tersedia |
| `POST /api/trips` | Mulai trip (+shift/kendaraan/catatan) | Tersedia |
| `GET /api/trips/{id}` | Detail trip + speed_logs | Tersedia |
| `PUT /api/trips/{id}` | Akhiri trip | Tersedia |
| `POST /api/trips/{id}/speed-logs` | Sync speed log massal | Tersedia |
| `GET /api/statistics/my-stats` | Statistik pribadi | Tersedia |
| `GET /api/dashboard/overview` | Dashboard supervisor | Tersedia |
| `GET /api/settings` | Baca pengaturan | Tersedia |
| `PUT /api/settings` | Ubah pengaturan (superuser/admin) | Tersedia |

Endpoint berikut **perlu ditambahkan/disesuaikan** backend agar paritas mobile penuh tercapai:

| Kebutuhan Mobile | Endpoint yang Diharapkan | Catatan |
|------------------|--------------------------|---------|
| CRUD karyawan (ME6) | `GET/POST/PUT/DELETE /api/users` | Saat ini hanya rute web `/superuser/employees` |
| Profil (ME8.1) | `GET/PUT /api/profile` | Saat ini rute web `/profile` |
| Ubah kata sandi (ME8.2) | `PUT /api/profile/password` | Saat ini rute web `/profile/password` |
| Logout JSON (ME1.2) | Respons JSON 200 pada `POST /api/auth/logout` | Saat ini redirect web |
| Leaderboard (ME5.4) | `GET /api/dashboard/leaderboard` | Atau sertakan pada payload overview |
| Push (ME9.4, Phase 2) | Registrasi device token + FCM | Belum ada |

---

## Definition of Done (DoD)

Setiap user story dianggap **DONE** jika:

- [ ] Code sudah di-review oleh minimal 1 developer lain
- [ ] Mengikuti design system & konvensi proyek (lint Flutter bersih)
- [ ] Unit/widget test ditulis untuk logika non-trivial dan lulus
- [ ] Acceptance criteria (Gherkin) terpenuhi semua
- [ ] Berfungsi pada skenario online **dan** offline (untuk fitur terkait)
- [ ] RBAC terverifikasi (peran tidak bisa mengakses fitur di luar haknya)
- [ ] Tidak ada koordinat GPS yang dikirim/disimpan (untuk fitur perekaman)
- [ ] Tidak ada bug Critical/High dari QA
- [ ] Diuji pada minimal 1 perangkat Android fisik
- [ ] Teks UI dalam Bahasa Indonesia & waktu dalam WIB
- [ ] Product Owner approved

---

## Success Metrics - Phase 1

| Metric | Target | Measurement |
|--------|--------|-------------|
| Keandalan perekaman trip | > 99% | Trip yang dimulai berhasil terekam lengkap (termasuk offline) |
| Keberhasilan sinkronisasi | > 98% | Trip/speed log dalam antrian yang berhasil tersinkron |
| Akurasi kecepatan | Selisih < 5% | Dibandingkan GPS referensi pada uji lapangan |
| Crash-free sessions | > 99.5% | Crash reporting tools |
| Konsumsi baterai | < 8%/jam | Saat trip aktif dengan tracking background |
| Cold start | < 3 detik | Waktu buka aplikasi sampai layar utama |
| Adopsi fitur inti | > 80% | Karyawan aktif memakai speedometer/perekaman |
| Penurunan pelanggaran kecepatan | 20% dalam 3 bulan | Dibanding baseline (selaras KPI sistem) |

---

## Risk Register

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Perekaman background dibunuh OEM (Xiaomi/Oppo/dll battery killer) | Critical | High | Foreground service + notifikasi persisten, panduan whitelist baterai, deteksi & resume trip dari DB lokal |
| Akurasi GPS buruk menghasilkan kecepatan salah | High | Medium | Smoothing (EMA), abaikan akurasi > 25 m, fallback haversine, indikator sinyal |
| Kehilangan data trip offline sebelum sync | Critical | Medium | Tulis ke DB lokal seketika, sync queue persisten, retry backoff, target keandalan > 98% |
| Konflik "satu trip aktif" antara mode offline & online | High | Medium | Penegakan aturan lokal + validasi server (422), pemetaan pseudo-id yang idempoten |
| Endpoint API untuk ME6/ME8 belum tersedia | High | Medium | Flag prasyarat backend lebih awal, jadwalkan ulang ke akhir Phase 1/Phase 1.5 bila perlu |
| Boros baterai menurunkan adopsi | High | Medium | Setelan lokasi seimbang, hentikan service saat idle, uji konsumsi pada trip panjang |
| Kebocoran data lintas peran | High | Low | RBAC di UI + penegakan policy server (defense in depth), penetration test |
| Tidak sengaja mengirim koordinat GPS | Medium | Low | Audit payload, test khusus privasi pada DoD |
| Distribusi iOS tertunda (butuh Mac) | Low | Medium | Fokus Android dulu; basis kode siap iOS, gunakan cloud-Mac CI saat siap |

---

## Roadmap Pasca Phase 1 (Ringkas)

- **Phase 2:** Push notifications real-time (FCM) untuk supervisor, ekspor laporan dari mobile, gamifikasi (badge/streak), multi-bahasa (ID/EN), build & rilis iOS.
- **Pertimbangan lanjut:** geofencing (auto-start saat keluar area) dan pemetaan rute - keduanya mengubah prinsip privasi "tanpa koordinat", perlu keputusan produk eksplisit sebelum diadopsi.

---

*Document Version: 1.0*  
*Produk: SafeTrack Mobile (Flutter)*  
*Backend: trip-monitor (Laravel + Sanctum)*  
*Dibuat: Juni 2026*  
*Zona Waktu: Asia/Jakarta (WIB)*

