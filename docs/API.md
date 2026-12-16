# Panduan Teknis API SisaBaik

Dokumen ini menguraikan daftar endpoint, struktur data (*payload*), standar keamanan, serta regulasi visibilitas data pada sistem API SisaBaik.

## Endpoint Pendaftaran Akun

Untuk memisahkan kebutuhan data setiap pengguna, SisaBaik menyediakan dua jalur registrasi khusus:

1. **Pendaftaran Akun Konsumen**
   * `POST /api/auth/register/consumer`
   * Digunakan untuk membuat akun baru bagi pengguna umum atau pembeli.

2. **Pendaftaran Akun Penyedia**
   * `POST /api/auth/register/provider`
   * Digunakan untuk mendaftarkan mitra penyedia makanan dengan melampirkan detail identitas usaha.

## Atribut Profil & Data Usaha

Struktur *payload* untuk keperluan pendaftaran mitra penyedia maupun pembaruan informasi bisnis meliputi parameter berikut:
* `business_name` (string, wajib): Nama resmi perusahaan atau nama merek dagang.
* `business_category` (string, wajib): Klasifikasi bidang kuliner (seperti Bakery, Restoran, atau Katering).
* `address` (string, wajib): Lokasi fisik tempat usaha beroperasi.
* `operational_hours` (string/object): Jadwal operasional pengambilan makanan berlebih (*surplus*).

## Kode Status Kesalahan (Error)

Respons ketika terjadi kegagalan sistem akan menggunakan kode status HTTP baku berikut:
* `400 Bad Request`: Data masukan tidak lolos validasi atau struktur *payload* keliru.
* `401 Unauthorized`: Kredensial atau token akses tidak dilampirkan, tidak sah, maupun sudah habis masa berlakunya.
* `403 Forbidden`: Pengguna tidak memiliki otorisasi yang memadai (contohnya akun mitra yang masih dalam proses verifikasi).
* `404 Not Found`: Alamat endpoint atau data yang diminta tidak tersedia.
* `429 Too Many Requests`: Jumlah permintaan melebihi kuota batas laju (*rate limit*) yang diizinkan.
* `500 Internal Server Error`: Terjadi gangguan internal yang tidak terduga pada sisi peladen (*server*) atau basis data.

## Pembatasan Laju Permintaan (Rate Limiting)

Kebijakan pembatasan trafik API diterapkan secara terpisah sesuai karakteristik endpoint:
* **Endpoint Publik / Umum**: Menggunakan ambang batas standar untuk mendukung kelancaran penelusuran katalog.
* **Endpoint Autentikasi & Transaksi**: Menerapkan ambang batas yang jauh lebih ketat untuk memitigasi risiko serangan *brute-force* dan manipulasi transaksi.

## Hak Akses & Cakupan Pesanan

Otorisasi terhadap data pesanan diatur secara ketat berdasarkan peran serta kepemilikan akun:
* **Konsumen**: Dibatasi hanya untuk mengakses, membuat, dan membatalkan transaksi yang dibuat oleh akunnya sendiri.
* **Penyedia**: Hanya memiliki wewenang untuk memproses pesanan yang ditujukan pada daftar produk atau gerainya sendiri.

## Regulasi Tampilan Katalog Publik

* Endpoint katalog publik (seperti `GET /api/catalog`) secara eksklusif hanya memuat daftar makanan dari **mitra penyedia yang telah terverifikasi dan disetujui**.
* Produk dari mitra yang status akunnya masih dalam tahap peninjauan akan disembunyikan secara otomatis dari tampilan publik.