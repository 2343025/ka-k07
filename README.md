# MANGAKU

Website statis rekomendasi manga dari kelompok **Geda Gedi**, dibuat untuk Tugas Besar Komputasi Awan. Situs ini adalah latihan, bukan layanan komersial.

## Tujuan Proyek

MANGAKU membantu pembaca menemukan manga berikutnya yang layak dibaca. Setiap judul dipilih oleh tim, lalu dirangkum dalam sinopsis singkat yang tidak membocorkan kejutan cerita. Situs ini tidak menyediakan bacaan. Pengunjung diarahkan membaca lewat penerbit atau platform resmi.

Proyek ini juga dipakai untuk latihan alur kerja berikut:

- Menulis website statis dengan HTML dan CSS
- Mengelola versi dengan Git dan GitHub
- Menerbitkan website di Cloudflare Pages
- Menguji, memperbarui, dan memulihkan website

## Struktur Folder

```
public/
├── index.html          Halaman utama (Beranda, Tentang, Manga, Keunggulan, Tim, Penyelenggara, FAQ, Kontak)
├── style.css           Gaya tampilan
├── videos/
│   └── latar.mp4       Video latar pada bagian Beranda
└── images/
    ├── hero.svg        Poster cadangan untuk video
    ├── kegiatan.svg    Ilustrasi pada bagian Tentang
    ├── foto/
    │   └── tentang.jpg Foto rak manga (menggantikan ilustrasi bila ada)
    └── manga/          Sampul manga (.jpg, .png, atau .webp)
```

Nama berkas sampul harus sama dengan nilai `berkas` di `index.html`, misalnya `takopi-no-genzai.jpg`.

## Mengubah Isi dan Gambar

- **Sampul manga:** simpan di `images/manga/` dengan nama `takopi-no-genzai`, `shangri-la-frontier`, `kage-no-jitsuryokusha`, dan `yakusoku-no-neverland` (.jpg, .png, atau .webp). Gunakan rasio 3:4 (misalnya 600x800), huruf kecil tanpa spasi, dan ukuran sebaiknya di bawah 300 KB. Selama gambar belum ada, kartu menampilkan sampul warna dengan judul.
- **Foto Tentang:** simpan sebagai `images/foto/tentang.jpg` dengan rasio 3:2 (misalnya 1200x800). Tanpa foto ini, yang tampil adalah ilustrasi `kegiatan.svg`.
- **Daftar manga:** diatur lewat larik `daftarManga` di bagian `<script>` pada `index.html` (judul, penulis, berkas, warna, dan sinopsis). Genre ditulis di dalam sinopsis, bukan sebagai label terpisah.
- **Daftar anggota:** diatur lewat larik `anggota` di `index.html` (nama dan tugas uji). Kartu menampilkan inisial nama secara otomatis.

## Tema Tampilan

Latar hitam-navy dengan aksen merah crimson dan ungu serta teks putih, terinspirasi palet karakter Chisa dari Wuthering Waves. Judul memakai font Fraunces. Bagian Penyelenggara memakai panel bergaya halaman manga.

## Isi Halaman

| Bagian | Isi |
|---|---|
| Beranda | Motto, tombol menuju rekomendasi dan tentang, serta statistik singkat |
| Tentang | Tujuan MANGAKU, foto rak manga, dan cara kerja rekomendasi |
| Manga | Empat rekomendasi dengan sampul, penulis, dan sinopsis di jendela detail |
| Keunggulan | Tiga prinsip kurasi |
| Our Team | Delapan anggota dengan inisial, nama, dan tugas uji masing-masing |
| Penyelenggara | Nama kelompok, jumlah anggota, dan brand proyek |
| FAQ | Pertanyaan umum |
| Kontak | Alamat email untuk saran rekomendasi atau pertanyaan |

## Menjalankan di Laptop

Jalankan perintah ini dari folder akar proyek di terminal Ubuntu (WSL):

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory public
```

Buka `http://localhost:8000` di browser. Alamat ini hanya untuk pengujian di laptop dan bukan URL pengumpulan. Tekan `Ctrl+C` untuk menghentikan server.

## Hosting

- **Platform:** Cloudflare Pages (paket Free)
- **Nama proyek:** ka-k07-gedagedi
- **Branch produksi:** `main`
- **Build command:** `exit 0`
- **Build output directory:** `public`
- **URL produksi:** https://ka-k07-gedagedi.pages.dev/
- **Repositori:** https://github.com/2343025/ka-k07

## Sumber Template, Gambar, dan Aset

| Berkas | Sumber | Keterangan |
|---|---|---|
| `index.html`, `style.css` | Dibuat kelompok | Tidak memakai template dari luar |
| Font Fraunces | Google Fonts | SIL Open Font License |
| `videos/latar.mp4` | Live wallpaper "Anime Chisa reading" oleh Green Kitten, diunduh dari [Wallper](https://www.wallper.app/wallpaper/anime/anime-chisa-reading-c2ec0a5d-33ec-4fac-9eb3-23831be450ee) (1920x1080, 0:22, 26,98 MB) | Hak cipta video milik pembuatnya (Green Kitten). Halaman sumber tidak mencantumkan lisensi untuk dipakai ulang di website. Dipakai hanya untuk keperluan tugas kuliah dan akan diganti dengan video berlisensi atau buatan sendiri jika izin tidak diperoleh. |
| `images/hero.svg` | Buatan sendiri oleh kelompok Geda Gedi | Dibuat sendiri untuk tugas ini. Boleh dipakai dalam proyek ini. |
| `images/kegiatan.svg` | Buatan sendiri oleh kelompok Geda Gedi | Dibuat sendiri untuk tugas ini. Boleh dipakai dalam proyek ini. |
| `images/foto/tentang.jpg` | Foto rak manga dari unggahan [Instagram](https://www.instagram.com/p/DfkLZe5idlw/) | Hak cipta milik pemilik unggahan. Dipakai hanya untuk keperluan tugas kuliah dan bukan untuk tujuan komersial. Kelompok tidak memiliki surat izin dari pemilik foto. |
| `images/manga/takopi-no-genzai.jpg` | Taizan 5, Shonen Jump+ (Shueisha) | Hak cipta milik Taizan 5 dan Shueisha. Dipakai hanya untuk identifikasi judul pada tugas kuliah. |
| `images/manga/shangri-la-frontier.jpg` | Katarina (cerita) dan Ryosuke Fuji (gambar), Weekly Shonen Magazine (Kodansha) | Hak cipta milik Katarina, Ryosuke Fuji, dan Kodansha. Dipakai hanya untuk identifikasi judul pada tugas kuliah. |
| `images/manga/kage-no-jitsuryokusha.jpg` | Daisuke Aizawa (novel) dan Anri Sakano (manga), The Eminence in Shadow | Hak cipta milik Daisuke Aizawa, Anri Sakano, dan penerbitnya. Dipakai hanya untuk identifikasi judul pada tugas kuliah. |
| `images/manga/yakusoku-no-neverland.jpg` | Kaiu Shirai (cerita) dan Posuka Demizu (gambar), Weekly Shonen Jump (Shueisha) | Hak cipta milik Kaiu Shirai, Posuka Demizu, dan Shueisha. Dipakai hanya untuk identifikasi judul pada tugas kuliah. |

Sampul manga dan foto rak manga pada bagian Tentang bukan karya kelompok dan tidak digunakan untuk tujuan komersial. Kelompok tidak memiliki surat izin dari pemegang hak cipta.

## Izin Penggunaan

Kode HTML dan CSS milik kelompok Geda Gedi dan dipakai untuk keperluan tugas kuliah. Sampul manga, judul, dan sinopsis adalah milik pengarang dan penerbit masing-masing. Pengunjung diarahkan membaca lewat penerbit atau platform resmi.

Untuk aset lain, ikuti izin yang tercantum di tabel sumber di atas.

## Anggota Kelompok

| Nama | Tugas Uji |
|---|---|
| Muhammad Hadri | U01 Akses publik |
| Ivan Christoferd J.P | U02 Isi halaman |
| Pintaka Arisna | U03 Gambar |
| Agung Prasetyo | U04 Navigasi |
| Kimi Rei Constantine | U05 Tampilan ponsel |
| Delia Euclid Paramitha | U06 Hosting jarak jauh |
| Gabriel Natanael | U07 Pembaruan |
| Tio Andriano | U08 Pemulihan |

## Catatan Pengembangan

- Jangan menaruh NIM, nomor telepon, sandi, token, atau file `.env` di repositori ini.
- Jangan membuat repositori baru setiap kali mengedit. Gunakan `git pull --ff-only` sebelum mulai bekerja.
- Catatan pengujian ada di `docs/hasil-uji.csv` dan catatan kontribusi di `docs/kontribusi.csv`.
