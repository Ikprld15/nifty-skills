# Format Hasil Riset Kompetitor Halaman 1

Hasil akhir berupa tab "Riset Kompetitor" di artifact laporan cek-gig-incognito, dari `assets/template-laporan.html`. Yang diisi hanya objek `DATA` (disalin dari laporan incognito) dan objek `DATA_K`. Setiap keyword tampil sebagai deretan kartu: kartu gig kita (bingkai biru), lalu 3–5 kompetitor dengan antrean terbanyak.

## 1. Isi objek DATA_K

| Field | Isi |
|---|---|
| `akun` | `{nama, link}` akun yang diriset. Wajib, karena laporan dapat terbit tanpa objek `DATA`. |
| `waktu` | Tanggal dan rentang jam riset dalam WIB, contoh `10 Desember 2026, 09.30–09.45 WIB`. |
| `filter` | `Indonesia`. |
| `temuan` | Maksimal 3 butir `{judul, isi}`: Fakta, Analisis, Perlu perhatian. |
| `keyword` | Satu objek per keyword yang diriset (lihat bagian 2). |
| `metode` | 2–3 paragraf cara riset. Sebutkan jumlah keyword dan jumlah gig yang dibuka. |

## 2. Isi setiap keyword

```
{keyword:"Chibi emotes", gigKita:"Chibi Emotes, Twitch Emotes", posisiKita:7,
 jumlahDicek:43, jumlahIklan:19, kandidatDibuka:8,
 kompetitor:[ {...gig kita, milikKita:true}, {...}, {...} ],
 rekomendasi:["...", "..."]}
```

1. **`keyword`** ditulis persis seperti di laporan incognito atau seperti yang diminta admin.
2. **`gigKita`**: nama gig kita untuk keyword ini. Lebih dari satu gig dipisah koma.
3. **`posisiKita`**: posisi terbaik gig kita di halaman 1 hasil filter Indonesia. `null` apabila tidak muncul.
4. **`jumlahDicek`**, **`jumlahIklan`**: jumlah seluruh kompetitor dan kompetitor iklan di halaman 1 (`total` dan `iklan` dari Langkah 3).
5. **`kandidatDibuka`**: jumlah gig kandidat yang dibuka (maksimal 8).
6. **`kompetitor`**: baris gig kita (`milikKita:true`) ditambah **3–5 kompetitor** antrean terbanyak. Template menampilkan maksimal 5 kompetitor.
7. **`rekomendasi`**: maksimal 3 butir.

## 3. Isi setiap kartu

```
{posisi:16, nama:"Usagi Ume", link:"https://www.fiverr.com/usagiume_art/slug",
 level:"level_one_seller", tipe:"org", fiverrChoice:false,
 judul:"draw emotes, chibi emotes, twitch emotes, animated emotes, vtuber for stream",
 rating:4.89, review:301, harga:15, durasi:3,
 antrean:6, loves:640, reviewSeller:736,
 tags:["twitch emotes","furry","twitch","animated emotes","emotes"],
 respons:"±1 jam", lastDelivery:"7 jam lalu",
 alasan:"Didukung review 301 jauh di atas median 57, respons ±1 jam, dan delivery terakhir kurang dari 1 hari lalu."}
```

| Field | Sumber | Tampil di kartu |
|---|---|---|
| `posisi`, `tipe` | Halaman pencarian | Baris atas: "#16 Organik" atau "#3 Iklan" |
| `nama`, `link`, `level`, `fiverrChoice` | Halaman pencarian | Nama seller (link ke gig) dan level |
| `judul` | `title` di halaman pencarian, tanpa "I will" | "I will ..." (2 baris) |
| `rating`, `review` | Halaman pencarian | ★ 4.89 (301) |
| `harga`, `durasi` | Halaman pencarian | From US$15, 3 hari |
| `tags` | Related tags di halaman gig, maksimal 5 | Chip ungu |
| `antrean` | `ordersInQueue` di halaman gig | Chip hijau (ikon truk) |
| `loves` | `gigCollectedCount` di halaman gig | Chip merah (ikon hati) |
| `reviewSeller` | Total review seller di halaman gig | Chip oranye (ikon bintang) |
| `respons`, `lastDelivery` | Halaman gig, opsional | Dipakai untuk analisis |
| `alasan` | Analisis 1–2 kalimat (SKILL.md Langkah 5). Kosong untuk gig kita | Catatan di bawah kartu |
| `milikKita` | `true` hanya untuk gig kita | Kartu berbingkai biru |

Nilai `null` tidak ditampilkan di kartu.

## 4. Pesan per keyword di chat (selama proses)

```
**[KEYWORD]** · gig kita: [nama gig] (posisi #[n], antrean [n]) · [kandidat] dari [total] gig dibuka

| # | Seller | Tipe | Antrean | Loves | Review | Harga |
|---|---|---|---|---|---|---|
| 16 | Usagi Ume | Organik | 6 | 640 | 301 | $15 |
```

Tampilkan 3–5 kompetitor yang masuk kartu saja.
