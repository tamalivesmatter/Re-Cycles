[README.md](https://github.com/user-attachments/files/36102117/README.md)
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
| `robots.txt` | Perizinan crawling sederhana |

Semua halaman memakai satu domain dan link relatif. Tidak ada build step.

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

## Catatan produksi

- Ganti data statistik, lokasi mesin, email helpdesk, dan ketentuan saldo dengan data asli.
- Validasi NPM masih demo. Untuk produksi, hubungkan ke API SIAKAD dan backend penarikan.
- Landing page memakai GSAP + ScrollTrigger dan Chart.js dari CDN. Halaman login dan dashboard tidak memakai dependency JavaScript.
- Palet: kertas `#f2edde`, hijau `#0d5a38`, amber `#f2b41d` untuk nilai uang.
