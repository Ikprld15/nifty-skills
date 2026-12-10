# nifty-skills

Marketplace skill internal Nifty Studio. Dikelola oleh Koordinator (Ika Aprilia). Repository ini bersifat private.

## Isi plugin nifty-studio

| Skill | Fungsi | Pengguna |
|---|---|---|
| cs-inggris-pemula-3d | Balasan chat buyer 3D mengikuti 16 tahap SOP Chat Admin, dengan penjelasan | Admin baru akun Ika Nifty, Kaya Nifty |
| cs-inggris-pemula-gfs | Balasan chat buyer GFS mengikuti SOP Chat Admin GFS, dengan penjelasan dan format BREAKDOWN | Admin baru akun Airi Himari |
| cs-inggris-advance-3d | Balasan cepat sesuai arahan admin + terjemahan | Admin berpengalaman akun 3D |
| cs-inggris-advance-gfs | Terjemahan, maksud klien, dan 2 opsi balasan | Admin berpengalaman akun Airi Himari |
| cs-mira-headhunter-3d | Balasan untuk Mira (Template A–E) | Admin akun 3D |
| cs-mira-headhunter-gfs | Balasan untuk Mira (Template A–E) | Admin akun Airi Himari |
| cek-gig-incognito | Posisi gig halaman 1–10 (original dan ads) + loves | Admin Marketing, Koordinator |
| riset-kompetitor-page1 | Kompetitor Indonesia di halaman 1 + analisis kenapa ramai | Admin Marketing, Koordinator |
| rnd-gig | Draft gig baru (judul, tag, deskripsi, paket, FAQ) | Admin Marketing, Koordinator |

## Cara pasang (untuk tim)

1. Pastikan akun GitHub Anda sudah diberi akses ke repository ini oleh Koordinator.
2. Di Claude: **Customize → Plugins → Add marketplace**, lalu masukkan `[username-github]/nifty-skills`.
3. Pasang plugin **nifty-studio**, lalu nyalakan **Sync automatically**.
4. Untuk skill riset (cek-gig-incognito, riset-kompetitor-page1, rnd-gig): gunakan aplikasi Claude desktop.

## Ketentuan

1. Perubahan isi skill hanya dilakukan oleh Koordinator di repository ini.
2. Admin tidak boleh membuat salinan skill dengan nama yang sama di akun pribadi.
3. Masukan perbaikan skill disampaikan ke Koordinator beserta contoh kasusnya.

## Cara update (Koordinator)

1. Edit file di folder `plugins/nifty-studio/skills/[nama-skill]/`.
2. Naikkan `version` di `.claude-plugin/marketplace.json` dan `plugins/nifty-studio/.claude-plugin/plugin.json` (contoh 1.0.0 → 1.1.0).
3. Commit dengan pesan yang jelas, contoh `cs-inggris-pemula-3d: tambah aturan face rigging`.
4. Di Claude, buka marketplace lalu pilih **Check for updates** untuk memastikan versi terbaru sudah masuk.
