---
name: "cek-gig-incognito"
description: Gunakan saat Admin Marketing atau Koordinator Nifty Studio ingin mengecek posisi setiap gig di satu akun Fiverr secara real time tanpa login (setara incognito), berdasarkan keyword dari Related tags tiap gig, di halaman 1–10, terpisah antara posisi original dan ads, beserta jumlah love tiap gig. Hasil berupa artifact berbranding Nifty. Wajib diawali link akun Fiverr. Pemicu - "cek gig incognito", "cek posisi gig", "ranking gig", "gig kita di page berapa", "cek love gig".
---

# Cek Posisi Gig Incognito — Nifty Studio

Yang dimaksud cek gig incognito adalah melihat hasil pencarian Fiverr seperti yang dilihat buyer baru, yaitu tanpa login dan tanpa riwayat personal, dengan tujuan mengetahui posisi nyata setiap gig, baik posisi original (organik) maupun posisi iklan (ads), beserta jumlah love hari ini.

Hasil akhir wajib berupa **artifact** dari template `assets/template-laporan.html` (palet logo Nifty). Aturan isi ada di `references/format-hasil.md`. Baca keduanya sebelum menyusun hasil.

## 1. Input wajib

1. **Link akun Fiverr** yang dicek, contoh `https://www.fiverr.com/username`. Skill tidak boleh berjalan tanpa link ini. Apabila admin belum memberikannya, minta terlebih dahulu.
2. **Hasil cek sebelumnya** (opsional). Dapat berupa link artifact laporan sebelumnya atau teks yang ditempel admin. Apabila ada, skill menambahkan perubahan love dan posisi.

## 2. Langkah kerja

### Langkah 1 — Ambil daftar gig
1. Ambil username dari link akun.
2. Ambil daftar gig yang tayang. Apabila konektor Fiverr tersedia, gunakan alat daftar gig penjual. Apabila tidak, buka halaman profil akun di browser.
3. Tampilkan daftar gig (nama singkat + link) dalam satu pesan singkat, lalu langsung lanjut.

### Langkah 2 — Siapkan browser tanpa login
1. Gunakan browser yang tersedia di sesi (browser bawaan aplikasi Claude desktop atau Claude in Chrome).
2. Buka https://www.fiverr.com dan cek status login: header memuat "Sign in" dan "Join" berarti tidak login. Apabila Fiverr dalam kondisi login, hasil tidak setara incognito. Sampaikan ke admin dan minta memakai browser yang tidak login ke Fiverr. Claude tidak boleh logout dari akun admin tanpa izin.
3. Buka halaman gig pertama. Apabila muncul verifikasi manusia, ikuti bagian 3. Pengalaman uji coba: verifikasi biasanya muncul sekali di awal, lalu proses berjalan lancar setelah admin menyelesaikannya.

### Langkah 3 — Ambil love dan keyword per gig
1. Buka halaman setiap gig secara berurutan (navigasi biasa di tab yang sama).
2. **Keyword wajib diambil dari bagian "Related tags"** di bagian bawah halaman gig. Bagian ini dimuat saat halaman digulir. Keyword ditulis persis seperti di halaman.
3. Jumlah tag tidak selalu 5. Apabila halaman hanya memuat 4 tag atau kurang, pakai yang ada dan beri catatan. Keyword tidak boleh ditambah atau dikarang.
4. **Loves** diambil dari angka di samping ikon hati (elemen `collect-count`).
5. Jalankan JavaScript berikut di tab gig:

```javascript
window.scrollTo(0, document.body.scrollHeight);
await new Promise(r => setTimeout(r, 2500));
window.scrollTo(0, document.body.scrollHeight);
await new Promise(r => setTimeout(r, 1500));
const h = [...document.querySelectorAll('h2,h3,h4,p,span,div')]
  .find(e => /^\s*Related tags\s*$/i.test(e.textContent));
const tags = h ? [...h.parentElement.querySelectorAll('a,li,span')]
  .map(e => e.innerText.trim())
  .filter((t, i, a) => t && !/Related tags/i.test(t) && a.indexOf(t) === i) : [];
const loves = document.querySelector('.collect-count')?.innerText.trim() || '-';
({ tags, loves, title: document.title.slice(0, 40) })
```

6. Apabila jumlah tag yang terbaca kurang dari 5, konfirmasi dengan membaca teks halaman setelah kata "Related tags" (`document.body.innerText`).
7. Tampilkan tabel gig + keyword + loves dalam satu pesan, lalu langsung lanjut ke pencarian.

### Langkah 4 — Cari posisi di halaman 1–10
1. Kumpulkan semua keyword unik dari seluruh gig. Satu keyword cukup dicari satu kali, karena satu pencarian mencatat posisi semua gig akun sekaligus.
2. **Cara membaca halaman pencarian.** Jangan membuka dan menggulir setiap halaman pencarian satu per satu. Dari tab Fiverr yang sama (sesi tidak login yang sama), ambil HTML halaman pencarian dengan `fetch` lalu baca data gig di dalamnya. Halaman yang dirender hanya memuat sebagian kartu, sedangkan data lengkapnya ada di HTML.
3. **Cara membedakan original dan ads.** Label "Ad" di kartu berbentuk gambar, sehingga tidak dapat dibaca sebagai teks. Di data halaman, setiap gig diawali `{"gigId":`. Gig iklan memiliki `"type":"promoted_gigs"` sebelum `"seller_name"`. Gig dengan `recommendation_ftb` adalah baris rekomendasi, bukan hasil utama.
4. Jalankan proses sebagai pekerjaan latar di tab tersebut, lalu pantau progresnya. Tab tidak boleh dinavigasi selama proses berjalan. Kode:

```javascript
const KW = [/* semua keyword unik */];
const USER = 'username-akun';
window.__job = {status:'running', done:0, total:KW.length*10, res:{}, log:[], blockedAt:null};
(async () => {
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  for (const kw of KW) {
    __job.res[kw] = {};
    for (let p = 1; p <= 10; p++) {
      const r = await fetch('/search/gigs?query=' + encodeURIComponent(kw) + (p > 1 ? '&page=' + p : ''), {credentials:'include'});
      const t = await r.text();
      if (r.status !== 200 || /It needs a human touch|px-captcha/i.test(t.slice(0, 30000))) {
        __job.status = 'blocked'; __job.blockedAt = {kw, p, status: r.status}; return;
      }
      const seen = new Set();
      for (const s of t.split('{"gigId":').slice(1)) {
        const seller = (s.match(/"seller_name":"([^"]+)"/) || [])[1];
        if (seller !== USER) continue;
        const slug = (s.match(/"cached_slug":"([^"]+)"/) || [])[1];
        const head = s.slice(0, s.indexOf('"seller_name"'));
        const kind = /promoted_gigs/.test(head) ? 'ad' : (/recommendation_ftb/.test(head) ? 'ftb' : 'orig');
        const key = slug + '|' + kind; if (seen.has(key)) continue; seen.add(key);
        const o = __job.res[kw][slug] ||= {orig:[], ad:[], ftb:[]}; o[kind].push(p);
      }
      __job.done++;
      await sleep(1500 + Math.random() * 1500);
    }
  }
  __job.status = 'done';
})();
'started'
```

5. Pantau dengan membaca `__job.status`, `__job.done`, dan `__job.res` setiap ±3 menit (tunggu dengan perintah sleep di shell, bukan di dalam JavaScript, karena satu panggilan JavaScript dibatasi ±45 detik). Satu halaman memakan ±3,5 detik, jadi 370 halaman ±22 menit.
6. Begitu semua keyword satu gig selesai, kirim tabel gig tersebut ke admin, dengan tujuan hasil sebagian tetap bisa dipakai apabila proses terhenti.
7. **Posisi per gig** dibaca dari keyword milik gig itu saja: halaman original pertama dan semua halaman ads untuk slug gig tersebut.
8. **Temuan lintas gig.** Apabila sebuah keyword menampilkan gig lain dari akun yang sama, dan keyword itu bukan tag gig tersebut, catat di daftar lintas gig. Daftar ini menunjukkan gig yang saling bersaing.

### Langkah 5 — Susun dan terbitkan artifact
1. Salin `assets/template-laporan.html`, lalu ganti **hanya** isi objek `DATA` (di antara komentar `DATA LAPORAN` dan `AKHIR DATA`). Struktur, warna, dan font tidak boleh diubah.
   - Template yang sama dipakai skill riset-kompetitor-page1 (tab Riset Kompetitor, objek `DATA_K`) dan rnd-gig (tab RND Gig, objek `DATA_R`). Untuk cek baru, biarkan `DATA_K` dan `DATA_R` bernilai `null`.
   - Apabila sudah ada artifact laporan akun yang sama (misalnya dari riset-kompetitor-page1 atau rnd-gig yang dijalankan sendiri), salin `DATA_K` dan `DATA_R` dari artifact tersebut apa adanya, lalu terbitkan sebagai versi baru artifact yang sama. Beri tahu admin bahwa data kompetitor dan RND di artifact itu berasal dari tanggal sebelumnya.
2. Isi `DATA` mengikuti `references/format-hasil.md`.
3. Terbitkan sebagai artifact baru berjudul "Cek Posisi Gig [Nama Akun]", lalu kirim ringkasan maksimal 3 poin di chat. Link artifact tidak perlu ditulis ulang karena kartunya sudah tampil.
4. Apabila alat artifact tidak tersedia di sesi, kirim file HTML hasil isian ke admin.

## 3. Apabila diblokir

Apabila muncul verifikasi manusia (CAPTCHA, "press and hold", "It needs a human touch", HTTP 403) atau `__job.status` bernilai `blocked`:
1. Claude wajib berhenti dan tidak boleh mencoba melewati verifikasi.
2. Sampaikan ke admin keyword dan halaman tempat proses berhenti, beserta hasil yang sudah didapat.
3. Pastikan panel browser sedang ditampilkan, lalu minta admin menyelesaikan verifikasi sendiri di browser dan mengetik "lanjut". Claude melanjutkan dari keyword dan halaman terakhir.
4. Alternatif: admin mengirim screenshot hasil pencarian dari jendela incognito, lalu Claude melanjutkan dari screenshot.

## 4. Aturan

1. Angka dan posisi yang tidak terbaca ditulis `-`. Tidak boleh menebak.
2. Hasil hanya dibandingkan dengan cek yang memakai cara dan lokasi yang sama, karena hasil pencarian Fiverr dapat berbeda menurut lokasi, mata uang, dan waktu.
3. Skill hanya membaca halaman publik. Tidak boleh login, tidak boleh mengubah apa pun di akun, dan tidak boleh mengklik iklan.
4. Jeda antar halaman minimal 1,5 detik, dengan tujuan tidak memicu sistem anti-bot Fiverr.
