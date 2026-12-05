# Microbes & Synthetic Biology — UAS Learning Hub

Paket web belajar interaktif untuk mata kuliah Mikrobiologi. Dibuat sebagai static website tanpa backend, sehingga dapat dibuka secara lokal atau diterbitkan melalui GitHub Pages.

## Isi
- Materi inti 8 modul berdasarkan PPT kuliah 44 slide.
- Penjelasan istilah dan mekanisme dari tingkat dasar.
- Contoh hitungan dengan langkah penyelesaian.
- Rumus dan enam kalkulator interaktif.
- 24 soal pilihan ganda dengan filter tingkat kesulitan dan pembahasan.
- 9 latihan esai dengan kerangka jawaban.
- 16 flashcards, glosarium, referensi, dan progres belajar lokal.
- Tampilan responsif untuk desktop dan mobile.

## Pembaruan desain aksesibilitas
- Palet navy, putih, dan teal dengan kontras teks yang ditingkatkan.
- Tipografi Atkinson Hyperlegible untuk keterbacaan, dengan fallback Segoe UI/Arial.
- Ukuran paragraf, tabel, rumus, label, dan pembahasan diperbesar.
- Navigasi dan kontrol memiliki target sentuh lebih besar serta indikator fokus keyboard.
- Dark mode disesuaikan agar teks dan panel tetap terbaca.

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka `index.html` menggunakan browser modern.
3. Semua fitur utama berjalan tanpa server. Koneksi internet hanya diperlukan untuk font Google Fonts.

## Menerbitkan di GitHub Pages
1. Buat repository GitHub baru, misalnya `microbes-synthetic-biology-uas`.
2. Unggah `index.html`, `styles.css`, `app.js`, dan `README.md` ke direktori root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. URL biasanya berbentuk `https://USERNAME.github.io/REPOSITORY/`.

## Catatan penggunaan
- Progres modul dan jawaban latihan disimpan pada `localStorage` browser/perangkat. Progres tidak otomatis tersinkron antar perangkat.
- Materi PPT dosen menjadi sumber utama. Materi tambahan diberi label `PENGAYAAN`.
- PPT tidak menyediakan paket soal UAS formal atau rumus hitungan lengkap. Latihan dan rumus dalam hub ini disusun sebagai pengayaan berdasarkan konsep pada slide.
- Informasi regulasi dan perkembangan terbaru perlu diperiksa kembali sebelum digunakan untuk keputusan operasional atau penelitian.

## Struktur file
- `index.html`: struktur aplikasi
- `styles.css`: desain responsif
- `app.js`: materi, kalkulator, kuis, flashcards, glosarium, dan interaksi
