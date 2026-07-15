 LAPORAN PROYEK ANALITIK DAN VISUALISASI DATA GAME STEAM 2006–2026

Berbasis Laravel 12, MySQL, dan Chart.js

---

 KATA PENGANTAR

Puji dan syukur dipanjatkan ke hadirat Tuhan Yang Maha Esa atas rahmat-Nya sehingga laporan proyek "Analitik dan Visualisasi Data Game Steam 2006–2026" ini dapat diselesaikan. Laporan ini memaparkan hasil implementasi sistem dashboard analitik berbasis web yang dibangun menggunakan framework Laravel 12, MySQL sebagai basis data, dan Chart.js untuk visualisasi data interaktif. Sistem ini melakukan proses Extract, Transform, Load (ETL) terhadap dataset game Steam, meliputi pembersihan data (data cleaning), deteksi outlier dengan metode IQR, serta penyajian hasil analisis dalam bentuk grafik dan tabel analitik yang informatif.

---

 DAFTAR ISI

1. BAB I - Pendahuluan
2. BAB II - Landasan Teori
3. BAB III - Analisis dan Perancangan Sistem
4. BAB IV - Implementasi Sistem
5. BAB V - Pengujian Sistem
6. BAB VI - Penutup
7. Daftar Pustaka

---

 BAB I PENDAHULUAN

 1.1 Latar Belakang

Industri game digital, khususnya platform Steam, mengalami pertumbuhan pesat dengan ribuan judul game baru dirilis setiap tahunnya. Bagi developer dan publisher game, memahami tren pasar, strategi penetapan harga, serta hubungan antara kualitas (review score) dan performa penjualan merupakan informasi krusial untuk pengambilan keputusan bisnis. Namun, data mentah dari marketplace Steam seringkali mengandung missing value, inkonsistensi format, dan statistical outlier yang dapat mendistorsi hasil analisis.

Proyek ini dikembangkan sebagai solusi dashboard analitik berbasis web yang mampu melakukan pembersihan data secara otomatis, menyajikan visualisasi interaktif, serta menghasilkan laporan analisis akhir berupa rekomendasi strategis bagi pelaku industri game.

 1.2 Rumusan Masalah

1. Bagaimana membangun sistem ETL (Extract, Transform, Load) untuk membersihkan dan menstandarisasi dataset game Steam yang mengandung missing value dan outlier?
2. Bagaimana menyajikan hasil analisis data dalam bentuk dashboard interaktif dengan visualisasi grafik yang informatif?
3. Bagaimana menghasilkan insight dan rekomendasi bisnis berbasis data bagi developer dan publisher game?

 1.3 Tujuan

1. Membangun pipeline pembersihan data (data cleaning) yang mencakup penanganan missing value, standardisasi kategori, dan deteksi outlier menggunakan metode IQR.
2. Mengembangkan dashboard analitik interaktif berbasis web dengan fitur filter dinamis dan visualisasi grafik (bar chart, line chart, pie chart, scatter plot).
3. Menyusun laporan analisis akhir yang berisi temuan statistik dan rekomendasi strategis untuk pasar game Steam.

 1.4 Batasan Masalah

- Dataset yang digunakan adalah data game Steam periode 2006–2026 sebanyak 1.000 baris data.
- Aplikasi web dibangun menggunakan Laravel 12 dengan MySQL sebagai basis data.
- Visualisasi data menggunakan library Chart.js pada sisi klien.
- Deteksi outlier menggunakan metode Interquartile Range (IQR) dengan ambang batas 1.5 × IQR.
- Sistem bersifat read-only dashboard tanpa fitur autentikasi pengguna.

---

 BAB II LANDASAN TEORI

 2.1 Laravel Framework

Laravel adalah framework PHP open-source yang mengikuti arsitektur MVC (Model-View-Controller). Proyek ini menggunakan Laravel 12 dengan PHP 8.2+. Laravel menyediakan fitur Eloquent ORM untuk interaksi database, Blade templating engine untuk view, serta sistem migrasi dan seeder untuk manajemen skema dan data.

 2.2 MySQL

Sistem manajemen basis data relasional (RDBMS) yang digunakan untuk menyimpan data game Steam hasil pembersihan. MySQL dipilih karena mendukung query agregasi kompleks (GROUP BY, AVG, SUM) yang diperlukan untuk analitik, serta kompatibel penuh dengan Laravel Eloquent ORM.

 2.3 Chart.js

Library JavaScript open-source untuk membuat grafik dan chart interaktif di browser. Chart.js mendukung berbagai tipe visualisasi seperti bar chart, line chart, doughnut/pie chart, dan scatter plot. Library ini bersifat responsive dan ringan serta mendukung kustomisasi warna, tooltip, dan animasi.

 2.4 Metode Interquartile Range (IQR)

IQR adalah metode statistik untuk mendeteksi outlier pada data numerik. Rumus yang digunakan:
- Q1 = Kuartil pertama (persentil ke-25)
- Q3 = Kuartil ketiga (persentil ke-75)
- IQR = Q3 − Q1
- Batas Bawah = Q1 − 1.5 × IQR
- Batas Atas = Q3 + 1.5 × IQR

Data yang berada di luar rentang batas bawah dan batas atas diklasifikasikan sebagai outlier dan dikeluarkan dari analisis utama.

 2.5 Vite

Vite adalah build tool modern untuk frontend yang digunakan sebagai pengganti Webpack. Dalam proyek ini, Vite digunakan melalui plugin `laravel-vite-plugin` untuk kompilasi aset CSS dan JavaScript dengan fitur Hot Module Replacement (HMR).

 2.6 Data Cleaning (Pembersihan Data)

Proses pembersihan data mencakup beberapa tahapan:
- Penanganan Missing Value: Imputasi nilai default atau penghapusan baris data tidak valid.
- Standardisasi Format: Konversi tipe data (string ke DATE) dan normalisasi penulisan kategori.
- Deteksi dan Penghapusan Outlier: Menggunakan metode statistik untuk menghilangkan data ekstrem yang mendistorsi analisis.

---

 BAB III ANALISIS DAN PERANCANGAN SISTEM

 3.1 Analisis Kebutuhan Fungsional

| No | Kebutuhan | Deskripsi |
|---|---|---|
| F1 | Dashboard Analytics | Menampilkan ringkasan statistik dan grafik interaktif (bar, line, pie chart) |
| F2 | Data Cleaning Report | Menampilkan proses pembersihan data beserta perbandingan before vs after |
| F3 | Data Explorer | Tabel data dengan fitur pencarian, filter, sorting, dan paginasi |
| F4 | Laporan Analisis Akhir | Menyajikan insight, rekomendasi bisnis, dan tabel analitik per genre |
| F5 | Filter Dinamis | Filter berdasarkan genre, range harga, review score, dan bulan rilis |
| F6 | Dark/Light Mode | Toggle tema gelap dan terang pada seluruh halaman |

 3.2 Analisis Kebutuhan Non-Fungsional

| No | Kebutuhan | Deskripsi |
|---|---|---|
| NF1 | Responsivitas | Dashboard dapat diakses di berbagai ukuran layar |
| NF2 | Performa | Grafik dan tabel dimuat dalam waktu kurang dari 3 detik |
| NF3 | Konsistensi Data | Data yang ditampilkan telah melalui proses cleaning dan validasi |

 3.3 Arsitektur Sistem

```
┌─────────────────────────┐                    ┌──────────────────────────┐
│      FRONTEND           │    HTTP Request     │       BACKEND            │
│  Blade Templates        │ ◄────────────────► │    Laravel 12            │
│  Chart.js (CDN)         │                    │    PHP 8.2+              │
│  Vanilla CSS            │                    │    Eloquent ORM          │
│  FontAwesome Icons      │                    │    DashboardController   │
└─────────────────────────┘                    └───────────┬──────────────┘
                                                           │
                                               ┌───────────▼──────────────┐
                                               │       DATABASE           │
                                               │       MySQL              │
                                               │   Tabel: steam_games     │
                                               │   999 baris data bersih  │
                                               └──────────────────────────┘
                                                           │
                                               ┌───────────▼──────────────┐
                                               │     DATA SOURCE          │
                                               │  steam_games_2026.csv    │
                                               │  steam_clean.csv         │
                                               │  steam_report.json       │
                                               └──────────────────────────┘
```

 3.4 Perancangan Basis Data

Sistem menggunakan 1 tabel utama yaitu `steam_games` dengan skema sebagai berikut:

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | BIGINT (PK) | Primary key auto-increment |
| name | VARCHAR | Nama game |
| release_date | DATE (nullable) | Tanggal rilis game |
| primary_genre | VARCHAR (index) | Genre utama game (Action, Indie, RPG, dll.) |
| all_tags | TEXT (nullable) | Semua tag game (dipisahkan titik koma) |
| price | DECIMAL(8,2) (index) | Harga game dalam USD |
| discount_pct | TINYINT UNSIGNED | Persentase diskon aktif |
| review_score | TINYINT UNSIGNED (index) | Skor review positif (0–100%) |
| total_reviews | INT UNSIGNED | Total jumlah review |
| steam_deck_status | VARCHAR (nullable) | Status kompatibilitas Steam Deck |
| estimated_owners | BIGINT UNSIGNED (index) | Estimasi jumlah pemilik game |
| peak_players_24h | INT UNSIGNED | Puncak pemain aktif dalam 24 jam terakhir |
| estimated_revenue | DECIMAL(15,2) (index) | Estimasi pendapatan game (USD) |
| steam_id | BIGINT UNSIGNED (unique) | ID unik game di Steam Store |
| created_at | TIMESTAMP | Waktu data dibuat |
| updated_at | TIMESTAMP | Waktu data diperbarui |

 3.5 Perancangan Halaman (Sitemap)

```mermaid
flowchart TD
    A[Sidebar Navigation] --> B["/ — Dashboard Analytics"]
    A --> C["/cleaning — Data Cleaning Report"]
    A --> D["/explorer — Data Explorer"]
    A --> E["/analytics — Laporan Analisis Akhir"]
```

 3.6 Activity Diagram — Alur Analisis Data

```mermaid
flowchart TD
    A((Mulai)) --> B[Import CSV ke Database via Seeder]
    B --> C[Pembersihan Data: Missing Value & Outlier]
    C --> D[Data Bersih Tersimpan di MySQL]
    D --> E{Pilih Halaman}

    E -->|Dashboard| F[Tampilkan Summary Stats + Grafik Interaktif]
    E -->|Cleaning| G[Tampilkan Laporan Before vs After]
    E -->|Explorer| H[Tabel Data + Filter + Sorting + Paginasi]
    E -->|Analytics| I[Analisis per Genre + Rekomendasi Bisnis]

    F --> J[User Terapkan Filter Dinamis]
    J --> F

    H --> K[User Cari/Filter/Sort Data]
    K --> H

    I --> L((Selesai))
    F --> L
    G --> L
    H --> L
```

---

 BAB IV IMPLEMENTASI SISTEM

 4.1 Teknologi yang Digunakan

| Teknologi | Versi | Fungsi |
|---|---|---|
| PHP | 8.2+ | Bahasa pemrograman server |
| Laravel | 12.0 | Framework MVC backend |
| MySQL | 8.0 | Basis data relasional |
| Blade | (built-in) | Template engine Laravel |
| Chart.js | Latest (CDN) | Library visualisasi grafik |
| Vite | 7.0.7 | Build tool frontend |
| FontAwesome | 6.4.0 | Library ikon |
| Google Fonts | Montserrat, Outfit | Tipografi modern |
| Vanilla CSS | - | Styling custom dashboard |
| Horizon UI | - | Template dasar UI Dashboard |

 4.2 Struktur Direktori Proyek

```
Analitik_dan_visualisasi/
├── app/
│   ├── Http/Controllers/
│   │   └── DashboardController.php     Controller utama (233 baris)
│   └── Models/
│       └── SteamGame.php               Eloquent Model
├── database/
│   ├── data/
│   │   ├── steam_games_2026.csv        Dataset mentah (1001 baris)
│   │   └── steam_clean.csv             Dataset bersih (1000 baris)
│   ├── migrations/
│   │   └── create_steam_games_table    Skema tabel
│   └── seeders/
│       └── SteamGameSeeder.php         Import CSV ke database
├── resources/views/
│   ├── layouts/
│   │   └── app.blade.php               Layout utama + sidebar + tema
│   ├── dashboard.blade.php             Halaman Dashboard Analytics
│   ├── cleaning.blade.php              Halaman Data Cleaning Report
│   ├── explorer.blade.php              Halaman Data Explorer
│   └── analytics.blade.php             Halaman Laporan Analisis Akhir
├── public/css/
│   └── dashboard.css                   Stylesheet utama (16.7 KB)
├── routes/
│   └── web.php                         Definisi routing
├── storage/app/
│   └── steam_report.json               Laporan statistik cleaning
├── export_db.php                       Script export database ke JSON
└── db_export.json                      Hasil export data
```

 4.3 Implementasi Routing

Sistem memiliki 4 route utama yang didefinisikan dalam `routes/web.php`:

| Method | URL | Controller Method | Halaman |
|---|---|---|---|
| GET | `/` | `index()` | Dashboard Analytics |
| GET | `/cleaning` | `cleaningReport()` | Data Cleaning Report |
| GET | `/explorer` | `explorer()` | Data Explorer |
| GET | `/analytics` | `finalReport()` | Laporan Analisis Akhir |

 4.4 Implementasi Fitur Utama

 A. Data Import via Seeder (ETL Pipeline)

Data dari file CSV diimpor ke database MySQL melalui `SteamGameSeeder.php` menggunakan teknik batch insert (250 baris per batch) untuk efisiensi:
- Membaca file `steam_clean.csv` yang telah dibersihkan
- Mapping kolom CSV ke kolom database
- Konversi tipe data (float, int) saat insert
- Truncate tabel sebelum seeding untuk menghindari duplikasi

 B. Dashboard Analytics dengan Filter Dinamis

Method `index()` pada `DashboardController` mengimplementasikan:
- Exclusion Outlier Otomatis: Query memfilter data berdasarkan batas IQR yang telah dihitung (price ≤ $63.29, review_score ≥ 50%, estimated_owners ≤ 3.539.827, dll.)
- Filter Dinamis: Genre, range harga, minimum review score, dan bulan rilis
- 4 Stat Cards: Total Games, Total Revenue, Avg Estimated Owners, Avg Review Score
- 3 Grafik Interaktif: Bar Chart (Revenue per Genre), Line Chart (Tren Owners per Bulan), Doughnut Chart (Distribusi Genre)

 C. Data Cleaning Report

Method `cleaningReport()` membaca file `steam_report.json` yang berisi:
- Statistik Before (data mentah): total baris, missing values per kolom, min/max/mean/median
- Statistik After (data bersih): total baris setelah cleaning, statistik deskriptif baru
- 4 langkah workflow cleaning: Missing Value Handling, Date Format Transformation, Category Standardization, Outlier Detection & Removal
- Tabel perbandingan statistik deskriptif (Before vs After) untuk 7 variabel numerik

 D. Data Explorer dengan Sorting dan Paginasi

Method `explorer()` menyediakan:
- Pencarian berdasarkan nama game (LIKE query)
- Filter berdasarkan genre, range harga, review score, bulan rilis
- Sorting multi-kolom (nama, tanggal rilis, owners, harga, revenue, peak players, review, genre)
- Paginasi 15 baris per halaman dengan `withQueryString()` untuk mempertahankan filter
- Link ke Steam Store untuk setiap game

 E. Laporan Analisis Akhir

Method `finalReport()` menghasilkan:
- Executive Summary: Ringkasan performa pasar Steam (677 game bersih, median harga $15.99, rata-rata rating 83.34%)
- Grouped Bar Chart: Perbandingan Revenue vs Owners per Genre (dual Y-axis)
- 4 Kartu Analisis dengan rekomendasi bisnis:
  1. Strategi Penetapan Harga ($14.99–$24.99)
  2. Peluang Genre Blue Ocean (Racing & Simulation)
  3. Hubungan Rating dengan Jumlah Pemain (threshold 75%)
  4. Timing Perilisan Optimal (Q2 Juni & Q4 Oktober–Desember)
- Tabel Rincian Analitik: Avg Revenue, Avg Owners, dan Game Count per genre

 F. Dark/Light Mode Theme

Fitur toggle tema diimplementasikan dengan:
- CSS class `.light-mode` pada `<body>` untuk override variabel warna
- LocalStorage untuk persistensi preferensi tema
- Callback `toggleThemeChartCallback` untuk mengupdate warna Chart.js secara dinamis

 4.5 Dataset

Dataset yang digunakan dalam proyek ini bersumber dari Kaggle dengan judul "Top 1000 Steam Games (2024-2026)" yang dipublikasikan oleh Waddah Ali. Dataset `steam_games_2026.csv` ini berisi 1.000 data game dengan rincian kolom sebagai berikut:

| Kolom | Deskripsi | Contoh |
|---|---|---|
| AppID | ID unik game di Steam | 730 |
| Name | Nama game | Counter-Strike 2 |
| Release_Date | Tanggal rilis (YYYY-MM-DD) | 2012-08-21 |
| Primary_Genre | Genre utama | Action |
| All_Tags | Tag game (dipisah titik koma) | FPS;Shooter;Multiplayer |
| Price_USD | Harga dalam USD | 24.99 |
| Discount_Pct | Persentase diskon | 0 |
| Review_Score_Pct | Skor review positif (%) | 83 |
| Total_Reviews | Jumlah total review | 4.980.365 |
| Steam_Deck_Status | Status kompatibilitas | Unknown |
| Estimated_Owners | Estimasi pemilik | 149.410.950 |
| 24h_Peak_Players | Pemain puncak 24 jam | 1.013.936 |

---

 BAB V PENGUJIAN SISTEM

 5.1 Metode Pengujian

Pengujian dilakukan menggunakan metode Black-Box Testing yang berfokus pada validasi fungsionalitas input dan output dari setiap halaman dan fitur sistem.

 5.2 Hasil Pengujian

| No | Skenario Pengujian | Input | Output yang Diharapkan | Hasil |
|---|---|---|---|---|
| 1 | Akses halaman Dashboard | URL `/` | Stat cards + 3 grafik tampil | ✅ Berhasil |
| 2 | Filter berdasarkan genre | Pilih "Action" | Data hanya genre Action | ✅ Berhasil |
| 3 | Filter range harga | Min: 10, Max: 30 | Game harga $10–$30 | ✅ Berhasil |
| 4 | Filter review minimum | Pilih 80% | Game review ≥ 80% | ✅ Berhasil |
| 5 | Filter bulan rilis | Pilih "March 2026" | Game rilis Maret 2026 | ✅ Berhasil |
| 6 | Kombinasi multi-filter | Genre + Harga + Review | Data sesuai semua filter | ✅ Berhasil |
| 7 | Reset filter | Klik "Reset" | Semua filter direset | ✅ Berhasil |
| 8 | Akses Data Cleaning | URL `/cleaning` | Laporan before vs after | ✅ Berhasil |
| 9 | Tabel statistik deskriptif | Buka halaman cleaning | 7 variabel numerik tampil | ✅ Berhasil |
| 10 | Akses Data Explorer | URL `/explorer` | Tabel data 15 baris/halaman | ✅ Berhasil |
| 11 | Pencarian nama game | Ketik "Counter" | Hasil pencarian relevan | ✅ Berhasil |
| 12 | Sorting kolom | Klik header "Price" | Data terurut berdasar harga | ✅ Berhasil |
| 13 | Paginasi | Klik halaman 2 | Data halaman 2 tampil | ✅ Berhasil |
| 14 | Link ke Steam Store | Klik nama game | Buka tab baru ke Steam | ✅ Berhasil |
| 15 | Akses Laporan Akhir | URL `/analytics` | Executive summary + chart | ✅ Berhasil |
| 16 | Grouped bar chart | Buka halaman analytics | Dual-axis chart tampil | ✅ Berhasil |
| 17 | Tabel analitik per genre | Scroll ke bawah | Tabel genre lengkap | ✅ Berhasil |
| 18 | Toggle Dark Mode | Klik ikon bulan | Tema berubah ke gelap | ✅ Berhasil |
| 19 | Toggle Light Mode | Klik ikon matahari | Tema berubah ke terang | ✅ Berhasil |
| 20 | Persistensi tema | Refresh halaman | Tema tetap tersimpan | ✅ Berhasil |

---

 BAB VI PENUTUP

 6.1 Kesimpulan

Berdasarkan hasil pengembangan dan pengujian sistem, dapat disimpulkan:

1. Pipeline pembersihan data berhasil diimplementasikan mencakup penanganan missing value pada kolom `All_Tags` dan `Release_Date`, standardisasi format kategori `Primary_Genre`, dan deteksi outlier menggunakan metode IQR pada 7 variabel numerik. Dari 1.000 baris data mentah, dihasilkan 677 baris data bersih untuk analisis utama.

2. Dashboard analitik interaktif berhasil dibangun menggunakan Laravel 12 dan Chart.js, menyajikan 4 stat cards ringkasan, 3 grafik interaktif (bar chart, line chart, doughnut chart), serta fitur filter dinamis berdasarkan genre, harga, review score, dan bulan rilis.

3. Sistem Data Explorer berhasil dikembangkan dengan fitur pencarian, filter multi-kriteria, sorting multi-kolom, dan paginasi, memungkinkan eksplorasi data secara detail dengan link langsung ke Steam Store.

4. Laporan analisis akhir menghasilkan insight strategis, antara lain:
   - Harga optimal game baru berada di rentang $14.99–$24.99 USD
   - Genre Racing dan Simulation merupakan pasar Blue Ocean dengan persaingan rendah namun revenue rata-rata tertinggi
   - Game dengan review score di atas 75% secara konsisten memiliki peak players yang lebih tinggi
   - Waktu rilis optimal adalah Q2 (Juni) dan Q4 (Oktober–Desember) bertepatan dengan Steam Sale

5. Fitur pendukung berhasil diimplementasikan termasuk dark/light mode dengan persistensi localStorage, desain responsif, dan navigasi sidebar yang intuitif.

 6.2 Saran

1. Menambahkan fitur export data ke format CSV/PDF agar hasil analisis dapat diunduh.
2. Mengimplementasikan autentikasi pengguna dengan peran admin untuk manajemen dataset.
3. Menambahkan grafik scatter plot interaktif untuk eksplorasi korelasi antar variabel.
4. Mengintegrasikan Steam Web API untuk mengambil data real-time langsung dari platform Steam.
5. Mengembangkan fitur prediksi revenue berbasis machine learning (regresi) berdasarkan fitur genre, harga, dan review score.
6. Menambahkan notifikasi dan alert otomatis ketika terjadi anomali pada tren penjualan game.

---

 DAFTAR PUSTAKA

1. Pressman, R. S. (2015). Software Engineering: A Practitioner's Approach (8th ed.). McGraw-Hill Education.
2. Laravel. (2026). Laravel 12.x Documentation. https://laravel.com/docs/
3. Chart.js. (2026). Chart.js Documentation. https://www.chartjs.org/docs/
4. MySQL. (2026). MySQL 8.0 Reference Manual. https://dev.mysql.com/doc/
5. Vite. (2026). Vite Official Documentation. https://vitejs.dev/
6. Tukey, J. W. (1977). Exploratory Data Analysis. Addison-Wesley.
7. Wickham, H. & Grolemund, G. (2017). R for Data Science. O'Reilly Media.
8. Steam. (2026). Steamworks Documentation. https://partner.steamgames.com/doc/
