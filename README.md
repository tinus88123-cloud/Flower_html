# 🌸 Buket Bunga 3D — Point-Cloud WebGL (`bunga.html`)

Visualisasi grafis 3D interaktif yang merender buket bunga bergaya ***point-cloud*** secara prosedural menggunakan **HTML5 Canvas**, **Pure WebGL**, dan **GLSL Shaders** dalam satu file mandiri (`bunga.html`) tanpa pustaka eksternal.

## ✨ Fitur Utama

* **Generasi Bunga Prosedural 3D:** Membentuk ribuan titik partikel (*point-cloud*) untuk menyusun berbagai jenis bunga dalam satu buket:

  * **Lily (Pink-Magenta):** Lengkap dengan gradasi kelopak dan benang sari kuning-oranye.

  * **Mawar Merah Tua:** Disusun menggunakan pola spiral *phyllotaxis* berbasis *Golden Angle* ($\approx 2.39996\text{ rad}$ atau $137.5^\circ$).

  * **Tulip Putih:** Dengan aksen pangkal kelopak berwarna kuning hangat.

  * **Bluebell:** Rangkaian bunga lonceng biru yang melengkung di bagian depan.

  * **Tangkai, Daun & Serbuk Emas:** Dilengkapi partikel serbuk sari bercahaya yang melayang di latar gelap.

* **Pure WebGL & Custom GLSL Shaders:** Menggunakan konteks `webgl` (`powerPreference: 'high-performance'`) untuk merender ribuan partikel secara mulus pada kecepatan 60 FPS.

* **Siklus Animasi Mekar & Gugur:** Mengatur transisi fase secara otomatis mulai dari kuncup, mekar penuh dengan proyeksi kamera orbit 3D, hingga fase kelopak berguguran (*petal shedding*).

* **Zero Dependencies:** Seluruh struktur HTML, gaya CSS, *shader* GLSL, dan logika JavaScript berada di dalam satu file tunggal `bunga.html`.

## 🚀 Cara Menjalankan

Karena seluruh kode berada dalam satu file statis tanpa proses *build*, kamu bisa langsung menjalankannya dengan salah satu cara berikut:

### 1. Buka Langsung di Browser

1. Unduh atau *clone* repositori ini:

   ```
   git clone https://github.com/tinus88123-cloud/bunga-3d-webgl.git
   cd bunga-3d-webgl
   
   ```

2. Klik dua kali file **`bunga.html`** untuk membukanya langsung di browser modern (Chrome, Edge, Safari, atau Firefox) yang mendukung WebGL.

### 2. Menggunakan Local Server (Opsional)

Jika ingin menjalankannya melalui server lokal (misalnya menggunakan VS Code Live Server atau `npx`):

```
npx serve .

```

Lalu buka alamat lokal yang muncul di terminal (biasanya `http://localhost:3000/bunga.html`).

## 🧠 Arsitektur Kode (`bunga.html`)

Secara internal, kode di dalam `bunga.html` terbagi menjadi empat bagian utama:

1. **Konstanta Matematika & Distribusi Spiral**
   Menggunakan konstanta lingkaran penuh $\tau = 2\pi$ (`TAU`) dan sudut emas (`GOLDEN_ANGLE`) untuk mendistribusikan posisi partikel kelopak secara alami tanpa terlihat kaku.

2. **Inisialisasi WebGL & Kompilasi Shader**
   Mengambil elemen `<canvas id="gl">`, mengonfigurasi konteks WebGL, serta menyusun *Vertex Shader* dan *Fragment Shader* untuk menghitung proyeksi perspektif kamera orbit 3D (`uR`, `uF`) dan pendar cahaya partikel.

3. **Pembangkit Geometri Buket (`totalPetals`)**
   Menghitung koordinat 3D $(x, y, z)$, warna RGB, ukuran titik, serta parameter fase untuk setiap lapisan kelopak (`tLayer`), batang, dan partikel latar.

4. **Render Loop (`requestAnimationFrame`)**
   Menghitung selisih waktu antar-*frame* (`dt`), memperbarui progres siklus animasi (`CYCLE_DURATION`), menyinkronkan indikator status fase (`updatePhaseUI`), dan menggambar ulang kanvas secara *real-time*.

## 📁 Struktur Proyek

```
├── bunga.html    # Kode sumber lengkap (HTML, CSS, WebGL Shaders, & JavaScript)
└── README.md     # Dokumentasi proyek

```

## 📄 Lisensi

Proyek ini dirilis di bawah lisensi **MIT**. Bebas digunakan, dimodifikasi, dan dikembangkan lebih lanjut untuk keperluan belajar maupun eksplorasi grafis WebGL.
