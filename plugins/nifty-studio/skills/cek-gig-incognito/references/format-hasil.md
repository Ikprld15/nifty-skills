# Format Hasil Cek Gig Incognito

Hasil akhir berupa artifact dari `assets/template-laporan.html`. Yang diisi hanya objek `DATA`. Pesan per gig di chat (selama proses) memakai tabel di bagian 5.

## 1. Isi objek DATA

| Field | Isi |
|---|---|
| `akun` | `{nama, link}`. Nama tampilan akun dan link profil. |
| `waktu` | Tanggal dan rentang jam cek dalam WIB, contoh `9 Desember 2026, 16.20–16.47 WIB`. |
| `status` | `Tidak login (setara incognito)` atau `Login (hasil tidak setara incognito)`. |
| `pembanding` | Tanggal cek sebelumnya bila ada, selain itu `null`. |
| `temuan` | Maksimal 3 butir `{judul, isi}`: Fakta, Perubahan (hanya bila ada pembanding), Perlu perhatian. Analisis boleh menggantikan Perubahan bila tidak ada pembanding. |
| `gigs` | Satu objek per gig, urut sesuai daftar gig akun. |
| `lintas` | Daftar keyword yang memunculkan gig lain dari akun yang sama. Kosongkan `[]` bila tidak ada. |
| `metode` | Tiga paragraf cara cek. Ubah jumlah keyword dan halaman sesuai cek hari itu. |

## 2. Isi setiap gig

```
{nama:"Anime PFP", loves:117, lovesPrev:null, link:"https://www.fiverr.com/akun/slug",
 kw:[["Anime pfp", 1, [], null], ...], catatan:"..."}
```

1. **`nama`** diambil dari inti judul gig, ditulis Title Case. Contoh: judul "I will create 3D low poly character for games" menjadi `Low Poly Character`. Tampilan otomatis memakai huruf kapital.
2. **`loves`** adalah jumlah love hari ini. `lovesPrev` diisi angka cek sebelumnya bila ada.
3. **`kw`** berisi `[keyword, halamanOriginal, halamanAds, halamanOriginalSebelumnya]`:
   - `halamanOriginal`: halaman pertama gig muncul tanpa label iklan (1–10). `null` apabila tidak ditemukan sampai halaman 10 (tampil sebagai `-`).
   - `halamanAds`: array semua halaman tempat gig muncul sebagai iklan, contoh `[5,8,9]`. Array kosong apabila tidak muncul. Template otomatis menulis rentang (`1-10`, `1-4`) atau daftar (`5, 8, 9`).
   - `halamanOriginalSebelumnya`: diisi bila ada pembanding, selain itu boleh dihilangkan.
4. **`catatan`** (opsional) untuk hal yang perlu diketahui admin, contoh "Halaman gig hanya memuat 4 related tags."

## 3. Isi lintas gig

```
["Twitch panels", "Twitch Panels", "Twitch Overlay", 4, []]
```

Urutan: keyword, gig pemilik tag, gig yang muncul, halaman original, array halaman ads. Hanya dicatat apabila keyword tersebut bukan tag dari gig yang muncul.

## 4. Perubahan dari cek sebelumnya

Template menampilkan selisih secara otomatis dari `lovesPrev` dan elemen keempat `kw`:
- Love: `▲ 4` atau `▼ 2`.
- Halaman original: `▲ dari 3` (naik ke halaman lebih kecil) atau `▼ dari 1`.

## 5. Tabel per gig di chat (selama proses)

```
**[NAMA GIG SINGKAT, HURUF KAPITAL]**

Loves : [angka]

| ORIGINAL | PAGE | ADS | PAGE |
|---|---|---|---|
| [keyword 1] | [halaman] | [keyword 1] | [halaman] |
```

## 6. Contoh

**TWITCH OVERLAY**

Loves : 3

| ORIGINAL | PAGE | ADS | PAGE |
|---|---|---|---|
| Animated overlay | 3 | Animated overlay | 5, 8, 9 |
| Twitch overlay | 2 | Twitch overlay | 5 |
| Vtuber overlay | 2 | Vtuber overlay | - |
| Stream overlay | 2 | Stream overlay | - |
| Overlay | - | Overlay | 2, 10 |
