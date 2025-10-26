
# Prompt Pembuatan Website LPH UNIRA Malang (Versi Lengkap)

## Ringkasan Proyek

Buat sebuah website multi-halaman yang informatif dan profesional untuk Lembaga Pemeriksa Halal (LPH) Universitas Islam Raden Rahmat (UNIRA) Malang. Website ini harus secara akurat mereplikasi struktur dan konten dari situs `lph.uniramalang.ac.id`, dengan desain yang modern, bersih, dan responsif.

## Struktur Situs (Sitemap)

Buat halaman-halaman berikut dengan struktur URL yang sesuai:

*   `/` (Halaman Utama)
*   `/profil/` (Tentang LPH Unira)
*   `/visi-dan-misi/`
*   `/struktur-organisasi/`
*   `/auditor/`
*   `/laboratorium/`
*   `/berita/` (Halaman arsip berita)
*   `/berita/{slug-berita}/` (Halaman detail untuk setiap artikel berita)
*   `/pendaftaran/syarat/`
*   `/pendaftaran/alur/`
*   `/pendaftaran/download/`
*   `/kontak/`

## Konten per Halaman

### 1. Header (Konsisten di semua halaman)

*   **Logo:** Logo LPH UNIRA.
*   **Judul Situs:** "LPH UNIRA Malang".
*   **Menu Navigasi Utama:**
    *   **Home** (Link ke `/`)
    *   **Profil** (Dropdown)
        *   Tentang LPH Unira (Link ke `/profil/`)
        *   Visi dan Misi (Link ke `/visi-dan-misi/`)
        *   Struktur Organisasi (Link ke `/struktur-organisasi/`)
        *   Auditor Halal (Link ke `/auditor/`)
    *   **Laboratorium** (Link ke `/laboratorium/`)
    *   **Berita** (Link ke `/berita/`)
    *   **Pendaftaran** (Dropdown)
        *   Syarat Pendaftaran (Link ke `/pendaftaran/syarat/`)
        *   Alur Sertifikasi (Link ke `/pendaftaran/alur/`)
        *   Download Berkas (Link ke `/pendaftaran/download/`)
    *   **Contact** (Link ke `/kontak/`)
*   **Tombol Tambahan:** "SIHalal | LPH UNIRA"

### 2. Halaman Utama (`/`)

*   **Hero Section:** Judul "Lembaga Pemeriksa Halal Universitas Islam Raden Rahmat", slogan "Daftar Sertifikasi halal mandiri lebih cepat dan mudah", dan tombol CTA "DAFTAR DI SINI" ke `https://ptsp.halal.go.id/`.
*   **Didukung oleh:** Tampilkan logo-logo pendukung.
*   **Ringkasan Tentang Kami:** Judul "Profil LPH Unira Malang" dengan paragraf pengantar.
*   **Tugas LPH UNIRA:** Daftar tugas LPH.
*   **Visi & Misi:** Tampilkan Visi dan Misi secara singkat.
*   **Proses Kegiatan Audit:** Tampilkan 8 langkah proses audit secara visual (misalnya dengan ikon dan nomor).
*   **Syarat Sertifikasi Halal:** Tampilkan 5 poin persyaratan utama.
*   **Berita Terbaru:** Tampilkan preview beberapa artikel berita terbaru.
*   **Ajakan Kontak:** Judul "Jika Ada Pertanyaan, Silahkan Hubungi Kami" dengan tombol ke halaman kontak.

### 3. Halaman Tentang LPH Unira (`/profil/`)

*   **Judul:** "Tentang LPH UNIRA"
*   **Konten:** Masukkan teks lengkap dari halaman profil yang sudah ada.

### 4. Halaman Visi dan Misi (`/visi-dan-misi/`)

*   **Judul:** "VISI LPH UNIRA" dan "MISI LPH UNIRA"
*   **Konten:** Tampilkan visi dalam format blockquote dan misi dalam format daftar (list).

### 5. Halaman Struktur Organisasi (`/struktur-organisasi/`)

*   **Judul:** "Struktur Organisasi"
*   **Konten:** Tampilkan gambar bagan struktur organisasi.

### 6. Halaman Auditor Halal (`/auditor/`)

*   **Judul:** "TIM AUDITOR HALAL"
*   **Konten:** Buat layout kartu (card) untuk setiap auditor, menampilkan foto, nama lengkap, gelar, dan nomor registrasi.
    *   Dr. Zainal Abidin, M.Si (REG RI AH 100046023)
    *   Adzimatnur Muslihasari, S.Si., M.Pd (REG RI AH 200045823)
    *   Muhammad Farid, S.P (REG RI AH 100045923)

### 7. Halaman Laboratorium (`/laboratorium/`)

*   **Judul:** "LABORATORIUM"
*   **Konten:** Masukkan paragraf penjelasan tentang kerjasama dengan LSIH UB. Di bawahnya, buat galeri gambar peralatan laboratorium dengan keterangan untuk setiap gambar.

### 8. Halaman Berita (`/berita/`)

*   **Judul:** "Berita Terbaru"
*   **Konten:** Tampilkan daftar semua artikel berita dalam format ringkasan (judul, tanggal, dan kutipan singkat). Setiap ringkasan harus memiliki tautan "Read More" ke halaman detailnya.

### 9. Halaman Syarat Pendaftaran (`/pendaftaran/syarat/`)

*   **Judul:** "Syarat Pendaftaran"
*   **Konten:** Tampilkan gambar yang berisi syarat pendaftaran. Jika memungkinkan, transkripsikan teks dari gambar ke dalam format HTML untuk aksesibilitas yang lebih baik.

### 10. Halaman Alur Sertifikasi (`/pendaftaran/alur/`)

*   **Judul:** "Alur Sertifikasi"
*   **Konten:** Tampilkan gambar bagan alur sertifikasi. Idealnya, buat ulang alur ini menggunakan HTML dan CSS untuk tampilan yang lebih bersih dan responsif.

### 11. Halaman Download Berkas (`/pendaftaran/download/`)

*   **Judul:** "Download Berkas Pendaftaran"
*   **Konten:** Buat tabel dengan kolom "No.", "Keterangan", dan "Download". Isi tabel dengan daftar berkas dan tautan unduhan yang sesuai.

### 12. Halaman Kontak (`/kontak/`)

*   **Judul:** "Contact"
*   **Konten:** Tampilkan informasi kontak (Alamat, Telepon, Email) dengan ikon yang sesuai. Tambahkan peta Google Maps yang disematkan. Sertakan juga tombol CTA ke WhatsApp.

### 13. Footer (Konsisten di semua halaman)

*   **Widget 1:** Deskripsi singkat LPH UNIRA.
*   **Widget 2:** Tautan media sosial (Facebook, Twitter, Instagram).
*   **Widget 3 (Quick Links):** Ulangi struktur menu navigasi utama.
*   **Widget 4 (Contact Info):** Tampilkan kembali alamat, email, dan nomor WA.
*   **Baris Bawah:** Teks copyright "© 2025 LPH UNIRA".

## Desain dan Teknologi

*   **Desain:** Profesional, bersih, modern, dan terpercaya. Gunakan whitespace secara efektif. Palet warna harus konsisten dengan branding UNIRA (dominan biru dan putih).
*   **Teknologi:** Gunakan HTML5, CSS3, dan JavaScript. Pertimbangkan untuk menggunakan framework CSS seperti Bootstrap 5 atau Tailwind CSS untuk memastikan responsivitas dan mempercepat pengembangan.
*   **Responsif:** Desain harus mobile-first dan dapat beradaptasi dengan baik di semua ukuran layar (desktop, tablet, dan smartphone).
*   **Aksesibilitas:** Ikuti praktik terbaik WCAG untuk memastikan website dapat diakses oleh semua pengguna.

## Aset

*   Semua gambar dan logo harus dioptimalkan untuk web.
*   Berkas yang dapat diunduh harus ditautkan dengan benar.
