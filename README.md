# SafeTrack Mobile

Aplikasi mobile **Flutter** untuk **SafeTrack - Speed Monitoring System**: speedometer real-time dan perekam perjalanan (trip) berbasis GPS untuk karyawan, dengan pemantauan kepatuhan kecepatan oleh supervisor dan admin.

SafeTrack Mobile adalah **klien native** untuk backend `trip-monitor` (Laravel + Sanctum REST API). Karyawan merekam perjalanan berangkat/pulang kerja, aplikasi memantau kecepatan terhadap batas yang ditentukan, dan data disinkronkan ke server untuk keperluan monitoring keselamatan.

> Catatan privasi: aplikasi hanya merekam **metrik kecepatan + jarak turunan**. **Koordinat GPS tidak pernah dikirim atau disimpan** ke server.

> Status: tahap awal/scaffolding. Spesifikasi fitur lengkap (Epic, user story, acceptance criteria) ada di [`mobile-phase-1-core-mvp.md`](mobile-phase-1-core-mvp.md).

---

## Fitur Utama (Phase 1)

- **Autentikasi & peran** — login via NPK atau email (Sanctum token); tiga peran: `employee`, `superuser` (supervisor), `admin`.
- **Speedometer real-time** — gauge kecepatan (km/h) dengan zona warna terhadap batas kecepatan.
- **Perekaman trip** — mulai/akhiri perjalanan dengan pilihan shift (Non Shift / Pagi / Malam) dan kendaraan (Mobil / Motor).
- **Offline-first** — trip tetap terekam tanpa sinyal (GPS tidak butuh internet) lalu disinkronkan otomatis saat online.
- **Tracking background** — perekaman tetap berjalan saat layar mati melalui foreground service.
- **Peringatan pelanggaran** — notifikasi suara/getar/visual saat melebihi batas kecepatan.
- **Riwayat & statistik** — daftar trip, detail + grafik kecepatan, statistik pribadi per periode.
- **Monitoring supervisor** — dashboard, semua trip, peringkat pelanggaran, dan manajemen karyawan.

---

## Tech Stack

- **Flutter** (channel `stable`), **Dart** `>= 3.12`
- **Backend**: Laravel + Sanctum (`trip-monitor`), REST API dengan prefix `/api`
- **Target**: Android (utama), iOS-ready dari basis kode yang sama
- Rekomendasi paket (ditambahkan seiring implementasi): `dio`, `go_router`, `provider`/`riverpod`, `geolocator`, `permission_handler`, `flutter_secure_storage`, `drift`/`sqflite`, `flutter_foreground_task`, `flutter_local_notifications`, `connectivity_plus`, `fl_chart`, `intl`

---

## Prasyarat (Prerequisites)

Sebelum setup di environment baru, pastikan tersedia:

| Kebutuhan | Versi / Catatan |
|-----------|-----------------|
| Flutter SDK | channel `stable`, kompatibel Dart `>= 3.12` (`flutter --version`) |
| Android Studio | versi terbaru (termasuk Android SDK & Platform Tools) |
| JDK | **Java 17** (proyek Android dikonfigurasi `sourceCompatibility`/`jvmTarget` = 17) |
| Android device/emulator | Android dengan layanan lokasi (GPS) aktif untuk uji speedometer |
| Git | untuk meng-clone repositori |
| (Opsional) macOS + Xcode | hanya jika ingin build/rilis versi iOS |

Verifikasi kesiapan toolchain:

```bash
flutter doctor
```

Selesaikan semua item yang ditandai bermasalah (terutama Android toolchain & lisensi) sebelum lanjut.

---

## Setup di Environment Baru

### 1. Clone repositori

```bash
git clone <url-repositori-ini>
cd flutter_application_1
```

### 2. Ambil dependensi

```bash
flutter pub get
```

### 3. Konfigurasi alamat backend (API)

Aplikasi membutuhkan base URL backend `trip-monitor` (Laravel). Sediakan lewat `--dart-define` saat run/build (tanpa hardcode di kode):

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api
```

Catatan alamat backend:

- **Emulator Android** mengakses host (laptop) melalui **`10.0.2.2`**, bukan `localhost`.
- **Perangkat fisik** harus memakai **IP LAN laptop** (mis. `http://192.168.x.x:8000/api`) dan berada di jaringan yang sama.
- Pastikan backend Laravel berjalan, mis. `php artisan serve --host=0.0.0.0 --port=8000`.

> Konvensi env var di atas (`API_BASE_URL`) mengikuti rencana di Epic ME10.3. Sesuaikan bila implementasi memakai mekanisme konfigurasi lain.

### 4. Cek perangkat & jalankan

```bash
flutter devices          # pastikan emulator/HP terdeteksi
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api
```

Saat aplikasi berjalan: tekan `r` untuk hot reload, `R` untuk hot restart, `q` untuk berhenti.

---

## Menjalankan Backend (trip-monitor)

Aplikasi ini bergantung pada API `trip-monitor`. Secara ringkas:

```bash
cd /path/ke/trip-monitor
composer install
cp .env.example .env       # lalu sesuaikan DB & APP_URL
php artisan key:generate
php artisan migrate --seed  # menyiapkan tabel + akun contoh
php artisan serve --host=0.0.0.0 --port=8000
```

Lihat dokumentasi di repositori `trip-monitor` untuk detail lengkap dan kredensial contoh.

---

## Perintah Berguna

```bash
flutter pub get            # ambil/menyegarkan dependensi
flutter analyze            # static analysis / lint
flutter test               # menjalankan unit & widget test
flutter run                # menjalankan aplikasi (debug)
flutter clean              # bersihkan artefak build bila ada masalah
```

---

## Build Rilis (Android)

```bash
# APK (distribusi langsung)
flutter build apk --release --dart-define=API_BASE_URL=https://api.safetrack.example/api

# App Bundle (Google Play)
flutter build appbundle --release --dart-define=API_BASE_URL=https://api.safetrack.example/api
```

> Sebelum rilis produksi, ganti signing config debug pada `android/app/build.gradle.kts` dengan signing key rilis Anda. Versi iOS membutuhkan macOS + Xcode (basis kode Dart tetap sama).

---

## Struktur Proyek (ringkas)

```
flutter_application_1/
├── lib/                       # kode aplikasi (Dart) — tempat seluruh fitur dibangun
│   └── main.dart
├── android/                   # shell native Android (izin, app id, konfigurasi)
├── ios/                       # shell native iOS (butuh macOS untuk build)
├── linux/                     # target desktop Linux (tidak dipakai untuk mobile)
├── test/                      # unit & widget test
├── pubspec.yaml               # manifest dependensi
├── mobile-phase-1-core-mvp.md # spesifikasi Scrum / product backlog Phase 1
└── README.md
```

> Anda menulis aplikasi di `lib/`. Folder `android/`, `ios/`, `linux/` adalah target build yang dihasilkan otomatis dan jarang disentuh (hanya untuk izin, nama/ikon aplikasi, dan konfigurasi platform).

---

## Izin Android yang Dibutuhkan

Fitur inti memerlukan izin berikut (dideklarasikan di `android/app/src/main/AndroidManifest.xml`):

- `INTERNET` — sinkronisasi ke backend
- `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` — pembacaan kecepatan via GPS
- `ACCESS_BACKGROUND_LOCATION` — perekaman saat aplikasi di background
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION` — tracking saat layar mati
- `POST_NOTIFICATIONS` — notifikasi pelanggaran/status trip (Android 13+)

---

## Troubleshooting

- **Tidak bisa konek ke backend dari emulator** — gunakan `10.0.2.2` (bukan `localhost`); untuk HP fisik gunakan IP LAN dan pastikan satu jaringan.
- **Build Android gagal soal Java** — pastikan JDK **17** aktif (`java -version`) dan dikenali Android Studio/Gradle.
- **Kecepatan tidak muncul** — aktifkan layanan lokasi perangkat dan berikan izin lokasi; uji di luar ruangan untuk sinyal GPS yang baik.
- **Masalah build aneh** — jalankan `flutter clean` lalu `flutter pub get`.

---

## Dokumentasi & Standar

- Spesifikasi fitur lengkap: [`mobile-phase-1-core-mvp.md`](mobile-phase-1-core-mvp.md)
- Zona waktu: **Asia/Jakarta (WIB)** untuk seluruh tampilan waktu
- Bahasa UI: **Bahasa Indonesia**

---

## Maintainer

- **Zulfikar Hidayatullah** — +62 857-1583-8733
