# Tactical Naval Combat

## Deskripsi
Tactical Naval Combat merupakan game perang kapal laut sederhana yang dibuat menggunakan HTML, CSS, dan JavaScript. Pemain bertugas menyerang kapal musuh pada papan radar berukuran 8x8, sementara Bot AI akan memberikan serangan balasan.

## Fitur Utama
- Papan permainan berukuran 8x8.
- Penempatan kapal secara acak.
- Sistem serangan HIT dan MISS.
- Bot AI dengan Target Mode.
- Statistik serangan pemain secara real-time.
- Indikator kapal musuh yang berhasil ditenggelamkan.
- Log pertempuran real-time.
- Modal kemenangan dan fitur reset permainan.

## Statistik Serangan Pemain
Game menampilkan statistik serangan secara real-time yang terdiri dari:
- Total tembakan yang dilakukan pemain.
- Jumlah serangan HIT.
- Jumlah serangan MISS.
- Persentase akurasi serangan.

Rumus akurasi:

Akurasi = (Jumlah HIT / Total Tembakan) × 100%

Statistik akan kembali ke nilai awal ketika permainan di-reset.

## Teknologi
- HTML5
- CSS3
- JavaScript (ES6+)

## Struktur Folder
```text
pemweb-lab11-kapal-42530028/
├── assets/
│   └── images/
├── css/
│   └── style.css
├── js/
│   └── game.js
├── index.html
└── README.md
```

## Cara Menjalankan
1. Clone repository ini.
2. Buka folder project menggunakan Visual Studio Code.
3. Jalankan file `index.html` menggunakan Live Server.
4. Mulai permainan dengan menyerang papan Radar Musuh.

## Repository
https://github.com/Gus-putra/pemweb-lab11-kapal-42530028

## Hasil Pengujian
Pengujian dilakukan untuk memastikan seluruh fitur permainan berjalan dengan baik.

Hasil pengujian:
- Papan permainan berhasil dibuat dengan ukuran 8x8.
- Kapal ditempatkan secara acak.
- Serangan HIT dan MISS berjalan.
- Bot AI dapat memberikan serangan balasan.
- Statistik serangan diperbarui secara real-time.
- Status kapal musuh berubah ketika seluruh bagiannya terkena serangan.
- Modal kemenangan muncul ketika seluruh kapal musuh dihancurkan.
- Tombol reset mengembalikan permainan ke kondisi awal.
- Game berhasil dijalankan melalui GitHub Pages.