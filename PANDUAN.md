# BUKU PANDUAN — Web "Cuan dengan AI" (Web Penghasil Uang)

**Pemilik:** Cipta / Digipus-ai (SatuKiki) · **Task ID:** BD-20261127-005
**Status:** DRAF — butuh persetujuan Cipta sebelum dipublish/dijual.
**Repo:** https://github.com/podcastmeong/web-cuan-ai
**Preview live (GitHub Pages):** https://podcastmeong.github.io/web-cuan-ai/
**Lokasi lokal:** `~/workspace/web-cuan-ai/`

---

## 1. Apa website ini?

Website statis niche **"Cuan dengan AI"** — panduan praktis menghasilkan uang memakai AI gratis. Tujuannya tiga:

1. **Menarik pengunjung** lewat artikel panduan yang jujur dan bisa dipraktikkan (SEO organik).
2. **Menghasilkan uang** lewat (a) slot iklan (nantinya, mis. Google AdSense) dan (b) tautan ke Toko Digipus-ai sendiri (produk digital: aplikasi, game, website, eBook) + kontak WhatsApp untuk jasa.
3. **Membangun kepercayaan** — tidak ada janji cepat kaya, tidak ada testimoni karangan, harga mengacu ke pasar.

Palet: navy `#14263d` + biru soft `#8fb4d9` (selaras brand Digipus-ai). Mobile-first, tanpa framework, tanpa database — hanya HTML + 1 file CSS.

## 2. Struktur file

```
web-cuan-ai/
├── index.html                  Landing page (hero, 3 jalur cuan, 5 artikel, CTA toko/WA)
├── artikel/
│   ├── riset-ide-usaha-ai.html      Panduan 1 — riset ide usaha
│   ├── buat-produk-digital-ai.html  Panduan 2 — buat produk digital
│   ├── jualan-marketplace-ai.html   Panduan 3 — jualan di marketplace
│   ├── optimasi-toko-online-ai.html Panduan 4 — optimasi toko online
│   └── buat-ebook-ai.html           Panduan 5 — buat eBook dengan AI
├── tools.html                  Direktori tools AI gratis (label GRATIS / FREEMIUM jujur)
├── kontak.html                 WhatsApp + toko + batasan layanan
├── styles.css                  Satu-satunya CSS (dipakai semua halaman)
├── sitemap.xml                 Daftar 8 URL (base URL GitHub Pages)
├── robots.txt                  Izinkan semua + tunjuk sitemap
└── PANDUAN.md                  Dokumen ini
```

Setiap halaman punya: `<title>` + `<meta description>` sendiri, header navigasi yang sama, footer yang sama, dan label "DRAF" di footer.

## 3. Cara melihat draf

- **Live:** https://podcastmeong.github.io/web-cuan-ai/
- **Lokal:** `cd ~/workspace/web-cuan-ai && python3 -m http.server 8811`, buka http://127.0.0.1:8811/

## 4. Cara menambah artikel baru (ulang langkah ini tiap artikel)

1. Salin salah satu file di `artikel/` menjadi nama baru, mis. `artikel/judul-baru-ai.html`.
2. Ganti `<title>`, `<meta name="description">`, `<h2>`, isi, dan breadcrumb.
3. Tambahkan kartu artikel di `index.html` (bagian "Panduan terbaru") dan tautan "Langkah berikutnya" dari artikel terkait.
4. Tambahkan URL-nya ke `sitemap.xml`.
5. Cek lokal (lihat §6), commit, push — Pages terbit otomatis dalam 1–3 menit.

## 5. Cara mengembangkan jalur cuan

### A. Slot iklan (saat ini PLACEHOLDER — "Slot Iklan — Belum Aktif")
1. Daftarkan domain final website ke Google AdSense (butuh domain sendiri + konten cukup + traffic; akun AdSense dibuat oleh Cipta bila belum ada).
2. Setelah disetujui, salin kode unit iklan AdSense.
3. Ganti tiap `<div class="iklan">…</div>` dengan kode unit iklan tersebut (ada di `index.html` + 5 artikel + `tools.html`).
4. **Jangan** pasang AdSense sebelum situs punya domain final dan konten yang cukup — pengajuan yang ditolak akan memperlambat pengajuan berikutnya.

### B. Tautan ke toko sendiri (sudah aktif)
- Semua tombol "Toko Digipus-ai" mengarah ke https://toko.digipus-ai.my.id dan tombol WhatsApp ke https://wa.me/6281247986994.
- Bila toko pindah domain atau ada promo, cukup ganti URL di semua file (cari `toko.digipus-ai.my.id`).
- **eBook "Cuan dengan AI" TIDAK dijual di sini** — statusnya DITAHAN sampai caranya terbukti menghasilkan uang. Jangan menambahkan tautan jualnya tanpa keputusan Cipta.

### C. Affiliate produk lain (belum dipasang)
- Bila nanti ada program affiliate (mis. Impact.com, Lazada, Blibli), tambahkan tautan affiliate pada halaman tools/artikel yang relevan, dengan label jelas "tautan affiliate".
- Jangan menyembunyikan status affiliate dari pembaca.

## 6. Cara verifikasi sebelum lapor/publish (wajib)

```bash
cd ~/workspace/web-cuan-ai
python3 -m http.server 8811 &   # server lokal
# 1. Semua halaman harus HTTP 200:
for p in / /artikel/riset-ide-usaha-ai.html /artikel/buat-produk-digital-ai.html \
  /artikel/jualan-marketplace-ai.html /artikel/optimasi-toko-online-ai.html \
  /artikel/buat-ebook-ai.html /tools.html /kontak.html /styles.css /sitemap.xml /robots.txt; do
  curl -s -o /dev/null -w "%{http_code} $p\n" "http://127.0.0.1:8811$p"
done
# 2. Cek tautan internal mati (skrip Python, lihat riwayat tugas BD-20261127-005)
# 3. Cek mobile 360px dengan Playwright (venv ~/tools/venvs/playwright/):
#    overflow-x harus 0 di semua halaman; tabel di-scroll horizontal di dalam wadahnya.
# 4. Setelah push, cek live: semua URL di sitemap harus 200 dan
#    gh api repos/podcastmeong/web-cuan-ai/pages/builds/latest -> status "built".
```

Hasil verifikasi 27 Nov 2026 22:40 WIB: lokal 11/11 URL = 200, 0 tautan internal mati (8 halaman), mobile 360px overflow 0 di semua halaman (setelah perbaikan tabel di `tools.html`); live 5/5 URL dicek = 200, build "built".

## 7. Aturan yang berlaku untuk website ini

- **DRAF dulu:** perubahan tampilan/konten besar tunjukkan ke Cipta sebelum publish.
- **Jangan mengarang:** tidak ada testimoni, angka penghasilan, atau klaim "terbukti" tanpa bukti nyata.
- **Harga level pasar:** riset harga pasar dulu sebelum mencantumkan harga apa pun.
- **Gratis dulu:** tools yang disebut harus benar-benar punya paket gratis; label FREEMIUM bila ada batas.
- **Jangan bayar apa pun** tanpa persetujuan Cipta (domain, AdSense berbayar, dsb. — tidak ada yang dibayar di tugas ini).
- **Repo terpisah:** jangan edit repo toko `~/workspace/digistore-ai/` untuk website ini.

## 8. Langkah berikutnya (menunggu keputusan Cipta)

1. Cipta meninjau preview dan menyetujui/merevisi (isi, judul, tampilan).
2. Bila disetujui: pasang domain final (mis. subdomain cuan.digipus-ai.my.id atau domain baru) + ganti base URL di `sitemap.xml`/`robots.txt` + daftarkan ke Google Search Console.
3. Tambah artikel rutin (target: 1–2 artikel/minggu) mengikuti pola Panduan 1–5.
4. Bila traffic sudah ada: ajukan AdSense dan ganti slot placeholder dengan unit iklan asli.
5. Pantau: kunjungan, artikel paling dibaca, klik ke toko/WA — lalu perbaiki yang paling lemah (lihat Panduan 4).
