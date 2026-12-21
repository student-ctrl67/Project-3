# ThinkingFast

Belajar cepat, bisa offline kapan saja.

Aplikasi belajar kosakata: kamus dengan pencarian dan import PDF, flashcard, dan latihan soal.
Berisi 1.486 entri: Bahasa Inggris, Bahasa Jepang, IT & Pemrograman, Matematika, dan Seni Rupa.

## Isi folder
- `index.html` : aplikasi siap tayang (hasil rakitan)
- `sw.js` : mode offline
- `manifest.webmanifest`, `*.png` : logo dan ikon aplikasi
- `src/App.jsx` : kode sumber (React, Tailwind CSS, lucide-react)

Mengubah `src/App.jsx` saja tidak mengubah situs. `index.html` harus dirakit ulang.

## Catatan
- Data kata dan status hafalan tersimpan di browser masing-masing perangkat.
- Import PDF memakai pdf.js dari cdnjs. PDF hasil scan (gambar) tidak terbaca.

Made by Egis
