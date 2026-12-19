# Penyelarasan Bab 10 — Integrasi End-to-End SisaBaik

## 1. Gambaran Umum

Bab 10 menyatukan antarmuka Vue 3 dengan layanan Express serta basis data PostgreSQL pada platform SisaBaik. Cakupan integrasinya meliputi:

- Manajemen sesi dan kredensial pengguna.
- Pendaftaran serta masuk akun untuk pembeli maupun mitra penyedia.
- Pengaturan profil usaha dan kurasi/verifikasi penyedia.
- Etalase penawaran pangan.
- Pembuatan, pembaruan, serta administrasi daftar penawaran.
- Pemesanan dan orkestrasi transaksi.
- Proses pembatalan, penolakan, serah-terima, dan pelunasan.
- Panel kendali khusus pembeli dan penyedia.
- Validasi payload serta penanganan error API.

Di sisi klien, aplikasi diracik memakai Vue 3 dan Vite; sementara sisi server memakai Express yang terhubung ke PostgreSQL.

## 2. Stack Teknologi

| Komponen | Peran |
|---|---|
| Node.js | Lingkungan eksekusi JavaScript |
| npm | Manajer paket |
| Vue 3 | Pustaka UI frontend |
| Vite | Server pengembangan dan bundler frontend |
| Vue Router | Pengaturan rute antarmuka |
| Express | Kerangka API backend |
| PostgreSQL | Sistem basis data utama |
| pgAdmin | Utilitas inspeksi dan administrasi basis data |

Versi rilis yang dipakai selama pengembangan:

- Node.js: 24.19.0
- npm: 11.9.0

## 3. Tata Letak Direktori

Garis besar struktur repositori:

```text
sisabaik-api/
├── database/
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── lib/
│   │   ├── router/
│   │   ├── views/
│   │   ├── App.vue
│   │   ├── main.js
│   │   └── style.css
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
├── scripts/
├── src/
├── public/
├── .env
├── package.json
├── package-lock.json
└── README.md
```

Kedua lapisan memiliki pohon dependensi terpisah: pemasangan paket frontend dijalankan di direktori `frontend`, sedangkan paket backend dipasang dari akar repositori.

## 4. Pengaturan Variabel Lingkungan

Konfigurasi lokal backend ditempatkan pada berkas `.env` dengan skema berikut:

```env
PORT=3000
PGHOST=localhost
PGPORT=5432
PGDATABASE=sisabaik_dev
PGUSER=postgres
PGPASSWORD=
JWT_SECRET=

NODE_ENV=development
HOST=127.0.0.1
TRUST_PROXY_HOPS=0
PGSSL=disable
```

**Ketentuan penting:**

- Isi `PGPASSWORD` dengan kredensial PostgreSQL lokal.
- Isi `JWT_SECRET` dengan kunci rahasia penandatanganan token.
- Hindari menuliskan kredensial atau secret ke Git, dokumentasi, maupun tangkapan layar.
- Pertahankan `.env` tetap lokal dan keluarkan dari riwayat commit.

## 5. Pemasangan Dependensi

### Sisi Backend

Dari folder root proyek:

```powershell
npm ci
```

### Sisi Frontend

Dari folder root proyek:

```powershell
npm --prefix frontend ci
```

Pemakaian `npm ci` memastikan instalasi mengacu ketat pada lockfile agar hasil antar-mesin seragam.

## 6. Menjalankan Mode Pengembangan

### Menyalakan server API

Di direktori utama:

```powershell
npm run dev
```

Alamat layanan:

```text
http://127.0.0.1:3000/
```

### Menyalakan antarmuka

Di jendela terminal terpisah:

```powershell
cd frontend
npm run dev
```

Alamat antarmuka:

```text
http://127.0.0.1:5173/
```

### Penerusan proxy

Vite dikonfigurasi untuk membelokkan request `/api` ke server Express:

```text
Frontend: http://127.0.0.1:5173/
Backend:  http://127.0.0.1:3000/
API:      /api
```

Konsistensi penggunaan `127.0.0.1` meminimalkan friksi *origin/host* saat menguji cookie, sesi, dan konektivitas.

## 7. Sesi, Klien HTTP, dan Pengambilan Data

### Manajemen sesi

Berkas:

```text
frontend/src/lib/sesi.js
```

Cakupannya meliputi:

- Identitas pengguna aktif.
- Access token.
- Indikator status sesi.
- Penanda logout.
- *Generation/version counter* agar respons usang tidak menimpa sesi baru.

Karena berdiam di memori runtime, *refresh* browser akan memutus sesi dan mewajibkan login ulang.

### Utilitas API

Berkas:

```text
frontend/src/lib/api.js
```

Tugas utamanya:

- Mengirimkan permintaan HTTP ke server.
- Menyisipkan header otorisasi bila diperlukan.
- Melakukan serialisasi JSON.
- Memvalidasi bentuk respons.
- Menangani kegagalan HTTP dan gangguan jaringan.
- Membersihkan sesi saat token/autentikasi dinyatakan tidak sah.

Error dinormalisasi lewat `ApiError` dan `pesanError()`.

### Composable pembacaan

Berkas:

```text
frontend/src/composables/useBaca.js
```

Mengorkestrasi siklus fetch data, mencakup:

- Status *loading*.
- Muatan hasil.
- Pesan error.
- Pembatalan request sebelumnya (*abort*).
- Perlindungan terhadap *race condition* dari respons lama.

## 8. Rute dan Tampilan

Penghalaan memakai Vue Router dengan strategi *hash history* melalui `frontend/src/router/index.js`.

| Tampilan | Kegunaan |
|---|---|
| Katalog | Etalase penawaran aktif |
| Login | Masuk ke akun terdaftar |
| Daftar | Pembuatan akun baru |
| Profil Penyedia | Pengaturan identitas usaha |
| Penawaran Saya | Manajemen item milik penyedia |
| Pesanan | Rekap pesanan pengguna |
| Detail Pesanan | Rincian dan aksi transaksi |
| Dashboard | Ringkasan metrik sesuai peran |
| Akses Ditolak | Pemberitahuan pelanggaran otorisasi |
| Halaman Tidak Ditemukan | Fallback untuk rute tidak valid |

Setiap navigasi melewati *guard* yang menilai status login, peran, serta kelayakan verifikasi penyedia.

## 9. Pendaftaran dan Otorisasi

Alur registrasi mengakomodasi dua tipe akun: pembeli dan penyedia. Validasi awal di klien tetap dikunci ulang di server.

Aturan validasi:

- Nama lengkap: 2–100 karakter.
- Email: sesuai format baku.
- Kata sandi: minimal 15 karakter, maksimal 72 byte.
- Konfirmasi kata sandi: wajib identik.
- Penyedia: wajib melengkapi detail usaha, alamat, dan kontak telepon.

Penetapan peran maupun status verifikasi dikendalikan penuh oleh backend. Penyedia baru harus lolos tinjauan sebelum membuka akses pengelolaan penawaran.

## 10. Administrasi Penawaran

Penyedia terverifikasi dapat mengatur katalognya di menu Penawaran Saya, termasuk:

- Membuat dan menyunting penawaran.
- Menetapkan harga acuan dan harga diskon.
- Mengatur stok, satuan, serta masa berlaku.
- Mengunggah foto produk.

Pembaruan menerapkan *optimistic concurrency* berbasis versi; jika bentrok, server merespons HTTP `409` sehingga pengguna harus memuat ulang data terbaru sebelum menyimpan ulang. Mutasi stok sepenuhnya berada di backend—bukan kalkulasi sisi klien.

## 11. Etalase dan Pembuatan Pesanan

Halaman katalog mendukung pencarian kata kunci, penyaringan kategori, paginasi, serta *fetching* berbasis API. Pemesanan cukup mengirim ID penawaran dan jumlah unit:

```json
{
  "items": [
    {
      "penawaranId": 1,
      "kuantitas": 2
    }
  ]
}
```

Seluruh kalkulasi harga, total, *snapshot* harga, validasi stok, pengurangan kuota, maupun *restock* idempoten saat pembatalan/penolakan diproses di backend. Ketidakcukupan atau bentrokan stok memicu status `409`.

## 12. Siklus Hidup Transaksi

Urutan pemrosesan pesanan:

1. Pembeli mengajukan pesanan.
2. Penyedia menyetujui atau menolak.
3. Penyedia menandai siap diambil.
4. Serah-terima dan pencatatan pembayaran dilakukan sesuai skema.
5. Pesanan ditutup sebagai selesai.

Pembatalan oleh pembeli hanya berlaku sebelum konfirmasi sesuai aturan, sedangkan penolakan oleh penyedia mengikuti kondisi transaksi.

### Transaksi berbayar

Penyelesaian mensyaratkan konfirmasi serah-terima sekaligus bukti penerimaan dana.

### Transaksi gratis

Item Rp0 tidak menghasilkan arus kas masuk/keluar, namun tetap dapat tercatat pada metrik unit terdistribusi.

## 13. Ringkasan Dashboard

Metrik disusun menurut peran dan ditarik langsung dari endpoint backend (bukan agregasi ulang di klien).

### Sisi pembeli

- Total belanja pada transaksi lunas dan selesai.
- Selisih hemat (harga normal vs harga penawaran).
- Volume unit yang diterima.

### Sisi penyedia

- Pendapatan dari pesanan berbayar yang tuntas.
- Valuasi harga normal atas unit tersalurkan.
- Nilai potongan/penghematan.
- Total unit terdistribusi.

Pesanan berstatus *pending* atau siap ambil belum masuk hitungan selesai. Item gratis tidak menambah pendapatan/pengeluaran, tetapi dapat memengaruhi volume unit dan nilai normal sesuai rumus server.

## 14. Skema dan Migrasi PostgreSQL

Migrasi diterapkan lewat:

```powershell
npm run db:migrate
```

Perintah ini menyiapkan struktur autentikasi dan transaksi tanpa menghapus data maupun kredensial yang sudah ada.

Entitas inti yang diverifikasi:

- `detail_pesanan`
- `pengambilan`
- `pengguna`
- `penawaran`
- `penyedia`
- `pesanan`

Kolom tambahan yang dipantau:

- `penawaran.versi`
- `penawaran.foto`
- `pesanan.status_pembayaran`
- `detail_pesanan.nama_penawaran`

Verifikasi memakai pgAdmin dan kueri `SELECT`. Perubahan status transaksi wajib melalui alur aplikasi, bukan manipulasi SQL langsung.

## 15. Validasi dan Uji Integrasi

Uji end-to-end dijalankan secara lokal mencakup server, UI, dan PostgreSQL.

### Matriks hasil uji

| Skenario | Status |
|---|---|
| Server API aktif | Lulus |
| Koneksi PostgreSQL | Lulus |
| Cek `/api/health` | Lulus |
| Request tanpa kredensial | Mengembalikan `AUTH_REQUIRED` |
| Proxy Vite ke backend | Lulus |
| Akses awal frontend | Lulus |
| Rute pesanan oleh guest | Terarah ke login |
| Registrasi & login pembeli | Lulus |
| Registrasi & login penyedia | Lulus |
| Verifikasi akun penyedia | Lulus |
| Pembuatan 3 penawaran | Lulus |
| Revisi harga penawaran | Lulus |
| Pencarian katalog | Lulus |
| Filter kategori & paginasi | Lulus |
| Order berbayar | Lulus |
| Pembatalan oleh pembeli | Lulus |
| Persetujuan oleh penyedia | Lulus |
| Status siap diambil | Lulus |
| Validasi serah-terima & bayar | Lulus |
| Penyelesaian order berbayar | Lulus |
| Dashboard pembeli | Sesuai ekspektasi |
| Dashboard penyedia | Sesuai ekspektasi |
| Penolakan order gratis | Lulus |
| Penyelesaian order gratis | Lulus |
| Dashboard order gratis | Sesuai ekspektasi |
| Build frontend | Lulus |
| Preview frontend | Lulus |
| Build dari root | Lulus |
| Eksekusi lewat `start:local` | Lulus |

### Simulasi perhitungan (Paket Roti Integrasi)

- Harga awal: Rp20.000
- Harga revisi: Rp7.000
- Kuantitas: 2 paket

| Metrik | Nominal / Jumlah |
|---|---:|
| Subtotal harga normal | Rp40.000 |
| Total bayar | Rp14.000 |
| Total hemat | Rp26.000 |
| Stok awal | 5 |
| Sisa stok | 3 |

Angka dihitung dari *snapshot* harga dan kuantitas yang tercatat di transaksi.

## 16. Kompilasi dan Mode Preview

### Build UI

Di dalam `frontend`:

```powershell
npm run build
```

Output tersimpan di `frontend/dist/`.

### Preview hasil build

Masih di `frontend`:

```powershell
npm run preview
```

Tersedia di `http://127.0.0.1:4173/`.

### Build dari akar proyek

```powershell
npm run build
```

Memicu kompilasi frontend dari root.

### Menjalankan bundel lewat Express

```powershell
npm run start:local
```

Dapat dibuka di `http://127.0.0.1:3000/` (Express melayani aset statis hasil build sekaligus API). Hindari menjalankan `npm run dev` backend bersamaan dengan `start:local` pada port yang sama.

## 17. Batasan Implementasi

1. Sesi di memori hilang saat *refresh*.
2. Belum terhubung ke *payment gateway* eksternal.
3. Pencatatan bayar masih mengandalkan konfirmasi internal.
4. Verifikasi email belum tersedia.
5. Fitur pemulihan/reset sandi belum ada.
6. Pembaruan UI belum bersifat *real-time*.
7. Metrik dashboard bergantung pada catatan tersimpan dan aturan server.
8. Uji lokal belum merepresentasikan audit keamanan maupun *load test* produksi.

## 18. Praktik Keamanan

- Token dan kredensial tidak dipublikasikan di dokumentasi/README.
- Validasi dan otorisasi per peran ditegakkan di backend.
- Akses kelola penawaran dibatasi untuk penyedia terverifikasi.
- Visibilitas pesanan mengikuti kepemilikan/hak akses.
- Konflik versi dan stok diselesaikan di server.
- `.env`, `node_modules`, serta artefak build dikecualikan dari commit.

## 19. Penutup

Seluruh lapisan SisaBaik pada Bab 10—Vue 3, Express, dan PostgreSQL—telah terhubung dan teruji pada alur utama mulai dari autentikasi, katalog, transaksi, hingga dashboard. Proses build (mandiri maupun dari root) serta skenario run lokal telah berjalan sesuai target modul.