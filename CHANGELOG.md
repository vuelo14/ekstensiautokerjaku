# Changelog

Semua perubahan yang signifikan pada proyek Ekstensi Auto Fill Kerjaku akan didokumentasikan di file ini.

## [2.3] - 2026-12-22

### Ditambahkan (Added)
- **Navigasi 3 Tab Ringkas (`AI Gemini` | `Excel` | `Alat Web`)**: Memisahkan utilitas halaman (Auto Click Checkbox, Toggle Kolom Rincian, dan Jeda Form) ke tab **`Alat Web`** dengan tampilan kartu dan *toggle switch* modern agar tab input lebih ringkas.
- **Accordion Pengaturan API & Model AI**: Menyembunyikan input API Key dan pemilihan model ke dalam menu lipat otomatis (`✓ Siap`) jika API Key sudah tersimpan, sehingga layar langsung fokus ke Tanggal, Jam, dan Prompt.
- **Tombol Minimize (`—`) & Penyimpanan Status Panel**: Menambahkan tombol lipat ke titlebar serta menyimpan status buka/tutup panel di storage (pada perangkat sentuh/layar kecil otomatis mulai dalam keadaan tertutup agar tidak menutupi tabel Kerjaku).
- **Floating Dock (FAB) Dapat Digeser + Tombol Cepat `Ceklis Semua`**: Tombol melayang kini dapat digeser bebas dan secara otomatis menampilkan tombol cepat **`Ceklis Semua`** (disertai notifikasi *toast*) saat halaman memiliki checkbox aktif seperti di `penilaian_aktivitas`.
- **Mode *Bottom Sheet* & Optimasi Layar Sentuh**: Pada layar sentuh (`pointer: coarse` / tablet & ponsel), tombol dan *toggle switch* diperbesar agar mudah disentuh, font input disesuaikan (`14–16px`) untuk mencegah *auto-zoom*, tinggi panel memakai `dvh` agar nyaman saat keyboard muncul, petunjuk `Ctrl + Q` disembunyikan otomatis, dan kolom `Aktivitas` / `Rincian Aktivitas` tersusun vertikal rapi pada ponsel layar sempit (`<= 640px`).

### Diperbaiki (Fixed)
- **Drag Titlebar di Tablet & Ponsel Android**: Mengganti mekanisme drag dari mouse-only menjadi **Pointer Events** (`pointerdown`/`pointermove`/`pointerup`/`pointercancel`) + fallback Touch/Mouse Events dengan `touch-action: none` serta pembatas layar (*viewport clamping*), sehingga titlebar panel dapat digeser lancar menggunakan jari maupun stylus tanpa memicu scroll atau *pull-to-refresh*.

---

## [2.2] - 2026-11-22

### Ditambahkan (Added)
- **Kolom Rincian Aktivitas pada Tabel Web Kerjaku**: Menampilkan teks rincian aktivitas (dari tooltip ikon `fa-pencil-square`) langsung di kolom terpisah **`Rincian Aktivitas`** di sebelah kolom `Aktivitas`, baik pada halaman **Aktivitas** (`#tbl-list`) maupun halaman **Penilaian Aktivitas** (`#tbl-data`).
- **Kompatibilitas Penuh DataTables**: Menggunakan teknik *split* visual 2 kolom di dalam sel `Aktivitas` agar struktur jumlah kolom HTML tetap utuh dan bebas dari error/warning DataTables (`Requested unknown parameter`) saat reload AJAX, sorting, pencarian, maupun pagination.
- **Pelestarian Ikon Lampiran Dokumen**: Tetap mempertahankan tombol/ikon **Lihat Dokumen Aktivitas** (`fa-file`) pada baris yang memiliki dokumen lampiran (seperti aktivitas WFH).
- **Toggle Tampilan Kolom Rincian**: Menambahkan opsi checkbox **`TAMPILKAN KOLOM RINCIAN DI TABEL`** pada panel ekstensi (aktif secara default dan tersimpan di storage browser) untuk beralih antara tampilan kolom rincian dan tampilan asli tabel.
- **Auto Click Checkbox Halaman**: Menambahkan tombol **`Auto Click Checkbox`** dan **`Batal`** pada panel ekstensi untuk menceklis atau membatalkan seluruh checkbox aktif yang terlihat di halaman web secara otomatis tanpa mengganggu checkbox milik panel ekstensi.

---

## [2.1] - 2026-10-13

### Diubah (Changed)
- **Pembaruan Model AI**: Menghapus opsi model Gemini Pro dan memperbarui daftar model agar fokus pada seri Flash berkecepatan tinggi: `gemini-3.5-flash` (Default), `gemini-3.5-flash-lite` (Super Ringan & Cepat), `gemini-3.6-flash`, `gemini-3.7-flash`, dan `gemini-3.8-flash`.
- **Rantai Fallback Lebih Efisien**: Jalur *auto-fallback* kini mencakup seri Flash dan Flash-Lite v3.5 hingga v3.8 untuk kecepatan generate maksimal dan kehematan kuota.
- **Auto-Reset Cache Model**: Penyimpanan lokal otomatis membersihkan konfigurasi model pro lama jika sebelumnya sempat tersimpan.

---

## [2.0] - 2026-09-17 (AI Gemini Edition)

### Ditambahkan (Added)
- **Integrasi Google Gemini AI**: Menghasilkan jadwal aktivitas harian secara otomatis berbasis AI dari instruksi prompt bebas tanpa perlu membuka Excel.
- **Penyimpanan API Key Otomatis**: Input API Key tersimpan secara lokal dan aman di browser (`chrome.storage.local` / `localStorage`) dengan fitur Show/Hide password.
- **Dukungan Multi-Model dengan Auto-Fallback**: Mendukung pemilihan model Gemini (`gemini-2.5-flash`, `gemini-2.0-flash`, `gemini-1.5-flash`, `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-1.5-pro`) dan otomatis berganti ke model cadangan jika kuota limit atau terjadi error.
- **Pilihan 1 Hari & Rentang Hari**: Opsi generate aktivitas harian atau sekaligus rentang beberapa hari kerja (otomatis melewati hari Sabtu & Minggu).
- **Aturan Jeda 1 Menit (Anti-Overlap)**: Jam aktivitas dipartisi proporsional dengan jeda tepat 1 menit antar aktivitas dan dukungan waktu istirahat (12:00 - 13:00) agar tidak ada waktu yang bertabrakan.
- **Auto-Lookup Database Kerjaku (`/Aktivitas/search`)**: Otomatis mencocokkan nama kegiatan ke endpoint server Kerjaku untuk mendapatkan `bk_id`, nama aktivitas resmi, dan `output_stn` secara dinamis.
- **Pratinjau (Preview) Interaktif**: Menampilkan daftar kartu aktivitas hasil AI lengkap dengan badge jam, tanggal, bk_id, catatan, dan tombol hapus per baris sebelum disubmit.
- **Tab Switcher**: Mempertahankan Mode Excel (TSV) manual sehingga pengguna tetap fleksibel memilih metode pengisian.

---

## [1.1] - 2026-05-03

### Ditambahkan (Added)
- **Desain UI Glassmorphism**: Panel UI dirombak total menjadi desain modern tembus pandang bergaya kaca (*glassmorphism*), dengan dukungan efek bayangan, border melengkung, dan tipografi yang jauh lebih elegan.
- **Mobile Support (Touch Events)**: Dukungan penuh untuk perangkat seluler. Kotak panel kini bisa ditahan dan digeser menggunakan sentuhan jari (Android/iOS) berkat *event* `touchstart`, `touchmove`, dan `touchend`.
- **Floating Action Button (FAB)**: Menambahkan tombol melayang dengan ikon bot di pojok kanan bawah. Tombol ini otomatis muncul ketika panel disembunyikan, sangat membantu pengguna smartphone yang tidak memiliki _keyboard_ fisik.
- **Tombol Tutup Panel (Minimize)**: Menambahkan tombol silang 'X' pada *header* panel untuk menyembunyikan panel melalui klik layar.
- **Lebar Responsif (Responsive Width)**: Menyesuaikan lebar panel menjadi dinamis (`width: 90%`, `max-width: 340px`) sehingga tampil rapi di ukuran layar smartphone sekecil apa pun.
- **Warna Status Dinamis**: Panel indikator log *status* kini berubah-ubah gaya secara otomatis (Kuning saat proses berjalan, Hijau saat tugas selesai, Merah saat pengguna menekan stop).
- **Animasi Transisi (Smooth Animation)**: Aksi menyembunyikan panel atau memunculkan panel kini dihiasi dengan animasi *fade out* dan animasi *scale* yang halus.

### Diubah (Changed)
- Desain *button* (tombol) kini memanfaatkan perpaduan warna *gradient* cerah dan disisipkan dengan ikon-ikon SVG.
- Input data teks menggunakan struktur font khusus (`monospace`) untuk meningkatkan keterbacaan data mentah (raw text) dari Excel.

---

## [1.0] - Versi Perdana

### Ditambahkan (Added)
- **Fungsi Inti**: Bot otomatis untuk mengisi *form* kegiatan harian portal "Kerjaku" Indramayu berdasarkan data hasil *copy-paste* aplikasi Excel (format TSV).
- **Auto Mapping**: Mendeteksi otomatis urutan teks dari kolom A sampai J untuk mencocokkan Tanggal, Jam, Aktivitas, Catatan, hingga Output.
- **Filter Kolom J**: Memberikan opsi untuk menyortir atau memfilter baris mana yang ingin diproses.
- **Custom Delay**: Menyediakan input waktu tunggu fleksibel (dalam detik) untuk memastikan _server_ merespons tiap aksi penambahan data tanpa *error*.
- **Drag & Drop Basic**: Panel UI _basic_ melayang di atas *website* yang bisa digeser dengan menggunakan kursor (mouse) dan fitur *shortcut* *keyboard* `Ctrl + Q`.
