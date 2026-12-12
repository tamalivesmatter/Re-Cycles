# RE:CYCLES — Panduan Fitur, Website, & Langkah Selanjutnya

## 1. Fitur Website

### 1.1 Halaman Publik (index.html — Eco-Brutalist Editorial)
- **Hero**: Judul besar "Botol bekas. Jadi saldo.", deskripsi, CTA Daftar dengan NPM, statistik live (mesin beroperasi)
- **Statistik dampak**: 128.460 botol terkumpul, 3.212 kg plastik dialihkan, Rp32.1jt saldo, 1.840 mahasiswa aktif (data placeholder)
- **Kalkulator saldo**: Geser slider "Botol per minggu", hitung otomatis saldo 12 mingka ke depan, grafik Chart.js, metode DANA/GoPay/Bank
- **Empat langkah cara kerja**: Masukkan NPM & email → Setor botol di mesin → Mesin hitung saldo → Tarik/tukar
- **Verifikasi NPM (SIAKAD)**: Form cek NPM 8–12 digit, status aktif dicek ke SIAKAD (simulasi demo)
- **Email pribadi untuk verifikasi**: Kode verifikasi 6 digit dikirim ke email pribadi (mode demo: kode apa saja)
- **Syarat tarik saldo**: Minimal Rp20.000 (80 botol), metode DANA/GoPay/Bank, biaya admin Rp0, maksimal 1×24 jam kerja, saldo berlaku 12 bulan
- **Jadwal dan lokasi mesin**: Gedung A (07.30–16.00), Perpustakaan (08.00–16.00), Kantin Utama (07.30–15.00), Senin–Jumat bukac, Sabtu/Minggu tutup
- **FAQ**: 8 pertanyaan botol, nilai, masa aktif, NPM tidak terbaca, frekuensi tarik, merchandise, saldo hangus
- **Final CTA**: "Botol di tas? Jadikan saldo." → link ke verifikasi NPM

### 1.2 Halaman Masuk (login.html — Swiss Transaction)
- Masuk dengan NPM 8–12 digit dan password minimal 6 karakter
- Validasi per field dengan pesan error yang jelas, tidak hanya warna
- Tautan ke dashboard demo untuk calon pengguna yang belum punya akun
- Catatan: data tidak dikirim ke server, hanya disimpan di browser ini (demo)

### 1.3 Dashboard Transaksi (app.html — Swiss Transaction)
- **Saldo dan poin**: Tampilan besar, nominal uang rata kanan (tabular-nums), poin terpisah dari saldo
- **QR setor pribadi**: Kode QR ilustrasi untuk ditunjukkan ke mesin (tidak dapat dipindai di demo)
- **Dampak pribadi**: Botol terkumpul, setoran, poin sejak bergabung
- **Riwayat transaksi**: Filter Semua / Setoran / Penarikan, ID transaksi, waktu, status Berhasil/Diproses/Gagal
- **Tarik saldo**: Form nominal, metode DANA/GoPay/Bank, nomor tujuan, nama pemilik, ringkasan sebelum konfirmasi, dialog konfirmasi, struk digital dengan ID transaksi dan waktu
- **Keamanan transaksi**: Tombol dikunci saat proses, cegah double withdrawal, saldo tidak cukup ditolak, reset data demo di footer

### 1.4 Animasi Baru (dengan GSAP dari CDN)
- **Landing page**: Klik pada visual botol di hero → animasi scale+rotate + fade out
- **Dashboard**: Klik pada nominal saldo → animasi "dissect" dengan background amber & shadow, lalu kembali
- Keduanya menggunakan GSAP dari CDN (`https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js`), tidak ada dependency tambahan

## 2. Panduan Website (Bagaimana Menggunakannya)

### 2.1 Jalankan Lokal
```bash
cd /home/tamalivesmatter/unslop
python3 -m http.server 8000
```
Buka `http://localhost:8000` di browser.

### 2.2 Flow Presentasi (8 langkah)
1. Buka `index.html`, lihat hero dan statistik dampak
2. Klik "Daftar pakai NPM", isi email pribadi + NPM
3. Klik "Cek NPM dan Kirim Verifikasi", masukkan kode verifikasi 6 digit (demo)
4. Arahkan ke `app.html` — lihat dashboard: saldo, poin, QR, riwayat
5. Klik "Tarik saldo", isi nominal, pilih metode, isi nomor tujuan dan nama, konfirmasi
6. Lihat struk digital dengan ID transaksi dan waktu, saldo berkurang
7. Kembali ke `index.html` untuk FAQ dan jadwal mesin
8. Klik "Sudah punya akun? Masuk" → login.html → app.html

### 2.3 Deploy
- **GitHub Pages**: Push repo ke GitHub, Settings → Pages → branch `main`, folder `/ (root)`, Save. Situs: `https://<user>.github.io/<repo>/`
- **Vercel**: Import repo GitHub, Framework **Other**, Build command dikosongkan, Output directory: root, Deploy.

### 2.4 Catatan Penting
- Semua data (saldo Rp47.250, poin 189, riwayat, mesin) adalah **data demo/prototipe** dan disimpan di `localStorage` browser, **bukan server asli**
- Tidak ada transaksi uang nyata, tidak ada email yang benar-benar terkirim
- Gunakan data demo saat presentasi kelas, jangan masukan data pribadi asli

## 3. Langkah Selanjutnya jika Dilirusai (Prototipe → Produksi)

### 3.1 Data Kampus yang Perlu Digasih
- Data SIAKAD mahasiswa aktif (NPM valid, status cuti/lulus)
- Data mesin setor botol: lokasi lengkap, jam operasional per hari, kapasitas per shift
- Nilai per botol plastik (Rp250 dalam prototipe, sesuaikan dengan kebijakan kampus)
- Biaya admin penarikan (Rp0 dalam prototipe, bisa ditambahkan)
- Ketentuan masa berlaku saldo (12 bulan dalam prototipe, bisa diubah)
- Daftar merchandise yang bisa ditukar poin

### 3.2 Backend yang Perlu Dibangun
- **API integrasi SIAKAD**: Verifikasi NPM ke database universitas (status aktif, bukan cuti/lulus)
- **Backend penarikan saldo**: Proses transfer ke DANA/GoPay/bank, simpan riwayat transaksi
- **Payment gateway**: Integrasi DANA, GoPay, bank transfer (BCA/BRI/BNI/Mandiri)
- **Sistem verifikasi email**: Kirim kode verifikasi 6 digit ke email pribadi mahasiswa
- **Database user**: Simpan data akun, saldo, poin, riwayat per user
- **Auditas keamanan**: Rate limit kode verifikasi, lockout, session security, PIN/OTP penarikan

### 3.3 Desain & UI yang Perlu Dikembangkan
- **Email templat**: Desain email verifikasi dan struk penarikan
- **Notifikasi push/email**: Saldo menipis, transaksi berhasil, masa aktif hampir habis
- **Dark mode opsional**: Untuk dashboard (dikasih opsi, bukan default layar pembayaran)
- **Responsive yang lebih baik**: Test di 375px, 768px, 1024px, 1440px, pastikan semua elemen tidak tumpang tindih
- **Screen reader testing**: Pastikan semua elemen memiliki label yang jelas

### 3.4 Legal & Kebijakan
- **Persetujuan Universitas**: Kerjasama dengan UN PGRI Kediri, izin penggunaan nama dan logo
- **Privacy Policy**: Aturan pengumpulan data mahasiswa, penggunaan email, data saldo transaksi
- **Terms of Service**: Ketentuan penggunaan, minimal tarik, masa berlaku, batas frekuensi
- **Data retention**: Berapa lama data disimpan, hukum penghapusan data setelah mahasiswa lulus/cuti

### 3.5 Skalabilitas
- **Multi-campus**: Bisa dikembangkan untuk kampus lain dengan konfigurasi berbeda
- **Merchandise inventory**: Sistem stok dan pengelian merchandise untuk tukar poin
- **Mobile app**: Aplikasi native atau PWA untuk notifikasi dan penarikan cepat
- **Integrasi dengan aplikasi kampus**: Single sign-on via SIAKAD, kalender jam mesin

### 3.6 Budget Estimasi (Prototipe → Produksi)
| Item | Estimasi Biaya | Catatan |
|---|---|---|
| Domain (.id/.ac.id) | Rp100.000–200.000/tahun | Tergantung ekstensi |
| Backend server (VPS) | Rp500.000–2.000.000/tahun | Depend traffic |
| Database (managed) | Rp300.000–1.000.000/tahun | PostgreSQL/MySQL |
| Payment gateway | Per-transaction | Fee per withdrawal |
| Verifikasi email/SMS | Per-SMS | Sesuai paket pengirim |
| Desain UI/UX | Proyek | Satu kali atau retainer |
| Legal & izin | Proyek | Mahalnya tergantung universitas |
| **Total per tahun** | **Rp1.000.000–5.000.000+** | **Hanya estimasi proyeksi** |

## 4. Struktur Repositori Ini

```
unslop/
├── index.html        → Landing page publik (eco-brutalist)
├── login.html        → Halaman masuk demo NPM+password
├── app.html          → Dashboard transaksi (swiss modernism)
├── swiss.css         → Stylesheet bersama untuk login & dashboard
├── design-system/
│   └── re-cycles/
│       └── MASTER.md → Token, komponen, aturan desain
├── robots.txt        → Perizinan crawling sederhana
├── README.md         → Cara jalan + deploy GitHub Pages/Vercel
├── README2.md        → File ini: fitur, panduan, langkahanjutkan
├── recycles_presentasi.docx → Word dokumentasi presentasi
├── recycles_presentasi.html → HTML versi presentasi
├── original.browser.png → Screenshot browser (tidak dipush tujuan)
├── redesigned.html   → File desain alternatif (tidak dipush tujuan)
└── redesigned.png    → Gambar desain (tidak dipush tujuan)
```

File `original.browser.png`, `redesigned.html`, `redesigned.png` adalah artefak proses dan **tidak** dimaksud dipusuh ke repository tujuan.

## 5. Checklist sebelum Produksi

- [ ] Ganti semua data placeholder dengan data asli kampus UN PGRI Kediri
- [ ] Pasang validasi NPM ke API SIAKAD asli (real-time)
- [ ] Bangun backend penarikan saldo + integrasi payment gateway
- [ ] Siapkan email helpdesk resmi dan kontak admin
- [ ] Perbaiki ketentuan saldo dan masa berlaku sesuai kebijakan universitas
- [ ] Lakukan uji keamanan: rate limit, lockout, session security
- [ ] Lakukan uji aksesibilitas layar kecil (mobile: 375/768/1024/1440)
- [ ] Lakukan uji screen reader (NVDA/TalkBack)
- [ ] Lakukan uji `prefers-reduced-motion`
- [ ] Tulis Privacy Policy dan Terms of Service
- [ ] Dapatkan persetujuan formal dari Universitas Nusantara PGRI Kediri
- [ ] Luncurkan versi beta terbatas (hanya tim & dosen)
- [ ] Luncurkan publik setelah uji beta berhasil

---
*Dokumen ini dibuat untuk memantau perkembangan RE:CYCLES dari prototipe kelas menuju realizasi produksi. Setiap bagian bisa dikembangkan secara bertahap sesuai prioritas dan budget yang tersedia.*