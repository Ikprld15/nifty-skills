# Format Hasil RND Gig

Hasil akhir berupa tab "RND Gig" di artifact laporan cek-gig-incognito yang sama, dari `assets/template-laporan.html`. Yang diisi adalah objek `DATA` dan `DATA_K` (disalin apa adanya dari laporan) serta objek `DATA_R`.

## 1. Isi objek DATA_R

| Field | Isi |
|---|---|
| `akun` | `{nama, link}` akun pemilik gig. Wajib, karena laporan dapat terbit tanpa objek `DATA`. |
| `waktu` | Tanggal dan rentang jam RND dalam WIB. |
| `gigs` | Satu objek per gig yang di-RND. Gig yang di-RND ulang menggantikan objek lamanya. |
| `metode` | 2–3 paragraf cara RND: keyword sumber, filter level, jumlah benchmark, sumber data. |

## 2. Isi setiap gig

| Field | Isi |
|---|---|
| `nama` | Nama gig singkat, sama dengan laporan incognito. |
| `levelAkun` | `seller_level` akun kita apa adanya, contoh `level_two_seller`. |
| `filterLevel` | Teks level benchmark, contoh `Level 1 dan Level 2` atau `Maksimal Level 2`. |
| `filterLokasi` | Teks lokasi seller benchmark, contoh `Indonesia`. `null` apabila semua negara. |
| `sumberKeyword` | Keyword yang dipakai mencari benchmark. |
| `benchmark` | 4–6 akun benchmark (format kartu di bagian 3). |
| `frekuensiTag` | Array `[tag, jumlah akun]`, urut dari terbanyak, maksimal 15. |
| `keywordUtama` | Satu keyword utama, ditulis huruf kecil seperti tag. |
| `alasanKeyword` | 1–2 kalimat: kenapa keyword ini dipilih, dari frekuensi tag dan posisi gig kita di laporan incognito. |
| `sekarang` | `{judul, tags:[...], harga:[basic, standard, premium]}` kondisi gig saat ini. `null` untuk gig baru. |
| `judul` | `{bagian:[[teks, jenis], ...]}` tanpa "I will". `jenis`: `pemanis`, `utama`, atau `keyword`. Gabungan teks adalah judul utuh. |
| `tags` | 5 tag. Tag pertama adalah keyword utama. |
| `deskripsi` | 8 objek `{bagian, teks}` sesuai urutan panduan. Keyword utama ditandai `**...**`. Baris baru ditulis `\n`. |
| `paket` | 3 objek `{tingkat, nama, deskripsi, harga, durasi, revisi}` untuk Basic, Standard, Premium. Keyword utama di nama atau isi ditandai `**...**`. |
| `acuanHarga` | 1–2 kalimat: median harga per paket dari benchmark dan alasan harga usulan. |
| `faq` | 10 objek `{q, a, jenis}`. `jenis`: `khusus` (3–4 buah) atau `umum`. |
| `catatan` | Hal yang wajib dicek admin sebelum dipakai, contoh promo yang perlu dikonfirmasi atau kapasitas illustrator. |

## 3. Isi setiap kartu benchmark

```
{posisi:3, nama:"Cloudya", link:"https://www.fiverr.com/seller/slug", level:"level_one_seller", tipe:"org",
 judul:"draw custom twitch emote and sub badges for vtuber stream", rating:4.9, review:49,
 harga:5, durasi:2, antrean:7, loves:50, reviewSeller:55,
 tags:["sub badges","vtuber","animated emote","twitch","emotes"],
 catatan:"Muncul di halaman 1 dengan 49 review; paket Basic $5, Standard $25, Premium $50."}
```

Nilai `null` tidak ditampilkan.

## 4. Tampilan otomatis template

1. Judul diberi warna per bagian (pemanis, keyword utama, pendukung) dan penghitung karakter. Lebih dari 80 karakter tampil merah.
2. Deskripsi ditampilkan per bagian, dengan penghitung karakter (maksimal 1.200) dan tombol salin.
3. Isi paket diberi penghitung karakter (maksimal 100).
4. Tombol salin tersedia untuk judul, tag, deskripsi, dan FAQ. Huruf tebal tidak ikut tersalin; admin menebalkannya di editor Fiverr.

## 5. Pesan di chat (selama proses)

Setelah benchmark selesai dibaca, kirim satu pesan:

```
**[NAMA GIG]** · keyword sumber: [keyword] · benchmark [level]

| # | Seller | Level | Review | Harga | Antrean | Tag |
|---|---|---|---|---|---|---|
| 3 | Cloudya | Level 1 | 49 | $5 | 7 | sub badges, vtuber, ... |

Keyword utama usulan: **[keyword]** ([n] dari [n] benchmark memakai tag ini)
```
