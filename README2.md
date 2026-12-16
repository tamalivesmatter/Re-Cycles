# RE:CYCLES — Panduan Fitur, Arsitektur, & Langkah Selanjutnya

Slogan: **Recycle Today, Earn Tomorrow**. Prototipe daur ulang botol plastik kampus UN PGRI Kediri: setor botol, saldo/poin masuk, lalu **tarik saldo** atau **tukar reward**.

## 1. Fitur Website

### 1.1 Halaman Publik (index.html — Eco-Brutalist Editorial)
- **Hero**: kicker `RE:CYCLE ♻️ — Recycle Today, Earn Tomorrow`, judul **"Botol bekas jadi Reward"**, deskripsi "Cukup tap KTM, saldo masuk otomatis", CTA **Daftar pakai NPM** dan **Hitung saldoku**
- **Dua opsi penukaran di hero**: **Uang** (+1 poin, ke payment gateway) dan **Merchant** (tukar poin → tumbler)
- **Statistik dampak**: contoh 128.460 botol terkumpul, 3.212 kg plastik, Rp32,1jt saldo, 1.840 mahasiswa aktif (data placeholder)
- **Kalkulator saldo**: geser slider "Botol per minggu", hitung saldo 12 minggu ke depan, grafik Chart.js, metode DANA/GoPay/Bank
- **Empat langkah cara kerja**: Daftar NPM & email → Setor botol di mesin → Mesin hitung, saldo masuk → Tarik atau tukar
- **Verifikasi NPM (SIAKAD)**: form cek NPM 8–12 digit, status aktif dicek ke SIAKAD (simulasi demo)
- **Email pribadi untuk verifikasi**: kode verifikasi 6 digit dikirim ke email pribadi (mode demo: kode apa saja)
- **Syarat tarik saldo**: minimal Rp20.000 (80 botol), metode DANA/GoPay/Bank, biaya admin Rp0, maksimal 1×24 jam kerja, saldo berlaku 12 bulan
- **Jadwal dan lokasi mesin**: Gedung A (07.30–16.00), Perpustakaan (08.00–16.00), Kantin Utama (07.30–15.00), Senin–Jumat buka, Sabtu/Minggu tutup
- **FAQ**: 8 pertanyaan botol, nilai, masa aktif, NPM tidak terbaca, frekuensi tarik, merchandise, saldo hangus
- **Final CTA**: "Botol di tas? Jadikan saldo." dengan dua opsi (Uang → payment gateway, Merchant → tukar poin → tumbler)
- **Navigasi mobile**: burger menu di bawah 980px
- **Aset**: logo & maskot WebP transparan (`assets/`)

### 1.2 Halaman Masuk (login.html — Swiss Transaction)
- Masuk dengan NPM 8–12 digit dan password minimal 6 karakter
- Validasi per field dengan pesan error yang jelas, tidak hanya warna
- Tautan ke dashboard demo untuk calon pengguna yang belum punya akun
- Logo memakai `assets/logo-light.webp` (varian terang) agar terbaca di panel hijau
- Catatan: data tidak dikirim ke server, hanya disimpan di browser ini (demo)

### 1.3 Dashboard Transaksi (app.html — Swiss Transaction)
- **Saldo dan poin**: tampilan besar, nominal uang rata kanan (tabular-nums), poin terpisah dari saldo
- **QR setor pribadi**: kode QR ilustrasi untuk ditunjukkan ke mesin (tidak dapat dipindai di demo)
- **Dampak pribadi**: botol terkumpul, setoran, poin sejak bergabung
- **Riwayat transaksi**: filter Semua / Setoran / Penarikan, ID transaksi, waktu, status Berhasil/Diproses/Gagal
- **Penarikan (2 opsi)**:
  1. **Tarik Saldo** — form nominal, metode DANA/GoPay/Bank, nomor tujuan, nama pemilik, ringkasan, dialog konfirmasi, struk digital. Minimal Rp20.000.
  2. **Tukar Reward** — tukar **500 poin** dengan **Tumbler RE:CYCLES**; **500 poin setara saldo Rp20.000**. Penukaran hanya memotong poin, saldo tidak berkurang. Reward diklaim di helpdesk kampus.
- **Keamanan transaksi**: tombol dikunci saat proses, cegah klik ganda, saldo/poin tidak cukup ditolak, reset data demo di footer
- **Riwayat reward**: transaksi tampil `−500 poin` dan masuk filter "Penarikan"

### 1.4 Animasi & Interaksi (GSAP dari CDN)
- **Landing page**: klik visual botol di hero → animasi scale+rotate + fade out
- **Dashboard**: klik nominal saldo → animasi "dissect" dengan background amber & shadow, lalu kembali
- **Navigasi**: burger menu mobile (toggle `aria-expanded`, tutup saat link diklik)
- Semua memakai GSAP dari CDN; login tidak memakai dependency JavaScript

## 2. Arsitektur

### 2.1 Bentuk
- Situs **statis** satu domain, **tanpa build step**, link relatif.
- Dua lapis desain: **Eco-Brutalist Editorial** (publik) dan **Swiss Modernism** (transaksi).
- Tidak ada backend. Semua state disimpan di **`localStorage`** browser.

### 2.2 File
```
index.html            Landing publik (style inline, eco-brutalist)
login.html            Masuk (memuat swiss.css)
app.html              Dashboard + Penarikan (memuat swiss.css)
swiss.css             Style bersama login & dashboard
assets/               logo.webp, logo-light.webp, maskot-1.webp, maskot-2.webp
design-system/re-cycles/MASTER.md   Token & aturan desain
README.md / README2.md
recycles_presentasi.html / .docx    Panduan presentasi + Q&A
```

### 2.3 Kunci `localStorage`
| Kunci | Isi |
|---|---|
| `recycles_user` | `{ name, npm }` |
| `recycles_balance` | saldo rupiah (default 47250) |
| `recycles_points` | poin (default 189) |
| `recycles_tx` | array transaksi (setoran, tarik, reward, bonus) |

Transaksi reward memakai field `points` (bukan `amount`) sehingga tampil `−N poin` dan dihitung sebagai "keluar".

### 2.4 Alur pendaftaran
Email pribadi + NPM → cek NPM ke SIAKAD (simulasi) → kirim kode 6 digit → verifikasi → `app.html`.

## 3. Panduan Website (Bagaimana Menggunakannya)

### 3.1 Jalankan Lokal
```bash
cd /path/ke/unslop
python3 -m http.server 8000
```
Buka `http://localhost:8000` di browser.

### 3.2 Flow Presentasi (9 langkah)
1. Buka `index.html`, tunjukkan hero `RE:CYCLE ♻️ / Botol bekas jadi Reward` dan statistik dampak
2. Klik "Daftar pakai NPM", isi email pribadi + NPM
3. Klik "Cek NPM dan Kirim Verifikasi", masukkan kode verifikasi 6 digit (demo)
4. Arahkan ke `app.html` — lihat dashboard: saldo, poin, QR, riwayat
5. Buka menu **Penarikan** → tab **Tarik Saldo**, isi nominal, pilih metode, isi nomor tujuan & nama, konfirmasi, lihat struk
6. Masih di **Penarikan** → tab **Tukar Reward**, tunjukkan tumbler 500 poin (= Rp20.000) dan alur konfirmasi (butuh poin ≥500)
7. Lihat riwayat: transaksi tarik (`−Rp`) dan reward (`−poin`) muncul
8. Kembali ke `index.html` untuk FAQ dan jadwal mesin
9. Klik "Sudah punya akun? Masuk" → `login.html` → `app.html`

### 3.3 Deploy
- **GitHub Pages**: push repo, Settings → Pages → branch `main`, folder `/ (root)`, Save. Situs: `https://<user>.github.io/<repo>/`
- **Vercel**: import repo, Framework **Other**, Build command kosong, Output directory root, Deploy
- **Netlify**: import repo, publish directory root (`netlify.toml` sudah `publish = "."`)

### 3.4 Catatan Penting
- Semua data (saldo Rp47.250, poin 189, riwayat, mesin) adalah **data demo/prototipe**, disimpan di `localStorage`, **bukan server asli**
- Poin demo awal **189** (< 500), jadi penukaran tumbler menampilkan kekurangan poin. Untuk demo sukses, set `recycles_points` ≥ 500 di `localStorage` atau lewat tombol reset yang disesuaikan
- Tidak ada transaksi uang nyata, tidak ada email yang benar-benar terkirim
- Jangan masukkan data pribadi asli saat presentasi kelas

## 4. Langkah Selanjutnya jika Dilirik ke Produksi

### 4.1 Data Kampus yang Perlu Disiapkan
- Data SIAKAD mahasiswa aktif (NPM valid, status cuti/lulus)
- Data mesin setor: lokasi, jam operasional, kapasitas per shift
- Nilai per botol (Rp250 di prototipe) dan konversi poin (500 poin = Rp20.000 di prototipe)
- Biaya admin penarikan (Rp0 di prototipe)
- Masa berlaku saldo (12 bulan di prototipe)
- Daftar & stok merchandise reward (tumbler, tote bag, kaos)

### 4.2 Backend yang Perlu Dibangun
- **API integrasi SIAKAD**: verifikasi NPM (aktif, bukan cuti/lulus)
- **Backend penarikan**: transfer DANA/GoPay/bank, simpan riwayat
- **Backend reward**: stok tumbler, klaim, status pengiriman/pengambilan
- **Payment gateway**: DANA, GoPay, transfer bank (BCA/BRI/BNI/Mandiri)
- **Verifikasi email**: kirim kode 6 digit ke email pribadi
- **Database user**: akun, saldo, poin, riwayat per user
- **Audit keamanan**: rate limit, lockout, session security, PIN/OTP penarikan

### 4.3 Desain & UI
- Template email verifikasi & struk penarikan
- Notifikasi push/email (saldo, transaksi, masa aktif)
- Dark mode opsional untuk dashboard (bukan default layar pembayaran)
- Uji responsive 375/768/1024/1440 dan screen reader
- Uji `prefers-reduced-motion`

### 4.4 Legal & Kebijakan
- Persetujuan universitas, izin nama & logo
- Privacy Policy (data mahasiswa, email, transaksi)
- Terms of Service (minimal tarik, masa berlaku, batas frekuensi, ketentuan reward)
- Data retention (penyimpanan & penghapusan setelah lulus/cuti)

### 4.5 Skalabilitas
- Multi-campus dengan konfigurasi berbeda
- Inventory merchandise & reward
- Mobile app/PWA
- Integrasi single sign-on SIAKAD dan kalender mesin

### 4.6 Budget Estimasi (Prototipe → Produksi)
| Item | Estimasi Biaya | Catatan |
|---|---|---|
| Domain (.id/.ac.id) | Rp100.000–200.000/tahun | Tergantung ekstensi |
| Backend server (VPS) | Rp500.000–2.000.000/tahun | Tergantung traffic |
| Database (managed) | Rp300.000–1.000.000/tahun | PostgreSQL/MySQL |
| Payment gateway | Per-transaction | Fee per penarikan |
| Verifikasi email/SMS | Per-SMS | Sesuai paket pengirim |
| Desain UI/UX | Proyek | Satu kali atau retainer |
| Legal & izin | Proyek | Tergantung universitas |
| **Total per tahun** | **Rp1.000.000–5.000.000+** | **Estimasi proyeksi** |

## 5. Struktur Repositori Ini

```
unslop/
├── index.html        → Landing page publik (eco-brutalist)
├── login.html        → Halaman masuk demo NPM+password
├── app.html          → Dashboard + Penarikan (swiss modernism)
├── swiss.css         → Stylesheet bersama login & dashboard
├── assets/
│   ├── logo.webp         → Logo transparan (latar terang)
│   ├── logo-light.webp   → Logo varian terang (latar hijau)
│   ├── maskot-1.webp     → Maskot transparan
│   └── maskot-2.webp     → Maskot transparan
├── design-system/
│   └── re-cycles/
│       └── MASTER.md → Token, komponen, aturan desain
├── robots.txt        → Perizinan crawling sederhana
├── netlify.toml      → Konfigurasi deploy Netlify
├── README.md         → Cara jalan + deploy
├── README2.md        → File ini: fitur, arsitektur, langkah lanjut
├── recycles_presentasi.docx → Word panduan presentasi + Q&A
└── recycles_presentasi.html → HTML sumber panduan presentasi
```

## 6. Checklist sebelum Produksi

- [ ] Ganti semua data placeholder dengan data asli kampus UN PGRI Kediri
- [ ] Pasang validasi NPM ke API SIAKAD asli (real-time)
- [ ] Bangun backend penarikan saldo + integrasi payment gateway
- [ ] Bangun backend reward (stok tumbler, klaim, status)
- [ ] Tetapkan konversi poin resmi (500 poin = Rp20.000 di prototipe)
- [ ] Siapkan email helpdesk resmi dan kontak admin
- [ ] Sesuaikan ketentuan saldo, poin, dan masa berlaku
- [ ] Uji keamanan: rate limit, lockout, session security
- [ ] Uji aksesibilitas & layar kecil (375/768/1024/1440)
- [ ] Uji screen reader (NVDA/TalkBack)
- [ ] Uji `prefers-reduced-motion`
- [ ] Tulis Privacy Policy dan Terms of Service
- [ ] Dapatkan persetujuan formal Universitas Nusantara PGRI Kediri
- [ ] Luncurkan beta terbatas (tim & dosen), lalu publik

---
*Dokumen ini memantau perkembangan RE:CYCLES dari prototipe kelas menuju realisasi produksi. Setiap bagian bisa dikembangkan bertahap sesuai prioritas dan budget.*
