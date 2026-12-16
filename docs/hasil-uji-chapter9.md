# Dokumentasi Hasil Pengujian — Bab 9: Pengembangan Antarmuka Pengguna Berbasis Vue

Dokumen ini merangkum catatan evaluasi atas penerapan antarmuka sisi klien (*frontend*) aplikasi SisaBaik yang dibangun menggunakan kerangka kerja Vue 3, Vite, dan Tailwind CSS berdasarkan panduan pada Bab 9.

## 1. Detail Pelaksanaan Pengujian

* **Pelaksana Uji:** Mahasiswa / Tim Pengembang SisaBaik
* **Referensi Commit:** `feat: build SisaBaik Vue components`
* **Spesifikasi Lingkungan:**
  * Node.js: v22.18.0
  * npm: 10.9.2

## 2. Evaluasi Fungsionalitas Komponen & Fitur

Proses pengujian dijalankan secara lokal melalui server pengembangan Vite (`http://localhost:5173`) sekaligus memverifikasi tahapan kompilasi *build* produksi. Rincian temuan pengujian meliputi:

* **Katalog serta Interaksi Pencarian & Penyaringan:** Komponen daftar penawaran mampu merespons kata kunci pencarian dan opsi filter kategori secara langsung (*real-time*). Data bawaan dari *fixture* lokal berhasil dimuat secara optimal di memori peramban.
* **Tampilan Keadaan Kosong (*Empty State*):** Antarmuka kondisi kosong lengkap dengan grafis SVG muncul secara tepat ketika kueri pencarian tidak menghasilkan kecocokan maupun saat daftar produk belum tersedia.
* **Pengisian Formulir Valid:** Formulir input makanan berlebih (*surplus*) menerima masukan dengan baik, menerapkan validasi reaktif, dan sukses menambahkan entri baru ke dalam *state* lokal melalui mekanisme `emits`.
* **Penanganan Formulir Tidak Valid:** Sistem validasi efektif memblokir pengiriman data apabila ditemukan kolom wajib yang belum terisi atau format masukan yang keliru, disertai kemunculan notifikasi kesalahan yang informatif.
* **Mekanisme Aliran Data (`Props` & `Emits`):** Pertukaran data antarkomponen berlangsung sesuai rancangan. Komponen induk menyalurkan data penawaran ke komponen anak lewat `props`, sementara peristiwa penambahan entri maupun pembaruan filter diteruskan kembali ke induk menggunakan `emits`.
* **Kalkulasi Ringkasan Pembeli dan Penyedia:** Komponen ringkasan menghitung secara otomatis jumlah penawaran aktif, volume makanan surplus yang berhasil diselamatkan, serta akumulasi estimasi nilai secara reaktif merujuk pada data *fixture* lokal di memori.

## 3. Lampiran Bukti Visual (Daftar Tangkapan Layar)

Berikut merupakan daftar tangkapan layar yang telah dikonfirmasi keberadaannya pada folder kerja:

1. Antarmuka Katalog Penawaran Makanan Surplus
2. Antarmuka Kondisi Kosong (*Empty State*)
3. Mekanisme Validasi Formulir Tidak Valid (Notifikasi kesalahan input)
4. Proses Pengiriman Formulir Valid (Penambahan data penawaran berhasil)
5. Penyesuaian Tata Letak Responsif pada Layar Seluler (*Mobile View*)
6. Log Terminal saat Eksekusi *Build* Produksi (`npm run build`)

## 4. Tinjauan Arsitektur dan Aspek Keamanan

* Pada tahapan modul ini, aplikasi peramban belum terhubung dengan layanan API *backend* eksternal; seluruh pengelolaan *state* sepenuhnya beroperasi secara lokal di memori peramban memanfaatkan data *fixture*.
* Sistem *backend* yang dikembangkan pada Modul 8 tetap mengelola fitur registrasi mandiri, verifikasi mitra penyedia, proses autentikasi, serta hak akses (*otorisasi*). Penghubungan penuh antara antarmuka Vue 3 dan layanan *backend* dijadwalkan pada sesi atau modul selanjutnya.
* Seluruh berkas dokumentasi maupun kode sumber *frontend* dipastikan bebas dari informasi kredensial sensitif seperti berkas konfigurasi `.env` *backend*, kata sandi, nilai *hash*, token JWT, maupun data pengguna asli.