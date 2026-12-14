# Bukti Praktik Week 12

Backend berjalan di `http://localhost:8081`. Frontend diuji melalui `http://localhost:5500/frontend/login.html`.

| Skenario | Hasil aktual | Bukti |
| --- | --- | --- |
| `GET /api/products` tanpa token | `401 Unauthorized` | Screenshot Postman belum tersedia |
| `POST /api/auth/login` dengan kredensial lab | `200 OK` | Screenshot Postman belum tersedia |
| `GET /api/products` dengan Bearer valid | `200 OK` | Screenshot Postman belum tersedia |
| Login browser dan katalog tampil | Berhasil | [04-catalog-after-login.png](04-catalog-after-login.png) |

Tiga status API diverifikasi melalui request HTTP langsung. Chrome juga berhasil menjalankan tambah, edit, hapus, dan logout. Akses langsung ke katalog setelah logout kembali ke halaman login; salinan token yang belum kedaluwarsa masih diterima backend. Token palsu dan password salah sama-sama menghasilkan `401`.

## Mengambil screenshot Postman

Impor [koleksi Week 12](Week12.postman_collection.json) lalu jalankan request 01, 02, dan 03 secara berurutan. Request 02 otomatis menyimpan JWT ke variabel koleksi `{{token}}`. Simpan screenshot yang memperlihatkan URL, konfigurasi autentikasi atau body request, dan status respons:

1. `01-products-no-token.png`
2. `02-login-success.png` — samarkan nilai JWT tanpa menutupi status `200 OK` dan `tokenType`.
3. `03-products-bearer.png` — tampilkan referensi `{{token}}`, bukan nilai token.

Jawaban lima pertanyaan tersedia di [jwt.md](jwt.md).
