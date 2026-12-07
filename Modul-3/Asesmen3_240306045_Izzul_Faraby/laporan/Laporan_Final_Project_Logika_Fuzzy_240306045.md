**LAPORAN PROJECT AKHIR**
**MATA KULIAH LOGIKA FUZZY**
**HidroFuzzy-pH: Sistem Pengendalian Kadar pH Larutan Hidroponik
Berbasis Logika Fuzzy (Mamdani)**
Disusun untuk memenuhi tugas Project Akhir
Mata Kuliah Logika Fuzzy
Disusun oleh:
**Izzul Faraby**
NIM: 240306045
**PROGRAM STUDI TEKNOLOGI INFORMASI**
**UNIVERSITAS ISLAM NEGERI MATARAM**
**2026**

---


# DAFTAR ISI

| Bagian / Subbab | Halaman |
| --- | --- |
| DAFTAR GAMBAR | iii |
| DAFTAR TABEL | iv |
| BAB I. PENDAHULUAN | 1 |
|    1.1 Latar Belakang | 1 |
|    1.2 Identifikasi dan Rumusan Masalah | 2 |
|    1.3 Tujuan Project | 2 |
|    1.4 Manfaat Project | 3 |
|    1.5 Batasan Project | 3 |
|    1.6 Gambaran Umum Solusi | 4 |
| BAB II. LANDASAN TEORI | 5 |
|    2.1 Logika Fuzzy | 5 |
|    2.2 Himpunan Fuzzy dan Fungsi Keanggotaan | 5 |
|    2.3 Sistem Inferensi Fuzzy | 6 |
|    2.4 Tahapan Inferensi | 7 |
|    2.5 Teknologi yang Digunakan | 7 |
| BAB III. ANALISIS DAN PERANCANGAN SISTEM | 9 |
|    3.1 Analisis Permasalahan dan Kebutuhan | 9 |
|    3.2 Variabel Fuzzy | 9 |
|    3.3 Himpunan Fuzzy dan Fungsi Keanggotaan | 10 |
|       Persamaan Fungsi Keanggotaan dan Perhitungan Manual Penentuan Persamaan | 11 |
|    3.4 Basis Aturan (Rule Base) | 13 |
|    3.5 Metode Inferensi dan Defuzzifikasi | 14 |
|    3.6 Rancangan Alur Sistem | 14 |
|    3.7 Rancangan Aplikasi | 15 |
| BAB IV. IMPLEMENTASI SISTEM | 17 |
|    4.1 Lingkungan Implementasi | 17 |
|    4.2 Struktur Program | 17 |
|    4.3 Implementasi Fuzzifikasi | 18 |
|    4.4 Implementasi Inferensi | 19 |
|    4.5 Implementasi Defuzzifikasi | 19 |
|    4.6 Implementasi Antarmuka | 20 |
|    4.7 Contoh Eksekusi Sistem | 21 |
| BAB V. PENGUJIAN DAN EVALUASI | 23 |
|    5.1 Skenario Pengujian | 23 |
|    5.2 Hasil Pengujian | 23 |
|    5.3 Verifikasi Perhitungan | 27 |
|       Kasus Verifikasi 1: Zona Transisi 4 Aturan Aktif (ID 6 — pH Sekarang = 5,5; pH Sebelumnya = 5,7) | 27 |
|       Kasus Verifikasi 2: Zona Transisi 2 Aturan Aktif (ID 21 — pH Sekarang = 6,4; pH Sebelumnya = 6,0) | 28 |
|    5.4 Evaluasi Hasil | 29 |
|    5.5 Keterbatasan Sistem | 31 |
| BAB VI. PENUTUP | 32 |
|    6.1 Kesimpulan | 32 |
|    6.2 Saran Pengembangan | 32 |
| DAFTAR PUSTAKA | 33 |
| LAMPIRAN | 36 |
|    Lampiran A. Tautan Repositori (Link GitHub) dan Petunjuk Menjalankan Aplikasi | 36 |
|    Lampiran B. Dataset Pengujian (data/test_cases.csv) | 36 |
|    Lampiran C. Perhitungan Manual Fungsi Keanggotaan | 37 |
|    Lampiran D. Perhitungan Manual Inferensi dan Defuzzifikasi | 37 |
|    Lampiran E. Tangkapan Layar Aplikasi | 38 |
|    Lampiran F. Bukti Pengujian dan Hasil Tambahan | 38 |
|    Lampiran G. Tautan Video Demonstrasi | 39 |
|    CHECKLIST SEBELUM PENGUMPULAN | 39 |


# DAFTAR GAMBAR

| Nomor | Judul Gambar | Halaman |
| --- | --- | --- |
| Gambar 3.1 | Kurva Fungsi Keanggotaan Variabel Input pH Sekarang (0–14) | 12 |
| Gambar 3.2 | Kurva Fungsi Keanggotaan Variabel Input ΔpH (Sumbu Diperbesar ±1,5; Semesta Tetap ±14) | 12 |
| Gambar 3.3 | Kurva Fungsi Keanggotaan Variabel Output Koreksi Simulasi (−100 s.d. +100) | 13 |
| Gambar 3.4 | Flowchart Alur Sistem HidroFuzzy-pH (Mamdani) | 15 |
| Gambar 4.1 | Tangkapan Layar Antarmuka Aplikasi Streamlit pada Kondisi Bawaan (pH 6,00 / 6,00) | 21 |
| Gambar 4.2 | Kurva Agregasi MAX dan Titik Centroid untuk Kasus pH 5,5 / ΔpH −0,20 (z* = 43,87) | 22 |
| Gambar 4.3 | Tingkat Aktivasi Aturan (Firing Strength) untuk Kasus pH 5,5 / ΔpH −0,20 | 22 |
| Gambar 5.1 | Grafik Evaluasi Prediksi Fuzzy terhadap Referensi Aturan Tegas (N = 22) | 25 |
| Gambar 5.2 | Kurva Agregasi MAX dan Centroid Kasus Verifikasi 2 (pH 6,4 / ΔpH +0,40; z* = −48,57) | 29 |
| Gambar 5.3 | Grafik Analisis Sensitivitas Keluaran terhadap Perubahan pH dan ΔpH | 30 |
| Gambar 5.4 | Permukaan Keputusan 3D (Decision Surface) Model Fuzzy Mamdani | 31 |
| Gambar L.1 | Peta Keputusan 2D (Decision Map) Ruang Input (pH, ΔpH) | 39 |


# DAFTAR TABEL

| Nomor | Judul Tabel | Halaman |
| --- | --- | --- |
| Tabel 3.1 | Identifikasi Variabel Fuzzy Input dan Output | 10 |
| Tabel 3.2 | Himpunan Fuzzy, Bentuk Fungsi, Parameter, dan Rentang | 10 |
| Tabel 3.3 | Matriks Basis Aturan 3 × 3 (R1–R9) | 13 |
| Tabel 3.4 | Daftar Lengkap Aturan IF–THEN dan Alasan Agronomis | 13 |
| Tabel 4.1 | Lingkungan Implementasi Perangkat Lunak dan Pustaka | 17 |
| Tabel 4.2 | Struktur Berkas dan Peran Modul Program | 18 |
| Tabel 4.3 | Tahapan Eksekusi Lengkap untuk Input pH = 5,5 dan pH Sebelumnya = 5,7 | 21 |
| Tabel 5.1 | Hasil Evaluasi Batch Terhadap 22 Skenario Dataset Uji (hasil/hasil_evaluasi.csv) | 23 |
| Tabel 5.2 | Ringkasan Metrik Evaluasi Kuantitatif Sistem (N = 22) | 25 |
| Tabel 5.3 | Hasil Pengujian Black-Box Testing (EP dan BVA, 20 Kasus Uji) | 25 |
| Tabel 5.4 | Rincian Segmen Analitik Verifikasi Kasus 1 (pH 5,5; ΔpH −0,2) | 27 |
| Tabel 5.5 | Rincian Segmen Analitik Verifikasi Kasus 2 (pH 6,4; ΔpH +0,4) | 28 |
| Tabel 5.6 | Rekapitulasi Perbandingan Perhitungan Manual vs Hasil Program | 29 |


---


# BAB I. PENDAHULUAN


## 1.1 Latar Belakang

Pertanian perkotaan modern semakin mengandalkan sistem budidaya tanpa tanah atau hidroponik karena mampu menghemat penggunaan air, memanfaatkan lahan sempit secara vertikal, serta menghasilkan kualitas panen sayuran daun yang konsisten sepanjang tahun (Resh, 2012). Dalam sistem hidroponik seperti Deep Flow Technique (DFT) maupun Nutrient Film Technique (NFT), akar tanaman terendam atau dialiri larutan nutrisi secara terus-menerus, sehingga ketersediaan unsur hara sangat bergantung pada kestabilan derajat keasaman (pH) air nutrisi (Jones, 2005). Apabila nilai pH keluar dari rentang optimum—pada sayuran daun umumnya diasumsikan pada rentang 5,8 hingga 6,2—akar tanaman mengalami hambatan penyerapan ion hara makro maupun mikro (nutrient lockout), mengalami keracunan ion hidrogen atau aluminium pada kondisi terlalu asam, serta mengalami presipitasi unsur besi dan kalsium pada kondisi terlalu basa (Resh, 2012; Chen et al., 2022).

Pada praktik budidaya skala kecil hingga menengah, banyak pembudidaya maupun operator rumah kaca masih melakukan pemantauan dan penyesuaian pH secara manual atau menggunakan aturan ambang batas kaku (crisp threshold / logika Boolean IF–ELSE). Pengendalian manual berisiko memicu keterlambatan koreksi akibat kelalaian manusia (Hamdani, 2022), sedangkan pengendalian berbasis batas tegas memunculkan diskontinuitas keputusan yang tajam di titik perbatasan. Sebagai contoh, perubahan kecil sebesar 0,01 dari pH 5,80 menjadi 5,79 dapat langsung memicu lonjakan keputusan dari kondisi tidak bertindak ke tindakan koreksi penuh, sehingga memicu osilasi aktuator atau kelebihan dosis (Al Tahtawi & Kurniawan, 2020; Agustian et al., 2022).

Selain nilai pH pada satu waktu tertentu, dinamika kimia air hidroponik menuntut pengamatan arah laju perubahannya (ΔpH). Kondisi pH rendah yang sedang bergerak naik menuju target memerlukan intensitas koreksi yang berbeda dibandingkan kondisi pH rendah yang terus menurun menjauhi target. Konsep seperti 'agak rendah', 'hampir sesuai', atau 'mulai stabil' bersifat linguistik dan bertingkat, sehingga sangat relevan dimodelkan menggunakan Logika Fuzzy yang diperkenalkan oleh Zadeh (1965). Dengan menerapkan Sistem Inferensi Fuzzy metode Mamdani (Mamdani & Assilian, 1975), pengetahuan pakar budidaya dapat diterjemahkan menjadi aturan linguistik IF–THEN yang transparan, menghasilkan kurva keputusan yang halus dan kontinu, serta mudah diaudit oleh pengguna maupun pengembang sistem (Klir & Yuan, 1995; Ross, 2010).


## 1.2 Identifikasi dan Rumusan Masalah

Berdasarkan latar belakang yang telah diuraikan, permasalahan utama yang diidentifikasi dalam project ini meliputi: (1) fluktuasi pH larutan nutrisi hidroponik bersifat non-linear dan dipengaruhi oleh nilai pH aktual sekaligus tren perubahannya; (2) pengendalian berbasis batas tegas (crisp) menyebabkan lompatan keputusan tiba-tiba pada titik batas target 5,8 dan 6,2; serta (3) belum tersedianya aplikasi simulasi kendali pH berbasis Python modular yang memungkinkan penelusuran proses inferensi Mamdani, pengujian batch terhadap dataset skenario, dan verifikasi matematis secara transparan.

Rumusan masalah pada project akhir ini disusun sebagai berikut:

1. Bagaimana merancang variabel fuzzy, semesta pembicaraan, fungsi keanggotaan trapesium/segitiga, dan basis aturan 3×3 untuk merekomendasikan koreksi pH larutan nutrisi hidroponik berbasis metode Mamdani?
2. Bagaimana mengimplementasikan mesin inferensi Mamdani (implikasi MIN, agregasi MAX, dan defuzzifikasi centroid diskrit) secara modular menggunakan Python murni dan NumPy agar terpisah dari antarmuka web Streamlit?
3. Bagaimana performa dan kesesuaian keputusan sistem fuzzy dibandingkan dengan pembanding aturan tegas (Boolean) pada dataset pengujian menggunakan metrik Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), serta waktu komputasi?
4. Bagaimana tingkat keandalan dan konsistensi fungsional sistem ketika diuji menggunakan metode pengujian Black-Box (Equivalence Partitioning dan Boundary Value Analysis) serta diverifikasi terhadap perhitungan manual?

## 1.3 Tujuan Project

Tujuan spesifik yang ingin dicapai dan diverifikasi melalui implementasi sistem HidroFuzzy-pH adalah:

1. Merancang dan memodelkan sistem kendali simulasi kadar pH larutan hidroponik berbasis Logika Fuzzy Mamdani menggunakan dua variabel masukan utama (pH sekarang dan ΔpH yang diturunkan dari pH sebelumnya) serta satu variabel keluaran (koreksi simulasi pada rentang −100 sampai +100).
2. Mengimplementasikan mesin inferensi Mamdani secara modular di dalam berkas src/fuzzy_engine.py dengan validasi masukan yang ketat, proteksi pembagian nol pada defuzzifikasi centroid (N = 1001 titik), dan waktu respon inferensi di bawah 1 detik.
3. Membangun antarmuka aplikasi web interaktif berbasis Streamlit (src/app.py) yang menyajikan simulasi real-time, visualisasi kurva keanggotaan, grafik agregasi dan firing strength, peta keputusan 2D, serta evaluasi batch CSV.
4. Mengevaluasi perilaku sistem secara kuantitatif melalui skrip evaluasi batch (src/evaluasi_data.py) terhadap 22 skenario uji serta menguji kebenaran batas domain dengan 20 kasus uji Black-Box (tests/test_blackbox.py) dan verifikasi perhitungan manual.

## 1.4 Manfaat Project

- **Bagi Pembudidaya / Operator: **Membantu operator atau pembudidaya hidroponik memahami arah dan intensitas tindakan koreksi pH (Netral, Ringan, Sedang, Kuat) secara bertahap sekaligus melihat alasan linguistik aturan yang aktif sebelum melakukan penyesuaian larutan.
- **Bagi Mahasiswa dan Akademisi: **Menyediakan contoh konkret rekayasa sistem inferensi Mamdani yang terpisah antara logika inti dan antarmuka, lengkap dengan analisis matematis segmen centroid, uji sensitivitas, dan pengujian black-box untuk pembelajaran mata kuliah Logika Fuzzy.
- **Bagi Pengembangan Sistem Otomasi: **Menjadi prototipe perangkat lunak simulasi yang siap dikembangkan lebih lanjut ke arah integrasi sensor pH fisik, kalibrasi dosis pompa peristaltik, ataupun penalaan parameter otomatis berbasis data pakar.

## 1.5 Batasan Project

Agar pembahasan terarah dan sesuai dengan hasil implementasi aktual di repositori, project ini dibatasi oleh ketentuan berikut:

- **Sifat Simulasi: **Sistem beroperasi murni sebagai simulasi perangkat lunak berbasis Python dan antarmuka web lokal Streamlit; tidak terhubung langsung ke sensor pH fisik, mikrokontroler, maupun pompa peristaltik.
- **Makna Output: **Nilai luaran koreksi berada pada skala relatif −100 hingga +100 (satuan simulasi) dan BUKAN takaran volume bahan kimia (mL/mg pH Up atau pH Down).
- **Cakupan Variabel dan Data: **Variabel masukan dibatasi pada dua pengukuran pH berurutan (pH sekarang dan pH sebelumnya) dalam rentang 0–14 untuk menurunkan ΔpH. Sistem belum memodelkan variabel kimia lain seperti Electrical Conductivity (EC), Total Dissolved Solids (TDS), suhu air, volume tandon, dan kapasitas penyangga larutan.
- **Target Tanaman: **Rentang target pH 5,8–6,2 merupakan asumsi desain simetris untuk sayuran daun hidroponik. Jenis tanaman dengan target asimetris memerlukan penyesuaian parameter fungsi keanggotaan.
- **Penyimpanan Data dan Referensi Uji: **Sistem tidak menggunakan server basis data relasional (RDBMS seperti MySQL/PostgreSQL). Penyimpanan dataset skenario uji dan hasil ekspor menggunakan berkas tabular CSV statis (data/test_cases.csv, hasil/hasil_evaluasi.csv, hasil/hasil_blackbox.csv). Kolom koreksi_referensi pada dataset uji berasal dari pembanding aturan tegas (Boolean), bukan pengukuran pakar lapangan.
- **Metode Inferensi: **Metode inferensi dibatasi pada Fuzzy Mamdani (implikasi MIN, agregasi MAX, defuzzifikasi centroid diskrit 1001 titik) dengan 9 aturan lengkap 3×3.

## 1.6 Gambaran Umum Solusi

Solusi yang dibangun diberi nama HidroFuzzy-pH, sebuah aplikasi simulasi pengendalian kadar pH larutan hidroponik berbasis metode Mamdani. Pengguna memasukkan nilai pH saat ini dan pH pengukuran sebelumnya melalui slider atau input teks pada sidebar Streamlit (koma desimal maupun titik diterima, sedangkan nilai di luar 0–14 atau teks non-numerik ditolak secara aman). Sistem kemudian menghitung ΔpH secara otomatis, melakukan fuzzifikasi ke himpunan trapesium dan segitiga, mengevaluasi 9 aturan Mamdani dengan implikasi MIN serta agregasi MAX, lalu menghasilkan nilai koreksi crisp melalui defuzzifikasi centroid beresolusi 1001 titik. Hasilnya disajikan bersama label rekomendasi, tingkat urgensi berwarna, klasifikasi kondisi air (asam/netral/basa, status target, tren), tabel aktivasi aturan, serta lima jenis visualisasi grafik. Arsitektur proyek memisahkan mesin inferensi (src/fuzzy_engine.py) dari GUI (src/app.py), memungkinkan pengujian otomatis terhadap 22 skenario dataset evaluasi dan 20 kasus uji black-box.


---


# BAB II. LANDASAN TEORI


## 2.1 Logika Fuzzy

Logika fuzzy pertama kali diperkenalkan oleh Lotfi A. Zadeh pada tahun 1965 melalui teori himpunan kabur (fuzzy sets) sebagai perluasan dari himpunan tegas klasik (Zadeh, 1965). Pada himpunan klasik, keanggotaan suatu elemen x terhadap himpunan A hanya bersifat biner: 1 jika x menjadi anggota penuh dan 0 jika bukan. Sebaliknya, himpunan fuzzy mengizinkan derajat keanggotaan bertingkat pada selang kontinu [0, 1] melalui fungsi keanggotaan μ_A(x) (Klir & Yuan, 1995). Zimmermann (2001) menekankan bahwa kekuatan logika fuzzy terletak pada kemampuannya merepresentasikan penalaran kualitatif dan ketidakpastian linguistik secara matematis tanpa memaksakan batas diskret yang kaku.

Dalam konteks teknik kendali dan sistem pendukung keputusan, pendekatan fuzzy telah terbukti efektif menangani proses biologis dan kimiawi yang bersifat non-linear, seperti pengaturan pH dan kepekatan nutrisi hidroponik (Cox, 1998; Kusumadewi & Purnomo, 2004). Berbagai penelitian mutakhir menunjukkan keberhasilan logika fuzzy dalam otomatisasi hidroponik, baik pada sistem Deep Flow Technique maupun Nutrient Film Technique, karena kontroler fuzzy mampu meredam fluktuasi mendadak dibandingkan logika on-off konvensional (Al Tahtawi & Kurniawan, 2020; Chen et al., 2022; Nasution et al., 2023; Putra et al., 2024; Sitanayah et al., 2025).


## 2.2 Himpunan Fuzzy dan Fungsi Keanggotaan

Suatu sistem fuzzy dibangun di atas himpunan semesta pembicaraan (universe of discourse), yaitu keseluruhan rentang nilai numerik yang sah untuk sebuah variabel (Ross, 2010). Pada semesta pembicaraan tersebut didefinisikan beberapa himpunan fuzzy dengan label linguistik yang bermakna bagi operator manusia, seperti 'Rendah', 'Sesuai', dan 'Tinggi'. Setiap nilai numerik x dalam semesta dipetakan ke derajat keanggotaan μ(x) ∈ [0, 1] menggunakan kurva fungsi keanggotaan. Pemilihan bentuk kurva—seperti linear, segitiga, trapesium, atau Gaussian—memengaruhi kehalusan respons dan beban komputasi sistem inferensi (Harliana & Rahim, 2017).

Pada perancangan sistem kendali proses industri maupun pertanian presisi, fungsi keanggotaan trapesium (termasuk kasus khusus segitiga serta bahu kiri dan kanan) sering dipilih karena parameter geometrisnya (a, b, c, d) mudah ditafsirkan dan efisien secara komputasi (Ross, 2010; Harliana & Rahim, 2017). Secara formal, fungsi keanggotaan trapesium dengan syarat a ≤ b ≤ c ≤ d dirumuskan pada Persamaan (2.1):


> μ(x; a, b, c, d) = 0  (x ≤ a atau x ≥ d) | (x − a)/(b − a)  (a < x < b) | 1  (b ≤ x ≤ c) | (d − x)/(d − c)  (c < x < d)  (2.1)

Bila b = c, kurva trapesium tereduksi menjadi kurva segitiga; bila a = b, kurva membentuk bahu kiri yang bernilai 1 hingga titik c; dan bila c = d, kurva membentuk bahu kanan yang bernilai 1 sejak titik b hingga ujung atas semesta. Zona datar atau plateau [b, c] pada trapesium sangat berguna untuk mendefinisikan rentang target pH ideal yang stabil tanpa memicu koreksi berlebih (Kusumadewi & Purnomo, 2004).


## 2.3 Sistem Inferensi Fuzzy

Sistem Inferensi Fuzzy (Fuzzy Inference System / FIS) merupakan kerangka komputasi yang memetakan vektor masukan ke keluaran berbasis teori himpunan fuzzy, aturan IF–THEN, dan penalaran logika (Ross, 2010). Dalam literatur dikenal tiga arsitektur inferensi utama: metode Mamdani, Takagi–Sugeno–Kang (TSK/Sugeno), dan Tsukamoto. Metode Mamdani yang diperkenalkan oleh Mamdani dan Assilian (1975) menggunakan himpunan fuzzy pada bagian antiseden maupun konsekuen aturan, sehingga luaran tiap aturan tetap berbentuk himpunan linguistik yang memerlukan proses defuzzifikasi area.

Sebaliknya, metode Sugeno menggunakan fungsi konstan atau persamaan polinomial linear pada bagian konsekuen dan menghitung keluaran akhir melalui rata-rata terbobot (weighted average), sehingga unggul dalam efisiensi komputasi dan pemodelan matematis berbasis data (Takagi & Sugeno, 1985; Pakzad & Pakzad, 2018; Alimussadad et al., 2025). Sementara itu, metode Tsukamoto mewajibkan konsekuen aturan berbentuk himpunan fuzzy monoton agar setiap aturan menghasilkan nilai crisp tunggal sebelum dirata-ratakan (Irfan et al., 2018). Dalam studi implementasi hidroponik, baik Mamdani (Agustian et al., 2022; Hamdani, 2022) maupun pendekatan multi-tahap (Atmaja & Surantha, 2022; Waluyo et al., 2023) banyak diterapkan sesuai tujuan sistem.

Project HidroFuzzy-pH memilih metode Mamdani atas empat pertimbangan akademis dan praktis: (1) aturan linguistik berbasis himpunan output lebih intuitif dan mudah divalidasi oleh pakar agronomi tanpa menyusun persamaan regresi konsekuen; (2) kurva agregasi memungkinkan operator menelusuri secara visual bagaimana tiap aturan berkontribusi terhadap keputusan akhir; (3) defuzzifikasi centroid pada himpunan trapesium menghasilkan transisi nilai koreksi yang halus di zona perbatasan; serta (4) penelitian terkait pengendalian pH hidroponik mengonfirmasi kecocokan Mamdani untuk kendali berbasis aturan operator (Al Tahtawi & Kurniawan, 2020; Suryatini et al., 2021; Agustian et al., 2022).


## 2.4 Tahapan Inferensi

Pada Sistem Inferensi Fuzzy Mamdani, pemetaan dari nilai masukan crisp hingga keluaran crisp berlangsung melalui empat tahapan berurutan (Klir & Yuan, 1995; Ross, 2010):

- **1. Fuzzifikasi: **Mengubah nilai numerik tegas input (x₁, x₂) menjadi derajat keanggotaan μ pada masing-masing himpunan fuzzy masukan menggunakan Persamaan (2.1).
- **2. Evaluasi Aturan dan Implikasi (MIN): **Menentukan kekuatan aktivasi (firing strength, α_k) setiap aturan ke-k yang dihubungkan operator logika AND menggunakan fungsi t-norm minimum (MIN), yakni α_k = min(μ_A_k(x₁), μ_B_k(x₂)). Nilai α_k kemudian memotong (clipping) kurva konsekuen C_k menggunakan operator implikasi MIN: μ_C'k(z) = min(α_k, μ_C_k(z)).
- **3. Agregasi (MAX): **Menggabungkan seluruh himpunan output terpotong dari aturan yang aktif menjadi satu himpunan fuzzy gabungan μ_agg(z) memakai operator s-norm maksimum (MAX): μ_agg(z) = max_k μ_C'k(z).
- **4. Defuzzifikasi (Centroid): **Mengonversi kurva agregasi μ_agg(z) menjadi satu nilai skalar tegas z* menggunakan metode Centroid (Center of Gravity / COG). Van Leekwijck dan Kerre (1999) mengklasifikasikan centroid sebagai metode defuzzifikasi paling konsisten dalam mempertahankan kontinuitas dan sensitivitas terhadap seluruh area aturan aktif. Secara diskrit pada N titik sampel, centroid dihitung dengan Persamaan (2.2):

> z* = [ ∑_{i=1}^{N} (z_i · μ_agg(z_i)) ] / [ ∑_{i=1}^{N} μ_agg(z_i) ]  (2.2)


## 2.5 Teknologi yang Digunakan

Pengembangan perangkat lunak HidroFuzzy-pH memanfaatkan ekosistem bahasa pemrograman Python 3.13 karena keterbacaan sintaks dan dukungannya terhadap komputasi ilmiah. Operasi larik fungsi keanggotaan, pemotongan kurva implikasi, agregasi, dan penjumlahan centroid dijalankan dengan pustaka NumPy yang menyediakan vektorisasi array berkinerja tinggi (Harris et al., 2020). Untuk manajemen dataset uji, pembersihan data tabular, dan perhitungan metrik evaluasi MAE serta RMSE digunakan pustaka Pandas, sedangkan pembuatan visualisasi kurva fungsi keanggotaan, grafik agregasi, peta keputusan 2D, dan permukaan keputusan 3D ditangani oleh Matplotlib.

Antarmuka aplikasi web dibangun menggunakan framework Streamlit yang menganut siklus eksekusi reaktif dari atas ke bawah serta menyediakan mekanisme caching (@st.cache_data) untuk komputasi permukaan keputusan yang berat. Aplikasi ini tidak menggunakan sistem manajemen basis data (DBMS) eksternal; seluruh data masukan batch maupun hasil ekspor pengujian disimpan dalam format berkas teks terstruktur CSV (Comma-Separated Values). Pengelolaan versi kode sumber dilakukan dengan Git dan dihosting pada GitHub.


---


# BAB III. ANALISIS DAN PERANCANGAN SISTEM


## 3.1 Analisis Permasalahan dan Kebutuhan

Pada budidaya sayuran daun hidroponik (seperti selada atau sawi), larutan nutrisi ideal dipertahankan pada pH 5,8–6,2 (Resh, 2012; Jones, 2005). Dalam pengoperasian saat ini tanpa sistem pendukung keputusan berbasis fuzzy, operator harus menafsirkan selisih pengukuran pH secara manual atau mengandalkan aturan batas tegas yang kaku. Apabila hanya melihat nilai pH sesaat tanpa memperhitungkan arah perubahan (ΔpH), operator berisiko memberikan koreksi berlebihan saat larutan sebenarnya sudah bergerak mendekati target. Sebaliknya, aturan tegas memicu perubahan tindakan drastis pada perbatasan 5,8 dan 6,2.

Kebutuhan fungsional dan non-fungsional sistem yang dirumuskan untuk mengatasi masalah tersebut adalah:

- **Kebutuhan Fungsional — Validasi & Masukan: **Menerima dua masukan numerik (pH sekarang dan pH sebelumnya) melalui slider maupun input teks, mendukung tanda koma desimal Indonesia (contoh '6,2'), serta menolak nilai di luar [0, 14], teks non-angka, NaN, tak hingga, maupun input kosong.
- **Kebutuhan Fungsional — Pemrosesan & Klasifikasi: **Menghitung selisih ΔpH = pH sekarang − pH sebelumnya secara otomatis, menampilkan klasifikasi status kimia (ASAM/NETRAL/BASA), status terhadap target, serta tren pH.
- **Kebutuhan Fungsional — Inferensi & Visualisasi: **Menjalankan inferensi Mamdani 9 aturan untuk menghasilkan nilai koreksi crisp (−100 s.d. +100), label keputusan bertingkat, saran tindakan simulasi, serta visualisasi kurva keanggotaan, agregasi, firing strength, dan peta keputusan.
- **Kebutuhan Fungsional — Evaluasi Batch: **Menjalankan evaluasi batch dari berkas CSV (bawaan data/test_cases.csv atau unggahan pengguna) untuk menghitung MAE, RMSE, dan mengunduh hasil evaluasi CSV.
- **Kebutuhan Non-Fungsional: **Waktu eksekusi inferensi di bawah 1 detik per kasus; pemisahan modul logika murni dari antarmuka web agar dapat diuji secara otomatis tanpa server; serta antarmuka yang informatif namun tetap menyertakan peringatan keselamatan bahwa luaran bersifat simulasi.

## 3.2 Variabel Fuzzy

Sistem mengidentifikasi dua variabel masukan fuzzy (yaitu ph_sekarang dan delta_ph yang diturunkan langsung dari ph_sekarang − ph_sebelumnya) serta satu variabel keluaran fuzzy (koreksi). Pengukuran ph_sebelumnya berada pada semesta pH 0–14 dan berfungsi sebagai masukan historis pembentuk delta_ph.


**Tabel 3.1 Identifikasi Variabel Fuzzy Input dan Output**

| No. | Variabel | Jenis | Semesta Pembicaraan | Satuan/Keterangan |
| --- | --- | --- | --- | --- |
| 1 | ph_sekarang (Variabel Input 1) | Input | 0 – 14 | Skala pH larutan terbaru (target asumsi 5,8–6,2) |
| 2 | delta_ph = ph_sekarang − ph_sebelumnya (Variabel Input 2) | Input | −14 s.d. +14 | Selisih / laju perubahan antar-pengukuran (satuan ΔpH) |
| 3 | koreksi (Variabel Output) | Output | −100 s.d. +100 | Perintah koreksi simulasi (+ naikkan, − turunkan; BUKAN dosis kimia) |


## 3.3 Himpunan Fuzzy dan Fungsi Keanggotaan

Seluruh variabel menggunakan fungsi keanggotaan trapesium (termasuk kasus khusus segitiga di mana b = c, bahu kiri a = b, dan bahu kanan c = d) agar himpunan saling beririsan membentuk partisi satuan (jumlah derajat keanggotaan bernilai 1 untuk setiap titik pada semesta) dan memiliki zona datar pada target optimal.


**Tabel 3.2 Himpunan Fuzzy, Bentuk Fungsi, Parameter, dan Rentang**

| Variabel | Himpunan | Bentuk Fungsi | Parameter (a; b; c; d) | Rentang |
| --- | --- | --- | --- | --- |
| ph_sekarang | Rendah | Trapesium (Bahu Kiri) | (0,0; 0,0; 5,3; 5,8) | 0,0 – 5,8 |
| ph_sekarang | Sesuai | Trapesium | (5,3; 5,8; 6,2; 6,7) | 5,3 – 6,7 |
| ph_sekarang | Tinggi | Trapesium (Bahu Kanan) | (6,2; 6,7; 14,0; 14,0) | 6,2 – 14,0 |
| delta_ph | Turun | Trapesium (Bahu Kiri) | (−14,0; −14,0; −0,3; 0,0) | −14,0 – 0,0 |
| delta_ph | Stabil | Segitiga (b = c) | (−0,3; 0,0; 0,0; 0,3) | −0,3 – +0,3 |
| delta_ph | Naik | Trapesium (Bahu Kanan) | (0,0; 0,3; 14,0; 14,0) | 0,0 – +14,0 |
| koreksi | Turunkan Kuat | Trapesium (Bahu Kiri) | (−100; −100; −90; −60) | −100 – −60 |
| koreksi | Turunkan Sedang | Segitiga (b = c) | (−90; −60; −60; −30) | −90 – −30 |
| koreksi | Turunkan Ringan | Segitiga (b = c) | (−60; −30; −30; 0) | −60 – 0 |
| koreksi | Netral | Segitiga (b = c) | (−30; 0; 0; 30) | −30 – +30 |
| koreksi | Naikkan Ringan | Segitiga (b = c) | (0; 30; 30; 60) | 0 – +60 |
| koreksi | Naikkan Sedang | Segitiga (b = c) | (30; 60; 60; 90) | +30 – +90 |
| koreksi | Naikkan Kuat | Trapesium (Bahu Kanan) | (60; 90; 100; 100) | +60 – +100 |


### Persamaan Fungsi Keanggotaan dan Perhitungan Manual Penentuan Persamaan

Persamaan garis linear pada sisi miring fungsi keanggotaan diturunkan secara analitik menggunakan rumus persamaan garis melalui dua titik (x₁, μ₁) dan (x₂, μ₂), yaitu μ(x) = μ₁ + [(μ₂ − μ₁)/(x₂ − x₁)] · (x − x₁). Sebagai contoh penurunan manual pada zona transisi Rendah–Sesuai variabel ph_sekarang:

- **Penurunan Persamaan Garis Himpunan Rendah: **Untuk kurva turun himpunan 'Rendah' pada interval c = 5,3 (μ = 1) menuju d = 5,8 (μ = 0): kemiringan m = (0 − 1)/(5,8 − 5,3) = −1/0,5 = −2, sehingga μ_Rendah(x) = 1 − 2(x − 5,3) = (5,8 − x) / 0,5 untuk 5,3 < x < 5,8.
- **Penurunan Persamaan Garis Himpunan Sesuai: **Untuk kurva naik himpunan 'Sesuai' pada interval a = 5,3 (μ = 0) menuju b = 5,8 (μ = 1): kemiringan m = (1 − 0)/(5,8 − 5,3) = +1/0,5 = +2, sehingga μ_Sesuai(x) = (x − 5,3) / 0,5 untuk 5,3 < x < 5,8.
Dengan metode yang sama, persamaan lengkap fungsi keanggotaan kedua variabel input adalah sebagai berikut:


> μ_Rendah(pH) = 1 (0 ≤ pH ≤ 5,3) | (5,8 − pH)/0,5 (5,3 < pH < 5,8) | 0 (pH ≥ 5,8)
μ_Sesuai(pH) = 0 (pH ≤ 5,3 atau ≥ 6,7) | (pH − 5,3)/0,5 (5,3 < pH < 5,8) | 1 (5,8 ≤ pH ≤ 6,2) | (6,7 − pH)/0,5 (6,2 < pH < 6,7)
μ_Tinggi(pH) = 0 (pH ≤ 6,2) | (pH − 6,2)/0,5 (6,2 < pH < 6,7) | 1 (6,7 ≤ pH ≤ 14,0)  (3.1)


> μ_Turun(ΔpH) = 1 (ΔpH ≤ −0,3) | (−ΔpH)/0,3 (−0,3 < ΔpH < 0) | 0 (ΔpH ≥ 0)
μ_Stabil(ΔpH) = 0 (|ΔpH| ≥ 0,3) | (ΔpH + 0,3)/0,3 (−0,3 < ΔpH ≤ 0) | (0,3 − ΔpH)/0,3 (0 < ΔpH < 0,3)
μ_Naik(ΔpH) = 0 (ΔpH ≤ 0) | ΔpH/0,3 (0 < ΔpH < 0,3) | 1 (ΔpH ≥ 0,3)  (3.2)

Untuk keperluan pelaporan status air secara crisp (di luar komputasi inferensi), sistem juga menyediakan klasifikasi status kimia (pH < 7 ASAM, = 7 NETRAL, > 7 BASA), status terhadap target (< 5,8 TERLALU RENDAH, 5,8–6,2 SESUAI TARGET, > 6,2 TERLALU TINGGI), serta tren (ΔpH < −0,10 MENURUN, |ΔpH| ≤ 0,10 STABIL, > +0,10 MENINGKAT).


![Gambar 3.1 Kurva Fungsi Keanggotaan Variabel Input pH Sekarang (0–14)](../hasil/mf_ph_sekarang.png)
*Gambar 3.1 Kurva Fungsi Keanggotaan Variabel Input pH Sekarang (0–14)*


![Gambar 3.2 Kurva Fungsi Keanggotaan Variabel Input ΔpH (Sumbu Diperbesar ±1,5; Semesta Tetap ±14)](../hasil/mf_delta_ph.png)
*Gambar 3.2 Kurva Fungsi Keanggotaan Variabel Input ΔpH (Sumbu Diperbesar ±1,5; Semesta Tetap ±14)*


![Gambar 3.3 Kurva Fungsi Keanggotaan Variabel Output Koreksi Simulasi (−100 s.d. +100)](../hasil/mf_koreksi.png)
*Gambar 3.3 Kurva Fungsi Keanggotaan Variabel Output Koreksi Simulasi (−100 s.d. +100)*


## 3.4 Basis Aturan (Rule Base)

Dengan 3 label pada ph_sekarang dan 3 label pada delta_ph, dibentuk basis aturan penuh berukuran 3 × 3 = 9 aturan (R1–R9). Matriks aturan dirancang simetris terhadap titik tengah: aturan yang berada di kuadran berlawanan (Rendah↔Tinggi dan Turun↔Naik) memiliki besaran koreksi identik dengan tanda berlawanan.


**Tabel 3.3 Matriks Basis Aturan 3 × 3 (R1–R9)**

| pH \ ΔpH | Turun | Stabil | Naik |
| --- | --- | --- | --- |
| Rendah | R1: Naikkan Kuat | R2: Naikkan Sedang | R3: Naikkan Ringan |
| Sesuai | R4: Naikkan Ringan | R5: Netral | R6: Turunkan Ringan |
| Tinggi | R7: Turunkan Ringan | R8: Turunkan Sedang | R9: Turunkan Kuat |


**Tabel 3.4 Daftar Lengkap Aturan IF–THEN dan Alasan Agronomis**

| Kode | Aturan IF–THEN | Dasar/Alasan |
| --- | --- | --- |
| R1 | IF pH IS Rendah AND ΔpH IS Turun THEN koreksi IS Naikkan Kuat | pH terlalu asam dan terus menjauhi target ke bawah; butuh dorongan naik maksimum. |
| R2 | IF pH IS Rendah AND ΔpH IS Stabil THEN koreksi IS Naikkan Sedang | pH terlalu asam namun tidak lagi turun; perlu koreksi naik terukur. |
| R3 | IF pH IS Rendah AND ΔpH IS Naik THEN koreksi IS Naikkan Ringan | pH masih asam tetapi tren sudah bergerak naik menuju target; cegah overshoot. |
| R4 | IF pH IS Sesuai AND ΔpH IS Turun THEN koreksi IS Naikkan Ringan | pH masih ideal tetapi berisiko turun melewati batas bawah; koreksi preventif ringan. |
| R5 | IF pH IS Sesuai AND ΔpH IS Stabil THEN koreksi IS Netral | Kondisi optimal dan stabil; pertahankan tanpa koreksi. |
| R6 | IF pH IS Sesuai AND ΔpH IS Naik THEN koreksi IS Turunkan Ringan | pH masih ideal tetapi cenderung naik mendekati batas atas; tahan secara ringan. |
| R7 | IF pH IS Tinggi AND ΔpH IS Turun THEN koreksi IS Turunkan Ringan | pH terlalu basa namun sudah bergerak turun menuju target; cegah undershoot. |
| R8 | IF pH IS Tinggi AND ΔpH IS Stabil THEN koreksi IS Turunkan Sedang | pH terlalu basa dan tertahan statis di luar target; butuh koreksi turun sedang. |
| R9 | IF pH IS Tinggi AND ΔpH IS Naik THEN koreksi IS Turunkan Kuat | pH terlalu basa dan terus menjauhi target ke atas; butuh dorongan turun maksimum. |


## 3.5 Metode Inferensi dan Defuzzifikasi

Seluruh aturan R1–R9 dievaluasi menggunakan operator konjungsi AND (t-norm MIN): α_k = min(μ_ph(x), μ_dph(Δ)). Implikasi dilakukan memakai metode Mamdani MIN, yaitu memotong fungsi keanggotaan konsekuen setinggi α_k pada semesta output X_OUT yang didiskretisasi sebanyak N = 1001 titik dari −100,0 hingga +100,0 (langkah Δz = 0,2). Selanjutnya, hasil pemotongan seluruh aturan aktif digabungkan memakai operator agregasi MAX (s-norm maksimum) sehingga terbentuk kurva agregat μ_agg(z).

Proses defuzzifikasi dilakukan menggunakan metode Centroid diskrit sesuai Persamaan (2.2). Untuk menjaga keandalan numerik, fungsi centroid dilengkapi penjaga luas nol (EPS_LUAS = 10⁻⁹): apabila total luas agregat berada di bawah ambang tersebut, sistem mengembalikan status 'luas_nol' dan menetapkan koreksi aman = 0,0 tanpa membagi dengan nol. Nilai koreksi crisp z* kemudian dibulatkan dua desimal dan dipetakan ke label keputusan berdasarkan titik tengah antar puncak himpunan output (ambang |z*| < 15 = Netral; 15 ≤ |z*| < 45 = Ringan; 45 ≤ |z*| < 75 = Sedang; |z*| ≥ 75 = Kuat).


## 3.6 Rancangan Alur Sistem

Alur eksekusi sistem dimulai dari penerimaan nilai crisp (pH sekarang dan pH sebelumnya), dilanjutkan validasi ketat terhadap tipe bilangan dan batas semesta 0–14, perhitungan ΔpH, fuzzifikasi, evaluasi 9 aturan dan implikasi MIN, agregasi MAX, pengecekan luas agregasi sebelum defuzzifikasi centroid, hingga penyajian label keputusan dan visualisasi pada antarmuka. Alur sistem tersebut ditunjukkan pada Gambar 3.4.


![Gambar 3.4 Flowchart Alur Sistem HidroFuzzy-pH (Mamdani)](img/flowchart_sistem.png)
*Gambar 3.4 Flowchart Alur Sistem HidroFuzzy-pH (Mamdani)*


## 3.7 Rancangan Aplikasi

Aplikasi dirancang berbasis web reaktif menggunakan Streamlit dengan tata letak lebar (layout='wide'). Halaman utama terbagi menjadi panel sidebar kiri untuk pengaturan mode masukan (Slider atau Ketik Manual beserta validasi real-time) dan area konten utama yang terorganisasi dalam tiga tab: (1) Tab Simulasi yang memuat kartu hasil rekomendasi berwarna, metrik koreksi, progress bar intensitas 0–100, kartu kondisi air, tabel derajat keanggotaan serta kekuatan aktivasi aturan, dan lima grafik analitik; (2) Tab Evaluasi Dataset yang mendukung pemuatan data bawaan maupun unggahan CSV pengguna untuk menghitung MAE, RMSE, waktu inferensi, serta mengunduh hasil CSV; dan (3) Tab Tentang yang menjelaskan variabel, tabel interpretasi keputusan, dan batasan keselamatan sistem.

Dari sisi pengelolaan data, aplikasi ini tidak mengintegrasikan basis data relasional (MySQL/PostgreSQL). Seluruh data pengujian tersimpan pada berkas datar data/test_cases.csv (kolom: id, skenario, ph_sekarang, ph_sebelumnya, koreksi_referensi). Selain implementasi Streamlit aktif pada src/app.py, di dalam direktori docs/ terdapat dokumen rancangan UI/UX konseptual (Rancangan_UIUX_FuzzyHydro.pdf) sebagai referensi pengembangan antarmuka lanjutan di masa mendatang.


---


# BAB IV. IMPLEMENTASI SISTEM


## 4.1 Lingkungan Implementasi

Pengembangan dan verifikasi sistem HidroFuzzy-pH dijalankan pada lingkungan perangkat lunak aktual dengan spesifikasi pada Tabel 4.1.


**Tabel 4.1 Lingkungan Implementasi Perangkat Lunak dan Pustaka**

| Komponen | Teknologi/Versi | Keterangan |
| --- | --- | --- |
| Sistem Operasi | Windows 11 (Windows-11-10.0.26300-SP0) | Lingkungan lokal eksekusi skrip evaluasi, uji black-box, dan Streamlit |
| Bahasa Pemrograman | Python 3.13.1 | Bahasa utama pengimplementasian mesin fuzzy, evaluasi, dan pengujian |
| Database / Penyimpanan | Tidak memakai RDBMS (Berkas CSV statis) | Data uji dan hasil ekspor disimpan pada format CSV (data/test_cases.csv) |
| Library Komputasi | NumPy 2.2.3 | Operasi larik fungsi keanggotaan, clipping MIN, agregasi MAX, dan centroid |
| Library Pengolahan Data | Pandas 2.3.3 | Pembacaan CSV, preprocessing baris tidak valid, dan ringkasan metrik |
| Library Visualisasi | Matplotlib 3.10.1 | Pembuatan grafik MF, kurva agregasi, firing strength, dan kontur 2D/3D |
| Framework Antarmuka | Streamlit 1.57.0 | Server antarmuka web interaktif lokal (requirements.txt >= 1.30.0) |
| Perangkat Pengembangan | VS Code / Antigravity IDE, Git & GitHub | Penyuntingan kode modular dan manajemen repositori versi |


## 4.2 Struktur Program

Kode sumber diorganisasi secara modular pada direktori Asesmen3_240306045_Izzul_Faraby/ sehingga mesin logika (fuzzy_engine.py) dapat diimpor secara independen oleh aplikasi web (app.py), evaluasi batch (evaluasi_data.py), pembuat grafik (visualisasi.py), maupun uji otomatis (test_blackbox.py).

Struktur Direktori Proyek Asesmen3_240306045_Izzul_Faraby


```python
Asesmen3_240306045_Izzul_Faraby/
├── assets/PETUNJUK_SCREENSHOT.txt    # Panduan pengambilan screenshot Streamlit
├── data/test_cases.csv               # Dataset uji 22 skenario dan referensi tegas
├── demo/                             # Naskah & penanda tautan video demo
├── hasil/                            # Grafik PNG, hasil_evaluasi.csv, hasil_blackbox.md
├── laporan/                          # Laporan teknis akhir & grafik tambahan
├── src/
│   ├── fuzzy_engine.py               # Mesin Mamdani murni (NumPy)
│   ├── visualisasi.py                # Fungsi pembuat Figure Matplotlib
│   ├── evaluasi_data.py              # Preprocessing CSV, batch testing, MAE & RMSE
│   ├── buat_dataset.py               # Pembangun ulang data/test_cases.csv
│   └── app.py                        # Aplikasi antarmuka web Streamlit
├── tests/test_blackbox.py            # 20 kasus uji black-box (EP dan BVA)
└── requirements.txt                  # Spesifikasi dependensi Python
```


**Tabel 4.2 Struktur Berkas dan Peran Modul Program**

| Berkas / Modul | Fungsi Utama |
| --- | --- |
| src/fuzzy_engine.py | Validasi input 0–14, hitung ΔpH, trapmf(), fuzzifikasi(), inferensi_inti(), defuzzifikasi_centroid(), interpretasi_keputusan(), hitung_koreksi_ph(), dan pembanding koreksi_aturan_tegas(). |
| src/visualisasi.py | Menghasilkan Figure Matplotlib untuk fungsi keanggotaan, kurva agregasi & centroid, bar chart firing strength, peta keputusan 2D, permukaan 3D, aktual vs prediksi, dan analisis sensitivitas. |
| src/evaluasi_data.py | Memuat & membersihkan CSV, mengeksekusi inferensi batch 22 skenario, menghitung MAE, RMSE, bias, kesesuaian arah, serta mengidentifikasi dua error terbesar. |
| src/app.py | Menyediakan antarmuka web Streamlit dengan 3 tab (Simulasi, Evaluasi Dataset, Tentang), caching permukaan keputusan, dan penanganan galat validasi. |
| tests/test_blackbox.py | Mengeksekusi 20 kasus uji black-box (EP dan BVA) secara headless dan menulis laporan ke hasil/hasil_blackbox.md serta hasil_blackbox.csv. |


## 4.3 Implementasi Fuzzifikasi

Tahap fuzzifikasi diawali oleh validasi masukan menggunakan fungsi validasi_ph() yang mengonversi koma desimal menjadi titik, menolak nilai non-numerik, NaN, tak hingga, serta angka di luar rentang 0–14. Selanjutnya, hitung_delta_ph() menghitung ΔpH dengan pembulatan 10 desimal untuk menghilangkan galat floating-point kecil (seperti 5,5 − 5,7 = −0,20000000000000018), dan fungsi trapmf() bersama fuzzifikasi() memetakan kedua input menjadi derajat keanggotaan.

Potongan Kode Implementasi Fuzzifikasi pada src/fuzzy_engine.py (Baris 36–47 & 145–149)


```python
def trapmf(x, a, b, c, d):
    """Trapesium (a,b,c,d). Segitiga: b == c. Bahu kiri: a == b. Bahu kanan: c == d."""
    x = np.atleast_1d(np.asarray(x, dtype=float))
    y = np.zeros_like(x)
    if b > a:
        m = (x > a) & (x < b)
        y[m] = (x[m] - a) / (b - a)
    y[(x >= b) & (x <= c)] = 1.0
    if d > c:
        m = (x > c) & (x < d)
        y[m] = (d - x[m]) / (d - c)
    return y

def fuzzifikasi(ph, delta):
    mu_ph = {k: float(trapmf(ph, *p)[0]) for k, p in PH_SETS.items()}
    mu_dph = {k: float(trapmf(delta, *p)[0]) for k, p in DPH_SETS.items()}
    return mu_ph, mu_dph
```

Contoh hitung fuzzifikasi untuk input pH sekarang = 5,5 dan pH sebelumnya = 5,7 (ΔpH = −0,2): (1) Pada pH = 5,5 yang berada di lereng turun Rendah (5,3–5,8) sekaligus lereng naik Sesuai (5,3–5,8): μ_Rendah(5,5) = (5,8 − 5,5)/0,5 = 0,600; μ_Sesuai(5,5) = (5,5 − 5,3)/0,5 = 0,400; μ_Tinggi(5,5) = 0. (2) Pada ΔpH = −0,2 yang berada pada zona irisan Turun (−0,3 s.d. 0,0) dan Stabil (−0,3 s.d. 0,0): μ_Turun(−0,2) = (0,0 − (−0,2))/0,3 = 2/3 ≈ 0,667; μ_Stabil(−0,2) = (−0,2 − (−0,3))/0,3 = 1/3 ≈ 0,333; μ_Naik(−0,2) = 0.


## 4.4 Implementasi Inferensi

Fungsi inferensi_inti() mengiterasi daftar RULES (R1–R9), menghitung kekuatan aktivasi aturan a = min(mu_ph, mu_dph), memotong kurva OUT_MF dengan np.minimum(a, OUT_MF[lbl_out]) ketika a > 0, dan mengakumulasikannya dengan np.maximum(mu_agg, terpotong).

Potongan Kode Implementasi Evaluasi Aturan, Implikasi MIN, dan Agregasi MAX (src/fuzzy_engine.py Baris 167–177)


```python
    alpha = {}
    mu_agg = np.zeros_like(X_OUT)
    for rid, lbl_ph, lbl_dph, lbl_out in RULES:
        # Tahap 2a: kekuatan aktivasi aturan (MIN)
        a = min(mu_ph[lbl_ph], mu_dph[lbl_dph])
        alpha[rid] = a
        if a > 0.0:
            # Tahap 2b: implikasi MIN (pemotongan himpunan output)
            terpotong = np.minimum(a, OUT_MF[lbl_out])
            # Tahap 3: agregasi MAX
            mu_agg = np.maximum(mu_agg, terpotong)
```

Pada contoh pH = 5,5 dan ΔpH = −0,2, terdapat empat aturan aktif: R1 (Rendah & Turun -> Naikkan Kuat) dengan α₁ = min(0,600; 0,667) = 0,600; R2 (Rendah & Stabil -> Naikkan Sedang) dengan α₂ = min(0,600; 0,333) = 0,333; R4 (Sesuai & Turun -> Naikkan Ringan) dengan α₄ = min(0,400; 0,667) = 0,400; dan R5 (Sesuai & Stabil -> Netral) dengan α₅ = min(0,400; 0,333) = 0,333. Kelima aturan lainnya bernilai α = 0.


## 4.5 Implementasi Defuzzifikasi

Kurva agregasi mu_agg pada N_OUT = 1001 titik (−100 s.d. +100, Δz = 0,2) didefuzzifikasi melalui fungsi defuzzifikasi_centroid(). Nilai crisp kemudian dibulatkan dua angka di belakang koma dan dikonversi oleh interpretasi_keputusan() menjadi label serta rekomendasi.

Potongan Kode Defuzzifikasi Centroid Diskrit (src/fuzzy_engine.py Baris 152–160)


```python
def defuzzifikasi_centroid(z, mu_agg):
    luas = float(np.sum(mu_agg))
    if luas < EPS_LUAS:
        return None, "luas_nol"
    return float(np.sum(z * mu_agg) / luas), "ok"
```

Pada eksekusi contoh pH = 5,5 dan ΔpH = −0,2, jumlah total ordinat diskrit ∑ μ_agg(z_i) = 255,9667 dan jumlah momen berbobot ∑ z_i·μ_agg(z_i) = 11228,0200, sehingga centroid diskrit menghasilkan z* = 11228,0200 / 255,9667 = 43,8652 yang dibulatkan menjadi +43,87. Karena |43,87| < 45,0 dan bernilai positif, sistem menghasilkan keputusan 'Naikkan Ringan'.


## 4.6 Implementasi Antarmuka

Antarmuka aplikasi pada src/app.py terdiri atas: (1) Header judul dan banner peringatan bahwa output merupakan perintah simulasi (−100 s.d. +100); (2) Sidebar Parameter Masukan dengan pilihan radio Slider atau Ketik Manual dan penangkapan ValueError validasi; (3) Tab Simulasi yang menampilkan kartu rekomendasi berkode warna (hijau=Netral, biru=Ringan, kuning=Sedang, merah=Kuat), progress bar besar koreksi, 4 metrik kondisi air, tabel μ serta α aturan, dan 5 grafik Matplotlib; (4) Tab Evaluasi Dataset dengan uploader CSV, metrik MAE/RMSE, scatter plot, dan tombol unduh CSV; serta (5) Tab Tentang yang memuat ringkasan variabel dan batasan keselamatan.

Gambar 4.1 memperlihatkan tampilan antarmuka aplikasi saat dijalankan pada peramban lokal (http://localhost:8501) dengan kondisi masukan bawaan, yaitu pH sekarang 6,00 dan pH sebelumnya 6,00. Pada kondisi tersebut sistem menampilkan rekomendasi Netral dengan koreksi +0,00 satuan simulasi, ΔpH otomatis +0,00, posisi terhadap target SESUAI TARGET, dan tren pH STABIL. Status kimia, posisi terhadap target (asumsi 5,8–6,2), dan tren pH (stabil bila |ΔpH| ≤ 0,1) ditampilkan sebagai klasifikasi pendukung pelaporan, sedangkan keputusan koreksi ditentukan oleh inferensi fuzzy.


![Gambar 4.1 Tangkapan Layar Antarmuka Aplikasi Streamlit pada Kondisi Bawaan (pH 6,00 / 6,00)](../assets/screenshot_aplikasi.png)
*Gambar 4.1 Tangkapan Layar Antarmuka Aplikasi Streamlit pada Kondisi Bawaan (pH 6,00 / 6,00)*


## 4.7 Contoh Eksekusi Sistem

Tabel 4.3 merangkum penelusuran lengkap satu contoh eksekusi sistem dari input crisp hingga interpretasi akhir untuk pH sekarang = 5,5 dan pH sebelumnya = 5,7.


**Tabel 4.3 Tahapan Eksekusi Lengkap untuk Input pH = 5,5 dan pH Sebelumnya = 5,7**

| Tahap | Hasil Eksekusi Aktual (src/fuzzy_engine.py) |
| --- | --- |
| Input crisp | pH sekarang = 5,5; pH sebelumnya = 5,7 -> ΔpH otomatis = −0,20 |
| Hasil fuzzifikasi | μ_ph: Rendah = 0,600; Sesuai = 0,400; Tinggi = 0,000 | μ_dph: Turun = 0,667; Stabil = 0,333; Naik = 0,000 |
| Aturan aktif | R1 (α = 0,600 -> Naikkan Kuat), R2 (α = 0,333 -> Naikkan Sedang), R4 (α = 0,400 -> Naikkan Ringan), R5 (α = 0,333 -> Netral) |
| Hasil agregasi | Kurva gabungan MAX dari empat himpunan output terpotong pada rentang z ∈ [−30, +100] (Gambar 4.2) |
| Hasil defuzzifikasi | z* = +43,87 (satuan simulasi) melalui Centroid 1001 titik (status_defuzz = 'ok') |
| Interpretasi | Label: 'Naikkan Ringan' (tingkat = 1) | Status Kimia: ASAM | Target: TERLALU RENDAH | Tren: MENURUN. Saran: Koreksi ringan untuk naikkan pH; ukur ulang setelah beberapa saat. |


![Gambar 4.2 Kurva Agregasi MAX dan Titik Centroid untuk Kasus pH 5,5 / ΔpH −0,20 (z* = 43,87)](../hasil/agregasi_5.50_5.70.png)
*Gambar 4.2 Kurva Agregasi MAX dan Titik Centroid untuk Kasus pH 5,5 / ΔpH −0,20 (z* = 43,87)*


![Gambar 4.3 Tingkat Aktivasi Aturan (Firing Strength) untuk Kasus pH 5,5 / ΔpH −0,20](../hasil/firing_5.50_5.70.png)
*Gambar 4.3 Tingkat Aktivasi Aturan (Firing Strength) untuk Kasus pH 5,5 / ΔpH −0,20*


---


# BAB V. PENGUJIAN DAN EVALUASI


## 5.1 Skenario Pengujian

Pengujian dan evaluasi sistem dijalankan melalui dua skema komplementer terhadap modul logika murni:

- **1. Evaluasi Batch Dataset (22 Skenario): **Mengevaluasi 22 skenario pengujian pada data/test_cases.csv melalui skrip python src/evaluasi_data.py. Skenario mencakup seluruh sembilan aturan (R1–R9), batas domain (0,0 dan 14,0), batas target (5,8 dan 6,2), zona transisi, dan ambang tren (±0,10). Keluaran prediksi fuzzy dibandingkan dengan kolom koreksi_referensi yang berasal dari pembanding aturan tegas (Boolean) pada matriks 9 aturan yang sama (puncak ±90, ±60, ±30, 0).
- **2. Pengujian Black-Box (20 Kasus Uji): **Menjalankan 20 kasus uji otomatis pada skrip python tests/test_blackbox.py memakai teknik Equivalence Partitioning (partisi kondisi asam, netral, basa, tren naik/stabil/turun, tanda koma desimal) dan Boundary Value Analysis (batas semesta 0,0 / 14,0, input invalid −0,1 / 14,1 / teks / NaN / kosong, batas target 5,79 / 5,80 / 6,21, ambang stabilitas −0,10, simetri, dan uji waktu respons < 1 detik).

## 5.2 Hasil Pengujian

Seluruh 22 skenario evaluasi batch dari hasil/hasil_evaluasi.csv (berdasarkan eksekusi nyata python src/evaluasi_data.py) disajikan pada Tabel 5.1, diikuti ringkasan metrik pada Tabel 5.2.


**Tabel 5.1 Hasil Evaluasi Batch Terhadap 22 Skenario Dataset Uji (hasil/hasil_evaluasi.csv)**

| ID | Input 1 (pH) | Input 2 (Prev) | ΔpH | Ref | Output Fuzzy | Aturan Aktif | Err Abs & Skenario |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 4.8 | 5.1 | -0.30 | +90 | +86.06 | R1 | 3.94 (Rendah dan terus menurun) |
| 2 | 4.8 | 4.5 | +0.30 | +30 | +30.00 | R3 | 0.00 (Rendah tetapi meningkat) |
| 3 | 6.0 | 6.0 | +0.00 | +0 | +0.00 | R5 | 0.00 (Sesuai target dan stabil) |
| 4 | 7.5 | 7.2 | +0.30 | -90 | -86.06 | R9 | 3.94 (Tinggi dan terus meningkat) |
| 5 | 7.5 | 7.8 | -0.30 | -30 | -30.00 | R7 | 0.00 (Tinggi tetapi menurun) |
| 6 | 5.5 | 5.7 | -0.20 | +90 | +43.87 | R1+R2+R4+R5 | 46.13 (Transisi rendah-sesuai (contoh manual)) |
| 7 | 5.8 | 5.8 | +0.00 | +0 | +0.00 | R5 | 0.00 (Batas bawah target) |
| 8 | 6.2 | 6.2 | +0.00 | +0 | +0.00 | R5 | 0.00 (Batas atas target) |
| 9 | 7.0 | 7.0 | +0.00 | -60 | -60.00 | R8 | 0.00 (pH netral 7,0 stabil) |
| 10 | 0.0 | 0.0 | +0.00 | +60 | +60.00 | R2 | 0.00 (Batas bawah semesta) |
| 11 | 14.0 | 14.0 | +0.00 | -60 | -60.00 | R8 | 0.00 (Batas atas semesta) |
| 12 | 5.0 | 5.0 | +0.00 | +60 | +60.00 | R2 | 0.00 (Rendah dan stabil) |
| 13 | 6.0 | 5.7 | +0.30 | -30 | -30.00 | R6 | 0.00 (Sesuai target tetapi naik) |
| 14 | 6.0 | 6.3 | -0.30 | +30 | +30.00 | R4 | 0.00 (Sesuai target tetapi turun) |
| 15 | 6.8 | 6.8 | +0.00 | -60 | -60.00 | R8 | 0.00 (Tinggi dan stabil) |
| 16 | 6.5 | 6.4 | +0.10 | -60 | -39.35 | R5+R6+R8+R9 | 20.65 (Transisi sesuai-tinggi, naik pelan) |
| 17 | 5.6 | 5.6 | +0.00 | +60 | +25.95 | R2+R5 | 34.05 (Transisi rendah-sesuai, stabil) |
| 18 | 6.1 | 6.05 | +0.05 | +0 | -6.22 | R5+R6 | 6.22 (Sesuai target, perubahan sangat kecil) |
| 19 | 9.0 | 9.5 | -0.50 | -30 | -30.00 | R7 | 0.00 (Sangat tinggi dan menurun) |
| 20 | 3.5 | 3.6 | -0.10 | +60 | +65.12 | R1+R2 | 5.12 (Sangat rendah, perubahan tepat -0,1) |
| 21 | 6.4 | 6.0 | +0.40 | -90 | -48.57 | R6+R9 | 41.43 (Transisi sesuai-tinggi, naik cepat) |
| 22 | 5.2 | 5.0 | +0.20 | +30 | +40.91 | R2+R3 | 10.91 (Rendah dan naik sedang) |


**Tabel 5.2 Ringkasan Metrik Evaluasi Kuantitatif Sistem (N = 22)**

| Metrik Evaluasi | Nilai Hasil Eksekusi | Keterangan |
| --- | --- | --- |
| Jumlah sampel uji (N) | 22 | Seluruh baris lolos preprocessing (0 baris dibuang) |
| Mean Absolute Error (MAE) | 7,836 poin | Selisih rata-rata absolut terhadap pembanding aturan tegas |
| Root Mean Squared Error (RMSE) | 16,019 poin | Lebih besar dari MAE karena deviasi terpusat di zona transisi |
| Bias rata-rata (fuzzy − referensi) | −0,377 poin | Sangat kecil; tidak ada bias asimetris sistematis |
| Kesesuaian arah koreksi | 95,5% (21/22) | 1 deviasi tanda terjadi pada ID 18 (Ref 0 vs Fuzzy −6,22) |
| Waktu rata-rata per inferensi | 0,132 ms | Jauh di bawah batas kebutuhan non-fungsional (< 1.000 ms) |


![Gambar 5.1 Grafik Evaluasi Prediksi Fuzzy terhadap Referensi Aturan Tegas (N = 22)](../hasil/evaluasi_prediksi_vs_aktual.png)
*Gambar 5.1 Grafik Evaluasi Prediksi Fuzzy terhadap Referensi Aturan Tegas (N = 22)*

Selanjutnya, hasil eksekusi 20 kasus uji fungsional pada tests/test_blackbox.py (berdasarkan hasil/hasil_blackbox.csv) ditampilkan pada Tabel 5.3 dengan hasil keseluruhan 20/20 PASS.


**Tabel 5.3 Hasil Pengujian Black-Box Testing (EP dan BVA, 20 Kasus Uji)**

| ID | In 1 | In 2 | Skenario Uji | Output Aktual & Interpretasi | Status |
| --- | --- | --- | --- | --- | --- |
| TC-01 | 0.0 | 0.0 | Batas bawah semesta | Koreksi +60.00 (Naikkan Sedang); TERLALU RENDAH; STABIL | PASS |
| TC-02 | 14.0 | 14.0 | Batas atas semesta | Koreksi -60.00 (Turunkan Sedang); TERLALU TINGGI; STABIL | PASS |
| TC-03 | 6.0 | 6.0 | Nilai tengah target, stabil | Koreksi +0.00 (Netral); SESUAI TARGET; STABIL | PASS |
| TC-04 | 4.8 | 5.1 | Rendah dan menurun | Koreksi +86.06 (Naikkan Kuat); TERLALU RENDAH; MENURUN | PASS |
| TC-05 | 7.5 | 7.2 | Tinggi dan meningkat | Koreksi -86.06 (Turunkan Kuat); TERLALU TINGGI; MENINGKAT | PASS |
| TC-06 | 4.8 | 4.5 | Rendah tetapi sudah naik | Koreksi +30.00 (Naikkan Ringan); TERLALU RENDAH; MENINGKAT | PASS |
| TC-07 | 7.5 | 7.8 | Tinggi tetapi sudah turun | Koreksi -30.00 (Turunkan Ringan); TERLALU TINGGI; MENURUN | PASS |
| TC-08 | 5.8 | 5.8 | BVA: tepat di batas bawah target | Koreksi +0.00 (Netral); SESUAI TARGET; STABIL | PASS |
| TC-09 | 5.79 | 5.79 | BVA: tepat di bawah batas target | Koreksi +2.29 (Netral); TERLALU RENDAH; STABIL | PASS |
| TC-10 | 6.21 | 6.21 | BVA: tepat di atas batas target | Koreksi -2.29 (Netral); TERLALU TINGGI; STABIL | PASS |
| TC-11 | -0.1 | 6.0 | Input negatif (di luar semesta) | Ditolak: pH sekarang = -0.1 di luar rentang 0-14. | PASS |
| TC-12 | 14.1 | 6.0 | Input melebihi batas atas | Ditolak: pH sekarang = 14.1 di luar rentang 0-14. | PASS |
| TC-13 | abc | 6.0 | Input teks bukan angka | Ditolak: pH sekarang harus berupa bilangan (contoh: 6.2). | PASS |
| TC-14 | nan | 6.0 | Input NaN | Ditolak: pH sekarang tidak boleh NaN atau tak hingga. | PASS |
| TC-15 |  | 6.0 | Input kosong | Ditolak: pH sekarang harus berupa bilangan (contoh: 6.2). | PASS |
| TC-16 | 6,2 | 6,0 | Koma desimal diterima | Koreksi -19.09 (Turunkan Ringan); SESUAI TARGET; MENINGKAT | PASS |
| TC-17 | 4.8 | 5.1 | Simetri terhadap target 6,0 | Koreksi +86.06 (Naikkan Kuat); TERLALU RENDAH; MENURUN | PASS |
| TC-18 | 14.0 | 0.0 | Delta ekstrem +14 | Koreksi -86.06 (Turunkan Kuat); TERLALU TINGGI; MENINGKAT | PASS |
| TC-19 | 3.5 | 3.6 | Batas stabilitas tren (delta = -0,10) | Koreksi +65.12 (Naikkan Sedang); TERLALU RENDAH; STABIL | PASS |
| TC-20 | 6.0 | 5.7 | Waktu respon inferensi | 0.07 ms (koreksi -30.0) | PASS |


## 5.3 Verifikasi Perhitungan

Untuk memastikan kesesuaian implementasi kode src/fuzzy_engine.py terhadap teori matematis Mamdani dan integral Centroid, dilakukan verifikasi perhitungan manual secara analitik (integral piecewise linear tepat per segmen trapesium) pada dua kasus zona transisi dan membandingkannya dengan luaran program (grid diskrit N = 1001, Δz = 0,2).


### Kasus Verifikasi 1: Zona Transisi 4 Aturan Aktif (ID 6 — pH Sekarang = 5,5; pH Sebelumnya = 5,7)

Langkah 1 (Fuzzifikasi): ΔpH = 5,5 − 5,7 = −0,2. Dari Persamaan (3.1) dan (3.2) diperoleh μ_Rendah(5,5) = 0,600; μ_Sesuai(5,5) = 0,400; μ_Turun(−0,2) = 2/3 ≈ 0,667; dan μ_Stabil(−0,2) = 1/3 ≈ 0,333.
Langkah 2 (Aturan Aktif & Implikasi MIN): R1 = 0,600 (Naikkan Kuat); R2 = 1/3 (Naikkan Sedang); R4 = 0,400 (Naikkan Ringan); R5 = 1/3 (Netral).
Langkah 3 (Agregasi MAX & Integral Analitik Centroid): Gabungan keempat kurva terpotong membentuk delapan segmen garis linear pada interval z ∈ [−30, 100]. Luas setiap segmen [x₁, x₂] dengan tinggi (y₁, y₂) adalah A = (x₂ − x₁)(y₁ + y₂)/2 dan momennya adalah M = [(x₂ − x₁)/6] · [x₁(2y₁ + y₂) + x₂(y₁ + 2y₂)].


**Tabel 5.4 Rincian Segmen Analitik Verifikasi Kasus 1 (pH 5,5; ΔpH −0,2)**

| Segmen z | Rentang y = μ_agg(z) | Luas Segmen (A) | Momen Pertama (M = ∫ z·μ dz) |
| --- | --- | --- | --- |
| [−30, −20] | 0,0000 -> 0,3333 | 1,6667 | −38,8889 |
| [−20, 10] | 0,3333 -> 0,3333 | 10,0000 | −50,0000 |
| [10, 12] | 0,3333 -> 0,4000 | 0,7333 | 8,0889 |
| [12, 48] | 0,4000 -> 0,4000 | 14,4000 | 432,0000 |
| [48, 50] | 0,4000 -> 0,3333 | 0,7333 | 35,9111 |
| [50, 70] | 0,3333 -> 0,3333 | 6,6667 | 400,0000 |
| [70, 78] | 0,3333 -> 0,6000 | 3,7333 | 277,6889 |
| [78, 100] | 0,6000 -> 0,6000 | 13,2000 | 1174,8000 |
| TOTAL ANALITIK | Interval [−30, 100] | 51,1333 | 2239,6000 |

Nilai Centroid analitik kontinu Kasus 1 adalah z*_analitik = 2239,6000 / 51,1333 = 43,7992 ≈ +43,80. Sementara itu, eksekusi program (penjumlahan diskrit 1001 titik inklusif ujung) menghasilkan ∑ z_i·μ = 11228,0200 dan ∑ μ = 255,9667, sehingga z*_program = +43,87 (Naikkan Ringan).


### Kasus Verifikasi 2: Zona Transisi 2 Aturan Aktif (ID 21 — pH Sekarang = 6,4; pH Sebelumnya = 6,0)

Langkah 1 (Fuzzifikasi): ΔpH = 6,4 − 6,0 = +0,4. Dari Persamaan (3.1) dan (3.2) diperoleh μ_Sesuai(6,4) = (6,7 − 6,4)/0,5 = 0,600; μ_Tinggi(6,4) = (6,4 − 6,2)/0,5 = 0,400; μ_Rendah(6,4) = 0; dan karena ΔpH = +0,4 ≥ 0,3 maka μ_Naik(+0,4) = 1,000 (Turun = 0, Stabil = 0).
Langkah 2 (Aturan Aktif & Implikasi MIN): R6 (Sesuai & Naik -> Turunkan Ringan) memiliki α₆ = min(0,600; 1,000) = 0,600; dan R9 (Tinggi & Naik -> Turunkan Kuat) memiliki α₉ = min(0,400; 1,000) = 0,400.
Langkah 3 (Agregasi MAX & Integral Analitik Centroid): Kedua himpunan terpotong bertemu di z = −60 (μ = 0) dan membentuk lima segmen pada interval [−100, 0].


**Tabel 5.5 Rincian Segmen Analitik Verifikasi Kasus 2 (pH 6,4; ΔpH +0,4)**

| Segmen z | Rentang y = μ_agg(z) | Luas Segmen (A) | Momen Pertama (M = ∫ z·μ dz) |
| --- | --- | --- | --- |
| [−100, −72] | 0,4000 -> 0,4000 | 11,2000 | −963,2000 |
| [−72, −60] | 0,4000 -> 0,0000 | 2,4000 | −163,2000 |
| [−60, −42] | 0,0000 -> 0,6000 | 5,4000 | −259,2000 |
| [−42, −18] | 0,6000 -> 0,6000 | 14,4000 | −432,0000 |
| [−18, 0] | 0,6000 -> 0,0000 | 5,4000 | −64,8000 |
| TOTAL ANALITIK | Interval [−100, 0] | 38,8000 | −1882,4000 |

Nilai Centroid analitik kontinu Kasus 2 adalah z*_analitik = −1882,4000 / 38,8000 = −48,5155 ≈ −48,52. Eksekusi program menghasilkan ∑ z_i·μ = −9432,0133 dan ∑ μ = 194,2000, sehingga z*_program = −48,57 (Turunkan Sedang).


![Gambar 5.2 Kurva Agregasi MAX dan Centroid Kasus Verifikasi 2 (pH 6,4 / ΔpH +0,40; z* = −48,57)](img/agregasi_6.40_6.00.png)
*Gambar 5.2 Kurva Agregasi MAX dan Centroid Kasus Verifikasi 2 (pH 6,4 / ΔpH +0,40; z* = −48,57)*


**Tabel 5.6 Rekapitulasi Perbandingan Perhitungan Manual vs Hasil Program**

| Kasus Uji | Input (pH / Prev / ΔpH) | Aturan Aktif | Manual Analitik | Hasil Program | Selisih | Kesimpulan |
| --- | --- | --- | --- | --- | --- | --- |
| Kasus 1 (ID 6) | 5,5 / 5,7 / −0,2 | R1, R2, R4, R5 | +43,80 | +43,87 | 0,07 poin (0,15%) | Sesuai (Naikkan Ringan) |
| Kasus 2 (ID 21) | 6,4 / 6,0 / +0,4 | R6, R9 | −48,52 | −48,57 | 0,05 poin (0,11%) | Sesuai (Turunkan Sedang) |

Penjelasan Selisih: Selisih sangat kecil sebesar 0,07 poin pada Kasus 1 dan 0,05 poin pada Kasus 2 terjadi karena perhitungan manual memakai integrasi kontinu eksak, sedangkan fungsi defuzzifikasi_centroid() menggunakan penjumlahan Riemann persegi panjang pada 1001 titik diskrit tertutup (N_OUT = 1001, Δz = 0,2) yang mengikutsertakan bobot penuh titik ujung semesta z = +100 (μ = 0,60 pada Kasus 1) dan z = −100 (μ = 0,40 pada Kasus 2). Selisih < 0,2% ini masih sangat akurat dan tidak mengubah kategori keputusan.


## 5.4 Evaluasi Hasil

Berdasarkan Tabel 5.1 dan 5.2, 13 dari 22 kasus menghasilkan selisih 0,00 terhadap pembanding aturan tegas dan 15 kasus berselisih di bawah 5 poin. Deviasi terbesar justru muncul di zona transisi, yaitu ID 6 (error 46,13; fuzzy +43,87 vs referensi tegas +90) dan ID 21 (error 41,43; fuzzy −48,57 vs referensi tegas −90). Hal ini terjadi karena pembanding aturan tegas (Boolean) melompat seketika ke koreksi puncak ±90 saat melampaui batas crisp 5,8 atau 6,2, sedangkan sistem fuzzy Mamdani menimbang dua label keanggotaan sekaligus dan merata-ratakan beberapa aturan aktif menjadi keputusan bertahap. Perlu ditegaskan bahwa nilai MAE 7,836 dan RMSE 16,019 mengukur jarak terhadap aturan tegas, bukan kesalahan terhadap data pakar lapangan.

Pada pengujian Black-Box (Tabel 5.3), kelulusan 20/20 kasus membuktikan: (1) sifat kontinuitas di batas target 5,8 dan 6,2 pada TC-08, TC-09 (pH 5,79 -> +2,29), dan TC-10 (pH 6,21 -> −2,29); (2) simetri sempurna pada TC-17 di mana koreksi(4,8; 5,1) = −koreksi(7,2; 6,9) = +86,06; (3) penolakan aman terhadap seluruh input invalid (TC-11 s.d. TC-15); serta (4) cakupan seluruh 9 aturan R1–R9 tanpa kondisi ruang kosong (luas_nol tidak pernah terpicu untuk input valid).

Analisis sensitivitas (Gambar 5.3) dan permukaan keputusan (Gambar 5.4) memperlihatkan bahwa koreksi paling curam berubah di pita transisi pH 5,3–6,7 dan rentang ΔpH −0,3 s.d. +0,3, kemudian melandai secara datar (jenuh) di luar batas tersebut dengan nilai maksimum sekitar ±86,06 (bukan ±100) akibat pusat gravitasi trapesium bahu pada ujung semesta.


![Gambar 5.3 Grafik Analisis Sensitivitas Keluaran terhadap Perubahan pH dan ΔpH](../hasil/analisis_sensitivitas.png)
*Gambar 5.3 Grafik Analisis Sensitivitas Keluaran terhadap Perubahan pH dan ΔpH*


![Gambar 5.4 Permukaan Keputusan 3D (Decision Surface) Model Fuzzy Mamdani](../hasil/decision_surface.png)
*Gambar 5.4 Permukaan Keputusan 3D (Decision Surface) Model Fuzzy Mamdani*


## 5.5 Keterbatasan Sistem

1. Referensi evaluasi pada data/test_cases.csv masih menggunakan pembanding aturan tegas Boolean, bukan data empiris hasil penilaian pakar agronomi atau operator rumah kaca.
2. Sistem hanya menerima dua titik pengukuran pH tanpa memodelkan parameter kimia dan lingkungan lain seperti Electrical Conductivity (EC), suhu larutan, volume tandon, dan kapasitas penyangga air.
3. Basis aturan 3×3 (9 aturan) berskala ringkas dan dirancang simetris terhadap rentang target 5,8–6,2; jenis tanaman dengan target pH asimetris memerlukan modifikasi parameter.
4. Centroid pada himpunan bahu ujung (−100 s.d. −60 dan +60 s.d. +100) mengalami saturasi alami di sekitar ±86,06 sehingga tidak pernah mencapai nilai penuh ±100.
5. Antarmuka web Streamlit baru diuji sebagai simulasi pada peramban lokal (Gambar 4.1) dan belum diuji menggunakan perangkat keras sensor maupun pompa fisik.

---


# BAB VI. PENUTUP


## 6.1 Kesimpulan

1. Rancangan sistem kendali simulasi HidroFuzzy-pH berbasis Logika Fuzzy Mamdani berhasil memodelkan dua variabel input (ph_sekarang [0–14] dan delta_ph [−14 s.d. +14]) serta satu variabel output koreksi [−100 s.d. +100] ke dalam himpunan keanggotaan trapesium dan segitiga yang saling membentuk partisi satuan dengan 9 aturan lengkap 3×3.
2. Implementasi mesin inferensi murni pada src/fuzzy_engine.py (implikasi MIN, agregasi MAX, defuzzifikasi centroid diskrit 1001 titik) berjalan secara modular terpisah dari antarmuka Streamlit src/app.py, dilengkapi validasi input yang aman serta eksekusi rata-rata ~0,132 ms per inferensi (memenuhi target < 1 detik).
3. Evaluasi terhadap 22 skenario uji menghasilkan MAE = 7,836 poin, RMSE = 16,019 poin, bias −0,377 poin, dan kesesuaian arah tindakan 95,5% terhadap pembanding aturan tegas, di mana deviasi terbesar di zona transisi justru menunjukkan keunggulan transisi bertahap logika fuzzy dibandingkan lompatan kaku kontrol Boolean.
4. Pengujian Black-Box Testing (EP dan BVA) mencatat kelulusan 20 dari 20 kasus uji (100% PASS), dan verifikasi perhitungan manual pada dua kasus zona transisi (ID 6 dan ID 21) konsisten dengan keluaran program dengan selisih diskretisasi di bawah 0,2%.

## 6.2 Saran Pengembangan

1. Melakukan validasi ulang dan pengumpulan data referensi langsung dari pakar budidaya hidroponik guna mengganti pembanding aturan tegas pada dataset evaluasi.
2. Menambahkan modul basis data persisten (seperti SQLite atau PostgreSQL) untuk pencatatan log riwayat pengukuran pH berkala dan jejak rekomendasi koreksi.
3. Memperluas variabel input dengan menambahkan parameter Electrical Conductivity (EC), suhu air, serta menguji penalaan parameter otomatis menggunakan pendekatan Neuro-Fuzzy (ANFIS).
4. Sebelum integrasi dengan pompa dosing fisik, wajib dilakukan kalibrasi sensor pH, konversi keluaran simulasi menjadi durasi/dosis terukur sesuai volume tandon, dan pengujian keamanan aktuator.

---


# DAFTAR PUSTAKA

Seluruh referensi di bawah ini dikutip di dalam teks laporan dan disusun berdasarkan gaya sitasi APA Style (7th Edition), terdiri atas 7 buku teks relevan dan 19 artikel ilmiah ber-DOI terverifikasi.

- Agustian, I., Prayoga, B. I., Santosa, H., Daratha, N., & Faurina, R. (2022). NFT hydroponic control using Mamdani fuzzy inference system. Journal of Robotics and Control (JRC), 3(3), 374–383. https://doi.org/10.18196/jrc.v3i3.14714
- Al Tahtawi, A. R., & Kurniawan, R. (2020). pH control for deep flow technique hydroponic IoT systems based on fuzzy logic controller. Jurnal Teknologi dan Sistem Komputer, 8(4), 323–329. https://doi.org/10.14710/jtsiskom.2020.13822
- Alimussadad, M., Lestari, D., & Utomo, W. M. (2025). Smart hydroponic nutrient monitoring and control system using fuzzy logic and IoT. Jurnal ELTIKOM, 9(2). https://doi.org/10.31961/eltikom.v9i2.1494
- Atmaja, P., & Surantha, N. (2022). Smart hydroponic based on nutrient film technique and multistep fuzzy logic. International Journal of Electrical and Computer Engineering (IJECE), 12(3), 3146–3157. https://doi.org/10.11591/ijece.v12i3.pp3146-3157
- Chen, C.-H., Jeng, S.-Y., & Lin, C.-J. (2022). Fuzzy logic controller for automating electrical conductivity and pH in hydroponic cultivation. Applied Sciences, 12(1), 405. https://doi.org/10.3390/app12010405
- Cox, E. (1998). The fuzzy systems handbook: A practitioner's guide to building, using, and maintaining fuzzy systems (2nd ed.). Academic Press.
- Hamdani, M. W. (2022). Perancangan dan implementasi metode kontrol fuzzy logic Mamdani pada sistem kontrol TDS dan pH hidroponik. JTT (Jurnal Teknologi Terpadu), 10(2), 171–183. https://doi.org/10.32487/jtt.v10i2.1555
- Harliana, P., & Rahim, R. (2017). Comparative analysis of membership function on Mamdani fuzzy inference system for decision making. Journal of Physics: Conference Series, 930(1), 012029. https://doi.org/10.1088/1742-6596/930/1/012029
- Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., ... Oliphant, T. E. (2020). Array programming with NumPy. Nature, 585(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2
- Irfan, M., Ayuningtias, L. P., & Jumadi, J. (2018). Analisa perbandingan logic fuzzy metode Tsukamoto, Sugeno, dan Mamdani (Studi kasus: Prediksi jumlah pendaftar mahasiswa baru Fakultas Sains dan Teknologi UIN Sunan Gunung Djati Bandung). Jurnal Teknik Informatika, 10(1), 9–16. https://doi.org/10.15408/jti.v10i1.6810
- Jones, J. B., Jr. (2005). Hydroponics: A practical guide for the soilless grower (2nd ed.). CRC Press.
- Klir, G. J., & Yuan, B. (1995). Fuzzy sets and fuzzy logic: Theory and applications. Prentice Hall PTR.
- Kusumadewi, S., & Purnomo, H. (2004). Aplikasi logika fuzzy untuk pendukung keputusan. Graha Ilmu.
- Mamdani, E. H., & Assilian, S. (1975). An experiment in linguistic synthesis with a fuzzy logic controller. International Journal of Man-Machine Studies, 7(1), 1–13. https://doi.org/10.1016/S0020-7373(75)80002-2
- Nasution, I. S., Satriyo, P., Dhafir, M., Devianti, Iswanda, A., Rani, S., Fitria, S. R., & Munawar, A. A. (2023). Embedded fuzzy logic for controlling pH and nutrition in hydroponic cultivation. IOP Conference Series: Earth and Environmental Science, 1183(1), 012113. https://doi.org/10.1088/1755-1315/1183/1/012113
- Pakzad, A. E., & Pakzad, A. A. (2018). Fuzzy ponics: A fuzzy based system to control temperature, relative humidity, electrical conductivity and pH of hydroponics. International Journal of Engineering & Technology, 7(4.16), 308–312. https://doi.org/10.14419/ijet.v7i4.16.27858
- Putra, S. D., Heriansyah, H., Cahyadi, E. F., Anggriani, K., & Jaya, M. H. I. S. (2024). Development of smart hydroponics system using AI-based sensing. Jurnal Infotel, 16(3), 474–485. https://doi.org/10.20895/infotel.v16i3.1190
- Resh, H. M. (2012). Hydroponic food production: A definitive guidebook for the advanced home gardener and the commercial hydroponic grower (7th ed.). CRC Press.
- Ross, T. J. (2010). Fuzzy logic with engineering applications (3rd ed.). John Wiley & Sons.
- Sitanayah, L., Joseph, H. R. M., & Sanger, J. B. (2025). A low-cost hydroponic monitoring system with Internet of Things and fuzzy logic. Journal of Computing Theories and Applications, 2(3), 441–455. https://doi.org/10.62411/jcta.12059
- Suryatini, F., Pancono, S., Bhaskoro, S. B., & Muljono, P. M. S. (2021). Sistem kendali nutrisi hidroponik berbasis fuzzy logic berdasarkan objek tanam. ELKOMIKA: Jurnal Teknik Energi Elektrik, Teknik Telekomunikasi, Teknik Elektronika, 9(2), 263. https://doi.org/10.26760/elkomika.v9i2.263
- Takagi, T., & Sugeno, M. (1985). Fuzzy identification of systems and its applications to modeling and control. IEEE Transactions on Systems, Man, and Cybernetics, SMC-15(1), 116–132. https://doi.org/10.1109/TSMC.1985.6313399
- Van Leekwijck, W., & Kerre, E. E. (1999). Defuzzification: Criteria and classification. Fuzzy Sets and Systems, 108(2), 159–178. https://doi.org/10.1016/S0165-0114(97)00337-0
- Waluyo, Widura, A., Hadiatna, F., & Anugerah, D. (2023). Fuzzy-based smart farming and consumed energy comparison using the Internet of Things. IEEE Access, 11, 69241–69251. https://doi.org/10.1109/ACCESS.2023.3291616
- Zadeh, L. A. (1965). Fuzzy sets. Information and Control, 8(3), 338–353. https://doi.org/10.1016/S0019-9958(65)90241-X
- Zimmermann, H.-J. (2001). Fuzzy set theory—and its applications (4th ed.). Springer.

---


# LAMPIRAN


## Lampiran A. Tautan Repositori (Link GitHub) dan Petunjuk Menjalankan Aplikasi

Tautan repositori: https://github.com/Izzulfaraby/Logika-Fuzzy

Direktori project akhir: Modul-3/Asesmen3_240306045_Izzul_Faraby/


> **[DATA PERLU DILENGKAPI — Verifikasi Status Sinkronisasi GitHub]**
> Pastikan seluruh commit terbaru (termasuk file laporan final ini dan screenshot aplikasi di assets/) telah di-push ke repositori GitHub agar dosen pengampu dapat mengakses berkas lengkap.

Perintah Instalasi dan Eksekusi Aplikasi & Pengujian


```python
# 1. Masuk ke direktori root project dan aktifkan environment Python
cd "Modul-3/Asesmen3_240306045_Izzul_Faraby"
pip install -r requirements.txt

# 2. Jalankan antarmuka aplikasi web Streamlit
streamlit run src/app.py

# 3. Jalankan skrip evaluasi batch dan black-box test
python src/evaluasi_data.py
python tests/test_blackbox.py
```


## Lampiran B. Dataset Pengujian (data/test_cases.csv)

Berikut adalah 22 baris data skenario pengujian pada data/test_cases.csv beserta nilai pembanding aturan tegas (kolom koreksi_referensi):

| ID | Skenario | pH Sekarang | pH Sebelumnya | Koreksi Referensi |
| --- | --- | --- | --- | --- |
| 1 | Rendah dan terus menurun | 4.8 | 5.1 | 90.0 |
| 2 | Rendah tetapi meningkat | 4.8 | 4.5 | 30.0 |
| 3 | Sesuai target dan stabil | 6.0 | 6.0 | 0.0 |
| 4 | Tinggi dan terus meningkat | 7.5 | 7.2 | -90.0 |
| 5 | Tinggi tetapi menurun | 7.5 | 7.8 | -30.0 |
| 6 | Transisi rendah-sesuai (contoh manual) | 5.5 | 5.7 | 90.0 |
| 7 | Batas bawah target | 5.8 | 5.8 | 0.0 |
| 8 | Batas atas target | 6.2 | 6.2 | 0.0 |
| 9 | pH netral 7,0 stabil | 7.0 | 7.0 | -60.0 |
| 10 | Batas bawah semesta | 0.0 | 0.0 | 60.0 |
| 11 | Batas atas semesta | 14.0 | 14.0 | -60.0 |
| 12 | Rendah dan stabil | 5.0 | 5.0 | 60.0 |
| 13 | Sesuai target tetapi naik | 6.0 | 5.7 | -30.0 |
| 14 | Sesuai target tetapi turun | 6.0 | 6.3 | 30.0 |
| 15 | Tinggi dan stabil | 6.8 | 6.8 | -60.0 |
| 16 | Transisi sesuai-tinggi, naik pelan | 6.5 | 6.4 | -60.0 |
| 17 | Transisi rendah-sesuai, stabil | 5.6 | 5.6 | 60.0 |
| 18 | Sesuai target, perubahan sangat kecil | 6.1 | 6.05 | 0.0 |
| 19 | Sangat tinggi dan menurun | 9.0 | 9.5 | -30.0 |
| 20 | Sangat rendah, perubahan tepat -0,1 | 3.5 | 3.6 | 60.0 |
| 21 | Transisi sesuai-tinggi, naik cepat | 6.4 | 6.0 | -90.0 |
| 22 | Rendah dan naik sedang | 5.2 | 5.0 | 30.0 |


## Lampiran C. Perhitungan Manual Fungsi Keanggotaan

1) Kasus 1 (pH_t = 5,5; pH_(t-1) = 5,7 -> ΔpH = −0,2):
   • μ_Rendah(5,5) = (5,8 − 5,5)/(5,8 − 5,3) = 0,3 / 0,5 = 0,600
   • μ_Sesuai(5,5) = (5,5 − 5,3)/(5,8 − 5,3) = 0,2 / 0,5 = 0,400 | μ_Tinggi(5,5) = 0
   • μ_Turun(−0,2) = (0,0 − (−0,2))/(0,0 − (−0,3)) = 0,2 / 0,3 = 2/3 ≈ 0,667
   • μ_Stabil(−0,2) = (−0,2 − (−0,3))/(0,0 − (−0,3)) = 0,1 / 0,3 = 1/3 ≈ 0,333 | μ_Naik(−0,2) = 0

2) Kasus 2 (pH_t = 6,4; pH_(t-1) = 6,0 -> ΔpH = +0,4):
   • μ_Rendah(6,4) = 0
   • μ_Sesuai(6,4) = (6,7 − 6,4)/(6,7 − 6,2) = 0,3 / 0,5 = 0,600
   • μ_Tinggi(6,4) = (6,4 − 6,2)/(6,7 − 6,2) = 0,2 / 0,5 = 0,400
   • μ_Naik(+0,4) = 1,000 (karena 0,4 ≥ 0,3) | μ_Turun(+0,4) = 0 | μ_Stabil(+0,4) = 0


## Lampiran D. Perhitungan Manual Inferensi dan Defuzzifikasi

1) Kasus 1 (pH = 5,5; ΔpH = −0,2):
   • α_R1 = min(0,6; 2/3) = 0,6 (Naikkan Kuat: 60, 90, 100, 100 -> lereng naik mencapai 0,6 di z = 60 + 0,6×30 = 78)
   • α_R2 = min(0,6; 1/3) = 1/3 (Naikkan Sedang: 30, 60, 60, 90 -> mencapai 1/3 di z = 40 s.d. z = 80)
   • α_R4 = min(0,4; 2/3) = 0,4 (Naikkan Ringan: 0, 30, 30, 60 -> mencapai 0,4 di z = 12 s.d. z = 48)
   • α_R5 = min(0,4; 1/3) = 1/3 (Netral: −30, 0, 0, 30 -> mencapai 1/3 di z = −20 s.d. z = +20)
   • Agregasi MAX & Integral Centroid: ∑A = 51,1333; ∑M = 2239,6000; z* = 2239,6000 / 51,1333 = +43,80 (Program 1001-titik = +43,87).

2) Kasus 2 (pH = 6,4; ΔpH = +0,4):
   • α_R6 = min(0,6; 1,0) = 0,6 (Turunkan Ringan: −60, −30, −30, 0 -> mencapai 0,6 di z = −42 s.d. z = −18)
   • α_R9 = min(0,4; 1,0) = 0,4 (Turunkan Kuat: −100, −100, −90, −60 -> turun dari 0,4 ke 0 pada z = −72 s.d. −60)
   • Agregasi MAX & Integral Centroid: ∑A = 38,8000; ∑M = −1882,4000; z* = −1882,4000 / 38,8000 = −48,52 (Program 1001-titik = −48,57).


## Lampiran E. Tangkapan Layar Aplikasi


> **[DATA PERLU DILENGKAPI — Daftar Screenshot Aplikasi Streamlit yang Harus Dilampirkan]**
> Setelah menjalankan 'streamlit run src/app.py', ambil dan tempelkan empat screenshot berikut sesuai assets/PETUNJUK_SCREENSHOT.txt:
1. assets/screenshot_aplikasi.png — Tampilan utama default (pH sekarang 6,0; pH sebelumnya 6,0 -> Netral).
2. assets/screenshot_skenario_1.png — Kondisi asam & turun (4,8 / 5,1 -> Naikkan Kuat +86,06).
3. assets/screenshot_skenario_2.png — Kondisi transisi (5,5 / 5,7 -> Naikkan Ringan +43,87).
4. assets/screenshot_skenario_3.png — Kondisi basa & naik (7,5 / 7,2 -> Turunkan Kuat −86,06).


## Lampiran F. Bukti Pengujian dan Hasil Tambahan

Lampiran ini memuat peta keputusan 2D hasil eksekusi visualisasi.py pada seluruh domain pH (0–14) dan ΔpH (−1,5 s.d. +1,5), yang menegaskan kelulusan penuh tanpa zona mati.


![Gambar L.1 Peta Keputusan 2D (Decision Map) Ruang Input (pH, ΔpH)](../hasil/decision_map.png)
*Gambar L.1 Peta Keputusan 2D (Decision Map) Ruang Input (pH, ΔpH)*


## Lampiran G. Tautan Video Demonstrasi


> **[DATA PERLU DILENGKAPI — Tautan Video Demonstrasi Belum Tersedia]**
> Berkas demo/link_video_demo.txt saat ini masih berisi placeholder '[TAUTAN VIDEO]'. Rekam video demonstrasi singkat (menjalankan streamlit run src/app.py dan menguji skenario), unggah ke YouTube/Google Drive, lalu ganti penanda ini dengan tautan aktif.


## CHECKLIST SEBELUM PENGUMPULAN

| Item Checklist Format | Status Kesiapan |
| --- | --- |
| Identitas dan judul project lengkap. | Izzul Faraby / 240306045 terisi. |
| Masalah, tujuan, dan batasan dijelaskan. | Lengkap pada BAB I (1.1 – 1.6). |
| Variabel, domain, himpunan, dan parameter fungsi keanggotaan dicantumkan. | Lengkap pada Tabel 3.1 dan Tabel 3.2. |
| Persamaan dan perhitungan manual fungsi keanggotaan disertakan. | Lengkap pada Subbab 3.3 dan Lampiran C. |
| Basis aturan IF–THEN dijelaskan. | Lengkap pada Tabel 3.3 dan Tabel 3.4 (R1–R9). |
| Metode inferensi dan defuzzifikasi dijelaskan. | Lengkap pada Subbab 2.4, 3.5, 4.4, dan 4.5. |
| Alur program dan screenshot aplikasi disertakan. | Flowchart (Gambar 3.4) dan screenshot Streamlit (Gambar 4.1) terpasang. |
| Minimal 10 kasus pengujian ditampilkan. | Terlampaui: 22 skenario evaluasi batch (Tabel 5.1) + 20 kasus Black-Box (Tabel 5.3). |
| Minimal 2 kasus dibandingkan dengan perhitungan manual. | Lengkap pada Subbab 5.3 (Kasus 1 ID 6 dan Kasus 2 ID 21) & Lampiran D. |
| Kesimpulan dan keterbatasan berdasarkan hasil pengujian. | Lengkap pada Subbab 5.5 dan BAB VI. |
| Source code, data, dan petunjuk menjalankan aplikasi tersedia. | Tersedia di repositori dan Lampiran A–B. |
| Seluruh kutipan dan sumber tercantum pada daftar pustaka. | 26 referensi terverifikasi (7 buku + 19 artikel ber-DOI) konsisten APA Style. |
