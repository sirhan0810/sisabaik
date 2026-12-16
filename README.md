# Dokumentasi Integrasi Bab 10 — Arsitektur Full Stack SisaBaik

## 1. Gambaran Umum

Bab 10 berfokus pada penyatuan antarmuka klien (*frontend*) berbasis Vue 3 dengan layanan peladen (*backend*) Express serta basis data PostgreSQL ke dalam sistem aplikasi SisaBaik.

Cakupan utama integrasi ini meliputi:

* Manajemen sesi pengguna dan sistem autentikasi.
* Proses pendaftaran serta masuk akun untuk peran pembeli maupun mitra penyedia.
* Pengaturan informasi profil dan mekanisme verifikasi akun penyedia.
* Penyajian katalog penawaran makanan berlebih (*surplus*).
* Pembuatan, pembaruan, serta manajemen daftar penawaran.
* Alur pemesanan dan pengelolaan data transaksi.
* Proses pembatalan, penolakan, serah terima (*pengambilan*), serta pencatatan pembayaran pesanan.
* Halaman ringkasan (*dashboard*) khusus pembeli dan mitra penyedia.
* Validasi masukan data dan penanganan galat (*error handling*) API.

Lapisan antarmuka dikembangkan memakai Vue 3 bersama Vite, sementara sisi layanan *backend* memanfaatkan Express dengan PostgreSQL sebagai sistem penyimpanan data utama.

## 2. Tumpukan Teknologi (*Tech Stack*)

| Teknologi | Peran dalam Sistem |
|---|---|
| Node.js | Lingkungan eksekusi (*runtime*) JavaScript |
| npm | Manajer paket dan dependensi |
| Vue 3 | Kerangka kerja antarmuka pengguna (*frontend*) |
| Vite | Peladen pengembangan (*dev server*) dan kompilasi *build* *frontend* |
| Vue Router | Pengaturan rute dan navigasi antarmuka |
| Express | Kerangka kerja layanan *Backend* API |
| PostgreSQL | Sistem manajemen basis data relasional |
| pgAdmin | Utilitas administrasi dan inspeksi basis data |

Versi lingkungan yang digunakan selama proses pengembangan:

* **Node.js:** 24.19.0
* **npm:** 11.9.0

## 3. Susunan Direktori Proyek

Struktur folder utama repositori disusun sebagai berikut:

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

Direktori *frontend* dan *backend* mengelola berkas dependensinya masing-masing secara terpisah. Pemasangan paket *frontend* dijalankan di dalam subdirektori `frontend`, sedangkan paket *backend* dipasang dari direktori akar (*root*) proyek.

## 4. Pengaturan Variabel Lingkungan

Layanan *backend* memanfaatkan berkas `.env` untuk menyimpan parameter konfigurasi lingkungan lokal:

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

**Catatan Keamanan:**

* `PGPASSWORD` diisi menggunakan kata sandi basis data PostgreSQL lokal.
* `JWT_SECRET` diisi dengan kunci rahasia untuk penandatanganan token autentikasi.
* Informasi kredensial tidak boleh diunggah ke repositori Git, dicantumkan pada README, ataupun terekspos dalam tangkapan layar.
* Berkas `.env` wajib disimpan secara lokal dan dikecualikan dari daftar *commit*.

## 5. Pemasangan Dependensi

### Layanan Backend

Eksekusi perintah berikut dari direktori utama proyek:

```powershell
npm ci
```

### Antarmuka Frontend

Eksekusi perintah berikut dari direktori utama proyek:

```powershell
npm --prefix frontend ci
```

Perintah `npm ci` dipilih untuk memasang dependensi secara presisi mengikuti *lockfile* agar versi setiap pustaka tetap seragam.

## 6. Menjalankan Sistem pada Mode Pengembangan

### Menjalankan Layanan Backend

Dari direktori utama proyek, jalankan:

```powershell
npm run dev
```

Layanan *backend* akan aktif pada alamat:

```text
http://127.0.0.1:3000/
```

### Menjalankan Antarmuka Frontend

Buka sesi terminal terpisah dan jalankan:

```powershell
cd frontend
npm run dev
```

Antarmuka *frontend* akan aktif pada alamat:

```text
http://127.0.0.1:5173/
```

### Pengaturan Proxy Pengembangan

Antarmuka *frontend* mengonfigurasi *proxy* pada Vite untuk meneruskan seluruh lalu lintas permintaan `/api` menuju peladen *backend*:

```text
Frontend: http://127.0.0.1:5173/
Backend:  http://127.0.0.1:3000/
API:      /api
```

Penerapan alamat *host* `127.0.0.1` secara konsisten mencegah ketidaksesuaian *origin* saat menguji *cookie*, sesi, serta konektivitas aplikasi.

## 7. Manajemen Sesi dan Komunikasi API

### Pengelolaan Sesi

Berkas referensi:

```text
frontend/src/lib/sesi.js
```

Modul ini bertanggung jawab mengelola:

* Informasi profil pengguna yang tengah masuk (*logged in*).
* Token akses (*access token*).
* Notifikasi status sesi.
* Status keluar akun (*logout*).
* Penanda versi sesi untuk mencegah respons tertunda dari sesi lama menimpa sesi yang baru aktif.

Data sesi disimpan sementara di dalam memori aplikasi. Konsekuensinya, memuat ulang halaman peramban (*refresh*) akan menghapus status sesi sehingga pengguna diharuskan masuk kembali.

### Utilitas API (*API Helper*)

Berkas referensi:

```text
frontend/src/lib/api.js
```

Utilitas ini menangani berbagai aspek komunikasi jaringan, meliputi:

* Pengiriman permintaan HTTP ke peladen *backend*.
* Penyisipan *header* otorisasi secara otomatis bila dibutuhkan.
* Pengiriman muatan data berformat JSON.
* Validasi struktur respons yang diterima.
* Penanganan kode kesalahan HTTP.
* Penanganan gangguan konektivitas jaringan.
* Penghapusan sesi secara otomatis apabila peladen mengembalikan status token tidak sah atau kedaluwarsa.

Seluruh galat API distandardisasi melalui kelas `ApiError` dan fungsi `pesanError()`.

### Composable Pengambilan Data

Berkas referensi:

```text
frontend/src/composables/useBaca.js
```

*Composable* ini mengatur siklus pembacaan data asinkron, mencakup:

* Pelacakan status pemuatan (*loading*).
* Penyimpanan hasil data yang diperoleh.
* Pencatatan pesan kesalahan.
* Pembatalan permintaan sebelumnya yang belum rampung.
* Pencegahan *race condition* agar respons lama tidak menggantikan data terbaru.

## 8. Sistem Navigasi dan Daftar Halaman

Perpindahan antarmuka dikelola menggunakan Vue Router dengan mode *hash history*.

Berkas konfigurasi utama:

```text
frontend/src/router/index.js
```

Daftar halaman yang tersedia dalam aplikasi:

| Nama Halaman | Kegunaan Utama |
|---|---|
| Katalog | Menampilkan daftar penawaran makanan yang aktif |
| Login | Formulir autentikasi masuk akun pengguna |
| Daftar | Formulir pembuatan akun baru |
| Profil Penyedia | Pengaturan informasi identitas usaha mitra |
| Penawaran Saya | Manajemen daftar penawaran milik mitra penyedia |
| Pesanan | Riwayat dan daftar transaksi pengguna |
| Detail Pesanan | Rincian informasi serta tombol aksi pada pesanan |
| Dashboard | Ikhtisar metrik dan aktivitas pengguna |
| Akses Ditolak | Pemberitahuan pembatasan hak akses berdasarkan peran |
| Halaman Tidak Ditemukan | Tampilan penanganan rute atau URL yang tidak valid |

Sistem *router* menerapkan *navigation guard* untuk memvalidasi status autentikasi, peran akun, serta status verifikasi mitra penyedia.

## 9. Pendaftaran dan Autentikasi Akun

Fitur pembuatan akun disediakan untuk dua kategori peran:

* Pembeli (*Consumer*).
* Penyedia (*Provider*).

Pemeriksaan validasi masukan dilakukan di sisi *frontend* sekaligus diverifikasi ulang secara ketat pada sisi *backend*.

Aturan validasi yang diberlakukan mencakup:

* **Nama lengkap:** panjang antara 2 hingga 100 karakter.
* **Email:** wajib mengikuti format alamat surel yang sah.
* **Kata sandi:** panjang minimal 15 karakter dengan batas maksimal 72 *byte*.
* **Konfirmasi kata sandi:** wajib identik dengan kolom kata sandi utama.
* **Data tambahan penyedia:** wajib melengkapi nama usaha, alamat fisik, serta nomor telepon aktif.

Penetapan peran pengguna dan status verifikasi sepenuhnya dikendalikan oleh peladen. Akun mitra penyedia yang baru mendaftar wajib melewati tahapan tinjauan terlebih dahulu sebelum diizinkan memublikasikan penawaran.

## 10. Pengelolaan Penawaran Makanan

Mitra penyedia yang akunnya telah diverifikasi dapat mengatur penawaran melalui halaman **Penawaran Saya**.

Kapabilitas yang tersedia meliputi:

* Menambahkan penawaran baru.
* Memperbarui detail penawaran yang sudah ada.
* Menetapkan harga normal produk.
* Menetapkan harga diskon penawaran.
* Mengatur jumlah stok tersedia.
* Menentukan jenis satuan produk.
* Mengatur batas waktu berlaku penawaran.
* Mengunggah gambar produk penawaran.

Proses penyuntingan penawaran menerapkan mekanisme pengecekan versi (*optimistic locking*) guna mencegah timpa data dari entri yang sudah usang. Apabila terdeteksi ketidaksesuaian versi, peladen akan merespons dengan kode HTTP `409`, sehingga pengguna perlu menyegarkan data terbaru sebelum menyimpan ulang perubahan.

Seluruh kalkulasi pengurangan stok ditangani sepenuhnya oleh *backend*; *frontend* tidak diperbolehkan memodifikasi angka stok secara lokal seusai transaksi.

## 11. Katalog dan Mekanisme Pemesanan

Halaman katalog menyajikan daftar penawaran aktif bagi pengguna pembeli dengan dukungan fitur:

* Pencarian berdasarkan kata kunci.
* Penyaringan menurut kategori produk.
* Pembagian halaman (*paginasi*).
* Pengambilan data dinamis melalui API.

Pembeli melakukan pemesanan dengan mengirimkan daftar identitas penawaran beserta kuantitas yang diinginkan.

Contoh format muatan (*payload*) pemesanan:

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

Perhitungan harga satuan maupun total tagihan diproses dan divalidasi sepenuhnya di sisi *backend* sehingga *frontend* tidak mengirimkan nilai harga secara mandiri.

Tanggung jawab pemrosesan di sisi *backend* meliputi:

* Pengecekan ketersediaan stok terkini.
* Validasi jumlah kuantitas pesanan.
* Penyimpanan catatan detail transaksi.
* Perekaman harga saat transaksi dibuat (*price snapshot*).
* Pemotongan jumlah stok produk.
* Pemulihan stok secara otomatis apabila terjadi pembatalan atau penolakan pesanan yang sah.

Jika terjadi perebutan stok secara bersamaan, peladen dapat mengembalikan kode status `409`.

## 12. Siklus Alur Pesanan

Tahapan pemrosesan transaksi berjalan melalui urutan berikut:

1. Pembeli mengirimkan pesanan baru.
2. Penyedia meninjau untuk menerima atau menolak pesanan masuk.
3. Penyedia memperbarui status pesanan menjadi siap diambil.
4. Proses serah terima dan pencatatan pembayaran dilakukan sesuai kategori transaksi.
5. Status pesanan ditandai selesai.

Pembeli memiliki hak membatalkan pesanan selama belum dikonfirmasi oleh penyedia sesuai ketentuan sistem. Di sisi lain, penyedia dapat menolak pesanan berdasarkan kondisi operasional dan aturan transaksi. Logika pengembalian stok dikelola secara terpusat oleh *backend* untuk mencegah duplikasi penambahan stok.

### Transaksi Berbayar

Pesanan berbayar mewajibkan adanya konfirmasi serah terima makanan sekaligus pencatatan penerimaan dana sebelum statusnya dapat diselesaikan.

### Transaksi Gratis

Pesanan dengan harga penawaran Rp0 tidak menghasilkan arus pendapatan maupun pengeluaran finansial, namun jumlah unit yang tersalurkan tetap diakumulasikan ke dalam statistik metrik *dashboard*.

## 13. Ringkasan Aktivitas (*Dashboard*)

Halaman *dashboard* menyajikan statistik kinerja yang disesuaikan dengan peran pengguna.

### Dashboard Pembeli

Menampilkan indikator utama berupa:

* Total pengeluaran dari transaksi selesai yang pembayarannya telah tercatat.
* Total nilai penghematan berdasarkan selisih harga normal terhadap harga penawaran.
* Total kuantitas unit produk yang telah diterima.

### Dashboard Penyedia

Menampilkan indikator utama berupa:

* Akumulasi pendapatan dari transaksi berbayar yang telah rampung.
* Total nilai harga normal dari seluruh produk yang berhasil disalurkan.
* Akumulasi nilai diskon atau penghematan yang diberikan kepada pembeli.
* Total kuantitas unit produk yang telah terdistribusi.

Pesanan yang masih berstatus menunggu konfirmasi ataupun siap diambil belum dihitung ke dalam metrik transaksi selesai. Transaksi gratis tidak memengaruhi angka pendapatan maupun pengeluaran, tetapi tetap berkontribusi pada total unit dan nilai normal produk tersalurkan sesuai formula perhitungan *backend*. Seluruh angka pada *dashboard* diambil langsung dari layanan *backend* tanpa kalkulasi ulang di sisi *frontend*.

## 14. Basis Data dan Proses Migrasi

Penyimpanan data aplikasi bertumpu pada PostgreSQL. Eksekusi skrip migrasi dilakukan menggunakan perintah:

```powershell
npm run db:migrate
```

Skrip migrasi tersebut menyiapkan skema tabel autentikasi serta alur transaksi tanpa menghapus data maupun kata sandi yang sudah tersimpan sebelumnya.

Daftar tabel utama yang diverifikasi:

* `detail_pesanan`
* `pengambilan`
* `pengguna`
* `penawaran`
* `penyedia`
* `pesanan`

Atribut kolom tambahan yang turut diperiksa:

* `penawaran.versi`
* `penawaran.foto`
* `pesanan.status_pembayaran`
* `detail_pesanan.nama_penawaran`

Validasi struktur dan isi basis data dijalankan melalui pgAdmin serta kueri `SELECT`. Segala bentuk perubahan status transaksi wajib diproses melalui alur aplikasi, bukan melalui manipulasi langsung via perintah SQL.

## 15. Evaluasi Pengujian Integrasi

Pengujian menyeluruh dilaksanakan pada lingkungan lokal dengan menghubungkan layanan *backend*, antarmuka *frontend*, dan basis data PostgreSQL.

### Matriks Hasil Pengujian

| Skenario Pengujian | Status Hasil |
|---|---|
| Layanan *backend* aktif | Berhasil |
| Konektivitas basis data | Berhasil |
| Akses endpoint `/api/health` | Berhasil |
| Permintaan API tanpa token autentikasi | Mengembalikan kode `AUTH_REQUIRED` |
| Penerusan *proxy* Vite menuju *backend* | Berhasil |
| Akses antarmuka *frontend* | Berhasil |
| Akses halaman pesanan oleh pengunjung (*guest*) | Dialihkan ke halaman login |
| Pendaftaran dan login akun pembeli | Berhasil |
| Pendaftaran dan login akun penyedia | Berhasil |
| Proses verifikasi akun penyedia | Berhasil |
| Pembuatan tiga data penawaran | Berhasil |
| Pembaruan nominal harga penawaran | Berhasil |
| Fitur pencarian pada katalog | Berhasil |
| Penyaringan kategori dan paginasi | Berhasil |
| Pembuatan transaksi pesanan berbayar | Berhasil |
| Pembatalan pesanan oleh pembeli | Berhasil |
| Penerimaan pesanan oleh penyedia | Berhasil |
| Pembaruan status siap diambil | Berhasil |
| Validasi serah terima dan pembayaran | Berhasil |
| Penyelesaian transaksi pesanan berbayar | Berhasil |
| Verifikasi metrik *dashboard* pembeli | Sesuai ekspektasi |
| Verifikasi metrik *dashboard* penyedia | Sesuai ekspektasi |
| Penolakan transaksi pesanan gratis | Berhasil |
| Penyelesaian transaksi pesanan gratis | Berhasil |
| Verifikasi *dashboard* untuk pesanan gratis | Sesuai ekspektasi |
| Kompilasi *build* *frontend* | Berhasil |
| Pratinjau (*preview*) hasil *build* *frontend* | Berhasil |
| Kompilasi *build* dari direktori akar proyek | Berhasil |
| Menjalankan aplikasi terpadu via `start:local` | Berhasil |

### Simulasi Perhitungan Transaksi

Skenario uji menggunakan item penawaran **Paket Roti Integrasi** dengan rincian:

* **Harga normal:** Rp20.000
* **Harga penawaran setelah pembaruan:** Rp7.000
* **Jumlah pesanan:** 2 paket

Rincian hasil kalkulasi sistem:

| Komponen Perhitungan | Nilai |
|---|---:|
| Total nilai harga normal | Rp40.000 |
| Total nilai transaksi | Rp14.000 |
| Total penghematan | Rp26.000 |
| Jumlah stok awal | 5 |
| Sisa stok pascapemesanan | 3 |

Seluruh kalkulasi di atas mengacu pada nilai harga dan kuantitas yang terekam secara sah dalam transaksi.

## 16. Kompilasi *Build* dan Pratinjau (*Preview*)

### Kompilasi Build Frontend

Dari dalam direktori `frontend`, jalankan:

```powershell
npm run build
```

Proses ini akan menghasilkan berkas statis siap produksi di dalam folder:

```text
frontend/dist/
```

### Pratinjau Hasil Build Frontend

Masih di dalam direktori `frontend`, jalankan:

```powershell
npm run preview
```

Tampilan pratinjau dapat diakses melalui tautan:

```text
http://127.0.0.1:4173/
```

### Kompilasi Build dari Direktori Utama

Dari folder utama proyek, jalankan:

```powershell
npm run build
```

Perintah tersebut secara otomatis memicu proses *build* pada subdirektori *frontend*.

### Menjalankan Aplikasi Terpadu via Express

Dari folder utama proyek, jalankan:

```powershell
npm run start:local
```

Aplikasi penuh dapat dibuka pada alamat:

```text
http://127.0.0.1:3000/
```

Pada mode operasional ini, Express bertindak melayani berkas statis *frontend* hasil kompilasi *build* sekaligus menjalankan layanan *backend* API. Pastikan peladen pengembangan *backend* tidak dijalankan bersamaan dengan `start:local` apabila keduanya dikonfigurasi menggunakan nomor *port* yang identik.

## 17. Batasan Implementasi Saat Ini

Beberapa keterbatasan teknis pada versi integrasi ini antara lain:

1. Penyimpanan sesi *frontend* masih berbasis memori aplikasi sehingga pengguna perlu melakukan login ulang setiap kali halaman dimuat ulang.
2. Belum tersedia integrasi dengan gerbang pembayaran (*payment gateway*) pihak ketiga.
3. Pencatatan status pembayaran masih mengandalkan konfirmasi manual di dalam alur aplikasi.
4. Belum dilengkapi mekanisme verifikasi alamat surel (*email verification*).
5. Belum tersedia fitur pemulihan atau pengaturan ulang kata sandi (*reset password*).
6. Pembaruan status data belum berjalan secara *real-time* (seperti menggunakan WebSocket).
7. Statistik *dashboard* sepenuhnya bergantung pada catatan transaksi tersimpan serta aturan kalkulasi *backend*.
8. Pengujian pada lingkungan lokal belum mencakup pengujian keamanan menyeluruh maupun uji beban (*load testing*) skala produksi.

## 18. Kebijakan Keamanan dan Tata Kelola Data

Standar keamanan yang diterapkan dalam pengembangan meliputi:

* Token autentikasi tidak pernah dicantumkan ke dalam berkas dokumentasi.
* Kata sandi pengguna maupun basis data tidak ditulis pada berkas README.
* Seluruh validasi logika transaksi dipusatkan pada sisi *backend*.
* Otorisasi peran pengguna selalu diverifikasi sebelum memberikan akses ke halaman terbatas.
* Hanya mitra penyedia berstatus terverifikasi yang diizinkan mengelola daftar penawaran.
* Akses terhadap riwayat dan detail pesanan dibatasi ketat sesuai kepemilikan akun.
* Penanganan konflik versi data dan sinkronisasi stok dikendalikan oleh peladen.
* Berkas `.env`, direktori `node_modules`, serta artefak hasil *build* dikecualikan dari pelacakan *commit* Git.

## 19. Penutup

Pelaksanaan integrasi pada Bab 10 berhasil memadukan antarmuka Vue 3, peladen Express, dan basis data PostgreSQL menjadi satu kesatuan aplikasi SisaBaik yang fungsional—mencakup fitur autentikasi, manajemen penawaran, alur pemesanan, serah terima, pencatatan pembayaran, hingga *dashboard* berbasis peran.

Seluruh tahapan *build* dari direktori *frontend* maupun direktori akar proyek telah berjalan tanpa kendala, disertai keberhasilan uji coba melalui peladen pengembangan, mode pratinjau, serta server terpadu Express. Dengan demikian, pengembangan *full stack* pada Bab 10 telah memenuhi target implementasi serta pengujian fungsionalitas utama sesuai panduan modul.