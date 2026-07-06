# MRP – Analisis Harga Penjualan Mobil Bekas (Model Retail Price)

Notebook ini menganalisis tingkat depresiasi harga jual mobil bekas menggunakan **regresi eksponensial** untuk mengestimasi metrik **t50**, yaitu waktu yang dibutuhkan harga jual kendaraan untuk turun hingga **50%** dari nilai awalnya.

## Deskripsi

Proyek ini menggunakan data harga jual mobil dari file Excel untuk memodelkan hubungan antara **tahun kendaraan (`caryear`)** dan **estimasi harga jual (`expsellingprice`)** menggunakan fungsi eksponensial.

Model yang digunakan dinyatakan sebagai berikut:

```text
Harga = a × exp(b × Tahun)
```

Berdasarkan parameter hasil regresi, dihitung nilai **t50 (half-life)** untuk setiap kombinasi **tipe mobil**, **jenis bahan bakar**, dan **jenis transmisi**. Nilai t50 memberikan gambaran mengenai seberapa cepat nilai jual suatu kendaraan mengalami depresiasi seiring bertambahnya usia kendaraan.

---

## Fitur

* Membaca data kendaraan dari file Excel (`test.xlsx`).
* Menangani missing values pada kolom `fueltypename` untuk model kendaraan tertentu (misalnya **BRIO** diisi dengan **Bensin**).
* Menambahkan data kendaraan secara manual ke dalam dataset.
* Mengidentifikasi kombinasi unik berdasarkan:

  * `cartype`
  * `fueltypename`
  * `cartransmissionname`
* Melakukan fitting kurva eksponensial menggunakan `scipy.optimize.curve_fit`.
* Memvisualisasikan data aktual dan kurva hasil fitting menggunakan `matplotlib`.
* Menghitung nilai **t50** untuk setiap kombinasi kendaraan.
* Menyusun hasil analisis ke dalam dataframe `df_statistic`.

---

## Struktur Proyek

```text
MRP/
├── MRP.ipynb          # Notebook utama
├── test.xlsx          # Dataset input
└── README.md
```

---

## Pipeline Analisis

1. **Import Libraries**

   * Mengimpor library yang dibutuhkan seperti `pandas`, `numpy`, `matplotlib`, `scipy`, `sqlalchemy`, dan `scikit-learn`.

2. **Load dan Preprocessing Data**

   * Membaca dataset dari file `test.xlsx`.
   * Menangani missing values pada kolom `fueltypename`.

3. **Penambahan Data**

   * Menambahkan data kendaraan baru secara manual ke dalam dataframe.

4. **Identifikasi Kombinasi Kendaraan**

   * Mengambil seluruh kombinasi unik berdasarkan:

     * `cartype`
     * `fueltypename`
     * `cartransmissionname`

5. **Konversi Tipe Data**

   * Mengubah kolom `caryear` menjadi tipe numerik agar dapat digunakan dalam proses fitting.

6. **Regresi Eksponensial**

   * Untuk setiap kombinasi kendaraan:

     * Memfilter data sesuai kombinasi.
     * Menampilkan scatter plot data aktual.
     * Melakukan fitting kurva eksponensial menggunakan `curve_fit`.
     * Menghitung nilai **t50**.
     * Menampilkan grafik hasil fitting.

7. **Rekapitulasi Hasil**

   * Menyimpan seluruh hasil analisis ke dalam dataframe `df_statistic`.

---

## Requirements

```text
pandas
numpy
matplotlib
scipy
scikit-learn
sqlalchemy
openpyxl
```

### Instalasi

```bash
pip install pandas numpy matplotlib scipy scikit-learn sqlalchemy openpyxl
```

---

## Data Input

Notebook membutuhkan file Excel bernama **`test.xlsx`** dengan minimal struktur data berikut.

| Kolom                 | Deskripsi                  |
| --------------------- | -------------------------- |
| `caryear`             | Tahun kendaraan            |
| `brandname`           | Merek mobil                |
| `cartype`             | Tipe atau varian kendaraan |
| `fueltypename`        | Jenis bahan bakar          |
| `cartransmissionname` | Jenis transmisi            |
| `expsellingprice`     | Estimasi harga jual        |
| `modelname`           | Nama model kendaraan       |
| `statename`           | Wilayah atau provinsi      |
| `processdate`         | Tanggal pengambilan data   |

---

## Cara Menjalankan

1. Pastikan file `test.xlsx` berada pada direktori yang sama dengan notebook.
2. Instal seluruh dependency yang tercantum pada bagian **Requirements**.
3. Jalankan notebook secara berurutan mulai dari sel pertama hingga terakhir.
4. Setelah proses selesai, notebook akan menghasilkan:

   * Scatter plot data aktual.
   * Grafik hasil regresi eksponensial.
   * Dataframe `df_statistic` yang berisi nilai **t50** untuk setiap kombinasi kendaraan.

---

## Output

Output utama berupa dataframe **`df_statistic`** yang berisi hasil estimasi depresiasi harga kendaraan.

| Kolom                 | Deskripsi                                                                               |
| --------------------- | --------------------------------------------------------------------------------------- |
| `cartype`             | Tipe atau varian kendaraan                                                              |
| `fueltypename`        | Jenis bahan bakar                                                                       |
| `cartransmissionname` | Jenis transmisi                                                                         |
| `t50`                 | Estimasi waktu (tahun) yang dibutuhkan agar harga jual turun hingga 50% dari nilai awal |

Nilai **t50** dapat digunakan sebagai indikator tingkat depresiasi harga kendaraan. Semakin kecil nilai t50, semakin cepat kendaraan mengalami penurunan nilai jual.

---

