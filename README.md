# PostgreSQL dan pgAdmin

Salin `.env.example` menjadi `.env` jika belum punya konfigurasi lokal.
Isi nama pengguna PostgreSQL dan gunakan kata sandi yang berbeda untuk
PostgreSQL dan pgAdmin. Simpan nilai tersebut hanya di mesin lokal.

Jalankan `docker compose config --quiet` untuk memeriksa konfigurasi.
Jika valid, jalankan `docker compose up -d`. PostgreSQL memakai port
`22112` dan pgAdmin tersedia di [localhost](http://localhost:44112).

Jika sudah memakai volume lama, ganti kata sandi melalui layanan yang
bersangkutan. Mengubah `.env` saja tidak mengganti kata sandi pengguna
yang sudah ada. Jangan menghapus volume untuk mereset kata sandi.
