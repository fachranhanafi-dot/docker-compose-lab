# Multi-Container PostgreSQL & Adminer Lab

Orkestrasi layanan database PostgreSQL 16 dan antarmuka web Adminer menggunakan Docker Compose dengan fokus pada keamanan jaringan dan persistensi data.

## Arsitektur & Fitur Keamanan
- **Isolasi Jaringan:** Komunikasi antar-*container* berjalan lewat *bridge network* internal (`app-network`).
- **Akses Terbatas:** Port Adminer (`8081`) diikat khusus ke `127.0.0.1` dan diakses secara aman menggunakan SSH Port Forwarding.
- **Persistensi Data:** Menggunakan Docker Volume (`pgdata`) agar data database tetap aman saat *container* dihapus atau diperbarui.
- **Healthcheck & Dependency:** Adminer hanya berjalan setelah PostgreSQL lolos pemeriksaan kesiapan (`pg_isready`).
- **Manajemen Kredensial:** Pemisahan variabel rahasia menggunakan `.env` yang dikecualikan dari repositori.

## Cara Menjalankan
1. Salin template environment: `cp .env.example .env`
2. Sesuaikan kredensial di dalam file `.env`
3. Jalankan layanan: `docker compose up -d`
4. Akses dari mesin lokal via SSH Tunnel: `ssh -L 8081:127.0.0.1:8081 user@server-ip`

## Dokumentasi & Hasil Pengujian

### 1. Status Container & Healthcheck
![Status Container Docker](docker-ps.png)

### 2. Akses Adminer via SSH Tunnel
![Tampilan Web Adminer](adminer-ui.png)
