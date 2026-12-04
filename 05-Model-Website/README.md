# EduSmart React — Demo Website

Website demo EduSmart berbasis React + Vite, mengikuti arah visual prototype Figma.

## Fitur
- Login demo dengan input nama, email/username, password, dan pemilihan peran.
- Dashboard Admin, Guru, Siswa, dan Orang Tua.
- Admin: tambah dan hapus data siswa, guru, dan kelas.
- Guru: tambah materi, buat tugas, input nilai, catat absensi, dan buat pengumuman.
- Siswa: lihat materi/tugas, kirim jawaban teks, lihat nilai dan absensi.
- Orang Tua: pantau ringkasan nilai, absensi, dan perkembangan.
- Navigasi, pencarian, notifikasi, layout responsif, dan penyimpanan localStorage.

## Menjalankan
Pasang Node.js LTS, ekstrak ZIP, buka terminal di folder proyek, lalu jalankan:

```bash
npm install
npm run dev
```

Buka alamat yang ditampilkan Vite (biasanya http://localhost:5173).

Untuk build: `npm run build`.

## Batasan demo
Login belum memakai autentikasi server. Data disimpan di browser/perangkat yang sedang digunakan melalui localStorage dan tidak tersinkron antarperangkat. Jangan gunakan data pribadi siswa sungguhan. Untuk produksi perlu backend API, database, autentikasi, otorisasi server-side, validasi file, dan backup.

## Prototype Figma
https://www.figma.com/design/hveIUArQ5KOoTPkq1dTNDL/EduSmart-%E2%80%93-UI-UX-Prototype
