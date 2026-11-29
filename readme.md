# 🌱 PILAHIN — Make Every Waste Count!

> **Small Actions. Bigger Impact.**
>
> Platform web responsif berbasis simulasi AI, gamifikasi, dan komunitas untuk membantu masyarakat memilah sampah, mengecek kelayakan daur ulang, mencatat jadwal/aksi pilah, serta membangun kebiasaan berkelanjutan.

## 🔗 Tautan Penting Proyek

* **Live Demo (GitHub Pages):** [Lihat Demo](https://nico-alfianto.github.io/pilahin/) 

* **Google Colab Notebook (`.ipynb` — Analisis Riset & Eksplorasi):** [Buka Notebook di Google Colab](https://colab.research.google.com/drive/1IJavnUF4DIyovCEkNr1cyPR3L54axBQ5?usp=drive_link)

* **Dataset Referensi Riset (Zenodo):** [Household Waste Sorting Observation Dataset — Bogor (Zenodo Record 10889452)](https://zenodo.org/records/10889452)

* **Referensi Jurnal:** [GDrive](https://drive.google.com/drive/folders/10IHTNErkWDh4KRXGecd5n-evmNau6_Pp?usp=drive_link)

## ✨ Fitur Utama MVP (5 Menu Navigasi)

1. **Home (Dashboard & Jadwal Pilah)**

   * Ringkasan progres pengguna (**XP, Level, Eco Points, Total Scan, Daily Streak**).

   * **Jadwal & Catatan Kegiatan Pilah / Recycle** beserta pengingat interaktif.

   * **Peta Lokasi Recycle & Reduce Terdekat** (Bank Sampah & TPS 3R sekitar Ciomas–Bogor lengkap dengan tautan Google Maps).

   * **Kalender Hari Eco Dunia & Eco Fest** serta rekomendasi adaptif harian.

2. **Scan (Identifikasi & Kelayakan Daur Ulang)**

   * Unggah foto sampah atau pilih sampel cepat (*Botol PET, Kardus, Kaleng, Botol Kaca, Kulit Buah, Tisu Kotor*).

   * Menampilkan kategori material, status **Masih Bisa Di-Recycle / Kompos / Residu**, panduan penanganan langkah demi langkah, dan konfirmasi aksi untuk klaim poin.

3. **Challenge & Penukaran Eco Points**

   * Misi **Daily**, **Weekly**, dan **Community** dengan reward XP & Eco Points (EP).

   * **Tukar Eco Points ke Reward** dengan batas minimum jelas (mulai **300 EP** hingga **800 EP**) beserta riwayat penukaran.

4. **Community (Ekosistem Sosial)**

   * **Community Feed** untuk berbagi aksi pilah dan memberi dukungan.

   * **Berita & Kegiatan Terbaru**, **Leaderboard Mingguan**, dan **Kampanye Komunitas**.

5. **Profile & Eco Insight**

   * Edit profil pengguna (nama, peran/komunitas, bio), integrasi akun demo Google, dan koleksi *badge*.

   * Visualisasi grafik mingguan, distribusi kategori scan, serta **Panel Benchmark Riset Bogor & Metodologi**.

## 📊 Transparansi Sumber Data & Metodologi (Catatan Untuk Juri)

Untuk menjaga akurasi ilmiah dan kejelasan evaluasi lomba, sumber data pada proyek **PILAHIN** dipisahkan menjadi tiga lapisan:

| Lapisan Data | Sumber & Peran | Keterangan Teknis | 
| ----- | ----- | ----- | 
| **1. Riset Empiris & Validasi Masalah** | Dataset observasi rumah tangga di Bogor ([Zenodo `10889452`](https://zenodo.org/records/10889452), $n = 9.543$ observasi) diolah di [Google Colab `.ipynb`](https://colab.research.google.com/drive/1IJavnUF4DIyovCEkNr1cyPR3L54axBQ5?usp=drive_link) | Digunakan untuk merumuskan hipotesis dan aturan rekomendasi perilaku (misalnya pemilahan anorganik $47{,}7\%$ vs organik/residu $26{,}2\%$, serta peningkatan kepatuhan dengan penanda/stiker wadah). **Bukan** data aktivitas pengguna aplikasi dan **bukan** dataset gambar AI. | 
| **2. Simulasi Aktivitas & AI MVP Web** | Penyimpanan lokal browser (`localStorage`) pada `index.html` | XP, Eco Points, hasil identifikasi foto Scan, jadwal, dan penukaran reward berjalan sebagai simulasi interaktif di *client-side* agar dapat diuji langsung di GitHub Pages tanpa backend. | 
| **3. Lokasi & Kalender Lingkungan** | Titik fasilitas pengumpulan area Ciomas–Bogor & peringatan hari lingkungan | Referensi lokasi pengumpulan terpilah dengan tautan eksternal ke Google Maps. | 

## 🛠️ Teknologi yang Digunakan

* **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+)

* **Visualisasi & Ikon:** Chart.js & Lucide Icons

* **Penyimpanan Lokal MVP:** Web Storage API (`localStorage`)

* **Analisis Data Riset:** Python (Pandas, NumPy) di Google Colaboratory (`.ipynb`)

* **Hosting:** GitHub Pages (Static Web App)

## 🚀 Cara Menjalankan & Deploy ke GitHub Pages

1. **Jalankan Lokal:** Cukup buka file `index.html` langsung di browser modern (Chrome, Edge, Safari, atau Firefox).

2. **Deploy di GitHub Pages:**

   * Unggah `index.html` dan `README.md` ke branch `main` repositori GitHub.

   * Buka **Settings → Pages**.

   * Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.

## 📄 Kredit & Hak Cipta

© 2026 **PILAHIN** — Prototipe Lomba Eco Competition by **Nico**.
