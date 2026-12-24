# TitipJajan - Web + Android

Project Capacitor untuk membungkus website TitipJajan menjadi APK Android, tanpa mengubah alur data website.

## Konfigurasi

- Nama aplikasi: TitipJajan
- Package ID: `my.catatanqu.titipjajan`
- Folder web: `www`
- API: `https://catatanqu.my.id/api.php`

## Build APK melalui GitHub

1. Buat repository GitHub baru.
2. Upload seluruh isi folder proyek ini ke branch `main` (termasuk folder `.github`).
3. Buka tab **Actions** pada repository.
4. Pilih workflow **Build TitipJajan APK** lalu klik **Run workflow**. Workflow juga berjalan otomatis setiap push ke `main`.
5. Setelah selesai, buka hasil workflow dan unduh artifact **TitipJajan-APK**.
6. Ekstrak ZIP artifact; file instalasinya bernama `app-debug.apk`.

APK debug dapat dipasang langsung untuk pengujian. Untuk distribusi resmi/Play Store, buat build release dan gunakan keystore milik sendiri.

## Sinkronisasi website

File `www/index.html` adalah file HTML yang disiapkan untuk Android sekaligus website. Perubahan utamanya adalah API URL menjadi alamat HTTPS penuh.

Untuk memperbarui website, backup file website lama, lalu unggah isi `www/index.html` ke lokasi halaman utama website (misalnya `public_html/index.html`). Jangan menghapus `api.php` atau database server.

## PENTING: CORS pada server API

Aplikasi Capacitor memuat halaman dari origin `https://localhost`. Browser mengirim preflight OPTIONS karena API memakai header `X-App-Pin` dan `Content-Type: application/json`.

Pastikan `api.php` mengizinkan origin website dan origin Capacitor. Letakkan blok CORS berikut di bagian paling atas `api.php`, sebelum output apa pun, dan sesuaikan bila server sudah memiliki kebijakan CORS sendiri:

```php
<?php
$allowedOrigins = [
    'https://catatanqu.my.id',
    'https://www.catatanqu.my.id',
    'https://localhost'
];

$origin = $_SERVER['HTTP_ORIGIN'] ?? '';
if (in_array($origin, $allowedOrigins, true)) {
    header('Access-Control-Allow-Origin: ' . $origin);
    header('Vary: Origin');
}
header('Access-Control-Allow-Methods: GET, POST, OPTIONS');
header('Access-Control-Allow-Headers: Content-Type, X-App-Pin');

if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
    http_response_code(204);
    exit;
}
```

Jangan menambahkan `Access-Control-Allow-Credentials: true` karena aplikasi ini tidak menggunakan cookie untuk autentikasi PIN. Jika `api.php` sudah mengirim header CORS, gabungkan aturan tersebut agar tidak ada header duplikat.

## Catatan

- Tampilan memakai Tailwind CDN, Lucide CDN, dan Google Fonts; koneksi internet diperlukan untuk memuat aset tersebut.
- Data transaksi tetap berada di database server. PIN perangkat disimpan di localStorage aplikasi.
- Ekspor CSV/JSON dan pemilihan file restore perlu diuji pada beberapa perangkat Android karena perilaku unduhan/pemilih file bergantung pada WebView.
- File `api.php` belum disertakan. Periksa dan sesuaikan CORS di server sebelum pengujian APK.
