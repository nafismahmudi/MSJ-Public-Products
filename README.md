# MSJ Public Products

Repositori publik resmi untuk distribusi produk digital MSJ.

## Tujuan

Repositori ini menjadi tempat publikasi file dan materi produk yang memang telah disetujui untuk dibagikan kepada publik atau pembeli. Repositori ini **bukan** tempat penyimpanan source code internal, file kerja, rahasia dagang, kredensial, atau data pelanggan.

## Struktur

- `aksara-byte-wp/` — paket distribusi tema WordPress Aksara Byte yang telah lolos QA dan pemeriksaan lisensi.
- `aksara-byte-astro/` — paket distribusi template Astro Aksara Byte yang telah lolos QA dan pemeriksaan lisensi.
- `digital-downloads/` — produk digital lain yang disetujui untuk publikasi.
- `product-documentation/` — panduan penggunaan, instalasi, changelog, dan FAQ publik.
- `product-previews/` — gambar pratinjau dan materi promosi yang boleh dipublikasikan.

## Alur publikasi

1. Produk dikembangkan dan dikelola secara internal di WDECC.
2. Tim melakukan QA, pemeriksaan keamanan, pemeriksaan lisensi, dan pemeriksaan kelengkapan paket.
3. Pemilik produk menyetujui paket untuk distribusi publik.
4. Hanya artefak final yang disetujui yang disalin ke direktori produk di repositori ini.
5. Tautan unduhan yang sesuai kemudian digunakan pada kanal penjualan, termasuk Lynk.id.

## Struktur paket produk

Setiap produk sebaiknya memiliki folder sendiri dengan:
- `README.md` — ringkasan produk, versi, kompatibilitas, dan petunjuk unduhan.
- `releases/` — arsip distribusi final.
- `documentation/` — dokumentasi untuk pembeli.
- `previews/` — materi visual publik (jika diperlukan).
- `CHANGELOG.md` — riwayat perubahan versi.

## Ketentuan keamanan dan lisensi

- Jangan unggah `.env`, token, API key, password, private key, backup database, data pribadi, atau data pelanggan.
- Jangan unggah source internal atau aset pihak ketiga tanpa hak distribusi yang sesuai.
- Pastikan setiap rilis memiliki nomor versi, catatan perubahan, dan status QA.
- Untuk tema/plugin WordPress, patuhi kewajiban lisensi GPL dan lisensi dependensi yang berlaku.
- Publikasi file di repositori ini berarti file dapat diakses publik. Jangan gunakan repositori ini untuk file yang seharusnya hanya diterima pembeli tertentu atau memerlukan kontrol akses individual.

## Hubungan dengan WDECC

WDECC tetap menjadi sistem internal untuk tata kelola, pengembangan, QA, dan penyimpanan master. Repositori ini hanya menampung salinan distribusi publik yang telah disetujui.

**Status:** Repository library initialized. Belum ada paket produk yang dipublikasikan.
