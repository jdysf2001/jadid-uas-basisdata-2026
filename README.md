# Proyek UAS Basis Data 2026  
Nama: Mohammad Jadid  
NIM: 20240801304  
Mata Kuliah: Basis Data  
Judul Tugas: Pengembangan Sistem Informasi Rumah Sakit

Proyek ini merupakan pengembangan aplikasi Sistem Informasi Rumah Sakit berbasis Laravel yang dijalankan menggunakan Docker. Sistem ini memanfaatkan MinIO sebagai media penyimpanan berkas dan Metabase sebagai alat analisis serta visualisasi data.

---

## Teknologi yang Digunakan

- Laravel sebagai framework utama  
- Docker dan Docker Compose  
- MariaDB untuk basis data  
- MinIO sebagai object storage  
- Metabase untuk dashboard analitik  
- Livewire dan Filament untuk antarmuka aplikasi

---

## Struktur Layanan pada Docker

- php → menjalankan aplikasi Laravel  
- nginx → web server  
- db → database MariaDB  
- minio → penyimpanan objek  
- metabase → visualisasi data

---

## Instalasi Metabase

Tambahkan konfigurasi berikut ke dalam file `docker-compose.yml`:

```yaml
metabase:
  image: metabase/metabase:latest
  container_name: ${COMPOSE_PROJECT_NAME}_metabase
  hostname: metabase
  ports:
    - "3000:3000"
  environment:
    MB_DB_TYPE: h2
    MB_DB_FILE: /metabase-data/metabase.db
    MB_SITE_NAME: "Hospital Analytics - ${PROJECT_NAME}"
    MB_EMOJI_IN_LOGO: false
  volumes:
    - ./metabase/data:/metabase-data
  depends_on:
    - db
  restart: unless-stopped
```

---

## Instalasi MinIO

Tambahkan service MinIO pada `docker-compose.yml`:

```yaml
minio:
  image: minio/minio:latest
  container_name: ${COMPOSE_PROJECT_NAME}_minio
  restart: unless-stopped
  ports:
    - "9000:9000"
    - "9001:9001"
  environment:
    MINIO_ROOT_USER: minioadmin
    MINIO_ROOT_PASSWORD: minioadmin
  volumes:
    - ./minio/data:/data
  command: server /data --console-address ":9001"
```

Jalankan seluruh container:

```bash
docker-compose down
docker-compose up -d
```

---

## Akses MinIO

- URL : http://localhost:9000  
- Username : minioadmin  
- Password : minioadmin  

Buat bucket baru dengan nama: `uasbasisdata`.

---

## Integrasi MinIO dengan Laravel

Masuk ke container aplikasi:

```bash
docker exec -it uas-basisdata_php sh
```

Install library S3:

```bash
composer require league/flysystem-aws-s3-v3 "^3.0"
```

Tambahkan konfigurasi berikut pada `config/filesystems.php`:

```php
'minio' => [
    'driver' => 's3',
    'key' => env('MINIO_ACCESS_KEY'),
    'secret' => env('MINIO_SECRET_KEY'),
    'region' => env('MINIO_REGION'),
    'bucket' => env('MINIO_BUCKET'),
    'endpoint' => env('MINIO_ENDPOINT'),
    'use_path_style_endpoint' => true,
    'visibility' => 'public',
],
```

Tambahkan pada file `.env`:

```env
FILESYSTEM_DISK=minio

MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_REGION=us-east-1
MINIO_BUCKET=uasbasisdata
MINIO_ENDPOINT=http://minio:9000
MINIO_URL=http://localhost:9000
MINIO_USE_PATH_STYLE_ENDPOINT=true
```

---

## Perubahan Database

Tambahkan kolom upload gambar pada tabel rumah sakit:

```php
$table->string('upload_gambar')->nullable();
```

---

## Pembuatan Modul CRUD

```bash
dcm RumahSakit
dcm Poliklinik
dcm Pasien
dcm Dokter
dcm Obat
dcm JadwalPraktek
dcm Kunjungan
dcm Resep
```

---

## Konfigurasi Upload pada Filament

```php
Forms\Components\FileUpload::make('upload_gambar')
    ->disk('minio')
    ->visibility('public')
    ->image()
    ->maxSize(2048),
```

---

## Integrasi Metabase

1. Buka http://localhost:3000  
2. Login ke Metabase  
3. Tambahkan koneksi database MySQL  
4. Buat dashboard berdasarkan tabel RumahSakit

---

## Build Ulang Aplikasi

```bash
docker-compose down
docker-compose build --no-cache php
docker-compose up -d
```

---

## Akses Sistem

```
http://nama-project.test
```

# jadid-uas-basisdata-2026
