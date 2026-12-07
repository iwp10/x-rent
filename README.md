# X-RENT: Platform Penyewaan Mobil & Sepeda Motor Digital

[![Laravel 13](https://img.shields.io/badge/Laravel-13.x-red?style=flat-square&logo=laravel)](https://laravel.com)
[![Vue 3](https://img.shields.io/badge/Vue-3.x-green?style=flat-square&logo=vue.js)](https://vuejs.org)
[![Inertia.js](https://img.shields.io/badge/Inertia.js-v3-purple?style=flat-square&logo=inertia)](https://inertiajs.com)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-blue?style=flat-square&logo=tailwindcss)](https://tailwindcss.com)

**X-RENT** adalah aplikasi web penyewaan kendaraan (mobil dan sepeda motor) untuk paket harian, mingguan, dan bulanan. Aplikasi ini menyediakan katalog armada berbasis database, kalkulator estimasi biaya otomatis, formulir reservasi online dengan konfirmasi WhatsApp, pelacakan status pesanan tanpa login, serta panel admin untuk pengelolaan inventaris dan pesanan.

---

## Tujuan Proyek

1. Menyediakan katalog armada mobil dan motor yang transparan terkait tarif, spesifikasi teknis, dan status ketersediaan unit.
2. Mempermudah proses pemesanan online dengan kode booking unik (`XR-YYYYMMDD-XXXX`) dan integrasi langsung ke WhatsApp Admin.
3. Memberikan pelacakan status sewa mandiri bagi pelanggan melalui halaman `/cek-pesanan`.
4. Memusatkan pengelolaan unit armada dan status pesanan bagi pengelola melalui Panel Admin terautentikasi.

---

## Fitur Utama

1. **Beranda & Pencarian Cepat (`/`):** Menampilkan unit unggulan mobil dan motor, lokasi garasi/hub penjemputan, FAQ, serta form pencarian cepat menuju katalog.
2. **Katalog Armada Mobil & Motor (`/katalog`, `/armada-mobil`, `/armada-motor`):** Filter reaktif berdasarkan jenis kendaraan, kategori, transmisi, ketersediaan unit, pencarian kata kunci, pengurutan harga/tahun, dan switcher tarif Harian/Mingguan/Bulanan.
3. **Detail Unit & Kalkulator Harga (`/armada/{slug}`):** Galeri foto, spesifikasi teknis, syarat sewa, kalkulator biaya otomatis (tarif durasi + opsi antar-jemput + deposit), serta formulir reservasi online (`POST /booking`).
4. **Pelacakan Status Pesanan (`/cek-pesanan`):** Pelacakan pesanan berdasarkan kode booking dengan 4 tahap progress stepper (*Pesanan Dibuat -> Verifikasi Identitas & Unit -> Pengambilan / Serah Terima Unit -> Selesai & Pengembalian Deposit*).
5. **Panel Admin Terintegrasi (`/admin/login`, `/admin/dashboard`, `/admin/vehicles`, `/admin/bookings`):**
   - Autentikasi berbasis session Laravel (`auth` middleware).
   - Ringkasan statistik armada, status pesanan, dan estimasi pendapatan.
   - Manajemen Armada (tambah, ubah, hapus, dan ubah status unit `available`, `rented`, `maintenance`).
   - Manajemen Pesanan (pencarian, filter status, serta pembaruan status pesanan yang otomatis menyinkronkan status unit kendaraan).

---

## Tampilan Aplikasi

### Beranda
![Beranda X-RENT](docs/screenshots/home.png)

### Katalog Unit
![Katalog Unit](docs/screenshots/catalog.png)

### Detail Unit & Form Pemesanan
![Detail Unit](docs/screenshots/detail.png)

### Cek Status Booking (Track Order)
![Cek Status Booking](docs/screenshots/track.png)

### Panel Admin
![Panel Admin](docs/screenshots/admin.png)

---

## Teknologi yang Digunakan

| Bagian | Teknologi |
| --- | --- |
| Backend | Laravel 13.x (PHP 8.3+) |
| Frontend Bridge | Inertia.js v3 (`inertiajs/inertia-laravel ^3.5` & `@inertiajs/vue3 ^3.9.1`) |
| UI Framework | Vue 3 (`<script setup>`) + Vite 7 + Tailwind CSS v4 |
| Icons & Typography | `lucide-vue-next`, Material Symbols Outlined, Playfair Display, Plus Jakarta Sans, Inter |
| Database | MySQL (Development/Production), SQLite `:memory:` (PHPUnit Testing) |
| Testing & Code Style | PHPUnit 12, Laravel Pint |

---

## Arsitektur Proyek

Aplikasi menggunakan arsitektur **Modern Monolith** berbasis **Laravel + Inertia.js + Vue 3**:

- **Routing & Controllers (`routes/web.php`, `app/Http/Controllers/`):** Menangani request HTTP, validasi input, query Eloquent ORM, dan mengembalikan response Inertia (`Inertia::render(...)`) atau redirect dengan flash session.
- **Models & Relasi (`app/Models/`):** `Category`, `Vehicle`, `Booking`, dan `User` mengelola skema data, casting atribut, serta accessor (`status_label`, `prices`, `step_index`, `is_available`).
- **Frontend SPA (`resources/js/`):** Komponen Vue 3 menerima props langsung dari controller Laravel melalui Inertia.js tanpa perlu membangun REST API terpisah.

---

## Struktur Folder

```text
x-rent/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   │   ├── AuthController.php
│   │   │   │   ├── BookingManagementController.php
│   │   │   │   ├── DashboardController.php
│   │   │   │   └── VehicleManagementController.php
│   │   │   ├── BookingController.php
│   │   │   ├── HomeController.php
│   │   │   └── VehicleController.php
│   │   └── Middleware/
│   │       └── HandleInertiaRequests.php
│   └── Models/
│       ├── Booking.php
│       ├── Category.php
│       ├── User.php
│       └── Vehicle.php
├── database/
│   ├── migrations/
│   └── seeders/DatabaseSeeder.php
├── docs/screenshots/
├── resources/
│   ├── css/app.css
│   ├── js/
│   │   ├── Components/VehicleCard.vue
│   │   ├── Layouts/
│   │   │   ├── AdminLayout.vue
│   │   │   └── MainLayout.vue
│   │   └── Pages/
│   │       ├── Admin/
│   │       ├── Catalog.vue
│   │       ├── Home.vue
│   │       ├── TrackBooking.vue
│   │       └── VehicleDetail.vue
│   └── views/app.blade.php
├── routes/web.php
└── tests/Feature/
```

---

## Persyaratan Sistem

- **PHP** 8.3 atau lebih baru (ekstensi `pdo_mysql`, `pdo_sqlite`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `fileinfo`)
- **Composer** 2.x
- **Node.js** 20+ & **npm**
- **MySQL** 8.x / MariaDB (misalnya melalui Laragon atau XAMPP)
- **Git**

---

## Instalasi

```bash
git clone https://github.com/iwp10/x-rent.git
cd x-rent

composer install
npm install
```

Atau gunakan skrip otomatis Composer yang tersedia di `composer.json`:

```bash
composer run setup
```

---

## Konfigurasi Environment (`.env`)

Salin file template `.env.example` menjadi `.env`:

```bash
cp .env.example .env
```

Sesuaikan variabel berikut pada file `.env` sesuai environment lokal Anda (jangan pernah menyimpan kredensial asli di repository):

```env
APP_NAME=X-RENT
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_xrent
DB_USERNAME=root
DB_PASSWORD=

SESSION_DRIVER=database
QUEUE_CONNECTION=database
CACHE_STORE=database
VITE_APP_NAME="${APP_NAME}"
```

Buat database kosong `db_xrent` di MySQL, lalu jalankan generate key, migrasi, dan seeder:

```bash
php artisan key:generate
php artisan migrate:fresh --seed
```

Seeder (`DatabaseSeeder.php`) akan mengisi kategori, 11 unit armada (6 motor dan 5 mobil), data contoh booking, serta akun admin lokal (`admin@x-rent.test` / `password` dan `admin@xrent.id` / `password`).

---

## Menjalankan Aplikasi & Perintah Development

### Menjalankan Secara Terpisah (2 Terminal)

```bash
# Terminal 1: Laravel development server
php artisan serve

# Terminal 2: Vite dev server
npm run dev
```

### Menjalankan Secara Bersamaan

```bash
composer run dev
```

Akses aplikasi di:
- Situs Publik: <http://127.0.0.1:8000>
- Panel Admin: <http://127.0.0.1:8000/admin/login>

### Pemeriksaan Gaya Kode PHP (Laravel Pint)

```bash
php vendor/laravel/pint/builds/pint --test
```

---

## Perintah Build

Untuk membangun aset frontend produksi ke direktori `public/build`:

```bash
npm run build
```

---

## Pengujian (Testing)

### Automated Test (PHPUnit)

Pengujian otomatis menggunakan database SQLite in-memory sesuai konfigurasi `phpunit.xml`:

```bash
php artisan test
```

Atau melalui Composer:

```bash
composer test
```

Cakupan test meliputi:
- `HomeTest` & `ExampleTest`: halaman beranda.
- `CatalogTest`: halaman katalog, rute mobil, dan rute motor.
- `VehicleDetailTest`: halaman detail motor/mobil, pencarian berdasarkan ID, dan penanganan 404.
- `TrackBookingTest`: pelacakan kode booking dan penyimpanan reservasi online (`POST /booking`).
- `DatabaseIntegrationTest`: seeder admin, relasi kategori-kendaraan, accessor model, dan step index booking.
- `AdminPanelTest`: autentikasi login/logout, proteksi middleware, dashboard, CRUD armada, dan pembaruan status booking.

### Pengujian Manual Singkat

1. **Alur Pelanggan:** Buka `/`, filter unit di `/katalog`, pilih unit ke `/armada/{slug}`, ubah durasi (Harian/Mingguan/Bulanan), kirim formulir reservasi, lalu cek kode booking di `/cek-pesanan`.
2. **Alur Admin:** Masuk melalui `/admin/login`, uji tambah/ubah status unit di `/admin/vehicles`, dan perbarui status pesanan di `/admin/bookings`.

---

## Integrasi AI & Aset AI Lokal

Aplikasi inti **X-RENT** saat ini tidak menjalankan model AI runtime atau inferensi lokal di dalam aplikasi.

Untuk mendukung proses pengembangan berbantuan agen AI secara lokal, file skill/konfigurasi agen (seperti `.agents/` dan `AGENTS.md`) serta pola direktori model, cache, dan kredensial AI lokal (`models/`, `weights/`, `checkpoints/`, `.ollama/`, `.huggingface/`, `vector_db/`, `chroma_db/`, `embeddings/`, `ai_cache/`, `secrets/`, `credentials/`, `*.gguf`, `*.safetensors`, `*.onnx`, dll.) **dikecualikan melalui `.gitignore`** agar tetap berada di komputer lokal dan tidak ikut ter-push ke GitHub.

Jika kolaborator ingin memasang skill AntiSlop secara lokal di komputer masing-masing, jalankan:

```bash
npx antislop-ai
```

---

## Panduan Keamanan

- **Jangan pernah commit file `.env`**, private key, atau kredensial ke GitHub. Gunakan `.env.example` sebagai template publik.
- **Ganti kredensial admin default** (`admin@x-rent.test` / `password`) sebelum aplikasi dijalankan di lingkungan staging atau produksi.
- Pastikan `APP_DEBUG=false` dan `APP_ENV=production` saat deployment.
- Halaman login admin hanya menampilkan tombol bantuan kredensial seeder pada mode development (`import.meta.env.DEV`) dan tidak mengisi password secara otomatis.
- Seluruh form `POST`/`PUT`/`PATCH`/`DELETE` dilindungi oleh validasi server-side Laravel dan proteksi CSRF bawaan.

---

## Panduan Deployment

```bash
composer install --no-dev --optimize-autoloader
npm ci
npm run build

php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Pastikan web server (Nginx/Apache) mengarahkan document root ke folder `public/` serta direktori `storage/` dan `bootstrap/cache/` memiliki izin tulis yang sesuai.

---

## Panduan Kontribusi

1. Buat branch baru dari `main` untuk setiap fitur atau perbaikan (`git checkout -b feat/nama-fitur`).
2. Pastikan perubahan mengikuti standar kode Laravel Pint dan lolos seluruh test (`php artisan test` dan `npm run build`).
3. Pastikan tidak ada file `.env`, kredensial, atau aset AI lokal yang ikut masuk staging (`git status`).
4. Buat Pull Request ke branch `main` dengan deskripsi perubahan yang jelas.

### Kontributor

- Muhammad Dwi Ramadhan ([@iwp10](https://github.com/iwp10))
- Muhammad Alfikri Ardhana
