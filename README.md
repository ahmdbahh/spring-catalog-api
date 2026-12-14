# Spring Catalog API

## Jalankan lab Week 12 (Windows)

Jalankan kedua server dari root repository dan biarkan terminalnya terbuka.

1. Pastikan MySQL berjalan. Di terminal backend, muat secret yang dibuat pada Langkah 2 [panduan lab](LAB_GUIDE_WEEK12.md), lalu jalankan Spring Boot:

   ```powershell
   $env:JWT_SECRET = [Environment]::GetEnvironmentVariable('JWT_SECRET', 'User')
   .\mvnw.cmd spring-boot:run
   ```

   Tunggu log `Tomcat started on port 8081`.
2. Di terminal lain, jalankan server frontend:

   ```powershell
   python -m http.server 5500 --bind 127.0.0.1
   ```

   Alternatif: gunakan Live Server dari root repository. Jangan jalankan keduanya pada port yang sama.
3. Buka [http://localhost:5500/frontend/login.html](http://localhost:5500/frontend/login.html) dan masuk menggunakan akun lab `admin` / `password123`.

Jika browser menampilkan `ERR_CONNECTION_REFUSED` pada port `5500`, server frontend belum berjalan. Jika halaman login tampil tetapi login gagal dihubungi, periksa backend di port `8081`.
