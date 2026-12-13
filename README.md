# Proyek UAS Analisis Big Data
## Analisis Pola Keluhan dan Kinerja Penyelesaian Layanan Publik NYC 311 (Januari–Juni 2023) dengan Docker, Hadoop, dan Spark

### 1. Deskripsi Proyek

Proyek ini merupakan implementasi pipeline Big Data end-to-end untuk menganalisis data keluhan layanan publik NYC 311 periode Januari–Juni 2023. Seluruh proses pengolahan data dijalankan menggunakan Docker Compose, Apache Hadoop, dan Apache Spark.

Data NYC 311 dimasukkan ke HDFS, kemudian diproses menggunakan MapReduce dan Apache Spark. Spark digunakan untuk melakukan pembersihan data, analisis menggunakan DataFrame dan Spark SQL, serta pengelompokan data menggunakan algoritma K-Means dari MLlib. Hasil pengolahan disimpan dalam format Parquet dan divisualisasikan menggunakan notebook Python.

Pertanyaan bisnis yang ingin dijawab:
1. Jenis keluhan apa yang paling sering dilaporkan, dan kapan waktu pelaporan paling ramai berdasarkan bulan dan jam?
2. Instansi dan wilayah mana yang memiliki waktu penyelesaian keluhan paling lama?
3. Melalui kanal apa masyarakat paling sering menyampaikan keluhan, dan apakah terdapat perbedaan pada setiap wilayah?

### 2. Teknologi yang Digunakan

- Docker dan Docker Compose
- Apache Hadoop 3.4.2 (HDFS, YARN, dan MapReduce)
- Apache Spark 3.5.9 (PySpark)
- Hadoop Streaming
- Parquet
- Python (pandas, pyarrow, matplotlib, seaborn)

### 3. Struktur Folder

```text
proyek-uas/
├── data/
│   ├── nyc311.csv              # Dataset NYC 311 (511 MB)
│   └── hasil_spark/            # Hasil pemrosesan Spark dalam format Parquet
│
├── grafik/                     # Gambar hasil visualisasi
│
├── jobs/
│   ├── analisis_nyc311.py      # Pembersihan, analisis, dan K-Means menggunakan PySpark
│   ├── mapper.py               # Mapper untuk menghitung jenis keluhan
│   └── reducer.py              # Reducer untuk menjumlahkan jumlah keluhan
│
├── .gitattributes
├── .gitignore
├── README.md
├── config                      # Konfigurasi Hadoop
├── docker-compose.yml          # Konfigurasi container Hadoop dan Spark
└── visualisasi_nyc311.ipynb    # Notebook visualisasi hasil analisis
```

### 4. Persyaratan Sistem

Sebelum menjalankan proyek, pastikan perangkat telah memiliki:

- Docker Desktop dengan WSL 2 untuk Windows.
- Git dan Git LFS.
- RAM minimal 8 GB.
- Ruang penyimpanan kosong minimal 20 GB.
- Koneksi internet untuk mengunduh image Docker dan dataset.
- Python 3 dengan library pandas, pyarrow, matplotlib, dan seaborn untuk menjalankan visualisasi.

**Catatan dataset:** File `data/nyc311.csv` dikelola menggunakan Git LFS karena ukuran file sekitar 511 MB. Pastikan Git LFS telah terpasang agar dataset dapat diunduh ketika melakukan clone repository.

### 5. Cara Menjalankan Proyek

Seluruh perintah dijalankan melalui terminal pada direktori utama proyek.

**Langkah 1. Clone Repository**

```bash
git clone https://github.com/keziiuy/proyek-uas.git
cd proyek-uas
```

Pastikan file dataset tersedia:

```bash
ls data
```

Pada Windows PowerShell, gunakan:

```powershell
Get-ChildItem data
```

Pastikan terdapat file `nyc311.csv` di dalam folder `data`.

**Langkah 2. Menyalakan Klaster Hadoop dan Spark**

Jalankan Docker Compose:

```bash
docker compose up -d
```

Periksa status container:

```bash
docker compose ps
```

Pastikan seluruh container berjalan dengan status yang sesuai.

Tunggu sekitar satu menit, kemudian akses layanan melalui browser:

- HDFS NameNode: http://localhost:9870
- YARN ResourceManager: http://localhost:8088
- Spark Master: http://localhost:8080

**Langkah 3. Memasukkan Dataset ke HDFS**

Buat direktori untuk menyimpan dataset mentah:

```bash
docker compose exec namenode hdfs dfs -mkdir -p /user/hadoop/raw
```

Masukkan dataset ke HDFS:

```bash
docker compose exec namenode hdfs dfs -put /data/nyc311.csv /user/hadoop/raw/
```

Periksa apakah dataset berhasil dimasukkan:

```bash
docker compose exec namenode hdfs dfs -ls -h /user/hadoop/raw
```

Ukuran dataset yang diharapkan sekitar 511 MB.

**Langkah 4. Menjalankan Job MapReduce**

Proses MapReduce digunakan untuk menghitung jumlah laporan berdasarkan jenis keluhan (*Complaint Type*).

File yang digunakan:
- `jobs/mapper.py`: Membaca setiap baris dataset, mengambil nilai pada kolom Complaint Type (indeks ke-5), kemudian menghasilkan pasangan kategori keluhan dan nilai 1.
- `jobs/reducer.py`: Menjumlahkan seluruh nilai berdasarkan kategori keluhan sehingga menghasilkan jumlah laporan untuk setiap jenis keluhan.

Proses dijalankan menggunakan Hadoop Streaming dengan file mapper dan reducer tersebut.

Hasil penghitungan disimpan di HDFS pada direktori output MapReduce.

**Catatan:** Perintah Hadoop Streaming perlu disesuaikan dengan lokasi Hadoop Streaming JAR dan lokasi mount folder `jobs` pada konfigurasi Docker Compose.

**Langkah 5. Menjalankan Job Apache Spark**

Jalankan proses analisis menggunakan Spark:

```bash
docker compose exec spark-master /opt/spark/bin/spark-submit \
  --master spark://spark-master:7077 \
  /opt/jobs/analisis_nyc311.py
```

Proses ini meliputi:
- Pembersihan data.
- Analisis menggunakan Spark DataFrame.
- Analisis menggunakan Spark SQL.
- Pengelompokan data menggunakan algoritma K-Means.
- Penyimpanan hasil analisis dalam format Parquet di HDFS.

Pantau proses Spark melalui:

http://localhost:8080

Hasil yang diharapkan:
- Total baris data bersih: **1.385.539** dari 1.430.226 baris data mentah.
- Jenis keluhan paling banyak: **Illegal Parking** sebanyak 220.201 laporan.

**Langkah 6. Mengambil Hasil Pemrosesan dari HDFS**

Salin hasil pemrosesan dari HDFS ke dalam container NameNode:

```bash
docker compose exec namenode sh -c "mkdir -p /data/hasil_spark && hdfs dfs -get '/user/hadoop/output/hasil_*' /data/hasil_spark/ && hdfs dfs -get /user/hadoop/clean/nyc311_clean_parquet /data/hasil_spark/"
```

Hasil Parquet digunakan sebagai sumber data untuk proses visualisasi.

**Langkah 7. Menjalankan Visualisasi**

Buka file:

```text
visualisasi_nyc311.ipynb
```

Jalankan notebook menggunakan VS Code atau Jupyter Notebook.

Pastikan library Python yang diperlukan telah terpasang:

```bash
pip install pandas pyarrow matplotlib seaborn
```

Jalankan seluruh sel notebook secara berurutan untuk menghasilkan visualisasi dari hasil analisis Spark.

Grafik yang dihasilkan akan disimpan pada folder `grafik/`.

### 6. Dataset

**Nama Dataset:** 311 Service Requests from 2020 to Present

**Sumber Dataset:** NYC Open Data

https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9/about_data

Informasi dataset:
- Periode data: 1 Januari 2023 – 30 Juni 2023.
- Jumlah data mentah: 1.430.226 baris.
- Jumlah kolom: 15.
- Ukuran file: sekitar 511 MB.
- Format: CSV.
- Lisensi: NYC Open Data Terms of Use.
- Tanggal unduh: 1 Desember 2026.

Dataset telah disediakan pada folder `data/` dengan nama `nyc311.csv` dan dikelola menggunakan Git LFS.

Kolom yang digunakan dalam dataset:

`unique_key, created_date, closed_date, agency, agency_name, complaint_type, descriptor, location_type, incident_zip, status, resolution_description, borough, open_data_channel_type, latitude, longitude`

Data tersedia untuk umum dan digunakan untuk keperluan analisis. Dataset tidak menyertakan identitas pelapor.

### 7. Pemecahan Masalah

| Permasalahan | Solusi |
|---|---|
| Connection refused ke NameNode:8020 | Tunggu NameNode selesai menyala dan periksa Live Nodes di port 9870. |
| Folder HDFS kosong setelah restart | Ulangi proses memasukkan dataset ke HDFS. |
| Live Nodes = 0 | Periksa log DataNode menggunakan `docker compose logs datanode`. |
| Container berhenti sendiri | Periksa alokasi memori WSL dan Docker. |
| Permission denied saat Spark menulis ke HDFS | Pastikan konfigurasi pengguna Hadoop pada service Spark sudah benar. |
| Port already allocated | Ganti port pada konfigurasi Docker Compose. |
| Dataset tidak tersedia setelah clone | Pastikan Git LFS sudah terpasang dan jalankan `git lfs pull`. |

### 8. Menghentikan dan Menyalakan Kembali Container

Menghentikan container tanpa menghapus data:

```bash
docker compose stop
```

Menyalakan kembali container:

```bash
docker compose start
```

**Perhatian:** Hindari menjalankan `docker compose down -v` karena perintah tersebut dapat menghapus volume yang menyimpan data HDFS. Jika volume dihapus, proses pemasukan dataset ke HDFS perlu dilakukan kembali.

### 9. Anggota Kelompok

**Kelompok 5 – Kelas 2023**

| Nama | NIM |
|---|---|
| Erma Shafira Zulfianti | 23031554012 |
| Citra Ardhia Intan Nurhapsari | 23031554129 |
| Al-Zahra Mayluna | 23031554075 |
| Kezia Joice Cicilia Sibarani | 23031554191 |
