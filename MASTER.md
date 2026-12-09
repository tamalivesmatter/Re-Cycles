# Design System Master — RE:CYCLES

> **LOGIC:** Before building a page, check `design-system/re-cycles/pages/[page-name].md`.
> If that file exists, its rules **override** this Master file.
> If not, follow the rules below.
>
> Base generated with `ui-ux-pro-max` (`--design-system --variance 5 --motion 4 --density 6`),
> then reconciled with the shipped code. Where the generator and the code disagreed, the code wins.

---

**Project:** RE:CYCLES — setor botol plastik, saldo, tarik saldo
**Scope:** landing publik, login, dashboard mahasiswa
**Stack:** HTML statis, satu stylesheet per lapisan, tanpa build step
**Design Dials:** Variance 5/10 (Balanced) | Motion 4/10 (Standard) | Density 6/10 (Standard)

---

## 1. Dua lapis, satu palet

Skill merekomendasikan Minimalism & Swiss + Trust & Authority untuk produk finansial. Itu dipakai untuk layar transaksi, bukan untuk seluruh situs. Lapisan publik tetap membawa identitas daur ulang dan energi mahasiswa.

| Lapis | Halaman | Karakter | Sumber gaya |
|---|---|---|---|
| **Editorial / eco-brutalist** | `index.html` | Berisik, besar, editorial, border tebal, hard shadow, ticker | Brutalism + Editorial Grid |
| **Swiss transaksi** | `login.html`, `app.html` | Tenang, grid rapi, border 1px, tanpa shadow offset, angka tabular | Minimalism & Swiss, Trust & Authority |
| **Data kampus** (belum ada) | dashboard admin | Padat, tabel, filter | Swiss data-dense |

Aturan pemisah: **marketing boleh berisik, transaksi harus kalem.** Jangan pakai Anton, rotasi, marquee, atau scroll reveal di layar transaksi.

---

## 2. Token warna (dipakai di kedua lapisan)

| Role | Hex | Variabel | Aturan pakai |
|---|---|---|---|
| Paper | `#f2edde` | `--paper` | Latar utama. Bukan putih murni. |
| Paper 2 | `#e7dfc9` | `--paper-2` | Kartu sekunder, hover, panel dampak |
| Paper 3 | `#fbf8ee` | `--paper-3` | Permukaan kartu dan input |
| Ink | `#101811` | `--ink` | Teks utama, border tebal |
| Ink 2 | `#2f3d32` | `--ink-2` | Teks sekunder padat |
| Muted | `#576455` | `--muted` | Label, metadata. Rasio ≥5.9:1 di paper. |
| Green | `#0d5a38` | `--green` | Aksi utama, identitas, nominal masuk |
| Green 2 | `#178a52` | `--green-2` | Focus ring, indikator buka, hover tombol primer |
| Amber | `#f2b41d` | `--amber` | **Uang dan perhatian.** Maksimal satu CTA amber per layar. |
| Amber on dark | `#ffcc4d` | `--amber-on-dark` | Amber sebagai **teks** di atas hijau. `--amber` gagal kontras (4.43:1). |
| Red | `#9c2a1d` | `--red` | Gagal dan destructive saja |
| Hairline | `rgba(16,24,17,.22)` | `--hair` | Border 1px lapis transaksi |
| Hairline soft | `rgba(16,24,17,.12)` | `--hair-soft` | Pemisah baris |

Larangan:
- Tidak ada gradient ungu/pink, gradient mesh, atau glassmorphism.
- Tidak ada dark mode sebagai default. Boleh sebagai opsi nanti.
- Status tidak boleh dibedakan lewat warna saja. Selalu ada teks (`Berhasil`, `Diproses`, `Gagal`).
- Amber sebagai teks di atas hijau wajib `--amber-on-dark`. Teks tautan di panel hijau wajib `--paper`, bukan `--ink`.

---

## 3. Tipografi

| Peran | Font | Aturan |
|---|---|---|
| Display | **Anton** | Hanya headline marketing. Jangan di form, tombol, tabel, atau label. |
| UI | **Space Grotesk** | Semua teks antarmuka, label, tombol, paragraf. |
| Angka | **JetBrains Mono** | Saldo, nominal, ID transaksi, tanggal, kode. Wajib `font-variant-numeric: tabular-nums`. |

```html
<link href="https://fonts.googleapis.com/css2?family=Anton&family=JetBrains+Mono:wght@400;500;700&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Skala: 12 / 14 / 16 / 18 / 24 / 32 untuk UI. Eyebrow 0.56–0.66rem mono uppercase, tracking 0.1–0.14em.
Format uang: `Rp47.250` (tanpa spasi setelah Rp), rata kanan di kolom angka.

---

## 4. Bentuk, jarak, bayangan

**Lapis transaksi**
- Radius: 8px (tombol, input), 12px (kartu), 999px (chip, badge status).
- Border: 1px `--hair`. Tanpa shadow offset.
- Spacing rhythm: 4 / 8 / 12 / 16 / 20 / 24 / 32.
- Target sentuh minimum 44px. Tombol `min-height:46px`, tombol kecil 40–42px.

**Lapis editorial**
- Border 2px `--ink`, shadow keras `6px 6px 0` (besar) dan `3px 3px 0` (kecil).
- Sudut tajam. Rotasi kecil hanya untuk elemen dekoratif (struk, label tempel).

---

## 5. Komponen

### Tombol
```css
.btn{min-height:46px;padding:10px 16px;border:1px solid var(--hair);border-radius:8px;font-weight:600}
.btn-primary{background:var(--green);border-color:var(--green);color:var(--paper)}
.btn-primary:hover{background:#0a4a2e}
.btn-amber{background:var(--amber);border-color:var(--amber);color:var(--ink)} /* satu per layar */
.btn:disabled{opacity:.55;cursor:not-allowed}
```
Transisi hanya `background-color` dan `border-color`, 150ms. Jangan geser layout saat hover.

### Kartu
```css
.card{background:var(--paper-3);border:1px solid var(--hair);border-radius:12px;padding:24px}
```
Lapis editorial memakai border 2px + hard shadow, bukan kartu ini.

### Input
```css
.input{height:48px;border:1px solid var(--hair);border-radius:8px;background:var(--paper-3);padding:0 12px;font-size:.95rem}
.input:focus{border-color:var(--green);outline:2px solid rgba(23,138,82,.28);outline-offset:1px}
.input[aria-invalid="true"]{border-color:var(--red)}
```
Selalu: `<label for>`, hint via `aria-describedby`, error di `<p role="alert">`. Error tidak boleh hanya warna.

### Baris transaksi
Grid `36px | 1fr | auto`. Ikon arah (`+` masuk, `−` keluar) **plus** teks status. Nominal tabular, rata kanan.

### Badge status
| Status | Warna teks | Latar |
|---|---|---|
| Berhasil | `--green` | `rgba(23,138,82,.1)` |
| Diproses | `#644500` | `rgba(242,180,29,.2)` |
| Gagal | `--red` | `rgba(191,59,43,.08)` |

### Dialog konfirmasi
Wajib untuk aksi tak bisa dibatalkan (penarikan saldo). Isi: ringkasan nominal, metode, tujuan tersamar, biaya, total diterima. Tombol submit dikunci saat proses untuk mencegah dobel. Setelah sukses: ID transaksi, waktu, status, tombol selesai.

---

## 6. Gerak

**Lapis editorial:** GSAP + ScrollTrigger boleh. Reveal, ticker, counter. Wajib hormati `prefers-reduced-motion`.

**Lapis transaksi:** hanya feedback 150–200ms pada hover, focus, dan buka dialog. Tidak ada reveal, parallax, atau angka saldo yang menghitung ulang.

```css
@media (prefers-reduced-motion:reduce){
  *{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
```

Snippet stagger dari skill hanya untuk grid marketing, bukan tabel data:
```js
gsap.from('.grid-item',{opacity:0,y:16,duration:.4,stagger:{each:.06},ease:'back.out(1.4)'});
```

---

## 7. Anti-pattern (jangan)

- ❌ Emoji sebagai ikon struktural. Pakai SVG.
- ❌ Gradient ungu/pink, glow, gradient text.
- ❌ Glassmorphism atau neumorphism di layar uang.
- ❌ Dark mode default untuk pembayaran.
- ❌ Nominal saldo beranimasi saat halaman dibuka.
- ❌ Status hanya warna tanpa teks.
- ❌ Anton di tabel, tombol, atau label form.
- ❌ Lebih dari satu CTA amber per layar.
- ❌ Biaya admin yang tidak terlihat sebelum konfirmasi.
- ❌ Angka tidak tabular di kolom nominal.
- ❌ Target sentuh di bawah 44px.
- ❌ `outline:none` tanpa pengganti focus yang terlihat.

---

## 8. Checklist sebelum kirim

Terverifikasi:
- [x] Lighthouse accessibility 100 di `index.html`, `login.html`, `app.html`
- [x] Kontras teks panel hijau ≥4.5:1
- [x] Focus state terlihat di semua kontrol
- [x] `prefers-reduced-motion` dihormati
- [x] Status memakai teks, bukan warna saja
- [x] Dialog konfirmasi sebelum penarikan
- [x] Tombol submit terkunci saat proses

Belum terverifikasi:
- [ ] Tampilan 375px dan 768px (tool browser tidak punya resize viewport)
- [ ] Uji keyboard penuh pada alur penarikan
- [ ] Uji screen reader (NVDA/TalkBack)
- [ ] Dark mode (belum ada, dan bukan prioritas)

---

## 9. Cara pakai

1. Baca file ini sebelum menambah halaman.
2. Kalau halaman baru menyimpang, buat `design-system/re-cycles/pages/<nama>.md` dan tulis hanya penyimpangannya.
3. Jangan ubah token di sini tanpa mengubah `swiss.css` dan `index.html`. Token di kode adalah sumber kebenaran terakhir.
