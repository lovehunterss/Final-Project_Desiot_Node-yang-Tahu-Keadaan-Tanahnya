# FINAL PROJECT — NODE YANG TAHU KEADAAN TANAHNYA

**Nama Penyusun:** Gloria Gledis Saidui  
**NRP:** 5024241096  
**Mata Kuliah:** Desain & Aplikasi IoT  
**Topik:** Sistem pemantauan dan pengendalian penyiraman berdasarkan klasifikasi kelembapan tanah.

## 1. Deskripsi Proyek

Proyek ini mengintegrasikan jaringan BLE Mesh yang telah dibuat pada tugas sebelumnya dengan Wi-Fi, Mosquitto MQTT, Node-RED, model Machine Learning, dan dashboard.

Node 2 membaca sensor kelembapan tanah. Node 3 berperan sebagai Relay/Friend, Node 4 sebagai Provisioner/Proxy/Gateway Wi-Fi, sedangkan Node 1 mengendalikan pompa DC menggunakan layanan OnOff.

Node-RED menerima data melalui MQTT, melakukan pemrosesan dan klasifikasi, menampilkan hasil pada dashboard, serta dirancang untuk mengirim keputusan pengendalian pompa melalui MQTT, Gateway, dan BLE Mesh.

## 2. Link Video Demo

Video demonstrasi Final Project dapat diakses melalui Google Drive berikut:

**[Tonton Video Demo — Node yang Tahu Keadaan Tanahnya](https://drive.google.com/file/d/1cRPj930qyEoIq1kqnRlLIl3um3Hd_GYa/view?usp=sharing)**

## 3. Arsitektur Sistem

Arsitektur sistem yang dirancang:

`Node 2 (Sensor/LPN) → BLE Mesh → Node 3 (Relay/Friend) → BLE Mesh → Node 4 (Gateway Wi-Fi) → Wi-Fi/MQTT → Mosquitto → Node-RED + Model → Dashboard`

Jalur kendali balik:

`Node-RED → MQTT → Node 4 Gateway → BLE Mesh → Node 1 Pump (OnOff Server)`

Google Colab digunakan untuk pelatihan model Machine Learning, sedangkan inferensi pada sistem akhir direncanakan dilakukan melalui Node-RED.

## 4. Tabel Pemenuhan Rincian Pekerjaan

| No. | Pekerjaan sesuai slide | Bukti yang disertakan | Status berdasarkan bukti |
|---|---|---|---|
| 1 | Menghubungkan Node-RED ke Mosquitto, merekam data ke CSV, membangunkan Node 2, dan merekam kelas kering. | `04_Bukti_NodeRED/Flow_NodeRED_Lengkap.webp`, `02_Dataset/dataset_soil_moisture_raw.csv`, `01_Dokumentasi/Wiring_Rangkaian_Sistem.webp` | Flow Node-RED dan jalur pencatatan CSV terlihat. Data kelas kering tersedia. CSV merupakan transkripsi data yang diberikan, bukan ekspor mentah langsung dari Node-RED. |
| 2 | Merekam kelas lembap dan tergenang masing-masing 15 menit, menghitung rerata, simpangan baku, dan selisih, melatih model di Colab, serta mencatat akurasi. | `02_Dataset/dataset_soil_moisture_raw.csv`, `03_Machine_Learning/Soil_Moisture_ML.ipynb` | Data tiga kelas tersedia. Notebook menggunakan satu fitur `moisture`, bukan tiga fitur statistik yang diminta. Durasi 15 menit per kelas dan akurasi belum dapat diverifikasi. |
| 3 | Menyalin 12 angka model ke Function Node, menjalankan inferensi di Node-RED, menampilkan kelas di dashboard, dan memasang Catch Node. | `04_Bukti_NodeRED/Flow_NodeRED_Lengkap.webp`, `04_Bukti_NodeRED/Dashboard_Gauge_dan_Klasifikasi.webp`, `04_Bukti_NodeRED/Grafik_Kelembapan.webp` | Flow memperlihatkan node Exec/Python, Function kontrol pompa, MQTT Out `pompa/control`, Catch, gauge, grafik, dan status tanah. Dashboard memperlihatkan nilai 200 dengan label `lembap`. Penerapan tepat 12 angka model belum terverifikasi. |
| 4 | Menutup loop ke Node 1 melalui Mesh, mengembalikan Node 2 ke mode hemat daya, mengukur, melaporkan, dan merekam video. | `05_Bukti_ESP32/Node1_Pump_ON_OFF.webp`, `05_Bukti_ESP32/Node3_Relay_ON_OFF.webp`, `05_Bukti_ESP32/Node4_Gateway_Ready.webp`, `05_Bukti_ESP32/VSCode_Upload_4_Node.webp` | Serial Node 1 menampilkan PUMP READY serta PUMP ON/OFF. Node 3 menampilkan RELAY ON/OFF, Node 4 menampilkan GATEWAY READY, dan empat environment berhasil di-upload. Namun, bukti kendali otomatis dari prediksi ML sampai pompa melalui BLE Mesh belum terverifikasi. |

## 5. Dataset yang Didapatkan dan Analisis Hasil

Dataset diperoleh dari pembacaan sensor kelembapan tanah yang dikelompokkan menjadi tiga kondisi, yaitu tanah kering, tanah lembap, dan tanah basah/tergenang.

### 5.1 Tabel Dataset

| No. | Tanah Kering | Tanah Lembap | Tanah Basah/Tergenang |
|---:|---:|---:|---:|
| 1 | 105 | 14 | 86 |
| 2 | 250 | 125 | 48 |
| 3 | 306 | 91 | 419 |
| 4 | 332 | 210 | 986 |
| 5 | 268 | 225 | 688 |
| 6 | 144 | 240 | 656 |
| 7 | 129 | 208 | 784 |
| 8 | 128 | 49 | 528 |
| 9 | 162 | 0 | 304 |
| 10 | 174 | 94 | 218 |
| 11 | 167 | 381 | 16 |
| 12 | 179 | 402 | 0 |
| 13 | 147 | 391 | 90 |
| 14 | 160 | 370 | 75 |
| 15 | 169 | 353 | 0 |
| 16 | 176 | 358 | 11 |
| 17 | 165 | 336 | 0 |
| 18 | 165 | 317 | 0 |
| 19 | 150 | 313 | 36 |
| 20 | 143 | 307 | — |
| 21 | 144 | 299 | — |
| 22 | 2 | 288 | — |
| 23 | — | 300 | — |
| 24 | — | 289 | — |
| 25 | — | 289 | — |
| 26 | — | 285 | — |
| 27 | — | 279 | — |
| 28 | — | 275 | — |
| 29 | — | 274 | — |
| 30 | — | 272 | — |
| 31 | — | 266 | — |
| 32 | — | 272 | — |
| 33 | — | 265 | — |
| 34 | — | 82 | — |

**Keterangan:** Tanda (—) menunjukkan tidak terdapat data tambahan pada kelas tersebut, bukan nilai nol.

Jumlah keseluruhan data adalah 75 pembacaan, dengan rincian:

- Tanah kering: 22 data.
- Tanah lembap: 34 data.
- Tanah basah/tergenang: 19 data.

### 5.2 Analisis Statistik Dataset

Analisis statistik dilakukan untuk mengetahui karakteristik pembacaan sensor pada setiap kondisi tanah.

| Parameter | Kering | Lembap | Basah/Tergenang |
|---|---:|---:|---:|
| Jumlah data | 22 | 34 | 19 |
| Rata-rata (Mean) | 171,14 | 250,56 | 260,26 |
| Standar deviasi | 69,00 | 108,18 | 318,23 |
| Nilai minimum | 2 | 0 | 0 |
| Nilai maksimum | 332 | 402 | 986 |

*Catatan: Standar deviasi menggunakan perhitungan sampel.*

### 5.3 Analisis Hasil

Berdasarkan hasil pengolahan dataset, diperoleh karakteristik pembacaan sensor sebagai berikut:

1. **Tanah kering** memiliki rata-rata pembacaan sebesar 171,14 dengan rentang nilai 2–332. Data menunjukkan variasi pembacaan yang cukup besar.
2. **Tanah lembap** memiliki rata-rata sebesar 250,56 dengan rentang nilai 0–402. Pembacaan sensor juga menunjukkan variasi nilai.
3. **Tanah basah/tergenang** memiliki rata-rata sebesar 260,26 dengan rentang nilai 0–986. Kelas ini memiliki standar deviasi paling tinggi karena terdapat beberapa nilai pembacaan yang jauh berbeda dari nilai lainnya.

Hasil analisis menunjukkan bahwa ketiga kondisi tanah memiliki karakteristik pembacaan yang berbeda. Namun, terdapat nilai yang saling tumpang tindih antarkelas. Hal ini menunjukkan bahwa klasifikasi kondisi tanah tidak cukup ditentukan hanya berdasarkan satu nilai pembacaan sensor.

Dataset tersebut digunakan sebagai data awal untuk proses pelatihan dan pengujian model Machine Learning.

**Keterbatasan data:** Data yang tersedia belum dilengkapi timestamp atau bukti durasi pengambilan data selama 15 menit untuk setiap kelas. Oleh karena itu, pemenuhan ketentuan durasi pengambilan data belum dapat dipastikan.

## 6. Implementasi Machine Learning

Notebook `03_Machine_Learning/Soil_Moisture_ML.ipynb` memuat proses pelatihan model Machine Learning menggunakan algoritma Random Forest.

Tahapan yang terdapat pada notebook meliputi:

1. Membaca dataset `soil_moisture_dataset.csv`.
2. Memeriksa jumlah data, kelas, nilai kosong, dan statistik dataset.
3. Melakukan visualisasi menggunakan boxplot.
4. Melakukan encoding terhadap label kelas.
5. Membagi dataset menjadi data latih dan data uji dengan perbandingan 80:20.
6. Melatih model menggunakan `RandomForestClassifier(n_estimators=100, random_state=42)`.
7. Mengevaluasi model menggunakan accuracy, classification report, dan confusion matrix.
8. Menyimpan model dan Label Encoder dalam format `.pkl`.

**Catatan penting:** Notebook yang tersedia menggunakan satu fitur, yaitu `moisture`, dan algoritma Random Forest. Sementara itu, slide tugas meminta tiga fitur statistik berupa mean, standar deviasi, dan selisih, serta penerapan 12 angka model pada Function Node. Implementasi tersebut belum dapat dinyatakan selesai berdasarkan notebook dan bukti yang tersedia.

Notebook mengharapkan file `soil_moisture_dataset.csv` dengan kolom `moisture` dan `label`. File `02_Dataset/dataset_soil_moisture_raw.csv` perlu disesuaikan terlebih dahulu dengan format tersebut sebelum digunakan dalam pelatihan.

## 7. Link Google Colab

Notebook Google Colab — Soil Moisture ML:

[**Buka Notebook Google Colab**](https://colab.research.google.com/drive/19lr4OaWa7n7U3jXMI_XDpI1SUVKfH1fM?usp=sharing)

Notebook lokal juga disertakan pada:

`03_Machine_Learning/Soil_Moisture_ML.ipynb`

## 8. Bukti Dokumentasi

### 8.1 Foto Wiring Rangkaian

![Wiring rangkaian sistem](01_Dokumentasi/Wiring_Rangkaian_Sistem.webp)

Foto menunjukkan beberapa board ESP32, sensor kelembapan tanah pada media tanah, pompa DC, driver motor, relay, breadboard, dan kabel penghubung.

Detail pin tidak disimpulkan hanya dari foto, melainkan perlu merujuk pada kode dan wiring aktual.

### 8.2 Flow Node-RED

![Flow Node-RED](04_Bukti_NodeRED/Flow_NodeRED_Lengkap.webp)

Flow memperlihatkan topic `tanah/data`, pemrosesan data, pencatatan CSV, input Machine Learning, node Exec untuk `predict.py`, Debug, Catch, dashboard, Function `function_kontrol_pompa`, dan MQTT Out `pompa/control`.

### 8.3 Dashboard dan Grafik

**Dashboard Gauge dan Klasifikasi**

![Dashboard Gauge dan Klasifikasi](04_Bukti_NodeRED/Dashboard_Gauge_dan_Klasifikasi.webp)

Dashboard menampilkan nilai kelembapan 200 dan klasifikasi `lembap`.

**Grafik Kelembapan**

![Grafik Kelembapan](04_Bukti_NodeRED/Grafik_Kelembapan.webp)

Grafik menampilkan data dari topic `tanah/data`, termasuk titik bernilai 200 pada waktu yang terlihat di tooltip.

### 8.4 Hasil Node 1 — Pompa

![Serial monitor Node 1](05_Bukti_ESP32/Node1_Pump_ON_OFF.webp)

Serial monitor Node 1 menampilkan `NODE 1 - PUMP READY` dan perubahan status `PUMP ON` serta `PUMP OFF`.

Bukti tersebut menunjukkan firmware Node 1 dapat menampilkan perubahan status kendali pompa, tetapi belum membuktikan bahwa perubahan dipicu otomatis oleh hasil prediksi Machine Learning.

### 8.5 Bukti Node 3 — Relay

![Serial monitor Node 3](05_Bukti_ESP32/Node3_Relay_ON_OFF.webp)

Serial monitor Node 3 menunjukkan perubahan status relay ON/OFF.

### 8.6 Bukti Node 4 — Gateway

![Serial monitor Node 4](05_Bukti_ESP32/Node4_Gateway_Ready.webp)

Serial monitor Node 4 menampilkan status `GATEWAY READY`.

### 8.7 Bukti Upload ESP32

![Upload empat node ESP32](05_Bukti_ESP32/VSCode_Upload_4_Node.webp)

Dokumentasi menunjukkan empat environment ESP32 berhasil di-upload melalui PlatformIO.

### 8.8 Foto Dokumentasi Rangkaian

Foto dokumentasi rangkaian tambahan:

`01_Dokumentasi/Foto_Rangkaian.jpeg`

## 9. Cara Membuka Folder di VS Code

1. Ekstrak folder `Laporan_Final_Project_Node_Tanah` ke dalam folder proyek `Project_BLE_MESH_IRRIGATION`.
2. Buka terminal VS Code pada root proyek.
3. Jalankan perintah berikut:

```powershell
code Laporan_Final_Project_Node_Tanah
```

4. Buka file `README.md` untuk melihat laporan dan indeks dokumentasi.

Jika ingin menampilkan README laporan pada root proyek utama, jalankan:

```powershell
Copy-Item .\Laporan_Final_Project_Node_Tanah\README.md .\README.md -Force
```

**Perhatian:** Perintah tersebut akan mengganti README pada root proyek utama. Pastikan isinya sudah dicadangkan jika masih berisi dokumentasi lain.

## 10. Kesimpulan Sementara

Berdasarkan implementasi dan bukti dokumentasi yang tersedia, sistem telah memiliki beberapa komponen utama, yaitu empat node ESP32, jaringan BLE Mesh, komunikasi MQTT, flow Node-RED, dashboard pemantauan, dataset sensor, dan notebook Machine Learning.

Node 1 telah menunjukkan perubahan status pompa ON/OFF, Node 3 menunjukkan perubahan status relay, dan Node 4 menampilkan status gateway siap. Dashboard Node-RED juga telah menampilkan nilai kelembapan dan hasil klasifikasi.

Namun, masih terdapat beberapa bagian yang belum dapat diverifikasi sepenuhnya, yaitu penerapan tiga fitur statistik pada model, dokumentasi akurasi model, penerapan 12 angka model pada Function Node, kendali otomatis pompa melalui BLE Mesh berdasarkan prediksi Machine Learning, serta pengukuran mode hemat daya Node 2.

Dengan demikian, implementasi yang tersedia telah menunjukkan integrasi beberapa komponen utama sistem, tetapi pengujian keseluruhan alur otomatis masih perlu dilengkapi.

## 11. Struktur Folder

```text
Laporan_Final_Project_Node_Tanah/
├── README.md
├── 01_Dokumentasi/
│   ├── Foto_Rangkaian.jpeg
│   └── Wiring_Rangkaian_Sistem.webp
├── 02_Dataset/
│   ├── CATATAN_DATASET.md
│   └── dataset_soil_moisture_raw.csv
├── 03_Machine_Learning/
│   └── Soil_Moisture_ML.ipynb
├── 04_Bukti_NodeRED/
│   ├── Flow_NodeRED_Lengkap.webp
│   ├── Dashboard_Gauge_dan_Klasifikasi.webp
│   └── Grafik_Kelembapan.webp
├── 05_Bukti_ESP32/
│   ├── Node1_Pump_ON_OFF.webp
│   ├── Node3_Relay_ON_OFF.webp
│   ├── Node4_Gateway_Ready.webp
│   └── VSCode_Upload_4_Node.webp
└── 06_Referensi/
    └── Slide_Tugas_Final_Project.pdf
```
