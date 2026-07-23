# Pertemuan 3

> **Penyelamatan Raspberry Pi 5, Migrasi ke ESP32, dan Perancangan Sistem**

---

## Informasi Pertemuan

| Field               | Nilai               |
| ------------------- | ------------------- |
| **Tanggal**         | 20 Juli 2026        |
| **Waktu**           | 09.30 – 14.00 WIB   |
| **Lokasi**          | Ruang F1.2          |
| **Jenis Pertemuan** | Kerja Praktik Lapangan |
| **Pimpinan Rapat**  | Ketua Komunitas     |
| **Notulis**         | -                   |

---

## Agenda

1. Mencopot Raspberry Pi 5 dengan aman.
2. Flash SD card menggunakan Raspberry Pi Imager.
3. Tes sensor & servo pada Raspberry Pi 5.
4. Migrasi ke ESP32.
5. Pembuatan backend & frontend sistem.

---

## Diskusi

Pertemuan ketiga merupakan lanjutan dari permasalahan Raspberry Pi 5 pada pertemuan sebelumnya, sekaligus menjadi titik awal pengembangan sistem secara keseluruhan.

### 1. Mencopot Raspberry Pi 5

Ketua komunitas membawa alat restorasi HP untuk mencopot Raspberry Pi 5 yang sebelumnya tidak bisa dilepas dengan aman. Dengan alat tersebut, Raspberry Pi 5 berhasil dicopot tanpa kerusakan fisik.

---

### 2. Flash SD Card

Setelah Raspberry Pi 5 berhasil dilepas, dilakukan flashing SD card menggunakan **Raspberry Pi Imager** untuk menyiapkan sistem operasi yang baru.

---

### 3. Tes Sensor & Servo

Pengujian sensor dan servo dilakukan langsung pada Raspberry Pi 5, namun perangkat tidak terdeteksi. Ditemukan bahwa package Python pada Raspberry Pi 5 masih terlalu baru sehingga belum kompatibel dengan library sensor yang tersedia.

---

### 4. Migrasi ke ESP32

Karena kendala kompatibilitas pada Raspberry Pi 5, diputuskan untuk beralih menggunakan **ESP32** sebagai pengganti. Setelah migrasi, seluruh sensor dan servo dapat dijalankan secara normal tanpa kendala.

---

### 5. Pembuatan Backend & Frontend

Dimulai perancangan dan pengembangan sistem dengan spesifikasi sebagai berikut:

| Komponen | Teknologi |
|----------|-----------|
| **Backend** | Golang |
| **Frontend** | Shadcn UI |
| **Komunikasi Real-time** | WebSocket |
| **Protokol IoT** | MQTT (telemetri) |
| **Database** | PostgreSQL |

Data dari sensor dikirimkan melalui protokol **MQTT**, kemudian diterima oleh backend Golang untuk disimpan ke database **PostgreSQL** dan disajikan secara real-time ke frontend melalui **WebSocket**.

---

## Masalah yang Ditemukan

| Masalah | Penyebab | Dampak | Prioritas |
|---------|----------|--------|-----------|
| Sensor & servo tidak terdeteksi di Raspberry Pi 5 | Package Python terlalu baru, belum kompatibel dengan library sensor | Raspberry Pi 5 tidak dapat digunakan untuk pembacaan sensor | Tinggi |
| Raspberry Pi 5 macet di tempatnya (dari pertemuan sebelumnya) | Pemasangan terlalu kencang | Risiko kerusakan fisik | Tinggi |

---

## Keputusan yang Diambil

| Keputusan | Penanggung Jawab | Tenggat |
|-----------|-----------------|---------|
| Raspberry Pi 5 berhasil dicopot menggunakan alat restorasi HP | Ketua | Terselesaikan |
| Migrasi pembacaan sensor dari Raspberry Pi 5 ke ESP32 | Seluruh Anggota | Pertemuan ini |
| Backend menggunakan Golang dengan database PostgreSQL | Divisi Programming | Sedang dikerjakan |
| Frontend menggunakan Shadcn UI dengan WebSocket | Divisi Programming | Sedang dikerjakan |
| Komunikasi data sensor menggunakan protokol MQTT | Divisi IoT | Sedang dikerjakan |

---

## Tindak Lanjut

- [ ] Melanjutkan pengembangan backend Golang dan integrasi MQTT.
- [ ] Melanjutkan pengembangan frontend dengan Shadcn UI dan WebSocket.
- [ ] Menyiapkan skema database PostgreSQL untuk penyimpanan data telemetri.
- [ ] Mendokumentasikan konfigurasi ESP32 untuk pembacaan sensor dan servo.

---

## Daftar Hadir

| Nama | NIM | Kehadiran | Tanda Tangan |
| ---- | --- | --------- | ------------ |
| Rifky Dio Arianto | 22161562050 | - | - |
| Cikal Dwi Dyanto | 22161562064 | - | - |
| Muhammad Fahrur Ainuri | 22187203018 | - | - |
| Azhar Firmansyah | 24161562079 | - | - |
| Muhammad Khafidz M | 24161562067 | - | - |
| M. Daffa Rizantha | 24161562075 | - | - |
| M. Yunus Afandi | 25161562063 | - | - |
| Raditya Tegar Abdi R. | 25161562091 | - | - |
| M. Dwiki Rozak | 25161562021 | - | - |
| Alvin Widiantara | 25161562037 | - | - |
| Fahmi Nur Fadillah | 25161562034 | - | - |
| M. Farid Firdaus | 25161562079 | - | - |
| M. Sutan Syahrul | 24161562047 | - | - |
| Maheswara Puwa Hadi G. | 25183207039 | - | - |
| Yusril Ihza Shidiq | 24161562065 | - | - |
| Muhamad Soleh Hudin | 24161562055 | - | - |

---

## Foto Dokumentasi

> Lampirkan foto kegiatan rapat, diskusi, serta dokumentasi bersama seluruh peserta.

---

## Ringkasan Pertemuan

Pertemuan ketiga berhasil menyelesaikan masalah Raspberry Pi 5 yang macet menggunakan alat restorasi HP yang dibawa ketua. Setelah berhasil dicopot, SD card di-flash menggunakan Raspberry Pi Imager, namun pengujian sensor dan servo gagal karena package Python pada Raspberry Pi 5 belum kompatibel dengan library sensor yang ada. Sebagai solusi, dilakukan migrasi ke **ESP32** yang berhasil menjalankan seluruh sensor dan servo secara normal. Pada pertemuan ini juga dimulai perancangan sistem secara keseluruhan: backend **Golang** dengan database **PostgreSQL**, frontend **Shadcn UI** dengan **WebSocket**, dan komunikasi data sensor melalui protokol **MQTT**.
