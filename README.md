# RE:CYCLES

Prototipe landing page dan dashboard setor botol plastik untuk mahasiswa Universitas Nusantara PGRI Kediri.

## Halaman

| File | Isi |
|---|---|
| `index.html` | Landing page publik: hero, statistik dampak, kalkulator saldo, cara kerja, pendaftaran NPM + email pribadi + kode verifikasi + verifikasi SIAKAD, syarat tarik saldo, jadwal mesin, FAQ |
| `login.html` | Halaman masuk dengan NPM (demo, tanpa backend) |
| `app.html` | Dashboard transaksi: saldo, QR setor, dampak, riwayat, penarikan saldo |
| `swiss.css` | Style bersama untuk halaman login dan dashboard |
| `design-system/re-cycles/MASTER.md` | Token, komponen, dan aturan desain untuk halaman berikutnya |
| `README2.md` | Panduan fitur, cara pakai, dan langkah lanjut ke produksi |
| `robots.txt` | Perizinan crawling sederhana |

Semua halaman memakai satu domain dan link relatif. Tidak ada build step.

## Fleksibel di semua perangkat

Layout responsif untuk Android, iOS, tablet, dan desktop: 320, 375, 414, 768, 1024, 1440 px tanpa scroll horizontal. Kontrol sentuh minimal 44px, font input 16px agar iOS tidak auto-zoom, memakai `100dvh` untuk dialog, dan menghormati `prefers-reduced-motion`.

## Menjalankan lokal

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`.

## Demo

- **Pendaftaran** (`index.html#daftar`): masukkan email pribadi + NPM; verifikasi NPM + SIAKAD disimulasikan; kode verifikasi 6 digit apa saja; kode tidak benar-benar dikirim ke email; redirect ke `app.html`. Tidak terhubung backend.
- Login menerima NPM 8–12 digit dan password minimal 6 karakter. Data tidak dikirim ke server.
- Saldo awal Rp47.250, poin 189, dan riwayat contoh disimpan di `localStorage`.
- Penarikan saldo memotong saldo demo dan menambah transaksi berstatus "Diproses".
- Tombol **Reset data demo** di footer dashboard mengembalikan data awal.
- QR pada dashboard hanya ilustrasi dan tidak dapat dipindai.

## Deploy

**GitHub Pages**

```bash
cd /path/ke/folder/ini
git init
git branch -M main
git add index.html login.html app.html swiss.css robots.txt README.md design-system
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

Daftar file di repo ini: `index.html`, `login.html`, `app.html`, `swiss.css`, `robots.txt`, `netlify.toml`, `README.md`, `README2.md`, `design-system/`.

## Catatan produksi

- Ganti data statistik, lokasi mesin, email helpdesk, dan ketentuan saldo dengan data asli.
- Validasi NPM masih demo. Untuk produksi, hubungkan ke API SIAKAD dan backend penarikan.
- Landing page memakai GSAP + ScrollTrigger dan Chart.js dari CDN. Dashboard memakai GSAP dari CDN untuk animasi saldo; login tidak memakai dependency JavaScript.
- Animasi: klik botol di hero landing untuk animasi putar+fade; klik nominal saldo di dashboard untuk animasi "dissect" lalu kembali.
- Palet: kertas `#f2edde`, hijau `#0d5a38`, amber `#f2b41d` untuk nilai uang.
