# APP DEWA — Aplikasi Peramalan Deret Waktu

**APP DEWA (Aplikasi Peramalan Deret Waktu)** merupakan aplikasi berbasis web yang dikembangkan menggunakan **R Shiny** untuk membantu pengguna melakukan eksplorasi data deret waktu, menerapkan beberapa metode pemulusan (*smoothing*), serta mengevaluasi hasil peramalan.

Aplikasi ini dikembangkan sebagai proyek Tugas Akhir mata kuliah Komputasi Statistik oleh Kelompok 2, Program Studi Statistika, Universitas Negeri Jakarta.

<p align="center">
  **[Buka APP DEWA](https://appdewabykelompok2stat23unj.shinyapps.io/APPDEWAbyKelompok2Stat23UNJ/)**
</p>

---

## Daftar Isi

1. [Gambaran Umum](#gambaran-umum)
2. [Fitur Aplikasi](#fitur-aplikasi)
3. [Metode Peramalan](#metode-peramalan)
4. [Ukuran Evaluasi](#ukuran-evaluasi)
5. [Teknologi dan Paket R](#teknologi-dan-paket-r)
6. [Menjalankan Aplikasi Secara Lokal](#menjalankan-aplikasi-secara-lokal)
7. [Panduan Penggunaan](#panduan-penggunaan)
8. [Format dan Ketentuan Data](#format-dan-ketentuan-data)
9. [Dataset Contoh: Historis BBCA 2015–2024](#dataset-contoh-historis-bbca-2015-2024)
10. [Tim Pengembang](#tim-pengembang)

---

## Gambaran Umum

Analisis deret waktu (*time series*) menggunakan data yang dikumpulkan secara berurutan berdasarkan waktu. Pola historis, seperti kecenderungan tren dan pola musiman, dapat dimanfaatkan untuk memperkirakan nilai pada periode mendatang.

APP DEWA dikembangkan untuk mempermudah proses tersebut melalui antarmuka interaktif. Pengguna dapat mengunggah dataset sendiri dalam format CSV, menentukan pengaturan pembacaan data, melihat statistik deskriptif dan visualisasi, kemudian menjalankan metode peramalan yang tersedia.

Aplikasi ini ditujukan sebagai sarana pembelajaran dan eksplorasi metode peramalan deret waktu. Hasil ramalan merupakan estimasi berdasarkan data dan pengaturan model yang digunakan, sehingga tetap perlu ditafsirkan sesuai konteks permasalahan.

## Fitur Aplikasi

| Menu | Fungsi |
|---|---|
| **Home** | Menampilkan pengenalan aplikasi dan petunjuk penggunaan. |
| **Pengantar Materi** | Menyajikan konsep dasar deret waktu, metode peramalan, rumus, dan ukuran evaluasi. |
| **Data & Statistik** | Mengunggah CSV, mengatur pemisah dan format data, mengurutkan observasi berdasarkan waktu, melihat tabel, statistik deskriptif, plot, dan dekomposisi. |
| **Single Moving Average (SMA)** | Melakukan peramalan menggunakan rata-rata bergerak tunggal. |
| **Double Moving Average (DMA)** | Melakukan peramalan menggunakan rata-rata bergerak ganda untuk data dengan tren linier. |
| **Simple Exponential Smoothing (SES)** | Melakukan pemulusan eksponensial sederhana. |
| **Holt's Exponential Smoothing (HES)** | Melakukan pemulusan eksponensial dengan komponen tren. |
| **Holt-Winters' Exponential Smoothing (HwES)** | Melakukan pemulusan eksponensial dengan komponen level, tren, dan musiman. |

Pada bagian hasil analisis, aplikasi menyediakan:
- Plot data aktual, nilai *fitted*, dan hasil ramalan.
- Detail model dan parameter yang digunakan.
- Tabel perbandingan data aktual, nilai *fitted*, dan residual.
- Tabel hasil ramalan untuk beberapa periode ke depan.
- Ukuran evaluasi model yang dihasilkan oleh fungsi `accuracy()` dari paket `forecast`.

## Metode Peramalan

APP DEWA menyediakan lima metode berikut.

### 1. Single Moving Average (SMA)

SMA menghitung rata-rata dari sejumlah observasi terakhir. Metode ini umumnya digunakan untuk data yang relatif stabil dan tidak menunjukkan tren atau pola musiman yang kuat.

### 2. Double Moving Average (DMA)

DMA menerapkan proses rata-rata bergerak sebanyak dua kali. Metode ini dikembangkan untuk menangani data yang memiliki kecenderungan tren linier.

### 3. Simple Exponential Smoothing (SES)

SES memberikan bobot lebih besar pada observasi terbaru dengan pembobotan yang menurun secara eksponensial. Metode ini sesuai untuk data tanpa tren dan pola musiman yang jelas.

Pengguna dapat memilih parameter pemulusan secara otomatis atau memasukkan nilai alpha secara manual.

### 4. Holt's Exponential Smoothing (HES)

Metode Holt merupakan pengembangan SES yang memperhitungkan dua komponen, yaitu level dan tren. Metode ini digunakan untuk data yang memiliki tren, tetapi tidak memiliki pola musiman.

Pengguna dapat memilih parameter secara otomatis atau mengatur alpha dan beta secara manual.

### 5. Holt-Winters' Exponential Smoothing (HwES)

Metode Holt-Winters memperhitungkan komponen level, tren, dan musiman. Aplikasi menyediakan pilihan pola musiman **additive** dan **multiplicative**, serta pengaturan frekuensi musiman.

Pengguna juga dapat memilih estimasi parameter otomatis atau memasukkan alpha, beta, dan gamma secara manual.

> **Catatan:** Kesesuaian metode bergantung pada karakteristik data. Pemilihan metode, frekuensi, dan parameter perlu mempertimbangkan pola serta interval observasi pada dataset.

## Ukuran Evaluasi

Kinerja model ditampilkan melalui ukuran evaluasi yang disediakan oleh paket `forecast`, antara lain:

| Ukuran | Penjelasan | Interpretasi umum |
|---|---|---|
| **ME (Mean Error)** | Rata-rata kesalahan bertanda antara nilai aktual dan hasil estimasi. | Nilai mendekati nol menunjukkan bias rata-rata yang kecil. |
| **RMSE (Root Mean Squared Error)** | Akar dari rata-rata kuadrat kesalahan. | Semakin kecil nilainya, semakin kecil kesalahan kuadrat dalam satuan data. |
| **MAE (Mean Absolute Error)** | Rata-rata nilai absolut kesalahan. | Semakin kecil nilainya, semakin kecil rata-rata kesalahan absolut. |
| **MAPE (Mean Absolute Percentage Error)** | Rata-rata kesalahan absolut dalam bentuk persentase. | Semakin kecil nilainya, semakin kecil kesalahan relatif; tidak sesuai jika nilai aktual nol. |

Perbandingan nilai evaluasi sebaiknya dilakukan pada data dan skema evaluasi yang sama. Nilai evaluasi yang ditampilkan aplikasi berasal dari perhitungan `accuracy()` terhadap objek model yang dibentuk.

## Teknologi dan Paket R

Aplikasi dikembangkan menggunakan bahasa pemrograman **R** dengan kerangka kerja **Shiny**.

Paket utama yang digunakan:

| Paket | Kegunaan dalam aplikasi |
|---|---|
| `shiny` | Membangun antarmuka dan reaktivitas aplikasi web. |
| `shinydashboard` | Menyusun tampilan dashboard dan navigasi. |
| `ggplot2` | Membuat visualisasi data. |
| `DT` | Menampilkan tabel interaktif. |
| `forecast` | Menjalankan metode peramalan dan menghitung evaluasi model. |
| `TTR` | Menghitung *Simple Moving Average* untuk SMA dan DMA. |
| `readr` | Mendukung kebutuhan pembacaan data. |
| `scales` | Mendukung pemformatan skala angka. |
| `dplyr` | Membantu manipulasi dan pengurutan data. |

## Menjalankan Aplikasi Secara Lokal

### Prasyarat

- R telah terpasang.
- RStudio (disarankan, tetapi tidak wajib).
- Koneksi internet diperlukan jika aplikasi memuat aset latar belakang dari URL eksternal.

### 1. Unduh atau klon repositori

Jika proyek tersedia dalam repositori Git, klon repositori tersebut:

```bash
git clone <URL_REPOSITORI>
```

Masuk ke direktori proyek:

```bash
cd <NAMA_FOLDER_PROYEK>
```

Ganti `<URL_REPOSITORI>` dan `<NAMA_FOLDER_PROYEK>` sesuai alamat repositori dan nama folder proyek yang digunakan.

### 2. Pasang paket yang dibutuhkan

Jalankan kode berikut pada konsol R:

```r
packages <- c(
  "shiny",
  "shinydashboard",
  "ggplot2",
  "DT",
  "forecast",
  "TTR",
  "readr",
  "scales",
  "dplyr"
)

installed <- rownames(installed.packages())
to_install <- setdiff(packages, installed)

if (length(to_install) > 0) {
  install.packages(to_install)
}
```

### 3. Jalankan aplikasi

Simpan kode aplikasi dalam file bernama `app.R`, kemudian jalankan:

```r
shiny::runApp()
```

Jika file berada di direktori lain, tentukan lokasi folder aplikasi:

```r
shiny::runApp("path/ke/folder/aplikasi")
```

## Panduan Penggunaan

1. Buka [APP DEWA](https://appdewabykelompok2stat23unj.shinyapps.io/APPDEWAbyKelompok2Stat23UNJ/) atau jalankan aplikasi secara lokal.
2. Masuk ke menu **Data & Statistik**.
3. Unggah dataset dengan format `.csv`.
4. Tentukan **Pemisah Data** sesuai struktur file, yaitu koma (`,`) atau titik koma (`;`).
5. Pilih **Kolom Tanggal** jika data menggunakan tanggal kalender.
6. Tentukan **Format Tanggal** yang sesuai dengan isi kolom. Jika data tidak memiliki tanggal kalender dan hanya berupa urutan observasi, pilih opsi **Periode (1, 2, 3, ...)**.
7. Tentukan **Format Angka dalam File**:
   - `1.000,00`: titik sebagai pemisah ribuan dan koma sebagai desimal.
   - `1,000.00`: koma sebagai pemisah ribuan dan titik sebagai desimal.
8. Periksa hasil pembacaan pada tab **Tabel Data** dan tinjau statistik deskriptif.
9. Gunakan tab **Plot & Dekomposisi** untuk melihat pola data. Atur variabel, frekuensi, dan tipe dekomposisi jika diperlukan.
10. Pilih metode peramalan melalui menu sidebar.
11. Pilih variabel yang akan diramal, atur parameter, dan tentukan jumlah periode ramalan.
12. Tekan tombol **Jalankan Analisis**.
13. Tinjau plot, detail model, tabel perbandingan, tabel ramalan, dan ukuran evaluasinya.

## Format dan Ketentuan Data

Aplikasi menerima file **CSV**. Beberapa hal yang perlu diperhatikan:

- File harus memiliki nama kolom pada baris pertama.
- Pilih pemisah kolom sesuai isi file.
- Kolom tanggal harus menggunakan salah satu format yang tersedia pada aplikasi: `dd/mm/yyyy`, `mm/dd/yyyy`, `yyyy-mm-dd`, atau `yyyy/mm/dd`.
- Untuk data berbasis urutan, gunakan opsi **Periode**.
- Kolom yang akan dianalisis sebagai variabel peramalan harus dapat dikenali sebagai numerik setelah proses konversi.
- Format angka harus dipilih sesuai pemisah ribuan dan desimal pada file.
- Aplikasi mengurutkan data berdasarkan kolom tanggal atau periode dan mengabaikan baris yang tidak memiliki tanggal/periode valid.
- Untuk analisis peramalan, pilih variabel numerik dengan observasi valid yang memadai. Fungsi pembentukan deret waktu pada aplikasi mensyaratkan minimal empat observasi non-NA.

**Perhatian mengenai format angka khusus:** kode aplikasi secara eksplisit menangani akhiran `%`, `k`, dan `M` pada nilai numerik. Akhiran lain, misalnya `B` pada notasi volume, belum ditangani secara khusus. Bersihkan atau konversikan nilai tersebut terlebih dahulu sebelum memilih kolomnya untuk analisis numerik. Pastikan pula tidak ada nilai teks yang tercampur dalam kolom numerik.

## Dataset Contoh: Historis BBCA 2015–2024

Proyek ini menyertakan file contoh **`Sample (Data Historis BBCA 2015-2024).csv`** untuk mencoba proses unggah dan eksplorasi data pada aplikasi.

Ringkasan struktur file contoh:

| Informasi | Keterangan |
|---|---|
| Jumlah observasi | 120 baris |
| Jumlah kolom | 7 kolom |
| Rentang waktu pada nama dataset | 2015–2024 |
| Kolom waktu | `Tanggal` |
| Kolom lainnya | `Terakhir`, `Pembukaan`, `Tertinggi`, `Terendah`, `Vol.`, `Perubahan%` |
| Pemisah file | Koma (`,`) |
| Format tanggal pada sampel | `dd/mm/yyyy` |
| Format angka harga | Notasi Indonesia, misalnya `9.675` |

**Pengaturan awal yang disarankan untuk mencoba file contoh:**

- Pemisah Data: **Koma (`,`)**.
- Kolom Tanggal: **Tanggal**.
- Format Tanggal: **dd/mm/yyyy**.
- Format Angka: **1.000,00 (Titik ribuan, Koma desimal)**.

Untuk percobaan awal, kolom **Terakhir** dapat dipilih sebagai variabel peramalan. Kolom `Vol.` berisi notasi volume seperti `1,35B`; karena akhiran `B` belum didukung oleh fungsi konversi angka pada kode aplikasi, kolom tersebut perlu dikonversi terlebih dahulu apabila ingin dianalisis sebagai variabel numerik.

Dataset contoh digunakan untuk demonstrasi penggunaan aplikasi. Pastikan sumber, definisi, dan periode data diperiksa kembali sebelum menggunakan hasil analisis untuk keperluan penelitian atau pengambilan keputusan.

## Tim Pengembang

**Kelompok 2 — Komputasi Statistik**  
Program Studi Statistika  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Jakarta

| No. | Nama | NIM |
|---:|---|---|
| 1 | Rahmad Azmy Rizkiyansyah D. | 1314623054 |
| 2 | Pandu Tegar Faradian | 1314623005 | 
| 3 | Nabilah Rahma Fauziah | 1314623034 |
| 4 | Kelly Audryna Salsabilla | 1314623057 |
| 5 | Shabrina Ghaisani Putri | 1314623026 |
| 6 | Yoshua Fernando Purba | 1314623061 |

---

## Tautan Aplikasi

**[APP DEWA — Aplikasi Peramalan Deret Waktu](https://appdewabykelompok2stat23unj.shinyapps.io/APPDEWAbyKelompok2Stat23UNJ/)**

Terima kasih telah menggunakan APP DEWA. Semoga aplikasi ini dapat membantu proses pembelajaran, eksplorasi, dan penerapan metode peramalan deret waktu.
