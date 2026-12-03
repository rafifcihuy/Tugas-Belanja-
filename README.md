<h1 align="center">🛍️ Nekoyo – Belanja Online</h1>

<p align="center">
  Website belanja online yang mudah, nyaman, dan responsif, dengan maskot kucing pink yang menemani kamu berbelanja~
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap">
</p>

<p align="center">
  <a href="https://rafifcihuy.github.io/Tugas-Belanja-/"><b>🌐 Coba Demo Langsung</b></a>
</p>

<p align="center">
  <img src="screenshots/laptop-beranda.png" alt="Tampilan beranda Nekoyo di laptop" width="900">
</p>

**Nekoyo** adalah website e-commerce front-end yang dibuat sebagai studi kasus *Aplikasi Belanja* pada mata kuliah **Interaksi Manusia dan Komputer (IMK)**, dengan fokus pada layout, transisi, umpan balik (feedback), dan pencegahan kesalahan pengguna. Pengguna dapat mencari produk, menyimpan favorit, mengisi keranjang, checkout, lalu memantau status pesanan.

## 📸 Tampilan

### 📱 Versi Mobile

Terang:

<img src="screenshots/mobile-terang.png" alt="Tampilan mobile mode terang: login, beranda, favorit, keranjang, lacak pesanan, akun">

Gelap:

<img src="screenshots/mobile-gelap.png" alt="Tampilan mobile mode gelap: login, beranda, favorit, keranjang, lacak pesanan, akun">

### 💻 Versi Laptop

| Detail Produk | Keranjang |
|:---:|:---:|
| <img src="screenshots/laptop-detail.png" alt="Halaman detail produk"> | <img src="screenshots/laptop-keranjang.png" alt="Halaman keranjang"> |

| Checkout | Lacak Pesanan |
|:---:|:---:|
| <img src="screenshots/laptop-checkout.png" alt="Halaman checkout"> | <img src="screenshots/laptop-lacak.png" alt="Halaman lacak pesanan"> |

| Login | Akun |
|:---:|:---:|
| <img src="screenshots/laptop-login.png" alt="Halaman login"> | <img src="screenshots/laptop-akun.png" alt="Halaman akun"> |

## ✨ Fitur Utama

- 🏠 **Beranda** – Banner promo, keunggulan toko, dan daftar produk.
- 🔍 **Pencarian Produk** – Cari berdasarkan nama atau kategori, tersedia juga halaman Cari khusus.
- 🗂️ **Filter dan Urutan** – Filter kategori, urutkan berdasarkan harga, rating, dan nama.
- ❤️ **Favorit** – Simpan produk yang disukai, hapus dengan animasi, dan **Urungkan** jika terhapus tidak sengaja. Ada juga tombol *Tambah semua ke keranjang*.
- 🛒 **Keranjang Belanja** – Tambah, ubah jumlah, dan hapus produk, lengkap dengan animasi produk terbang ke keranjang.
- 🎟️ **Kode Voucher** – Mendukung kode `HEMAT10` dan `PROMO5`.
- 🚚 **Pilihan Pengiriman** – Reguler (gratis ongkir untuk belanja di atas Rp500.000) dan express.
- 💳 **Checkout** – Validasi per kolom dengan pesan kesalahan yang jelas.
- 📦 **Lacak Pesanan** – Status pesanan yang diperbarui otomatis setiap 5 detik, dengan riwayat status.
- 🔐 **Login dan Daftar** – Sandi disimpan dalam bentuk *hash* SHA-256, dengan pilihan "Ingat aku".
- 👤 **Halaman Akun** – Data diri, statistik belanja, pesanan terakhir, dan favorit terbaru.
- 🌙 **Mode Gelap** – Slide terang/gelap, otomatis mengikuti pengaturan perangkat saat pertama dibuka.
- 📱 **Responsive Design** – Tampilan laptop dengan navbar atas, tampilan HP dengan *bottom navigation*.

## 🎓 Penerapan Prinsip IMK

| Prinsip | Penerapan di Nekoyo |
|---|---|
| Layout | Grid produk responsif, *bottom navigation* untuk HP, hierarki visual yang jelas |
| Transition | Animasi produk terbang ke keranjang, kartu favorit memudar saat dihapus, slide tema |
| Feedback | Toast notifikasi, badge jumlah keranjang, status pesanan, validasi kolom langsung |
| Pencegahan kesalahan | Validasi form, batas stok, tombol **Urungkan** pada favorit |
| Konsistensi | Pola kartu yang sama di Akun, warna dan komponen seragam di semua halaman |
| Aksesibilitas | Label ARIA, fokus keyboard terlihat, dukungan `prefers-reduced-motion` |

## 🧰 Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 | Membuat struktur halaman website |
| CSS3 | Mengatur desain, tema terang/gelap, dan animasi |
| JavaScript | Mengatur interaksi dan logika aplikasi |
| Bootstrap 5.3.3 | Membantu membuat layout responsif |
| Bootstrap Icons | Menyediakan ikon website |
| Google Fonts (Poppins) | Mengatur tipografi |
| LocalStorage | Menyimpan data akun, keranjang, favorit, pesanan, voucher, dan tema di browser |

## 📂 Struktur Folder

```text
Tugas-Belanja-/
│
├── css/
│   ├── custom.css
│   ├── modern.css
│   ├── hero.css
│   ├── lacak.css
│   ├── akun.css
│   ├── akun-favorit.css
│   ├── favorit.css
│   ├── login.css
│   └── tampilan.css
│
├── img/
│   ├── products/
│   └── (logo dan ilustrasi karakter)
│
├── js/
│   ├── data.js
│   ├── common.js
│   ├── home.js
│   ├── cari.js
│   ├── produk.js
│   ├── favorit.js
│   ├── keranjang.js
│   ├── checkout.js
│   ├── sukses.js
│   ├── pesanan.js
│   ├── lacak.js
│   ├── login.js
│   ├── akun.js
│   ├── akun-favorit.js
│   └── tampilan.js
│
├── screenshots/
│
├── index.html
├── cari.html
├── produk.html
├── favorit.html
├── keranjang.html
├── checkout.html
├── sukses.html
├── lacak.html
├── login.html
├── akun.html
│
└── README.md
```

## 🚀 Cara Menjalankan Project

1. Clone repository ini:

```bash
git clone https://github.com/rafifcihuy/Tugas-Belanja-.git
```

2. Masuk ke folder project:

```bash
cd Tugas-Belanja-
```

3. Buka folder menggunakan Visual Studio Code.

4. Jalankan file `index.html` menggunakan ekstensi **Live Server** (disarankan) atau langsung lewat browser.

5. Website Nekoyo siap digunakan!

> 💡 **Tips:** Daftar akun baru lewat halaman Login, atau langsung belanja sebagai tamu. Coba kode voucher `HEMAT10` saat checkout.

## 🛒 Kategori Produk

- Fashion
- Elektronik
- Rumah Tangga
- Olahraga

## 🎟️ Voucher Promo

| Kode Voucher | Diskon |
|---|---:|
| HEMAT10 | 10% |
| PROMO5 | 5% |

## 💾 Penyimpanan Data

Website ini menggunakan **Browser LocalStorage**, bukan database server. Data yang disimpan antara lain:

- Akun pengguna (sandi di-*hash* SHA-256)
- Keranjang belanja
- Daftar produk favorit
- Riwayat pesanan
- Voucher yang digunakan
- Tema tampilan

> ⚠️ Karena disimpan di browser, data hanya ada di perangkat yang sama dan akan hilang jika data browser dihapus. Sistem login pada project ini adalah simulasi front-end untuk keperluan pembelajaran.

## 🗺️ Rencana Pengembangan

- [ ] Migrasi ke **Laravel** dengan database MySQL dan autentikasi sungguhan
- [ ] Keranjang dan favorit tersimpan per akun di server
- [ ] Halaman ulasan dan rating produk

## 🎯 Tujuan Project

Project ini dibuat sebagai sarana pembelajaran dan penerapan kemampuan pengembangan website, khususnya **Front-End Web Development** dan prinsip **Interaksi Manusia dan Komputer**: HTML, CSS, JavaScript, Bootstrap, serta pengelolaan interaksi pengguna pada website e-commerce.

## 👨‍💻 Developer

**Rafif**

GitHub: [@rafifcihuy](https://github.com/rafifcihuy)

---

<p align="center">
  ⭐ Jangan lupa berikan star jika kamu menyukai project ini!
</p>