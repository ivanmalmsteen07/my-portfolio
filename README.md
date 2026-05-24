# Premium Neo-Minimalist Portfolio & Resume

Situs Web Portofolio & CV Satu Halaman (*Single-Page Website*) yang sangat profesional, modern, ringan, dan responsif. Dirancang khusus untuk posisi **Head of IT & Full-Stack Systems Architect** dengan estetika papan atas terinspirasi dari gaya desain Vercel, Linear, dan Stripe.

Website ini sepenuhnya mandiri (*self-contained*), bebas dari *overhead framework* yang berat, dimuat secara instan, dan 100% dioptimalkan untuk di-host secara gratis melalui **GitHub Pages**.

---

## 🌟 Fitur Unggulan

1. **Vercel & Linear-style Aesthetic**:
   * Skema warna obsidian dark premium (`#030712`) berkontras tinggi dengan garis batas tipis yang tajam (`border-slate-800`).
   * Pola latar belakang kisi-kisi teknik (*Technical Grid-Mesh*) yang dipadukan dengan lingkaran pendaran cahaya lembut (*ambient radial glows*) di latar belakang.
   * Tata letak **Bento Grid** asimetris modern untuk memaparkan 4 Pilar Strategis kepemimpinan dan keahlian sistem Anda.

2. **Dukungan Aset Visual Premium**:
   * Mengintegrasikan 4 aset gambar representatif kelas atas: Foto portrait studio IT Leader dengan border bersinar, mockup UI dashboard medis SIMRS, visual datacenter core server, dan skema integrasi HL7 FHIR API.

3. **Penyaringan Keahlian Interaktif**:
   * Pengunjung dapat memfilter kategori keahlian teknis (Backend, Frontend, Database, Jaringan) secara instan menggunakan tombol *filter pills* dengan efek transisi mikro yang mulus.

4. **Studi Kasus Metode STAR**:
   * Tiga studi kasus sistem enterprise kritis dijabarkan rapi dengan format *Situation, Task, Action, dan Result* (STAR) untuk memaparkan solusi konkret atas tantangan bisnis secara terstruktur.

5. **Timeline Karir Berbasis Dampak (*Impact-Driven Timeline*)**:
   * Garis waktu vertikal dengan visual indikator denyut neon yang berfokus menyorot angka metrik keberhasilan bisnis (seperti `99.99% Uptime SLA`, `65% Wait Time Reduction`).

6. **Resume Cetak A4 Mandiri (*Print-Ready CV*)**:
   * File khusus `cv.html` dengan desain minimalis formal yang dioptimalkan penuh untuk ukuran kertas A4.
   * Dilengkapi skrip otomatis pemicu dialog print browser (`?print=true`) saat tombol "Unduh CV" di halaman utama diklik.

7. **Toggle Mode Gelap/Terang Otomatis**:
   * Mendukung perpindahan tema manual (Dark/Light mode) serta deteksi otomatis preferensi sistem OS pengguna, tersinkronisasi penuh dengan `localStorage`.

8. **Formulir Kontak Elegan & Validasi Langsung**:
   * Formulir bergaya *formless* (hanya garis bawah minimalis) dengan validasi *live client-side* menggunakan JavaScript Vanilla dan animasi sukses *slide-up*.

---

## 🛠️ Tech Stack & Alat

* **Markup**: HTML5 Semantik
* **Styling**: Tailwind CSS v3 (Premium CDN dengan konfigurasi kustom)
* **Interaktivitas**: Vanilla JavaScript (ES6+, zero dependencies)
* **Tipografi**: Google Fonts (Outfit untuk heading, Inter untuk teks isi, JetBrains Mono untuk metrik/monospace)
* **Ikonografi**: SVG Vektor Kustom (Sangat ringan, responsif, dan tajam)

---

## 📂 Struktur Direktori Proyek

```text
portfolio/
├── index.html        # Halaman Portofolio Utama & Logika JavaScript
├── cv.html           # Layout Resume A4 & Skrip Autoprint PDF
├── README.md         # Dokumentasi Repositori GitHub
└── img/              # Direktori Aset Visual Utama
    ├── it_leader_portrait.jpg
    ├── simrs_dashboard_mockup.png
    ├── enterprise_datacenter_mockup.png
    └── hl7_fhir_schema_visual.png
```

---

## 🚀 Panduan Menjalankan Secara Lokal

### Menggunakan Server Lokal (XAMPP / Apache):
1. Pastikan folder `portfolio` berada di dalam direktori `htdocs` XAMPP Anda:
   `c:\xampp730\htdocs\portfolio\`
2. Aktifkan modul **Apache** melalui XAMPP Control Panel.
3. Buka browser Anda dan akses alamat berikut:
   👉 **[http://localhost/portfolio/](http://localhost/portfolio/)**

### Tanpa Server Lokal:
Anda juga dapat membuka file `index.html` secara langsung dengan klik ganda (*double-click*) file tersebut dari File Explorer untuk membukanya di browser favorit Anda.

---

## 🌐 Cara Deploy ke GitHub Pages (Akses Online Gratis)

1. **Buat Repositori Baru**:
   * Masuk ke akun [GitHub](https://github.com/) Anda.
   * Buat repositori baru bernama `portfolio` atau `resume`.
   * Pilih opsi **Public** (Wajib agar gratis) dan klik **Create repository** (jangan menambahkan README/gitignore bawaan GitHub).

2. **Unggah File via Command Line**:
   Buka terminal di komputer Anda, lalu jalankan rentetan perintah berikut:
   ```bash
   cd c:\xampp730\htdocs\portfolio\
   git init
   git add .
   git commit -m "Initial commit: Premium IT Leader Portfolio & Resume"
   git branch -M main
   git remote add origin https://github.com/USERNAME_GITHUB_ANDA/NAMA_REPOSITORI_ANDA.git
   git push -u origin main
   ```
   *(Atau unggah secara manual dengan menyeret folder `portfolio` langsung ke halaman upload di browser GitHub Anda).*

3. **Aktifkan GitHub Pages**:
   * Pada halaman repositori GitHub Anda, klik tab ⚙️ **Settings** (Pengaturan).
   * Pada menu bilah kiri, klik **Pages**.
   * Di bawah menu **Build and deployment** -> **Branch**, ubah *None* menjadi **main**, lalu klik **Save** (Simpan).
   * Tunggu 1 menit, segarkan halaman tersebut, dan website Anda sudah online sepenuhnya di URL yang disediakan oleh GitHub!

---

## ✍️ Identitas Pembuat

* **Nama**: Ivanofiq Adami Aji, S.Kom
* **Peran**: Head of IT & Full-Stack Systems Architect
* **Lokasi**: Kabupaten Kudus, Indonesia
* **LinkedIn**: [linkedin.com](https://linkedin.com)
* **GitHub**: [github.com/ivanmalmsteen07](https://github.com/ivanmalmsteen07)
* **Email**: ivanofiqadamiaji01@gmail.com
