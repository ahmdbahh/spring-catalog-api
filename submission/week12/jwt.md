# Week 12 — JWT Login dan Proteksi API

### 1. Mengapa JWT lebih baik daripada session-based authentication?

JWT lebih praktis untuk API stateless dengan beberapa instance backend: setiap instance dapat memvalidasi tanda tangan dan masa berlaku token tanpa mencari sesi di penyimpanan bersama. JWT tidak selalu lebih baik. Sesi server lebih mudah dicabut seketika, sedangkan JWT mandiri tetap berlaku hingga kedaluwarsa jika server tidak memiliki mekanisme pencabutan.

### 2. Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

File `application.properties` biasanya masuk Git dan dapat ikut dikemas ke artefak. Menyimpan nilai di environment memisahkannya dari kode sehingga bisa berbeda per lingkungan dan dirotasi tanpa mengubah repository. Di lab, file konfigurasi hanya berisi `app.jwt.secret=${JWT_SECRET}`. Base64 bukan enkripsi; siapa pun yang mendapat secret HS256 dapat menandatangani token. Untuk produksi, gunakan secret manager atau mekanisme injeksi secret yang sesuai.

### 3. Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

`addFilterBefore` memakai posisi `UsernamePasswordAuthenticationFilter` sebagai acuan agar autentikasi JWT berjalan di bagian awal rantai security. Filter JWT harus mengisi `SecurityContext` sebelum tahap otorisasi membaca identitas; jika terlambat, request dengan token valid bisa dianggap anonim. Pada lab, form login dinonaktifkan sehingga filter username/password tidak perlu benar-benar berjalan.

### 4. Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?

Pengguna belum mempunyai token saat memanggil login, jadi endpoint login harus dapat dipanggil tanpa JWT. `permitAll` tidak menghilangkan pemeriksaan username dan password oleh controller. API produk mewajibkan token valid agar hanya pengguna terautentikasi yang dapat membaca atau mengubah katalog. Pola `/api/auth/**` mengikuti cakupan lab; endpoint auth lain yang ditambahkan kemudian perlu dinilai satu per satu.

### 5. Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Logout hanya menghapus salinan token dari `localStorage` dan mengarahkan browser ke halaman login. Backend stateless tidak menerima perintah untuk mencabut token. Salinan token yang masih ada tetap diterima selama tanda tangannya valid dan belum melewati `exp`. Masa berlaku pendek membatasi jendela tersebut; pencabutan segera memerlukan mekanisme di server, misalnya denylist sampai token kedaluwarsa.
