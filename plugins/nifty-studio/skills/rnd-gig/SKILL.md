---
name: "rnd-gig"
description: Gunakan saat Admin Marketing atau Koordinator Nifty Studio ingin melakukan RND (riset dan perbaikan) satu gig Fiverr berdasarkan akun benchmark yang setara level, lalu mendapat draft gig lengkap siap tempel - judul, 5 tag, deskripsi 8 bagian, 3 paket dan harga, serta 10 FAQ. Dapat dipakai sendiri (cukup link gig) atau setelah cek-gig-incognito dan riset-kompetitor-page1. Hasil berupa tab "RND Gig" pada artifact laporan akun. Pemicu - "rnd gig", "rnd", "riset dan perbaiki gig", "optimasi gig", "buat ulang judul dan deskripsi gig".
---

# RND Gig — Nifty Studio

Yang dimaksud RND gig adalah riset akun benchmark yang setara level dengan akun kita, lalu menyusun ulang judul, tag, deskripsi, paket, dan FAQ satu gig berdasarkan hasil riset tersebut, dengan tujuan gig lebih mudah ditemukan algoritma Fiverr dan lebih meyakinkan pembeli.

Aturan isi gig ada di `references/panduan-rnd.md` (ringkasan modul Nifty "How To Riset"). Format data ada di `references/format-hasil.md`. Template ada di `assets/template-laporan.html`. Baca ketiganya sebelum menyusun hasil.

## 1. Input

Skill ini dapat dipakai **berdiri sendiri** atau **lanjutan** dari cek-gig-incognito dan riset-kompetitor-page1.

1. **Gig target (wajib).** Link gig, atau link akun ditambah nama gig. Untuk **gig baru** (belum ada di akun, termasuk akun baru), cukup link akun ditambah produk atau keyword, contoh "rnd gig baru low poly character untuk https://www.fiverr.com/username". Satu RND untuk satu gig. Apabila admin meminta beberapa gig, kerjakan satu per satu dan terbitkan setiap gig begitu selesai.
   - Apabila admin hanya menyebut nama gig tanpa link, dan percakapan ini tidak memuat laporan akun pemilik gig tersebut, minta link gig atau link akun terlebih dahulu.
2. **Laporan cek-gig-incognito (opsional).** Apabila ada (di percakapan yang sama atau link artifact) dan akunnya sama dengan gig target, laporan dipakai untuk posisi gig dan sebagai tempat hasil. Apabila tidak ada, skill tetap berjalan dalam mode berdiri sendiri.
3. **Keyword sumber (opsional).** Urutan penentuan:
   - Keyword yang disebut admin.
   - Mode lanjutan: keyword gig target dengan posisi original terbaik di laporan incognito.
   - Mode berdiri sendiri: tag pertama gig target (dibaca di Langkah 1).
4. **Promo (opsional).** Promo yang akan ditulis di bagian Diskon. Apabila tidak disebutkan, pakai promo di deskripsi gig saat ini. Claude tidak boleh mengarang promo baru.

## 1A. Parameter yang dapat diatur admin

Aturan benchmark tidak terpaku. Admin dapat mengubah parameter berikut di perintahnya. Parameter yang tidak disebut memakai nilai bawaan.

| Parameter | Nilai bawaan | Contoh permintaan admin | Cara menerapkan |
|---|---|---|---|
| Keyword sumber | Lihat Input poin 3 | "keyword funko pop" | `query=` di URL pencarian |
| Lokasi seller | Semua negara | "seller Indonesia" | Tambahkan `&ref=seller_location%3AID` di URL, dan `NEGARA = 'ID'` di kode |
| Level benchmark | Setara level akun (panduan bagian 1) | "maksimal Level 2", "hanya Level 1", "Level 1 sampai Top Rated" | Isi `LEVELS` sesuai tabel level di bawah |
| Jumlah benchmark | 4 berorder + 2 tanpa order | "6 benchmark", "tanpa akun yang belum ada order" | `MAKS_BERORDER`, `MAKS_TANPA_ORDER` (total maksimal 8) |
| Batas review | Aktif (review > 5 × median dikeluarkan) | "jangan buang seller lama" | `BATAS_REVIEW = false` |
| Halaman pencarian | Halaman 1, lanjut halaman 2 bila benchmark kurang dari 4 | "sampai halaman 2" | Jalankan kode di halaman 2 dan gabungkan hasil |

Tabel level:

| Permintaan | `LEVELS` |
|---|---|
| New seller | `['new_seller']` |
| Level 1 | `['level_one_seller']` |
| Level 2 | `['level_two_seller']` |
| Top Rated | `['top_rated_seller']` |
| Maksimal Level 1 | `['new_seller','level_one_seller']` |
| Maksimal Level 2 | `['new_seller','level_one_seller','level_two_seller']` |
| Minimal Level 1 | `['level_one_seller','level_two_seller','top_rated_seller']` |

Contoh: "rnd funko pop untuk https://www.fiverr.com/username, seller Indonesia maksimal Level 2" berarti keyword sumber `funko pop`, URL memakai filter lokasi Indonesia, dan `LEVELS = ['new_seller','level_one_seller','level_two_seller']`.

Aturan tetap yang tidak dapat diubah: bagian 4 (Aturan) dan batas karakter Fiverr di `references/panduan-rnd.md`.

## 2. Langkah kerja

### Langkah 1 — Kondisi gig saat ini
Untuk **gig baru**: lewati poin 1–2. Cek dulu daftar gig akun dengan konektor Fiverr; apabila ternyata sudah ada gig dengan produk yang sama, sampaikan ke admin dan lakukan RND untuk gig tersebut. Persona dan pengalaman diambil dari profil akun (`get_seller_profile`) dan deskripsi gig lain di akun yang sama. Field `sekarang` diisi `null`. Promo hanya ditulis apabila disebut admin atau dipakai di gig lain akun tersebut.

1. Ambil data gig target dari konektor Fiverr (`list_seller_gigs` dengan username akun): deskripsi, nama paket, harga, dan isi paket.
2. Buka halaman gig target dengan navigasi biasa dan jalankan JavaScript Langkah 4 poin 2 untuk membaca tag saat ini, antrean, dan loves. Judul saat ini diambil dari judul halaman (`document.title`, sebelum kata "by"). Apabila laporan incognito tersedia, tag boleh diambil dari `DATA.gigs[].kw` tanpa membuka halaman gig.
3. Ambil level akun kita (`seller_level`) dari data pencarian atau halaman gig.
4. Tentukan parameter benchmark: pakai permintaan admin (bagian 1A), selain itu nilai bawaan. Level bawaan mengikuti tabel di `references/panduan-rnd.md` bagian 1.
5. Sampaikan dalam satu pesan: gig target, keyword sumber, level akun, dan parameter benchmark yang dipakai (tandai yang berbeda dari bawaan). Lalu langsung lanjut.

### Langkah 2 — Siapkan browser
1. Gunakan browser yang tersedia di sesi, tanpa login ke Fiverr.
2. **Semua halaman wajib dibuka dengan navigasi biasa di tab.** Jangan memakai `fetch` atau iframe, karena keduanya ditolak Fiverr (HTTP 403) dan memicu verifikasi.
3. Apabila muncul verifikasi manusia, ikuti bagian 3.

### Langkah 3 — Cari akun benchmark
1. Navigasi ke `https://www.fiverr.com/search/gigs?query=[keyword sumber]`. Tanpa filter lokasi secara bawaan (seperti yang dilihat pembeli). Apabila admin meminta seller Indonesia, tambahkan `&ref=seller_location%3AID`.
2. Jalankan JavaScript berikut. Isi bagian PARAMETER sesuai bagian 1A.

```javascript
// ===== PARAMETER =====
const USERNAME = 'username-akun';
const LEVELS = ['level_one_seller', 'level_two_seller'];
const NEGARA = null;            // 'ID' untuk seller Indonesia saja
const MAKS_BERORDER = 4;
const MAKS_TANPA_ORDER = 2;     // 0 apabila akun tanpa order tidak dipakai
const BATAS_REVIEW = true;      // false apabila seller dengan review sangat banyak tetap dipakai
// =====================
const html = document.documentElement.outerHTML;
const g = (s, re) => (s.match(re) || [])[1];
const seen = new Set(); const rows = [];
for (const s of html.split('{"gigId":').slice(1)) {
  const id = g(s, /^(\d+)/); const head = s.slice(0, s.indexOf('"seller_name"'));
  if (/recommendation_ftb|choice_modality/.test(head) || seen.has(id)) continue; seen.add(id);
  rows.push({ posisi: +g(s, /"pos":(\d+)/) + 1, tipe: /promoted_gigs/.test(head) ? 'ad' : 'org',
    seller: g(s, /"seller_name":"([^"]+)"/), nama: g(s, /"seller_display_name":"([^"]+)"/),
    level: g(s, /"seller_level":"([^"]+)"/) || 'new_seller', negara: g(s, /"seller_country":"([^"]+)"/),
    rating: +g(s, /"buying_review_rating":([\d.]+)/), review: +g(s, /"buying_review_rating_count":(\d+)/),
    harga: +g(s, /"price":(\d+(?:\.\d+)?)/), durasi: +g(s, /"duration":(\d+)/),
    slug: g(s, /"cached_slug":"([^"]+)"/), judul: g(s, /"title":"([^"]+)"/) });
}
const setara = rows.filter(r => r.seller !== USERNAME && LEVELS.includes(r.level) && (!NEGARA || r.negara === NEGARA));
const rv = setara.map(r => r.review).filter(x => x > 0).sort((a, b) => a - b);
const med = rv.length ? rv[Math.floor(rv.length / 2)] : 0;
const layak = setara.filter(r => !BATAS_REVIEW || !med || r.review <= 5 * med);
const berorder = layak.filter(r => r.review > 0).sort((a, b) => b.review - a.review);
const tanpaOrder = layak.filter(r => r.review === 0).sort((a, b) => a.posisi - b.posisi);
({ total: rows.length, setara: setara.length, medianReview: med,
   dikeluarkan: setara.filter(r => !layak.includes(r)).map(r => r.nama + ' (' + r.review + ' review)'),
   gigKita: rows.filter(r => r.seller === USERNAME).map(r => r.posisi + ' ' + r.tipe),
   benchmark: [...berorder.slice(0, MAKS_BERORDER), ...tanpaOrder.slice(0, MAKS_TANPA_ORDER)].slice(0, 8) })
```

3. Benchmark yang dipakai: akun berorder dengan review terbanyak (maksimal `MAKS_BERORDER`), ditambah akun tanpa order yang muncul di halaman 1 (maksimal `MAKS_TANPA_ORDER`, sesuai panduan bagian 1 poin 5).
4. Apabila benchmark kurang dari 4, buka halaman 2 (`&page=2`, filter yang sama) dan jalankan kode yang sama.

### Langkah 4 — Baca detail benchmark
1. Buka halaman gig setiap benchmark (`https://www.fiverr.com/[seller]/[slug]`) dengan navigasi biasa dan jeda minimal 1,5 detik.
2. Tunggu halaman termuat, lalu jalankan:

```javascript
await new Promise(r => setTimeout(r, 1500));
const html = document.documentElement.outerHTML;
const n = re => { const m = html.match(re); return m ? +m[1] : null; };
window.scrollTo(0, document.body.scrollHeight); await new Promise(r => setTimeout(r, 2500));
const h = [...document.querySelectorAll('h2,h3,h4,p,span,div')].find(e => /^\s*Related tags\s*$/i.test(e.textContent));
const tags = h ? [...h.parentElement.querySelectorAll('a,li')].map(e => e.innerText.trim().toLowerCase()).filter((t, i, a) => t && !/related tags/i.test(t) && a.indexOf(t) === i) : [];
({ antrean: n(/"ordersInQueue":(\d+)/), loves: n(/"gigCollectedCount":(\d+)/),
   reviewSeller: n(/"ratingsCount":(\d+),"countryCode"/), tags })
```

   Tag dibaca dari bagian "Related tags" di halaman, karena sebagian tag (contoh yang diawali angka seperti "3d modeling") tidak selalu ada di data HTML. Apabila nilai `antrean` dan `loves` kosong, halaman belum selesai dimuat; jalankan sekali lagi.

3. Ambil paket benchmark (nama, harga Basic, Standard, Premium) dengan konektor Fiverr `list_seller_gigs` untuk username benchmark, lalu cocokkan `slug`. Apabila konektor tidak tersedia, baca harga paket dari halaman gig.
4. Deskripsi benchmark boleh dibaca hanya untuk melihat struktur dan kata pemanis. Kalimatnya tidak boleh disalin.
5. Kirim pesan benchmark di chat (format di `references/format-hasil.md` bagian 5).

### Langkah 5 — Tentukan keyword utama dan tag
1. Hitung frekuensi tag di semua benchmark.
2. Keyword utama dipilih dari tag yang paling sering dipakai **dan** sesuai produk gig. Apabila frekuensinya sama, utamakan keyword yang gig kita sudah di halaman 1 di laporan incognito.
3. Lima tag: keyword utama, lalu 4 tag dengan frekuensi tertinggi yang sesuai produk. Setiap tag maksimal 20 karakter.

### Langkah 6 — Susun draft gig
Ikuti `references/panduan-rnd.md`:
1. **Judul**: keyword utama di depan, kata pemanis di awal dan akhir, maksimal 80 karakter termasuk "I will".
2. **Deskripsi**: 8 bagian berurutan dalam bahasa Inggris, maksimal 1.200 karakter, keyword utama 3–6 kali dan ditebalkan. Gaya bahasa mengikuti persona akun di deskripsi saat ini (contoh Airi Himari: ramah, "Hwello", emotikon "^^").
3. **Paket**: nama dan isi paket memuat keyword utama secara alami, isi maksimal 100 karakter. Harga mengacu median benchmark, lalu dibandingkan dengan harga saat ini. Apabila usulan berbeda dari harga saat ini, jelaskan alasannya di `acuanHarga`.
4. **FAQ**: 10 buah, 3–4 khusus gig dan sisanya dari template umum. Jawaban mengikuti kebijakan akun (revisi, file, komersial) sesuai deskripsi saat ini.
5. **Catatan**: tulis hal yang wajib dicek admin, contoh promo, kapasitas illustrator, atau angka yang belum pasti.

### Langkah 7 — Terbitkan artifact
1. Salin `assets/template-laporan.html`. Template ini dipakai bersama oleh cek-gig-incognito (objek `DATA`), riset-kompetitor-page1 (objek `DATA_K`), dan rnd-gig (objek `DATA_R`). Tab hanya tampil untuk objek yang terisi.
2. Isi `const DATA_R = null;` dengan objek `DATA_R`, termasuk field `akun`.
3. **Mode berdiri sendiri, tanpa artifact laporan:** ganti objek `DATA` (di antara komentar `DATA LAPORAN` dan `AKHIR DATA`) menjadi `const DATA = null;` dan biarkan `DATA_K` bernilai `null`. Terbitkan sebagai artifact baru berjudul "RND [Nama Akun]".
4. **Apabila sudah ada artifact laporan akun yang sama** (dari skill mana pun): salin `DATA` dan `DATA_K` dari artifact tersebut apa adanya. Apabila artifact sudah memiliki `DATA_R`, tambahkan gig baru atau ganti gig yang sama, gig lain dipertahankan. Terbitkan sebagai versi baru artifact yang sama (link tetap sama).
5. Kirim ringkasan di chat: keyword utama, judul usulan, perubahan harga (bila ada), dan hal yang perlu dicek admin.

## 3. Apabila diblokir

Apabila muncul verifikasi manusia (CAPTCHA, "press and hold", "It needs a human touch", HTTP 403):
1. Claude wajib berhenti dan tidak boleh mencoba melewati verifikasi.
2. Sampaikan halaman tempat proses berhenti dan hasil yang sudah didapat.
3. Pastikan panel browser sedang ditampilkan, lalu minta admin menyelesaikan verifikasi sendiri dan mengetik "lanjut".

## 4. Aturan

1. Hasil RND adalah **draft**. Claude tidak boleh mengubah gig di Fiverr; perubahan dilakukan admin setelah disetujui Koordinator.
2. Tidak boleh menyalin judul, deskripsi, FAQ, thumbnail, atau karya kompetitor. Kata pemanis umum boleh dipakai; kalimat utuh tidak.
3. Tidak boleh mengarang promo, angka pengalaman, jumlah order, atau fitur paket yang tidak ada di gig saat ini atau tidak disebutkan admin.
4. Angka yang tidak terbaca ditulis `null`. Tidak boleh menebak.
5. Skill hanya membaca halaman publik. Tidak boleh login, mengklik iklan, atau menghubungi seller.
6. Maksimal 8 halaman gig benchmark dibuka per RND, ditambah halaman pencarian dan halaman gig kita.
7. **Benchmark wajib sesuai produk.** Hasil pencarian dapat memuat gig yang tidak sesuai produk karena kata keyword ikut cocok (contoh: keyword "funko pop" memunculkan music producer dan WPAP pop art). Sebelum memilih benchmark, saring gig dengan judul atau slug yang memuat produk target. Gig produk sejenis dengan media berbeda (contoh: gambar 2D untuk gig 3D) dapat dipakai sebagai acuan judul dan tag saja, tidak untuk harga, dan wajib ditandai di `catatan` benchmark.
8. **Akun Nifty Studio dan akun ekosistem Birru diperlakukan sama seperti akun lain.** Akun tersebut dapat dipakai sebagai benchmark selama memenuhi aturan dan parameter RND (level, lokasi, kesesuaian produk, batas review). Persaingan antar akun dalam ekosistem Nifty Studio atau Birru tidak dianalisis, tidak ditulis di `catatan`, dan tidak menjadi pertimbangan dalam rekomendasi. Akun yang sedang di-RND sendiri tetap tidak dipakai sebagai benchmark.
9. Judul benchmark yang tidak terbaca utuh ditulis dari slug link gig, dan hal tersebut dicatat di `metode`.
