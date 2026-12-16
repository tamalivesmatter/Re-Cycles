# RE:CYCLES

Prototipe landing page dan dashboard setor botol plastik untuk mahasiswa Universitas Nusantara PGRI Kediri. Slogan: **Recycle Today, Earn Tomorrow**.

## Halaman

| File | Isi |
|---|---|
| `index.html` | Landing page publik: hero (`Botol bekas jadi Reward`), statistik dampak, kalkulator saldo, cara kerja (tap KTM), pendaftaran NPM + email pribadi + kode verifikasi + verifikasi SIAKAD, syarat tarik saldo, jadwal mesin, FAQ |
| `login.html` | Halaman masuk dengan NPM (demo, tanpa backend) |
| `app.html` | Dashboard transaksi: saldo, poin, QR setor, dampak, riwayat, **Penarikan** (Tarik Saldo + Tukar Reward) |
| `swiss.css` | Style bersama untuk halaman login dan dashboard |
| `assets/` | Logo dan maskot (WebP transparan): `logo.webp`, `logo-light.webp`, `maskot-1.webp`, `maskot-2.webp` |
| `design-system/re-cycles/MASTER.md` | Token, komponen, dan aturan desain untuk halaman berikutnya |
| `README2.md` | Panduan fitur, cara pakai, arsitektur, dan langkah lanjut ke produksi |
| `recycles_presentasi.html` / `.docx` | Panduan presentasi kelas + Q&A |
| `robots.txt` | Perizinan crawling sederhana |

Semua halaman memakai satu domain dan link relatif. Tidak ada build step.

## Penarikan: dua opsi

Menu **Penarikan** di dashboard punya dua pilihan:

1. **Tarik Saldo** — tunai ke DANA, GoPay, atau bank. Minimal Rp20.000 per penarikan, proses maksimal 1×24 jam kerja.
2. **Tukar Reward** — tukar **500 poin** dengan Tumbler RE:CYCLES. 500 poin setara saldo Rp20.000. Penukaran hanya memotong poin, saldo tidak berkurang. Reward diklaim di helpdesk kampus.

## Fleksibel di semua perangkat

Layout responsif untuk Android, iOS, tablet, dan desktop: 320, 375, 414, 768, 1024, 1440 px tanpa scroll horizontal. Kontrol sentuh minimal 44px, font input 16px agar iOS tidak auto-zoom, memakai `100dvh` untuk dialog, dan menghormati `prefers-reduced-motion`. Menu navigasi landing berubah menjadi burger di bawah 980px.

## Palet warna

Diambil dari aset desain: paper `#f0eae8`, ink `#2a2914`, green `#576238`, amber `#ffda5f`, amber-on-dark `#ffcc4d`, red `#9c2a1d`. Amber hanya untuk uang/poin dan perhatian.

## Menjalankan lokal

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`.

## Demo

- **Pendaftaran** (`index.html#daftar`): masukkan email pribadi + NPM; verifikasi NPM + SIAKAD disimulasikan; kode verifikasi 6 digit apa saja; kode tidak benar-benar dikirim ke email; redirect ke `app.html`. Tidak terhubung backend.
- Login menerima NPM 8–12 digit dan password minimal 6 karakter. Data tidak dikirim ke server.
- Saldo awal Rp47.250, poin 189, dan riwayat contoh disimpan di `localStorage`.
- **Tarik saldo** memotong saldo demo dan menambah transaksi berstatus "Diproses".
- **Tukar reward** memotong 500 poin dan menambah transaksi "Tukar reward · Tumbler". Karena poin demo awal 189 (<500), tombol menampilkan kekurangan poin; untuk mencoba alur sukses, isi poin ≥500 lewat `localStorage` (`recycles_points`) atau ubah seed.
- Tombol **Reset data demo** di footer dashboard mengembalikan data awal.
- QR pada dashboard hanya ilustrasi dan tidak dapat dipindai.

## Deploy

**GitHub Pages**

```bash
cd /path/ke/folder/ini
git init
git branch -M main
git add index.html login.html app.html swiss.css robots.txt README.md README2.md assets design-system recycles_presentasi.html recycles_presentasi.docx
git commit -m "Build RE:CYCLES prototype"
gh repo create recycles --public --source=. --remote=origin --push
# atau tanpa gh:
# git remote add origin https://github.com/<user>/recycles.git
# git push -u origin main
```

Di GitHub Pages: Settings → Pages → Source: Deploy from a branch → branch `main`, folder `/ (root)` → Save.

Situs: `https://<user>.github.io/<repo>/`. Jika tanpa `gh`, create repo kosong di GitHub dulu; jangan initialize dengan README/license agar push tidak konflik.

**Vercel**

1. Push folder ke repository GitHub.
2. Import repository di Vercel.
3. Framework preset: **Other**.
4. Build command dikosongkan, output directory: root.
5. Deploy.

**Netlify**

Setiap `git push` ke branch yang terhubung otomatis memicu build/deploy ulang. Tidak perlu upload manual.

1. Netlify → Add new site → Import an existing project → pilih repo GitHub.
2. Build command dikosongkan, publish directory: root (`netlify.toml` sudah menetapkan `publish = "."`).
3. Deploy. Setelah itu, push berikutnya otomatis ter-deploy.

Daftar file di repo ini: `index.html`, `login.html`, `app.html`, `swiss.css`, `assets/`, `robots.txt`, `netlify.toml`, `README.md`, `README2.md`, `design-system/`, `recycles_presentasi.html`, `recycles_presentasi.docx`.

## Catatan produksi

- Ganti data statistik, lokasi mesin, email helpdesk, dan ketentuan saldo/poin dengan data asli.
- Validasi NPM masih demo. Untuk produksi, hubungkan ke API SIAKAD dan backend penarikan/reward.
- Landing page memakai GSAP + ScrollTrigger dan Chart.js dari CDN. Dashboard memakai GSAP dari CDN untuk animasi saldo; login tidak memakai dependency JavaScript.
- Animasi: klik botol di hero landing untuk animasi putar+fade; klik nominal saldo di dashboard untuk animasi "dissect" lalu kembali.
- Aset gambar memakai WebP transparan agar menyatu dengan latar paper maupun hijau. Varian `logo-light.webp` dipakai di panel hijau halaman masuk.
