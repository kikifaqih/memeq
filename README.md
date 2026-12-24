# SweetChoco — Website Katalog & Pemesanan WhatsApp (PWA)

Website statis responsif untuk SweetChoco, usaha pisang coklat dan minuman segar. Dibuat dengan HTML, CSS, dan JavaScript murni.

## Fitur

- Homepage, katalog, Tentang Kami, dan Kontak dengan identitas visual SweetChoco.
- Katalog Pisang Coklat, Minuman, dan Bundling / Paket Hemat.
- Pencarian dan filter kategori.
- Klik kartu produk untuk membuka detail dengan dua aksi: **Beli Sekarang** (langsung ke checkout) dan **Tambah ke Keranjang**.
- Variasi topping hanya untuk produk Pisang Coklat; topping dan harga dapat diatur admin.
- Level es hanya untuk produk Minuman dan Bundling; pilihan level es dapat diatur admin.
- Opsi kemanisan dan tingkat kepahitan kopi pada produk minuman yang sesuai.
- Dashboard admin untuk tambah/edit/hapus produk, stok, label produk (misalnya BEST SELLER, NEW, PROMO, COMING SOON), status tersedia, dan foto.
- Pembuatan bundling dengan memilih item dan kuantitas, lalu memberi potongan harga dalam persen atau nominal. Harga paket dihitung otomatis dari harga komponen setelah diskon.
- Jadwal pengantaran: pembeli dapat memilih antar sekarang atau menentukan tanggal dan jam. Jadwal lampau ditolak saat checkout.
- Estimasi ongkir otomatis berdasarkan kata kunci area pada alamat; tarif area dapat ditambah, diedit, dan dihapus oleh admin. Alamat di luar area yang diatur akan ditandai menunggu konfirmasi admin, tanpa mengarang tarif.
- Checkout tanpa akun yang menyusun pesan WhatsApp otomatis.
- Tombol pintasan WhatsApp, GoFood/Gojek, dan Instagram pada halaman Kontak.
- PWA dengan `manifest.json`, ikon 192/512, service worker, dan cache app shell untuk dukungan penggunaan offline terbatas.

## Cara menjalankan

1. Ekstrak ZIP ke sebuah folder.
2. Buka `index.html` di browser untuk melihat versi lokal. Untuk pengujian PWA gunakan HTTPS atau server localhost.
3. Untuk GitHub Pages, unggah seluruh isi folder `sweetchoco-website` ke repository project site yang sesuai.
4. Buka website di Chrome Android, lalu pilih **Install app / Instal aplikasi** dari menu Chrome jika opsi tersebut tersedia.

## Link toko

- WhatsApp admin: `6282399364490`
- GoFood: pintasan “Kami juga tersedia di Gojek” tersedia pada bagian Kontak.
- Instagram: `@sweetchooccoo` tersedia pada bagian Kontak.

## Dashboard admin demo

Tautan **Admin** berada di bagian footer.

- Username: `admin`
- Password: `sweet123`

Di dashboard, admin dapat mengatur produk dan stok, mengubah label, mengelola daftar topping dan level es, membuat bundling baru dengan komponen dan diskon, serta mengatur ongkir berdasarkan area/kata kunci alamat. Harga bundling baru dihitung dari harga semua komponen dikurangi diskon yang dipilih.

## Catatan penting untuk operasional

Versi ini tetap merupakan **frontend statis/demo tanpa backend**. Login demo, katalog, foto yang diunggah, pengaturan topping/level es, stok, dan tarif ongkir per area disimpan di `localStorage` perangkat/browser masing-masing. Data admin belum terlindungi autentikasi server dan tidak tersinkron antarperangkat. Stok bundling dikelola sebagai stok paket mandiri dan tidak otomatis mengurangi stok produk komponen.

PWA memberi cache app shell dan halaman bisa dibuka offline, tetapi pemesanan WhatsApp, GoFood, dan Instagram membutuhkan koneksi internet. Saat ada versi website baru, service worker versi baru akan mengganti cache lama.

Untuk pemakaian bisnis sungguhan, langkah berikutnya adalah menambahkan backend/database, autentikasi admin sisi server, stok terpusat, dan pencatatan pesanan.

## Struktur folder

- `index.html` — markup halaman, modal produk, keranjang, checkout, dan dashboard.
- `styles.css` — desain responsif.
- `app.js` — katalog, keranjang, WhatsApp, variasi, bundling, jadwal antar, admin.
- `manifest.json` — metadata PWA.
- `sw.js` — cache app shell dan fallback offline.
- `assets/` — logo, foto produk, dan ikon aplikasi.


## Pengaturan tarif ongkir

Admin perlu menambahkan area pengantaran, kata kunci alamat (dipisahkan koma), dan nominal ongkir pada dashboard. Sistem akan memilih kecocokan kata kunci terpanjang pada alamat yang diketik pembeli. Bila tidak ditemukan kecocokan tarif, checkout tetap dapat dilanjutkan dan ongkir diberi label menunggu konfirmasi admin. Karena tarif dan cakupan pengantaran aktual belum diberikan, tidak ada tarif wilayah yang diisi secara asumsi. Selain itu, versi statis tanpa backend menyimpan tarif yang diedit admin hanya pada browser admin; agar tarif otomatis tersedia bagi semua pelanggan, daftar tarif harus dimasukkan ke konfigurasi awal yang dipublikasikan atau disimpan pada backend/database bersama.
