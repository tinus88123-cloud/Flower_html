# 🌸 Bunga Coding Animation — Remotion

Proyek animasi video berbasis kode (**Programmatic Video**) yang dibangun menggunakan **[Remotion](https://www.remotion.dev/)**, **React**, dan **TypeScript**. 

Video berdurasi 42 detik ini memadukan simulasi pengetikan kode HTML/WebGL bergaya sinematik dengan visualisasi **buket bunga 3D *point-cloud*** (Lily, Mawar, Tulip, dan Bluebell) yang mekar, berotasi, lalu perlahan menggugurkan kelopaknya mengikuti irama musik.

---

## ✨ Fitur Utama

- **Simulasi Editor Kode 3D & Depth-of-Field:** Animasi ketikan baris demi baris pada file `bunga.html` lengkap dengan efek *glow* kursor neon, *blur* kedalaman ruang pada baris yang tidak aktif, serta pergerakan kamera 3D dinamis.
- **Terminal & Transisi *Zoom-In*:** Simulasi eksekusi perintah `open bunga.html` pada panel terminal yang dilanjutkan dengan transisi *zoom-in* menembus layar menuju kanvas bunga.
- **Buket Bunga 3D *Point-Cloud* Deterministik:** Ribuan partikel 3D dirender menggunakan HTML5 Canvas dengan *additive blending* (`lighter`) dan *seeded PRNG* (`mulberry32`) agar hasil *render* multi-thread Remotion bebas dari kedipan (*flicker*).
- **Timeline Terstruktur (1080×1920 @ 60fps):** Dioptimalkan langsung untuk format video vertikal (Instagram Reels, TikTok, dan YouTube Shorts).

---

## ⏱️ Struktur Timeline Animasi

| Rentang Waktu | Segmen | Deskripsi Visual |
| :--- | :--- | :--- |
| `00:00 – 00:17` | **Live Coding** | Pengetikan sintaks `bunga.html` dengan pergerakan kamera mengikuti baris aktif. |
| `00:17 – 00:21` | **Terminal Eksekusi** | Panel terminal muncul dari bawah, mengetik `open bunga.html`, dan menampilkan status berhasil. |
| `00:21 – 00:22` | **Transisi Zoom** | Kamera melakukan *zoom-in* menembus layar terminal menuju titik pusat kanvas bunga. |
| `00:22 – 00:33` | **Bunga Mekar & Orbit 3D** | Buket bunga mekar penuh disertai rotasi orbit kamera 3D dan serbuk emas yang melayang. |
| `00:33 – 00:42` | **Kelopak Rontok** | Kelopak bunga gugur secara bertahap menyisakan tangkai dan benang sari hingga akhir video. |

---

## 🛠️ Prasyarat

Pastikan perangkat kamu sudah terpasang:
- **Node.js** versi `18.0` atau lebih baru
- **npm** atau **pnpm** / **yarn**
- **FFmpeg** (otomatis diunduh oleh Remotion saat pertama kali melakukan *render*)

---

## 🚀 Cara Instalasi & Menjalankan

1. **Clone repositori ini**
   ```bash
   git clone https://github.com/username-kamu/video-bunga-remotion.git
   cd video-bunga-remotion
   ```

2. **Pasang dependensi**
   ```bash
   npm install
   ```

3. **Buka pratinjau interaktif (Remotion Studio)**
   ```bash
   npm run dev
   ```
   Browser akan terbuka otomatis di `http://localhost:3000` sehingga kamu bisa memutar dan mengecek setiap *frame* secara langsung.

---

## 🎬 Render ke File Video (.mp4)

Untuk mengekspor video final dalam resolusi **1080×1920 (60 fps)**:

```bash
npx remotion render BungaCodingVideo out/video-bunga.mp4
```

File hasil *render* akan tersimpan di folder `out/video-bunga.mp4`.

---

## 🎵 Menambahkan Musik Latar

1. Siapkan file audio (misalnya berformat `.mp3`) dan simpan ke dalam folder `public/` dengan nama `lagu.mp3`.
2. Buka file `src/BungaCodingVideo.tsx`, lalu hapus tanda komentar pada bagian `<Audio />`:
   ```tsx
   <Audio src={staticFile("lagu.mp3")} />
   ```
3. **Tips Sinkronisasi:** Potong atau geser *offset* audio agar bagian *chorus* (reff) jatuh tepat pada **detik ke-21** (`frame 1260`) bersamaan dengan momen buket bunga mulai mekar.

---

## 📁 Struktur Proyek

```text
├── public/
│   └── lagu.mp3                 # File musik latar (opsional)
├── src/
│   ├── BungaCodingVideo.tsx     # Komposisi utama (editor kode, terminal, & partikel bunga 3D)
│   ├── Root.tsx                 # Konfigurasi resolusi, FPS, dan durasi komposisi
│   └── index.ts                 # Entry point Remotion
├── package.json
└── README.md
```

---

## 📄 Lisensi

Proyek ini dirilis di bawah lisensi **MIT**. Silakan gunakan, modifikasi, dan kembangkan lebih lanjut untuk kebutuhan konten kreatifmu.