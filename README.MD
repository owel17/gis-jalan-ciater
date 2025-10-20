# 🗺️ Peta Jalan Desa Ciater, Subang – GEOJSON

## 📖 Deskripsi
Proyek ini berisi data **peta jaringan jalan di Desa Ciater, Kabupaten Subang, Jawa Barat**, dalam format **GEOJSON**.  
Data dibuat untuk keperluan tugas praktikum mata kuliah **GIS (Geographic Information System)** dengan tipe data `LineString` untuk menggambarkan jalur setiap ruas jalan.

File utama bernama:
> `jalan_ciater.geojson`

---

## 🎯 Tujuan Pembuatan
Tujuan pembuatan file GeoJSON ini adalah untuk:
1. Mempelajari representasi data spasial menggunakan format **GeoJSON**.  
2. Menunjukkan kemampuan membuat dan memvalidasi data **LineString (garis)** pada peta digital.  
3. Menyimpan dan mengelola data spasial agar dapat diintegrasikan dengan **MongoDB** dan aplikasi berbasis web GIS.

---

## 📍 Lokasi Wilayah
- **Desa / Kelurahan:** Ciater  
- **Kecamatan:** Ciater  
- **Kabupaten:** Subang  
- **Provinsi:** Jawa Barat  
- **Koordinat Perkiraan:**  
  - Bujur (Longitude): 107.64° – 107.66°  
  - Lintang (Latitude): -6.74° – -6.73°

---

## 🛣️ Daftar Jalan yang Tercakup
| No | Nama Jalan          | Jenis Geometry | Keterangan                            |
|----|---------------------|----------------|---------------------------------------|
| 1  | Jalan Ciater Lama   | LineString     | Jalan utama desa menuju arah Sariater |
| 2  | Jalan Sariater      | LineString     | Akses menuju kawasan wisata Sariater  |
| 3  | Jalan Lembah Sarimas| LineString     | Jalan dalam area perumahan dan villa  |
| 4  | Jalan Villa Cemp    | LineString     | Jalan lingkungan di sekitar villa     |
| 5  | Jalan Raya Ciater   | LineString     | Jalan besar penghubung antar desa     |
