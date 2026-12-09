[README.md](https://github.com/user-attachments/files/36086465/README.md)
# RE:CYCLES

Website penukaran botol plastik menjadi saldo untuk mahasiswa Universitas Nusantara PGRI Kediri.

Mahasiswa menyetor botol plastik di mesin kampus. Mesin menghitung botol dan mengubahnya menjadi rupiah (Rp 250 per botol). Saldo masuk ke akun, lalu bisa ditarik tunai atau ditukar dengan merchandise.

Repositori ini berisi **antarmuka frontend**. Backend, integrasi SIAKAD, dan perangkat mesin belum termasuk (lihat [Status](#status)).

## Aturan penukaran

- Harga: Rp 250 per botol.
- Jenis: botol plastik saja.
- Akun: mahasiswa aktif, diverifikasi lewat NPM (SIAKAD).
- Mesin: Senin sampai Jumat, pada jam kuliah dan jam kerja.
- Tarik tunai: minimal Rp 20.000.
- Merchandise: pilih tunai atau merchandise per penarikan, tidak bisa keduanya.
- Poin: setiap saldo yang terkumpul dikonversi menjadi poin.

## Fitur

| Halaman | Isi |
| --- | --- |
| Landing | Pengenalan, simulator saldo 12 minggu, cara kerja, aturan, jadwal mesin |
| Akun | Masuk dan daftar 3 langkah (data, verifikasi NPM, kata sandi) |
| Dasbor | Saldo, cincin progres menuju batas tarik tunai, grafik botol per minggu, riwayat |
| Setor | Kode QR dinamis (berganti tiap 60 detik) dan kartu sesi setoran |
| Tarik | Tarik tunai atau merchandise, dan pelacak status penarikan |
| Poin | Jumlah poin dan cara kerjanya |
| Mesin | Jadwal hari ini dan daftar titik mesin |

Tersedia mode terang dan gelap. Di ponsel, menu akun tampil sebagai bar bawah.

## Teknologi

- HTML, CSS, dan JavaScript tanpa framework, dalam satu file.
- [GSAP](https://gsap.com) dan ScrollTrigger untuk animasi.
- [Chart.js](https://www.chartjs.org) untuk diagram.
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) untuk kode QR.
- Font Bricolage Grotesque dan Figtree (Google Fonts).

Library dimuat dari CDN, jadi halaman butuh koneksi internet.

## Menjalankan

1. Simpan berkas halaman sebagai `index.html`.
2. Buka `index.html` di browser. Tidak ada proses build.

Untuk server lokal (opsional):

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Mengisi data nyata

Data yang belum tersedia ada di objek `CONFIG` pada bagian atas `<script>`:

```js
const CONFIG = {
  harga: 250,
  minTarik: 20000,
  machines: [],  // [{ nama: "...", lokasi: "..." }]
  merch: []      // [{ nama: "...", harga: 0 }]
};
```

Selama `machines` dan `merch` kosong, halaman menampilkan keadaan kosong yang sesuai. Semua angka akun (saldo, botol, poin) dimulai dari nol, tanpa data contoh.

## Status

Ini tampilan frontend. Hal-hal berikut masih perlu dibuat sebelum dipakai sungguhan:

- **Verifikasi SIAKAD dan login:** saat ini hanya memeriksa format NPM (angka, minimal 8 digit) di sisi browser. Perlu diganti dengan panggilan ke server.
- **Kode QR:** isinya teks biasa (`RECYCLES|NPM|waktu`) dan bisa dipalsukan. Server harus menandatangani kode dan menolak kode yang kedaluwarsa.
- **Penyimpanan data:** data hanya ada di memori halaman, jadi hilang saat halaman dimuat ulang. Perlu sesi dan basis data.
- **Mesin:** sesi setoran belum menerima data dari mesin.
- **Penarikan:** permintaan belum diproses atau disetujui oleh admin.
- **Anti-curang:** batas harian, deteksi jenis botol, dan penanganan mesin offline dikerjakan di backend dan mesin.

## Struktur

```
.
├── index.html   # seluruh antarmuka (HTML, CSS, JS)
└── README.md
```
