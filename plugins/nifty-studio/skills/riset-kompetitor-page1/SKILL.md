---
name: "riset-kompetitor-page1"
description: Gunakan saat Admin Marketing atau Koordinator Nifty Studio ingin meriset 3–5 kompetitor seller Indonesia dengan antrean order terbanyak di halaman 1 Fiverr untuk keyword tertentu, lengkap dengan orders in queue, loves, review seller, related tags, dan analisis kenapa ramai. Dapat dipakai sendiri (cukup link akun dan keyword) atau sebagai lanjutan cek-gig-incognito. Hasil berupa kartu di tab "Riset Kompetitor" pada artifact laporan akun. Pemicu - "riset kompetitor", "lanjut riset kompetitor", "kompetitor page 1", "cek kompetitor", "siapa yang ramai order", "riset kompetitor keyword ...".
---

# Riset Kompetitor Halaman 1 — Nifty Studio

Yang dimaksud riset kompetitor halaman 1 adalah lanjutan dari cek-gig-incognito. Skill ini membaca halaman 1 hasil pencarian dengan filter seller Indonesia, memilih kandidat kompetitor yang paling aktif, lalu menampilkan **3–5 kompetitor dengan antrean order terbanyak** per keyword, dengan tujuan mengetahui siapa yang paling ramai order dan alasannya, tanpa membuka semua gig di halaman 1.

Hasil ditambahkan sebagai tab kedua di artifact laporan cek-gig-incognito, dalam bentuk kartu. Template ada di `assets/template-laporan.html`, aturan isi di `references/format-hasil.md`. Baca keduanya sebelum menyusun hasil.

## 1. Input

Skill ini dapat dipakai **berdiri sendiri** atau **lanjutan** dari cek-gig-incognito.

1. **Mode berdiri sendiri.** Admin cukup memberikan:
   - **Link akun Fiverr (wajib)**, untuk mengenali gig kita di hasil pencarian.
   - **Keyword (wajib)**, satu atau beberapa. Contoh "riset kompetitor keyword Low poly character untuk https://www.fiverr.com/username".
   - Apabila salah satu belum diberikan, minta terlebih dahulu. Skill tidak boleh menebak keyword.
2. **Mode lanjutan.** Apabila ada laporan cek-gig-incognito (di percakapan yang sama atau link artifact):
   - Apabila admin menyebut keyword, skill **hanya** meriset keyword tersebut.
   - Apabila tidak, skill meriset semua keyword yang gig kita berada di halaman 1 original.
   - Keyword yang disebut admin tetapi gig kita tidak di halaman 1 original tetap boleh diriset. Beri catatan bahwa gig kita belum di halaman 1 untuk keyword tersebut.

## 2. Langkah kerja

### Langkah 1 — Tentukan keyword
1. Mode berdiri sendiri: pakai keyword yang disebut admin. Gig pemilik keyword dicatat dari hasil pencarian di Langkah 3 (gig dengan username akun kita). Apabila gig kita tidak muncul di halaman 1, tulis `posisiKita: null`.
2. Mode lanjutan: baca objek `DATA` dari laporan incognito. Apabila admin menyebut keyword, pakai keyword itu. Apabila tidak, ambil setiap keyword di `gigs[].kw` dengan `halamanOriginal = 1`.
3. Catat gig pemilik setiap keyword. Keyword yang dipakai beberapa gig cukup diriset satu kali.
4. Tampilkan daftar keyword dalam satu pesan singkat, lalu langsung lanjut.

### Langkah 2 — Siapkan browser
1. Gunakan browser yang tersedia di sesi (browser bawaan aplikasi Claude desktop atau Claude in Chrome), tanpa login ke Fiverr.
2. **Semua halaman wajib dibuka dengan navigasi biasa di tab.** Jangan memakai `fetch`, karena permintaan `fetch` ditolak Fiverr dengan HTTP 403 dan memicu verifikasi.
3. Apabila muncul verifikasi manusia, ikuti bagian 3.

### Langkah 3 — Baca halaman 1 dan pilih kandidat
1. Untuk setiap keyword, navigasi ke:
   `https://www.fiverr.com/search/gigs?query=[keyword]&ref=seller_location%3AID`
   (spasi diganti `%20`).
2. Jalankan JavaScript berikut. Kode ini membaca semua gig utama di halaman 1, mengeluarkan baris rekomendasi dan modul pilihan harga, lalu mengurutkan kandidat dari **aktivitas delivery terbaru** (bukti hasil kerja yang tampil di kartu pencarian), dengan tujuan menebak gig yang sedang ramai tanpa membuka semuanya.

```javascript
const html = document.documentElement.outerHTML;
const g = (s, re) => (s.match(re) || [])[1];
const now = Date.now() / 1000; const seen = new Set(); const rows = [];
for (const s of html.split('{"gigId":').slice(1)) {
  const id = g(s, /^(\d+)/); const head = s.slice(0, s.indexOf('"seller_name"'));
  if (/recommendation_ftb|choice_modality/.test(head) || seen.has(id)) continue; seen.add(id);
  const seg = s.slice(0, s.indexOf('"buying_review_rating_count"') + 60);
  const a = seg.indexOf('"filtered_delivery_attachments"'), b = seg.indexOf('"choice_eligibilities"');
  const ts = a < 0 ? [] : [...seg.slice(a, b > a ? b : seg.length).matchAll(/-(1[78]\d{8})\//g)].map(m => +m[1]);
  rows.push({ pos: +g(s, /"pos":(\d+)/) + 1, tipe: /promoted_gigs/.test(head) ? 'ad' : 'org',
    seller: g(s, /"seller_name":"([^"]+)"/), nama: g(s, /"seller_display_name":"([^"]+)"/),
    country: g(s, /"seller_country":"([^"]+)"/), level: g(s, /"seller_level":"([^"]+)"/),
    rating: +g(s, /"buying_review_rating":([\d.]+)/), review: +g(s, /"buying_review_rating_count":(\d+)/),
    harga: +g(s, /"price":(\d+(?:\.\d+)?)/), durasi: +g(s, /"duration":(\d+)/),
    fiverrChoice: g(s, /"is_fiverr_choice":(true|false)/) === 'true',
    slug: g(s, /"cached_slug":"([^"]+)"/), judul: g(s, /"title":"([^"]+)"/),
    d14: ts.filter(t => now - t < 14 * 86400).length, d30: ts.filter(t => now - t < 30 * 86400).length,
    terbaru: ts.length ? Math.round((now - Math.max(...ts)) / 86400) : null });
}
const comp = rows.filter(r => r.country === 'ID');
const median = k => { const v = comp.filter(r => r.seller !== 'USERNAME').map(r => r[k]).filter(x => x > 0).sort((a, b) => a - b); return v.length ? (v.length % 2 ? v[(v.length - 1) / 2] : (v[v.length / 2 - 1] + v[v.length / 2]) / 2) : null; };
const kandidat = comp.filter(r => r.seller !== 'USERNAME')
  .sort((a, b) => b.d14 - a.d14 || b.d30 - a.d30 || (a.terbaru ?? 999) - (b.terbaru ?? 999) || b.review - a.review)
  .slice(0, 8);
({ total: comp.length - comp.filter(r => r.seller === 'USERNAME').length,
   iklan: comp.filter(r => r.seller !== 'USERNAME' && r.tipe === 'ad').length,
   median: { review: median('review'), harga: median('harga'), durasi: median('durasi') },
   gigKita: comp.filter(r => r.seller === 'USERNAME'), kandidat })
```

   Ganti `USERNAME` dengan username akun kita.
3. Simpan `total`, `iklan`, `median`, `gigKita`, dan `kandidat`. Gig dengan `country` selain `ID` tidak dihitung.
4. **Uji coba (9 Desember 2026, keyword Furry illustration):** 4 kandidat teratas menurut aktivitas delivery sama dengan 4 dari 5 gig berantrean terbanyak hasil pengecekan semua gig. Karena itu, 8 kandidat dianggap cukup.

### Langkah 4 — Buka gig kandidat dan gig kita
1. Buka halaman setiap gig kandidat (maksimal 8) dan gig kita di keyword tersebut: `https://www.fiverr.com/[seller]/[slug]`, dengan navigasi biasa dan jeda minimal 1,5 detik antar halaman. Gig yang sudah dibuka di keyword lain tidak perlu dibuka lagi.
2. Jalankan JavaScript berikut di setiap halaman gig:

```javascript
const html = document.documentElement.outerHTML;
const n = re => { const m = html.match(re); return m ? +m[1] : null; };
({ antrean: n(/"ordersInQueue":(\d+)/),
   loves: n(/"gigCollectedCount":(\d+)/),
   reviewSeller: n(/"ratingsCount":(\d+),"countryCode"/),
   respons: n(/"responseTime":(\d+)/),
   deliveryTerakhir: n(/"recentDelivery":(\d+)/),
   memberSince: n(/"memberSince":(\d+)/),
   tags: [...new Set([...html.matchAll(/\{"name":"([^"]+)","slug":"[^"]+","formattedClassification":\{"type":"tagPage"/g)].map(m => m[1]))].slice(0, 5) })
```

3. Nilai yang tidak terbaca ditulis `null` (tampil `-` atau tidak ditampilkan). Tidak boleh menebak.
4. Urutkan kandidat dari `antrean` terbanyak, lalu ambil **3–5 teratas**:
   - Ambil 5 apabila kelimanya memiliki antrean minimal 1.
   - Ambil kurang dari 5 apabila sebagian kandidat berantrean 0, dengan minimal 3 kartu.
5. Kirim hasil per keyword di chat begitu selesai (format di `references/format-hasil.md` bagian 4).

### Langkah 5 — Analisis "kenapa ramai"
Tulis 1–2 kalimat untuk setiap kompetitor yang tampil, **hanya dari data yang terbaca**. Faktor yang dipertimbangkan:
1. Jumlah review gig dan total review seller (bukti sosial).
2. Level seller dan Fiverr's Choice.
3. Harga mulai dibanding median harga di keyword tersebut.
4. Durasi pengerjaan dibanding median durasi.
5. Posisi dan tampil sebagai iklan atau organik.
6. Kecepatan respons dan delivery terakhir (aktivitas seller).
7. Kecocokan judul dan related tags dengan keyword.
8. Lama bergabung (member since).

Analisis tidak boleh mengarang hal yang tidak terlihat di data, misalnya kualitas karya atau strategi internal seller.

### Langkah 6 — Rekomendasi per keyword
Bandingkan gig kita dengan kompetitor yang tampil, lalu tulis maksimal 3 rekomendasi konkret per keyword (contoh: judul, tags, harga paket Basic, durasi, iklan). Rekomendasi wajib realistis sesuai kapasitas produksi.

### Langkah 7 — Terbitkan artifact
1. Salin `assets/template-laporan.html`. Template ini dipakai bersama oleh cek-gig-incognito (objek `DATA`), riset-kompetitor-page1 (objek `DATA_K`), dan rnd-gig (objek `DATA_R`). Tab hanya tampil untuk objek yang terisi.
2. Isi `const DATA_K = null;` dengan objek `DATA_K` hasil riset (lihat `references/format-hasil.md`), termasuk field `akun`.
3. **Mode berdiri sendiri, tanpa artifact laporan:** ganti objek `DATA` (di antara komentar `DATA LAPORAN` dan `AKHIR DATA`) menjadi `const DATA = null;` dan biarkan `DATA_R` bernilai `null`. Terbitkan sebagai artifact baru berjudul "Riset Kompetitor [Nama Akun]".
4. **Apabila sudah ada artifact laporan akun yang sama** (dari skill mana pun): salin `DATA` dan `DATA_R` dari artifact tersebut apa adanya, lalu terbitkan sebagai versi baru artifact yang sama (link tetap sama).
5. Apabila admin hanya meminta keyword tertentu dan artifact sudah memiliki `DATA_K`, ganti hanya objek keyword yang diriset ulang, pertahankan keyword lain, dan perbarui `waktu` serta `temuan`.
6. Kirim ringkasan maksimal 3 poin di chat.

## 3. Apabila diblokir

Apabila muncul verifikasi manusia (CAPTCHA, "press and hold", "It needs a human touch", HTTP 403):
1. Claude wajib berhenti dan tidak boleh mencoba melewati verifikasi.
2. Sampaikan ke admin keyword atau gig tempat proses berhenti, beserta hasil yang sudah didapat.
3. Pastikan panel browser sedang ditampilkan, lalu minta admin menyelesaikan verifikasi sendiri dan mengetik "lanjut". Claude melanjutkan dari gig terakhir.

## 4. Aturan

1. Angka yang tidak terbaca ditulis `null`. Tidak boleh menebak.
2. Data kompetitor hanya dipakai untuk analisis internal. Tidak boleh menyalin judul, thumbnail, deskripsi, atau karya kompetitor ke gig kita. Thumbnail kompetitor tidak dimasukkan ke artifact.
3. Skill hanya membaca halaman publik. Tidak boleh login, tidak boleh mengklik iklan, dan tidak boleh menghubungi seller.
4. Posisi di hasil filter Indonesia berbeda dengan posisi di laporan incognito (tanpa filter). Keduanya tidak boleh dibandingkan langsung.
5. Maksimal 8 gig kandidat dibuka per keyword, ditambah gig kita.
