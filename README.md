# Segmentasi Pelanggan Bengkel Trust Auto Care and Service

Dokumentasi ini disiapkan sebagai panduan alur kerja, struktur dataset, dan acuan file bagi tim **Modeling**, **Evaluasi**, hingga **Tahap Selanjutnya (Strategi Bisnis / Dashboard / Deployment)**.

---

## 1. Ringkasan Proyek

Proyek ini bertujuan mengelompokkan pelanggan Bengkel Trust Auto Care and Service berdasarkan perilaku transaksi servis menggunakan metode **RFM (Recency, Frequency, Monetary)** dan **K-Means Clustering**.

Alur kerja yang sudah dikerjakan hingga saat ini:
1. **Eksplorasi Data (`EDA.ipynb`)** — memeriksa struktur tabel, *missing values*, duplikasi, tren jumlah transaksi per tahun, dan distribusi nominal transaksi.
2. **Preprocessing, Baseline Modeling & Analisis Segmen (`preprocessing.ipynb`)** — membangun dataset RFM tingkat pelanggan, menangani *skewness* dan skala fitur, mengevaluasi jumlah cluster optimal (`K = 2..10`), melatih model **K-Means (`K = 4`)**, menguji stabilitas & *outlier*, melabeli 4 segmen, serta menganalisis **rata-rata nilai transaksi** dan **pola pembelian sparepart** per segmen (`TBLServiceItemDt.xlsx` + `TBLItem.xlsx`).

---

## 2. Daftar File & Kegunaannya

### A. Notebook (Kode & Dokumentasi Proses)
| File | Fungsi | Kapan Digunakan |
| :--- | :--- | :--- |
| `EDA.ipynb` | Analisis eksploratif tabel transaksi servis, pelanggan, penjualan, pembelian, jasa, dan item. | Referensi memahami karakteristik data mentah dan *missing values*. |
| `preprocessing.ipynb` | Pipeline lengkap pembentukan fitur RFM (`418` pelanggan), log-transform, standardisasi, evaluasi `K = 2..10`, baseline `K-Means (K=4)`, uji stabilitas (ARI), silhouette, deteksi outlier, PCA, dan pelabelan segmen. | Acuan utama transformasi fitur, replikasi pipeline, atau menjalankan ulang untuk menghasilkan file `.csv`. |

### B. Dataset Hasil Preprocessing & Modeling (`.csv`) — **Panduan Pilihan File**
| File | Dimensi | Kegunaan Utama | Digunakan Oleh |
| :--- | :--- | :--- | :--- |
| **`dataset_rfm_pelanggan.csv`** | `418 × 5` | **Input utama untuk Modeling.** Berisi fitur RFM mentah (sebelum log-transform & scaling) per pelanggan. | **Tim Modeling** (eksperimen algoritma lain, tuning hyperparameter, perbandingan model). |
| **`hasil_segmentasi_pelanggan.csv`** | `418 × 6` | Output baseline `K-Means (K=4)` dengan kolom `Cluster` (`0–3`), sebelum pelabelan nama segmen. | **Tim Modeling / Evaluasi** untuk membandingkan hasil cluster baseline. |
| **`profil_cluster_final.csv`** | `4 × 8` | Ringkasan statistik RFM dasar (jumlah pelanggan, rata-rata, dan median R, F, M) untuk masing-masing cluster `0–3`. | **Tim Evaluasi / Bisnis** untuk melihat profil numerik dasar tiap kelompok. |
| **`profil_segmen_lengkap.csv`** | `4 × 20` | **Ringkasan karakteristik lengkap per segmen:** RFM, rata-rata & median nilai transaksi per servis, proporsi belanja sparepart, rata-rata item/servis, `Top_3_Sparepart`, dan `Top_3_Kategori_Item`. | **Tim Evaluasi / Bisnis / Dashboard** untuk analisis karakteristik tiap segmen secara menyeluruh. |
| **`pola_sparepart_per_segmen.csv`** | `20 × 9` | **Top 5 sparepart per segmen** (`NoItem`, `NamaItem`, `Jenis`, `Frekuensi_Transaksi`, `Total_Qty`, `Total_Penjualan`). | **Tim Evaluasi / Dashboard** untuk melihat pola pembelian sparepart per segmen. |
| **`customer_segmentation_final.csv`** | `418 × 7` | **Output final siap pakai** yang sudah memuat kolom `Cluster` dan `Segment` (label interpretasi bisnis). | **Tahap Selanjutnya** (Dashboard, CRM/Marketing, Rekomendasi Bisnis). |

### C. Data Mentah (`.xlsx`)
Data mentah berada di root folder. Berikut perannya dalam pipeline saat ini:
* **Digunakan langsung di `preprocessing.ipynb`:**
  * `TBLService.xlsx` (`8.234` baris, `28` kolom) — sumber transaksi servis (`2013-07-27` s.d. `2026-07-22`). Hanya **`2.993`** transaksi yang memiliki `NoPelanggan` valid (`SubTotalItem` & `SubTotalJasa` juga dipakai untuk proporsi belanja sparepart).
  * `TBLPelanggan.xlsx` (`424` baris, `15` kolom) — data master pelanggan untuk melengkapi `NamaPelanggan`.
  * `TBLServiceItemDt.xlsx` (`27.447` baris, `8` kolom) — detail penjualan sparepart per `NoService` (`12.765` baris cocok dengan `2.610` transaksi dari `402` pelanggan bersegmen).
  * `TBLItem.xlsx` (`8.725 × 33`) — master item/sparepart (`NamaItem`, `Jenis`, `16` kategori unik).
* **Dimuat & dinormalisasi ID-nya di `preprocessing.ipynb` (peluang *feature engineering* lanjutan):**
  * `TBLServiceJasaDt.xlsx` (`13.626 × 7`) — detail jasa servis (kunci relasi: `NoService`).
  * `TBLServiceItemDtFifo.xlsx` (`28.659 × 6`) — detail pemakaian item berbasis harga pokok FIFO (kunci relasi: `NoTransaksi` ↔ `NoService`, dan `NoItem`).
* **Tabel mentah tambahan di folder / dieksplorasi di `EDA.ipynb`:**
  * `TBLPenjualanHeader.xlsx` (`2.191 × 24` — hanya `51` baris memiliki `NoPelanggan`), `TBLPembelianHeader.xlsx` (`4.757 × 23`), `TBLPenjualanDetail.xlsx`, dan `TBLKendaraan.xlsx`.

> **Penting terkait Git:** Sesuai isi `.gitignore`, seluruh file `*.xlsx` dan `*.csv` **tidak di-track oleh Git**. Pastikan data mentah `.xlsx` atau hasil `.csv` dibagikan melalui penyimpanan tim (mis. Google Drive), lalu jalankan ulang `preprocessing.ipynb` jika ingin menghasilkan ulang seluruh file `.csv`.

---

## 3. Panduan Khusus untuk Tim Modeling

Jika Anda melanjutkan tahap **Modeling** (misalnya mencoba algoritma selain K-Means atau mengoptimalkan model):

### File mana yang harus dipakai?
* Gunakan **`dataset_rfm_pelanggan.csv`** sebagai dataset input dasar (jangan menggunakan `customer_segmentation_final.csv` sebagai fitur input karena sudah mengandung target/label hasil clustering baseline).

### Skema Kolom `dataset_rfm_pelanggan.csv`
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `NoPelanggan` | `string` | ID unik pelanggan (sudah di-`strip()`). **Jangan** jadikan fitur training, gunakan hanya sebagai identifier. |
| `NamaPelanggan` | `string` | Nama pelanggan dari `TBLPelanggan.xlsx`. **Jangan** jadikan fitur training. |
| `Recency` | `int` | Selisih hari dari transaksi terakhir pelanggan hingga `reference_date` (`max(Tanggal) + 1 hari`). Semakin kecil semakin baru berkunjung. |
| `Frequency` | `int` | Jumlah transaksi servis unik (`nunique(NoService)`). |
| `Monetary` | `float` | Total nilai transaksi (`sum(TotalAkhir)` dalam Rupiah). |

### Catatan Preprocessing yang Sudah Terverifikasi
1. **Integritas Data:** Total **`418`** pelanggan unik, **0 missing values**, dan hanya mengambil transaksi servis yang memiliki `NoPelanggan`.
2. **Skewness & Transformasi Log (`np.log1p`):**
   * `Recency` sudah mendekati simetris (skewness `-0.015348`), sehingga **tidak** di-log transform.
   * `Frequency` (skewness `11.722704`) dan `Monetary` (skewness `5.237198`) sangat *right-skewed* (> 1). Di `preprocessing.ipynb`, kolom dengan `skew() > 1` ditransformasi menggunakan `np.log1p()`, sehingga skewness turun menjadi `0.973025` (`Frequency`) dan `0.037843` (`Monetary`).
3. **Standardisasi:** Selalu gunakan `StandardScaler()` setelah transformasi log jika memakai algoritma berbasis jarak (K-Means, Hierarchical/Agglomerative, DBSCAN, GMM).
4. **Penanganan Outlier:**
   * Berdasarkan metode IQR pada data mentah, terdapat `35` outlier pada `Frequency` (`8.37%`) dan `40` outlier pada `Monetary` (`9.57%`), misalnya pelanggan sangat aktif (`PAK CAHYANTO`: 270 kali, Rp 214,1 juta) dan pelanggan instansi (`DINDUKCAPIL BLORA`, `KEC.JIKEN`, `PDAM KAB.BLORA`).
   * **Disarankan tidak membuang outlier tersebut** karena mereka merepresentasikan segmen VIP/korporasi yang sangat penting bagi bisnis bengkel; penggunaan `np.log1p()` sudah cukup meredam pengaruh skala ekstremnya.
5. **Ide Pengembangan Fitur (*Feature Engineering*):**
   * Jika model perlu diperkaya di luar 3 fitur RFM standar, tim Modeling dapat menggabungkan `TBLService.xlsx` dengan `TBLServiceJasaDt.xlsx`, `TBLServiceItemDtFifo.xlsx`, `TBLItem.xlsx`, atau `TBLKendaraan.xlsx` (misalnya proporsi belanja jasa vs sparepart, rata-rata nilai transaksi / *Average Order Value*, atau jumlah kendaraan per pelanggan). Pastikan semua kolom ID dinormalisasi dengan `.astype("string").str.strip()`.

---

## 4. Ringkasan Baseline Model (`preprocessing.ipynb`)

Model baseline yang digunakan saat ini adalah **`KMeans(n_clusters=4, random_state=42, n_init=10)`** pada data hasil `log1p` (untuk `Frequency` & `Monetary`) + `StandardScaler`.

* **Evaluasi K (`2..10`) pada baseline:**
  * `K = 2`: Inertia `659.64`, Silhouette `0.4009`
  * `K = 3`: Inertia `455.28`, Silhouette `0.3943`
  * **`K = 4` (dipilih):** Inertia `343.21`, Silhouette `0.3902`
  * `K = 5`: Inertia `281.84`, Silhouette `0.3785`
* **Stabilitas Model:** Diuji pada `random_state = [0, 21, 42, 100, 123, 2026]` menghasilkan **Adjusted Rand Index (ARI) `0.9692 – 1.0000`**.
* **PCA 2D:** `PCA1` (`68.86%`) + `PCA2` (`24.35%`) = **`93.21%`** total *explained variance*.
* **Silhouette per Cluster:** Terdapat `4` pelanggan dengan nilai silhouette negatif (Cluster 0: `2`, Cluster 2: `1`, Cluster 3: `1`).

---

## 5. Panduan untuk Tahap Selanjutnya (Bisnis / Dashboard / Deployment)

Untuk tim yang mengerjakan **interpretasi segmen, strategi promosi/retensi, atau pembuatan dashboard**, gunakan file **`customer_segmentation_final.csv`** (`418` pelanggan), **`profil_segmen_lengkap.csv`** (ringkasan lengkap RFM, rata-rata transaksi, dan pola pembelian sparepart), **`pola_sparepart_per_segmen.csv`** (Top 5 sparepart per segmen), serta **`profil_cluster_final.csv`**.

### Profil 4 Segmen Pelanggan (K-Means, K = 4)
| Cluster | Label `Segment` | Jumlah (%) | Median Recency (Hari) | Median Frequency | Rata-rata Nilai Transaksi (Rp) | Proporsi Sparepart | Top 3 Sparepart |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | `Pelanggan Bernilai Tinggi` | 89 (21,29%) | 626,0 | 15,0 | 1.878.860 | 65,21% | `Ring WP 6x18`, `Injector cleaner 150ml wealthy`, `Oli Rem BF3 Prestone Bening` |
| **1** | `Pelanggan Bernilai Rendah / Sudah Lama Tidak Bertransaksi` | 118 (28,23%) | 3.847,0 | 1,0 | 612.996 | 67,01% | `Oli Shell Helix HX7`, `Oli Rem BF3 Prestone Bening`, `Oli Toyota` |
| **2** | `Pelanggan Bernilai Menengah / Sudah Lama Tidak Bertransaksi` | 97 (23,21%) | 3.111,0 | 5,0 | 1.622.539 | 69,31% | `Oli Rem BF3 Prestone Bening`, `Ring WP 6x18`, `Oli Shell Helix HX7` |
| **3** | `Pelanggan Frekuensi Rendah / Relatif Baru Bertransaksi` | 114 (27,27%) | 864,0 | 2,0 | 1.790.642 | 64,38% | `Injector cleaner 150ml wealthy`, `Oli Shell Helix HX7`, `Filter Oli avanza` |

---

## 6. Cara Menjalankan Ulang Pipeline

### Kebutuhan Library
Pastikan environment Python Anda memiliki library berikut:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

### Langkah Reproduksi
1. Letakkan seluruh file data mentah `.xlsx` di root direktori proyek (sejajar dengan `preprocessing.ipynb`).
2. Jalankan seluruh sel di `preprocessing.ipynb` secara berurutan.
3. Notebook akan otomatis menghasilkan ulang keenam file `.csv`:
   * `dataset_rfm_pelanggan.csv`
   * `hasil_segmentasi_pelanggan.csv`
   * `profil_cluster_final.csv`
   * `customer_segmentation_final.csv`
   * `profil_segmen_lengkap.csv`
   * `pola_sparepart_per_segmen.csv`
