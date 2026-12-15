# Analisis Pola Keluhan dan Kinerja Penyelesaian Layanan Publik NYC 311

Proyek UAS Analisis Big Data mengenai pola keluhan dan kinerja penyelesaian layanan publik New York City (NYC) 311 selama Januari–Juni 2023. Proyek ini menggunakan klaster Hadoop dan Apache Spark yang dijalankan melalui Docker Compose untuk melakukan penyimpanan, pemrosesan, analisis, dan visualisasi data.

## Deskripsi Proyek

NYC 311 merupakan layanan yang digunakan masyarakat New York untuk melaporkan berbagai permasalahan dan keluhan terkait layanan publik. Dataset yang digunakan berisi laporan keluhan masyarakat selama Januari hingga Juni 2023.

Proyek ini bertujuan untuk menganalisis:

1. Jenis keluhan yang paling banyak dilaporkan serta waktu pelaporan yang paling ramai.
2. Kinerja penyelesaian laporan berdasarkan wilayah (*borough*) dan instansi.
3. Perbedaan penggunaan kanal pelaporan berdasarkan wilayah.
4. Persebaran geografis laporan keluhan menggunakan algoritma K-Means.

Pemrosesan dilakukan menggunakan Hadoop Distributed File System (HDFS), Hadoop MapReduce, Apache Spark, Spark SQL, dan Spark MLlib. Hasil pemrosesan kemudian disimpan dalam format Parquet dan digunakan untuk membuat visualisasi.

## Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| Docker dan Docker Compose | Menjalankan seluruh komponen dalam container. |
| Hadoop 3.4.2 | Infrastruktur pemrosesan dan penyimpanan data terdistribusi. |
| HDFS | Menyimpan dataset mentah, data bersih, dan hasil analisis. |
| YARN | Mengatur sumber daya dan menjalankan job MapReduce. |
| Hadoop Streaming | Menjalankan proses MapReduce menggunakan Python. |
| Apache Spark 3.5.9 | Melakukan pembersihan dan analisis data. |
| Spark SQL | Melakukan analisis menggunakan query SQL. |
| Spark MLlib | Melakukan pengelompokan lokasi menggunakan K-Means. |
| Python | Bahasa pemrograman untuk pemrosesan dan visualisasi data. |
| Pandas | Mengolah hasil data untuk visualisasi. |
| Matplotlib dan Seaborn | Membuat grafik dan visualisasi. |
| Jupyter Notebook | Menjalankan notebook visualisasi. |

## Struktur Folder

```text
<folder-proyek>/
│
├── data/
│   ├── nyc311.csv
│   └── hasil_spark/
│
├── grafik/
│
├── jobs/
│   ├── analisis_nyc311.py
│   ├── mapper.py
│   └── reducer.py
│
├── .gitignore
├── config
├── docker-compose.yml
├── README.md
└── visualisasi_nyc311.ipynb
```

Keterangan:
- `data/nyc311.csv`: Dataset utama yang digunakan dalam proyek. File ini diunduh secara terpisah dan tidak disimpan di GitHub karena ukurannya besar.
- `data/hasil_spark/`: Folder untuk menyimpan hasil pemrosesan Spark dalam format Parquet yang digunakan untuk visualisasi.
- `grafik/`: Menyimpan gambar hasil visualisasi.
- `jobs/analisis_nyc311.py`: Script PySpark untuk pembersihan data, analisis, dan K-Means.
- `jobs/mapper.py`: Script Mapper untuk proses Hadoop MapReduce.
- `jobs/reducer.py`: Script Reducer untuk proses Hadoop MapReduce.
- `config`: Berisi konfigurasi lingkungan Hadoop.
- `docker-compose.yml`: Konfigurasi enam container Hadoop dan Spark.
- `visualisasi_nyc311.ipynb`: Notebook untuk membuat visualisasi hasil analisis.

## Persyaratan

Sebelum menjalankan proyek, pastikan perangkat sudah memiliki:

1. Windows dengan WSL 2 atau sistem operasi yang mendukung Docker.
2. Docker Desktop.
3. Docker Compose.
4. Visual Studio Code atau Jupyter Notebook.
5. Python 3.
6. RAM yang memadai untuk menjalankan container Hadoop dan Spark.

Pastikan Docker Desktop sudah berjalan sebelum menjalankan perintah Docker Compose.

## Cara Menjalankan Proyek

### 1. Clone Repository

Unduh repository dari GitHub menggunakan perintah:

```bash
git clone https://github.com/keziiuy/UAS_BigData_Kelompok5.git
```

Masuk ke folder proyek:

```bash
cd UAS_BigData_Kelompok5
```

### 2. Download Dataset

Dataset tidak disertakan langsung dalam repository GitHub karena ukuran file sekitar 511,3 MB.

Unduh dataset melalui tautan Google Drive berikut:

[Download Dataset NYC 311 (Google Drive)](https://drive.google.com/file/d/1m4Ra9cz9HDpcI_aycInDP9g8X__BO8zU/view?usp=drive_link)

Setelah berhasil diunduh, letakkan file `nyc311.csv` ke dalam folder `data/`.

Pastikan susunan folder menjadi:

```text
data/
├── nyc311.csv
└── hasil_spark/
```

### 3. Menjalankan Docker Compose

Pastikan Docker Desktop sudah aktif. Jalankan seluruh container menggunakan:

```bash
docker compose up -d
```

Periksa status container:

```bash
docker compose ps
```

Proyek menggunakan enam container dalam satu jaringan Docker Compose:

- `namenode` dan `datanode` untuk HDFS.
- `resourcemanager` dan `nodemanager` untuk YARN.
- `spark-master` dan `spark-worker` untuk klaster Spark standalone.

Container Hadoop menggunakan image `apache/hadoop:3.4.2`, sedangkan Spark menggunakan image `spark:3.5.9-python3`. Worker Spark dikonfigurasi dengan 2 core dan memori 2 GB. Folder lokal `./data` dipasang pada NameNode sebagai `/data`, sedangkan `./jobs` dipasang sebagai `/opt/jobs` pada container Spark.

Pastikan seluruh container berjalan dengan status `running`.

### 4. Memeriksa Hadoop dan Spark

Buka alamat berikut melalui browser untuk memeriksa layanan:

| Layanan | Alamat dari browser komputer host | Kegunaan |
|---|---|---|
| HDFS NameNode | http://localhost:9870 | Antarmuka web HDFS; periksa **Live Nodes = 1**. |
| YARN ResourceManager | http://localhost:8088 | Memantau aplikasi dan job yang dijalankan melalui YARN. |
| Spark Master | http://localhost:8080 | Memantau klaster Spark standalone. |
| Spark Worker | http://localhost:8081 | Memantau worker Spark. |

**Catatan alamat dan port:** `localhost` digunakan ketika membuka antarmuka web dari browser pada komputer yang menjalankan Docker. Komunikasi antarkontainer tidak menggunakan `localhost`, tetapi nama layanan pada jaringan Docker Compose. Karena itu, Spark mengakses HDFS melalui `hdfs://namenode:8020` dan terhubung ke Spark Master melalui `spark://spark-master:7077`. Port `7077` merupakan port koneksi Spark Master, bukan alamat antarmuka web. Port `8020` merupakan alamat layanan HDFS yang digunakan Spark, bukan halaman web. Dengan demikian, alamat `localhost:9870`, `localhost:8088`, `localhost:8080`, dan `localhost:8081` adalah alamat pemantauan dari komputer host; sedangkan `namenode:8020` dan `spark-master:7077` dipakai untuk komunikasi internal container.

### 5. Memasukkan Dataset ke HDFS

Buat folder untuk menyimpan dataset mentah:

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

Dataset akan tersimpan pada lokasi:

```text
/user/hadoop/raw/nyc311.csv
```

### 6. Menjalankan Hadoop MapReduce

MapReduce digunakan untuk menghitung jumlah laporan berdasarkan jenis keluhan (*complaint_type*) pada dataset mentah.

**a. Menyiapkan Python pada NodeManager**

Image Hadoop yang digunakan tidak menyediakan Python 3 secara bawaan. Pada implementasi proyek, Python 3.6 dicoba dipasang pada container NodeManager dengan perintah berikut:

```bash
docker compose exec -u root nodemanager bash -c "yum install -y --disablerepo=base,updates,extras python36 && ln -sf /usr/bin/python3.6 /usr/bin/python3"
```

Ketersediaan paket bergantung pada repositori jaringan di dalam container. Jika instalasi gagal karena repositori atau DNS tidak dapat diakses, perintah tersebut perlu ditangani terlebih dahulu sebelum job Streaming dijalankan.

**b. Menyiapkan file Mapper dan Reducer**

Folder `jobs/` pada komputer terhubung ke container NameNode melalui `/opt/jobs`. Salin kedua file ke `/tmp` agar sesuai dengan lokasi file pada perintah Hadoop Streaming:

```bash
docker compose exec namenode cp /opt/jobs/mapper.py /tmp/mapper.py
docker compose exec namenode cp /opt/jobs/reducer.py /tmp/reducer.py
```

**c. Menjalankan Hadoop Streaming**

Jalankan perintah berikut:

```bash
docker compose exec namenode hadoop jar /opt/hadoop/share/hadoop/tools/lib/hadoop-streaming-3.4.2.jar \
-files /tmp/mapper.py,/tmp/reducer.py \
-mapper "python mapper.py" \
-reducer "python reducer.py" \
-input /user/hadoop/raw/nyc311.csv \
-output /user/hadoop/output_mr
```

Perintah tersebut menjalankan proses Mapper dan Reducer menggunakan Hadoop Streaming. Mapper membaca jenis keluhan dari dataset, sedangkan Reducer menjumlahkan laporan untuk setiap jenis keluhan.

Periksa hasil MapReduce:

```bash
docker compose exec namenode hdfs dfs -ls /user/hadoop/output_mr
```

Untuk melihat hasil perhitungan:

```bash
docker compose exec namenode hdfs dfs -cat /user/hadoop/output_mr/part-00000
```

**Catatan:** Jika perintah `python` tidak ditemukan pada NodeManager, periksa ketersediaan perintah Python di container. Sesuaikan pemanggilan Mapper dan Reducer menjadi `python3 mapper.py` dan `python3 reducer.py` apabila diperlukan.

### 7. Menjalankan Apache Spark

Spark berjalan sebagai klaster **standalone** yang terdiri dari satu master dan satu worker, pada jaringan Docker yang sama dengan Hadoop. Spark membaca dan menulis HDFS melalui `hdfs://namenode:8020`; alamat tersebut adalah nama layanan internal Docker, bukan `localhost`. Spark Master menerima koneksi pada `spark://spark-master:7077`, sedangkan antarmuka pemantauannya dibuka melalui `http://localhost:8080` dan worker melalui `http://localhost:8081`.

Spark digunakan untuk membersihkan data, melakukan analisis menggunakan Spark SQL dan DataFrame, serta menjalankan algoritma K-Means melalui Spark MLlib.

Jalankan script analisis menggunakan perintah:

```bash
docker compose exec spark-master /opt/spark/bin/spark-submit \
--master spark://spark-master:7077 \
/opt/jobs/analisis_nyc311.py
```

Script akan membaca dataset dari HDFS, melakukan pembersihan data, menjalankan analisis, dan menyimpan hasilnya kembali ke HDFS dalam format Parquet.

Hasil pemrosesan disimpan pada lokasi berikut:

| Hasil | Lokasi HDFS |
|---|---|
| Data bersih | `/user/hadoop/clean/nyc311_clean_parquet` (Parquet, sekitar 122 MB dan 200 berkas) |
| Analisis 1: Jenis keluhan | `/user/hadoop/output/hasil_1_top_keluhan_parquet` |
| Analisis 2: Kinerja wilayah | `/user/hadoop/output/hasil_2_kinerja_borough_parquet` |
| Analisis 3: Kanal dan instansi | `/user/hadoop/output/hasil_3_kanal_instansi_parquet` |
| Analisis 4: K-Means | `/user/hadoop/output/hasil_4_ml_kmeans_parquet` |

### 8. Menyalin Hasil Spark ke Folder Lokal

Agar hasil analisis dapat digunakan pada notebook visualisasi, salin data Parquet dari HDFS ke folder lokal `data/hasil_spark/`.

Jalankan perintah berikut:

```bash
docker compose exec namenode sh -c "mkdir -p /data/hasil_spark && hdfs dfs -get '/user/hadoop/output/hasil_*' /data/hasil_spark/ && hdfs dfs -get /user/hadoop/clean/nyc311_clean_parquet /data/hasil_spark/"
```

Perintah dijalankan melalui container NameNode. Karena folder lokal `./data` dipasang ke container tersebut sebagai `/data`, hasil yang disalin ke `/data/hasil_spark/` di dalam container akan tersedia pada folder lokal proyek `data/hasil_spark/`.

Setelah proses selesai, hasil pemrosesan akan tersedia di folder:

```text
data/hasil_spark/
```

### 9. Menjalankan Visualisasi

Visualisasi dilakukan menggunakan notebook `visualisasi_nyc311.ipynb`.

Pasang library Python yang diperlukan:

```bash
pip install pandas pyarrow matplotlib seaborn
```

Selanjutnya:

1. Buka folder proyek menggunakan Visual Studio Code.
2. Buka file `visualisasi_nyc311.ipynb`.
3. Pilih kernel Python yang sudah memiliki library yang diperlukan.
4. Pastikan folder `data/hasil_spark/` sudah berisi hasil pemrosesan Spark.
5. Jalankan seluruh cell notebook secara berurutan.

Notebook digunakan untuk membuat visualisasi berdasarkan hasil analisis, termasuk distribusi jenis keluhan, waktu pelaporan, kinerja penyelesaian, kanal pelaporan, dan persebaran geografis menggunakan hasil K-Means.

## Hasil Proyek

Berdasarkan hasil pemrosesan dan analisis, diperoleh beberapa hasil utama:

- Dataset mentah terdiri dari 1.430.226 laporan dengan ukuran sekitar 511,3 MB.
- Proses pembersihan menghasilkan 1.385.539 laporan.
- Data bersih disimpan dalam format Parquet di HDFS dengan ukuran sekitar 122 MB (sekitar 200 berkas), dibandingkan CSV mentah sekitar 511,3 MB.
- Jenis keluhan terbanyak pada data bersih adalah **Illegal Parking**, dengan 220.201 laporan.
- Waktu pelaporan paling ramai berada pada pukul 09.00–11.00.
- Bulan Mei menjadi bulan dengan jumlah laporan terbanyak pada periode pengamatan.
- Manhattan memiliki rata-rata waktu penyelesaian paling lama dibandingkan wilayah lainnya.
- Kanal pelaporan melalui situs web menjadi kanal yang paling banyak digunakan.
- K-Means digunakan untuk mengelompokkan persebaran geografis laporan menjadi lima klaster.

## Troubleshooting

Beberapa kendala yang mungkin muncul ketika menjalankan proyek:

**1. Container tidak berjalan**

Periksa status container:

```bash
docker compose ps
```

Jika diperlukan, lihat log container:

```bash
docker compose logs
```

**2. HDFS belum siap**

Jika muncul pesan `Connection refused` ke `namenode:8020`, berarti layanan HDFS di dalam jaringan Docker belum siap atau belum dapat dijangkau. Tunggu hingga NameNode dan DataNode selesai berjalan, lalu periksa `http://localhost:9870` dari browser komputer host dan pastikan **Live Nodes = 1**. Jangan mengganti `namenode:8020` dengan `localhost:8020` pada konfigurasi antarkontainer.

**3. Dataset tidak ditemukan**

Pastikan file `nyc311.csv` sudah berada di dalam folder `data/` dan nama file sudah sesuai.

**4. Python tidak ditemukan pada container Hadoop**

Pasang Python pada NodeManager menggunakan perintah instalasi pada bagian Hadoop MapReduce.

**5. Job MapReduce gagal karena direktori output sudah tersedia**

Hadoop tidak dapat menulis hasil ke direktori output yang sudah ada. Hapus direktori output sebelumnya sebelum menjalankan ulang:

```bash
docker compose exec namenode hdfs dfs -rm -r /user/hadoop/output_mr
```

**6. Hasil Spark tidak ditemukan**

Pastikan proses `spark-submit` sudah selesai tanpa error. Periksa lokasi hasil pada HDFS sebelum menyalinnya ke folder lokal.

**7. Library Python belum tersedia**

Pasang library yang dibutuhkan menggunakan perintah `pip install` pada bagian visualisasi.

## Menghentikan Docker Compose

Untuk menghentikan seluruh container tanpa menghapus container:

```bash
docker compose stop
```

Untuk menjalankan kembali container:

```bash
docker compose start
```

Untuk menghentikan sekaligus menghapus container dan jaringan yang dibuat Docker Compose:

```bash
docker compose down
```

**Catatan:** Data yang tersimpan di HDFS dapat hilang ketika container dihapus, bergantung pada konfigurasi penyimpanan yang digunakan. Simpan dataset asli di folder `data/` agar dapat dimasukkan kembali ke HDFS.

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Erma Shafira Zulfianti | 23031554012 |
| Citra Ardhia Intan Nurhapsari | 23031554129 |
| Al-Zahra Mayluna | 23031554075 |
| Kezia Joice Cicilia Sibarani | 23031554191 |

## Repository

GitHub: [UAS_BigData_Kelompok5](https://github.com/keziiuy/UAS_BigData_Kelompok5)
