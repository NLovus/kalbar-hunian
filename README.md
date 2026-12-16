# KalbarHunian — Aplikasi Web Portfolio & Katalog Agen Properti

**KalbarHunian** adalah aplikasi web *mobile-first* bergaya *Modern Bento-Hub* yang dirancang khusus untuk agen properti independen, pemasar KPR Subsidi/Komersil, maupun developer lokal agar dapat memamerkan katalog unit secara elegan dan mengonversi pengunjung langsung ke WhatsApp Bisnis.

🔗 **Live Demo:** [Buka Aplikasi KalbarHunian](https://nlovus.github.io/kalbar-hunian/)

---

## 🎯 Latar Belakang & Solusi Bisnis

Agen properti di lapangan sering menghadapi tiga kendala utama: informasi unit tercecer di banyak postingan media sosial, calon pembeli melakukan *bypass* (datang sendiri ke lokasi tanpa pendampingan agen), dan proses pembuatan materi promosi yang memakan waktu.

**KalbarHunian** menyelesaikan masalah tersebut dalam satu tautan ringkas (*Link-in-Bio*):
- **Sistem Privasi Lokasi (Anti-Bypass):** Alamat lengkap dan titik koordinat peta disimpan terpisah di tabel privat database yang dilindungi *Row Level Security* (RLS) Supabase sehingga hanya dapat diakses oleh agen setelah login. Pengunjung diarahkan menghubungi WhatsApp Bisnis untuk jadwal survei dan *shareloc*.
- **Konversi Langsung ke WhatsApp:** Setiap tombol konsultasi dan unit otomatis menyusun pesan terformat berisi nama perumahan, tipe, dan harga.
- **Deep-Link Khusus Per Unit:** Setiap listing memiliki tautan unik (contoh: `#unit=KH-01`) sehingga agen bisa mempromosikan satu unit spesifik di Facebook, TikTok, atau Status WA yang langsung membuka halaman detailnya.

---

## ✨ Fitur Utama

- **Tampilan Katalog & Pencarian Real-Time:** Pencarian cepat nama/area, filter kategori (*Subsidi/Komersil*), filter cepat (*Cicilan < 1,5 Jt*, *DP Ringan*, *Ready Stock*), serta sortir harga dan cicilan.
- **Pemetaan 19 Wilayah Administratif:** Terstruktur rapi untuk Kota Pontianak (6 kecamatan), Kabupaten Kubu Raya, hingga 12 Kabupaten/Kota di Kalimantan Barat.
- **Galeri Multi-Foto (Hingga 15 Foto/Unit) + Darkroom Lightbox:** Mendukung *touch swipe*, *thumbnail strip*, tampilan layar penuh, dan *Zoom 2x*.
- **Integrasi Video Tour:** Mendukung penyematan video YouTube/Shorts langsung di halaman detail serta tautan TikTok dan Instagram Reels.
- **Agent Studio Tersembunyi (Cloud-Synced):** Panel manajemen internal untuk tambah/edit unit, unggah foto ke *Cloud Storage* dengan kompresi otomatis, ubah profil WA, *export/import* data JSON, dan Generator Caption Promosi (template WA, FB Marketplace, IG/TikTok).

---

## 🔐 Akses Agent Studio (Mode Admin)

Untuk menjaga tampilan tetap bersih bagi calon pembeli, tombol admin tidak ditampilkan di antarmuka publik:
1. Gulir ke bagian paling bawah halaman, lalu **ketuk teks footer 5 kali dengan cepat** (atau tambahkan `#agen` di akhir URL).
2. Masuk menggunakan **Email** dan **Kata Sandi** akun agen yang terdaftar pada sistem autentikasi cloud.
3. Seluruh penambahan listing, unggahan foto unit, pembaruan profil WA, dan catatan alamat privat langsung tersinkronisasi secara *real-time* ke database cloud.

---

## 🛠️ Teknologi yang Digunakan

- **Frontend:** Vanilla HTML5, Modern CSS3 (*Custom Properties*, *Glassmorphism*, *Spring Transitions*), ES6+ JavaScript, Tailwind CSS
- **Backend & Database:** Supabase (*PostgreSQL Database*, *Row Level Security*, & *Authentication*)
- **Cloud Storage:** Supabase Storage (`property-photos`) untuk penyimpanan galeri foto unit
- **Hosting & Arsitektur:** Single-Page Interactive Web App di-host melalui GitHub Pages (cepat diakses di jaringan seluler)

---

## 💼 Layanan Pembuatan Website & Aplikasi

Tertarik memiliki website katalog interaktif, sistem manajemen properti, showroom, kuliner, atau aplikasi web kustom serupa untuk bisnis Anda? Silakan hubungi **NLovus Web Studio** melalui kontak resmi berikut:

- **Pengembang:** NLovus Web Studio
- **WhatsApp Bisnis:** [Konsultasi via WhatsApp](https://wa.me/6289531041678?text=Halo%20NLovus%20Web%20Studio,%20saya%20tertarik%20membuat%20website%20atau%20aplikasi%20seperti%20KalbarHunian.)
- **Email:** [hendriragiln@gmail.com](mailto:hendriragiln@gmail.com)
- **GitHub Portfolio:** [github.com/NLovus](https://github.com/NLovus)
- **Domisili:** Pontianak, Kalimantan Barat (Melayani Klien Seluruh Indonesia)
