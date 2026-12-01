# 🍽️ Tableau Gusteau

Sistem reservasi restoran **"Gusteau's"** berbasis web. Pelanggan dapat memesan meja dan memilih menu secara online, sementara pegawai restoran mengelola reservasi, menu, dan kapasitas dari halaman admin.

Dibuat untuk Tugas Besar mata kuliah **Implementasi dan Perancangan Perangkat Lunak**.

## ✨ Fitur

**Pelanggan**
- Melihat daftar menu per kategori
- Reservasi meja secara bertahap (data diri, tanggal & jam, jumlah tamu)
- Pre-order menu bersama reservasi
- Notifikasi email setelah reservasi

**Admin**
- Dashboard admin
- CRUD menu dan kategori
- Kelola data reservasi dan pesanan

## 🛠️ Teknologi

- Laravel 12 (PHP 8.2) + Laravel Breeze (autentikasi)
- MySQL
- Tailwind CSS, Alpine.js, Vite

## 🚀 Menjalankan Secara Lokal

```bash
git clone https://github.com/JeffryVisnu/gusteau-restaurant-reservation.git
cd gusteau-restaurant-reservation

composer install
npm install

cp .env.example .env
php artisan key:generate
# atur koneksi database dan MAIL_* di file .env

php artisan migrate
npm run dev        # di terminal terpisah
php artisan serve
```

Buka `http://localhost:8000`.

## 📸 Screenshots

<img width="2879" height="1556" alt="image" src="https://github.com/user-attachments/assets/2d2f8924-10b2-4a1d-b967-0f9cf39cbe3d" />
<img width="2852" height="1549" alt="Screenshot 2025-12-28 125033" src="https://github.com/user-attachments/assets/d31d3caf-1bee-4792-85e0-ea7f79238e72" />
<img width="2843" height="1564" alt="Screenshot 2025-12-28 123432" src="https://github.com/user-attachments/assets/0d65ce80-73ca-4e72-b69a-52cc76ad8e0d" />
<img width="2853" height="1563" alt="Screenshot 2025-12-28 125153" src="https://github.com/user-attachments/assets/dc529c85-f803-4d84-9a93-1ac2ad854127" />
<img width="2879" height="1553" alt="image" src="https://github.com/user-attachments/assets/2da38f7a-464c-4549-bbbc-10c0df99a44e" />
