# Toko Baju Bagisto

Toko Baju Bagisto adalah platform e-commerce khusus penjualan pakaian (toko baju) yang dibangun di atas framework **Laravel 12** dan sistem open-source e-commerce **Bagisto 2.4.x**. Proyek ini dioptimalkan untuk performa tinggi, kemudahan kustomisasi, dan pengembangan lokal yang efisien menggunakan **Laravel Sail (Docker)**.

---

## 🚀 Fitur Utama
*   **Storefront & Admin Panel Modern**: Tampilan responsif dan intuitif untuk pembeli serta sistem manajemen inventaris yang kuat untuk admin.
*   **Arsitektur Modular (Concord Module System)**: Pemisahan logika bisnis ke dalam paket-paket (*packages*) di bawah namespace `Webkul`.
*   **Dukungan Multi-bahasa & Mata Uang**: Menyediakan 21 bahasa bawaan termasuk Bahasa Indonesia.
*   **Docker Ready (Laravel Sail)**: Terintegrasi dengan MySQL 8, Redis, Elasticsearch 7.17 (untuk pencarian katalog super cepat), Kibana, dan Mailpit.
*   **Fitur E-Commerce Lengkap**: Sistem EAV (Entity-Attribute-Value), diskon belanja (Cart & Catalog Rules), manajemen inventaris multi-gudang, manajemen pelanggan, checkout, dan integrasi pembayaran (Stripe, PayPal, Razorpay, dll).

---

## 📁 Struktur Folder Proyek
Setiap paket fitur utama di-load secara modular dari direktori `packages/Webkul/`:
*   `packages/Webkul/Admin`: Logika kontrol, views, dan datagrid untuk dashboard Admin.
*   `packages/Webkul/Shop`: Tampilan toko online bagi pelanggan (storefront).
*   `packages/Webkul/Core`: Helper, model inti, listener, dan pertukaran nilai mata uang.
*   `packages/Webkul/Product`: Tipe produk, indexer pencarian, dan manajemen katalog.
*   `packages/Webkul/Sales`: Manajemen pemesanan, invoice, pengiriman (*shipments*), dan refund.

---

## 🛠️ Prasyarat
Sebelum memulai, pastikan perangkat lokal Anda telah terpasang:
*   [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Direkomendasikan untuk Windows/macOS) atau Docker Engine & Docker Compose (untuk Linux).
*   [Node.js](https://nodejs.org/) v18+ dan NPM (opsional jika menggunakan Node dari dalam container Sail).
*   [Git](https://git-scm.com/).

---

## ⚙️ Panduan Instalasi Lokal (Menggunakan Laravel Sail)

Ikuti langkah-langkah di bawah ini untuk menjalankan proyek pertama kali di lingkungan lokal Anda:

### 1. Kloning Repository
```bash
git clone https://github.com/NeiaKI/toko-baju-bagisto.git
cd toko-baju-bagisto
```

### 2. Salin Konfigurasi Environment
Salin file contoh konfigurasi `.env.example` menjadi `.env`:
```bash
cp .env.example .env
```
*(Sesuaikan detail koneksi database, port, dan variabel lingkungan lainnya jika diperlukan).*

### 3. Instal Dependensi PHP (Composer)
Gunakan container Docker sementara untuk menginstal dependensi Composer tanpa memerlukan PHP lokal:
```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php8.3-composer:latest \
    composer install --ignore-platform-reqs
```

### 4. Jalankan Laravel Sail
Mulai kontainer Docker di latar belakang (*detached mode*):
```bash
./vendor/bin/sail up -d
```
*(Jika ingin mempermudah pemanggilan, Anda bisa membuat alias: `alias sail="./vendor/bin/sail"`).*

### 5. Generate Application Key
```bash
./vendor/bin/sail artisan key:generate
```

### 6. Instal Bagisto & Seed Database
Jalankan proses instalasi Bagisto bawaan untuk membuat tabel database dan mengisi data dasar (*seeds*):
```bash
./vendor/bin/sail artisan bagisto:install
```
*Atau lakukan migrasi dan seeding standar secara manual jika database sudah terkonfigurasi:*
```bash
./vendor/bin/sail artisan migrate --seed
```

### 7. Buat Symbolic Link untuk Storage
```bash
./vendor/bin/sail artisan storage:link
```

---

## 🎨 Kompilasi Frontend Assets (Vite)

Aset frontend untuk Admin dan Shop dikelola menggunakan Vite dari masing-masing paket.

### Membangun Aset untuk Produksi (Production Build)

**Untuk Halaman Admin:**
```bash
cd packages/Webkul/Admin
npm install
npm run build
cd ../../..
```

**Untuk Halaman Shop (Toko Online):**
```bash
cd packages/Webkul/Shop
npm install
npm run build
cd ../../..
```

### Menjalankan Server Pengembangan (Hot Module Replacement / HMR)
Saat melakukan modifikasi kode frontend (CSS/JS/Vue), jalankan dev server dari direktori paket masing-masing:
```bash
# Untuk dev server Toko Online (Shop)
cd packages/Webkul/Shop
npm run dev

# Untuk dev server Admin Panel
cd packages/Webkul/Admin
npm run dev
```

---

## 🧪 Pengujian & Standar Gaya Kode

### 1. Menjalankan Unit/Feature Tests (Pest PHP)
Untuk memastikan seluruh fitur berjalan dengan benar, jalankan Pest testing suite melalui Sail:
```bash
./vendor/bin/sail artisan test --compact
```
Atau jalankan spesifik untuk paket tertentu:
```bash
./vendor/bin/sail artisan test --compact packages/Webkul/Admin/tests
```

### 2. Memeriksa & Memperbaiki Gaya Kode (Laravel Pint)
Proyek ini menggunakan Laravel Pint untuk menjaga kerapian kode. Gunakan perintah berikut sebelum melakukan komit:
```bash
# Memperbaiki gaya kode pada file yang diubah saja
./vendor/bin/sail bin pint --dirty

# Memeriksa seluruh gaya kode proyek
./vendor/bin/sail bin pint --test
```

---

## 📄 Lisensi
Toko Baju Bagisto didistribusikan di bawah lisensi **MIT**. Anda bebas menggunakan, memodifikasi, dan mendistribusikannya kembali.
