# KalbarHunian — Aplikasi Web Portfolio & Katalog Agen Properti

**KalbarHunian** adalah aplikasi web *mobile-first* bergaya *Modern Bento-Hub* yang dirancang khusus untuk agen properti independen, pemasar KPR Subsidi/Komersil, maupun developer lokal agar dapat memamerkan katalog unit secara elegan dan mengonversi pengunjung langsung ke WhatsApp Bisnis.

🔗 **Live Demo:** [Buka Aplikasi KalbarHunian](https://nlovus.github.io/kalbar-hunian/)

---

## Latar Belakang & Solusi Bisnis

Agen properti di lapangan sering menghadapi tiga kendala utama: informasi unit tercecer di banyak postingan media sosial, calon pembeli melakukan *bypass* (datang sendiri ke lokasi tanpa pendampingan agen), dan proses pembuatan materi promosi yang memakan waktu.

**KalbarHunian** menyelesaikan masalah tersebut dalam satu tautan ringkas (*Link-in-Bio*):
- **Sistem Privasi Lokasi (Anti-Bypass):** Alamat lengkap dan koordinat peta disimpan di catatan privat internal agen. Pengunjung diarahkan menghubungi WhatsApp Bisnis untuk jadwal survei dan *shareloc*.
- **Konversi Langsung ke WhatsApp:** Setiap tombol konsultasi dan unit otomatis menyusun pesan terformat berisi nama perumahan, tipe, dan harga.
- **Deep-Link Khusus Per Unit:** Setiap listing memiliki tautan unik (contoh: `#unit=KH-01`) sehingga agen bisa mempromosikan satu unit spesifik di Facebook, TikTok, atau Status WA yang langsung membuka halaman detailnya.

## Fitur Utama

- **Tampilan Katalog & Pencarian Real-Time:** Pencarian cepat nama/area, filter kategori (Subsidi/Komersil), filter cepat (*Cicilan < 1,5 Jt*, *DP Ringan*, *Ready Stock*), serta sortir harga dan cicilan.
- **Pemetaan 19 Wilayah Administratif:** Terstruktur rapi untuk Kota Pontianak (6 kecamatan), Kabupaten Kubu Raya, hingga 12 Kabupaten/Kota di Kalimantan Barat.
- **Galeri Multi-Foto (Hingga 15 Foto/Unit) + Darkroom Lightbox:** Mendukung *touch swipe*, *thumbnail strip*, tampilan layar penuh, dan *Zoom 2x*.
- **Integrasi Video Tour:** Mendukung penyematan video YouTube/Shorts langsung di halaman detail serta tautan TikTok dan Instagram Reels.
- **Agent Studio Tersembunyi:** Panel manajemen internal untuk tambah/edit unit, unggah foto dengan kompresi otomatis, ubah profil WA, *export/import* data JSON, dan **Generator Caption Promosi** (template WA, FB Marketplace, IG/TikTok).

## Cara Mencoba Mode Admin (Versi Demo)

Untuk menjaga tampilan tetap bersih bagi calon pembeli, tombol admin tidak ditampilkan di antarmuka publik:
1. Gulir ke bagian paling bawah halaman, lalu **ketuk teks footer 5 kali dengan cepat** (atau tambahkan `#agen` di akhir URL).
2. Masukkan PIN Demo: **`123456`**.
3. *Catatan: Pada versi demo statis ini, perubahan data tersimpan di penyimpanan lokal browser (IndexedDB). Untuk implementasi produksi klien, sistem dapat diintegrasikan dengan Cloud Database (Supabase/Firebase) dan autentikasi server.*

## Teknologi yang Digunakan

- **Frontend:** Vanilla HTML5, Modern CSS3 (Custom Properties, Glassmorphism, Spring Transitions), ES6+ JavaScript
- **Penyimpanan Demo:** IndexedDB API & Safe LocalStorage Wrapper
- **Arsitektur:** Single-Page Interactive Web App (*Zero External Framework Dependency*, cepat diakses di jaringan seluler)

---

## Layanan Pembuatan Website & Aplikasi Katalog

Tertarik memiliki website katalog interaktif serupa untuk bisnis properti, showroom, kuliner, atau usaha Anda dengan branding dan domain sendiri?

- **Pengembang:** NLovus Web Studio
- **WhatsApp Bisnis:** [Hubungi via WhatsApp](https://wa.me/628xxxxxxxxxx)
- **Domisili:** Pontianak, Kalimantan Barat (Melayani Klien Seluruh Indonesia)
