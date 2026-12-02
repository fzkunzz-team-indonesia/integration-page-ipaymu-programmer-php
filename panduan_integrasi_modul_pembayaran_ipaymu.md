# Panduan Integrasi & Arsitektur Modul Pembayaran iPaymu

Dokumentasi ini menjelaskan cara penggunaan modul pembayaran iPaymu menggunakan array `$_SESSION["dataset"]`, pengaturan endpoint *webhook/callback* JSON, serta bedah arsitektur lengkap seluruh folder dan file di dalam paket `integrationpagepayipaymu`.

---

## 1. Pengaturan Session pada Halaman Order / Checkout

Pastikan `session_start();` sudah dijalankan dan file modul/router sudah di-include di halaman order Anda. Atur variabel `$_SESSION["dataset"]` dan panggil fungsi `integrationpagepayipaymu()` seperti contoh berikut:

```php
<?php
session_start();
// Pastikan file modul/router sudah di-include sebelum memanggil fungsi
// require_once 'integrationpagepayipaymu/modules/integrationcode/modulesmodel.php';

$_SESSION["dataset"] = [
    "dataclient" => [
        "email" => $email,
        "name"  => $name,
        "phone" => $phone,
        "ref"   => uniqid(),
    ],
    "dataurlcallback" => [
        "notifyurl" => "https://duitaku.com/hookku",
        "cancelurl" => "https://example.com/callback/cancel",
        "returnurl" => "https://example.com/callback/return",
    ],
    "dataproduct" => [
        [
            "product"  => "Paket Data 10GB",
            "harga"    => 10000,
            "quantity" => 1,
        ],
    ],
    "dataopsional" => [
        "catatan" => "Pengiriman instan",
    ],
];

// Jalankan fungsi integrasi halaman pembayaran iPaymu
integrationpagepayipaymu();
```

> **Catatan:** Pastikan URL pada `"notifyurl"` (misalnya `https://duitaku.com/hookku`) mengarah ke endpoint callback yang dapat diakses secara publik lewat internet.

---

## 2. Pengaturan File Callback (Penerima Webhook JSON)

Pada file tujuan yang didaftarkan di `"notifyurl"`, gunakan kode berikut untuk menangkap, memvalidasi, dan mengambil data dari payload JSON yang diteruskan oleh sistem:

```php
<?php
header('Content-Type: application/json');

$rawInput = file_get_contents('php://input');
$payload  = json_decode($rawInput, true);

if (!is_array($payload)) {
    http_response_code(400);
    echo json_encode(['status' => 'error', 'message' => 'Payload JSON tidak valid']);
    exit;
}

// Ambil data dari payload yang dikirim
$nama = $payload["dataset"]['dataclient']['name'] ?? '';
$ref  = $payload["dataset"]['dataclient']['ref'] ?? '';

// Contoh penyimpanan log atau proses update database
file_put_contents("data.txt", $nama);

// Berikan respons JSON sukses agar server pengirim tahu callback telah diterima
http_response_code(200);
echo json_encode([
    'status'  => 'success',
    'message' => 'Callback berhasil diproses'
]);
exit;
```

---

## 3. Peta Lengkap Struktur Direktori

```text
integrationpagepayipaymu/
├── .htaccess                                    # Aturan keamanan & URL rewriting Apache
├── router.php                                   # Pengendali routing URL & akses halaman
├── testorder.php                                # Contoh halaman checkout / inisiasi transaksi
├── hookku.php                                   # Contoh endpoint penerima webhook/callback
└── modules/
    ├── config/                                  # [FOKUS UTAMA] Konfigurasi kredensial & environment
    │   ├── .configkey                           # File penyimpanan nilai rahasia (API Key & VA)
    │   └── configkey.php                        # Script pembaca & parser konfigurasi
    ├── integrationcode/
    │   └── modulesmodel.php                     # Core engine: fungsi integrationpagepayipaymu() & API cURL
    ├── basecheckout/                            # Direktori penyimpanan sementara JSON transaksi
    └── callbackmaincode/
        └── urlcallback.php                      # Penerima webhook resmi dari iPaymu & forwarder ke notifyurl
```

---

## 4. Penjelasan Rinci Folder `modules/config/`

Folder `modules/config/` merupakan pusat penyimpanan dan pemuatan kredensial API iPaymu agar tidak ditulis langsung (*hardcode*) di dalam logika aplikasi. Di dalamnya terdapat dua file utama:

### A. `modules/config/.configkey`
* **Fungsi Utama:** Bertindak sebagai file *environment* privat (mirip `.env`) yang menyimpan pasangan *key-value* untuk kredensial akun iPaymu dan mode lingkungan (Sandbox / Production).
* **Alasan Menggunakan Awalan Titik (`.`):** Secara default pada server web berbasis Linux/Apache, file yang diawali tanda titik dianggap sebagai *hidden file* dan diproteksi oleh `.htaccess` agar tidak dapat diakses langsung melalui browser oleh publik.
* **Parameter yang Dikonfigurasi:**
  * **VA (Virtual Account):** Nomor identifikasi merchant dari dashboard iPaymu.
  * **API Key:** Kunci otentikasi rahasia untuk menghasilkan *signature* HMAC SHA-256 saat melakukan *request* ke server iPaymu.
  * **URL / Mode Environment:** Menentukan endpoint API yang digunakan, apakah mengarah ke server uji coba (`https://sandbox.ipaymu.com/api/v2/...`) atau server produksi (`https://my.ipaymu.com/api/v2/...`).

### B. `modules/config/configkey.php`
* **Fungsi Utama:** Bertindak sebagai *loader* dan *parser* yang membaca isi file `.configkey` dari sistem file server, lalu memuatnya ke dalam variabel PHP (`$_ENV` atau konstanta/variabel global) agar siap dipakai oleh `modulesmodel.php` maupun `urlcallback.php`.
* **Cara Kerja Teknis:**
  1. **Resolusi Path:** Menggunakan `$_SERVER['DOCUMENT_ROOT']` atau `__DIR__` untuk memastikan lokasi file `.configkey` ditemukan secara akurat dari direktori mana pun script dipanggil.
  2. **Validasi Keberadaan File:** Mengecek apakah file `.configkey` tersedia dan dapat dibaca (`file_exists` / `is_readable`).
  3. **Parsing Baris demi Baris:** Membaca setiap baris teks di `.configkey`, mengabaikan baris kosong atau komentar (`#`), memecah string berdasarkan pemisah `=` (`explode('=', $line, 2)`), membersihkan spasi berlebih (`trim()`), lalu menyimpannya ke dalam array `$_ENV` (misalnya `$_ENV['IPAYMU_VA']` dan `$_ENV['IPAYMU_APIKEY']`).

---

## 5. Penjelasan Lengkap Seluruh Folder & File Lainnya

### A. Root Directory
* **`.htaccess`:**
  * Mengatur *URL Rewriting* menggunakan `mod_rewrite` sehingga URL terlihat bersih tanpa ekstensi `.php` (misalnya `/hookku` otomatis diarahkan ke `hookku.php`).
  * Memblokir akses langsung ke folder sensitif (`modules/`, `.configkey`, serta file JSON di `modules/basecheckout/`) dari browser.
  * Meneruskan *request* halaman pembayaran ke `router.php`.
* **`router.php`:**
  * Menjadi pintu gerbang utama untuk menampilkan antarmuka halaman pembayaran (*payment page*).
  * Membaca segmen URL (`$_GET`) untuk mencocokkan ID sesi transaksi yang tersimpan di `modules/basecheckout/`, lalu merender tampilan pilihan metode pembayaran (Virtual Account, QRIS, E-Wallet, dll.).
* **`testorder.php`:**
  * File simulasi alur pemesanan dari sisi *client/merchant*.
  * Berisi form atau inisialisasi struktur array `$_SESSION["dataset"]` (`dataclient`, `dataurlcallback`, `dataproduct`, `dataopsional`) dan memanggil fungsi `integrationpagepayipaymu()`.
* **`hookku.php`:**
  * Contoh file endpoint tujuan (`notifyurl`) yang dimiliki oleh sistem utama Anda.
  * Menerima terusan data JSON dari `urlcallback.php`, melakukan validasi `json_decode(file_get_contents('php://input'), true)`, dan memproses logika bisnis akhir (seperti mencatat nama pembeli ke file/database).

### B. Folder `modules/integrationcode/`
* **`modulesmodel.php`:**
  * Merupakan inti mesin integrasi yang mendefinisikan fungsi `integrationpagepayipaymu()`.
  * **Alur Kerja `modulesmodel.php`:**
    1. Memuat konfigurasi dari `modules/config/configkey.php`.
    2. Memvalidasi kelengkapan data di `$_SESSION["dataset"]`.
    3. Membuat file penyimpanan sementara berformat `<SessionID>.json` di dalam folder `modules/basecheckout/` yang berisi salinan lengkap `dataset` beserta metadata transaksi.
    4. Menyusun *header* otentikasi iPaymu v2 (enkripsi SHA-256 pada body request + HMAC-SHA256 menggunakan API Key).
    5. Mengirim permintaan ke API iPaymu via `cURL` (termasuk menyisipkan URL `urlcallback.php` sebagai penerima notifikasi resmi dari iPaymu).
    6. Menghapus `$_SESSION["dataset"]` setelah transaksi berhasil diinisiasi agar tidak terjadi duplikasi saat halaman di-*refresh*, lalu mengarahkan pengguna ke halaman pembayaran.

### C. Folder `modules/basecheckout/`
* **Fungsi Utama:** Direktori penyimpanan sementara (*temporary storage*) berbasis file JSON (`<SessionID>.json`).
* **Mengapa Dibutuhkan:** Ketika server iPaymu mengirimkan webhook pembayaran sukses di latar belakang, server iPaymu tidak membawa cookie sesi browser pembeli. Dengan menyimpan `dataset` ke file `<SessionID>.json` saat checkout dibuat, `urlcallback.php` dapat membaca kembali detail lengkap pesanan (`dataclient`, `dataproduct`, dan `notifyurl` tujuan) berdasarkan referensi transaksi yang masuk, lalu menghapus (`unlink`) file JSON tersebut setelah proses selesai.

### D. Folder `modules/callbackmaincode/`
* **`urlcallback.php`:**
  * Endpoint perantara (*middleware webhook*) yang didaftarkan langsung ke server iPaymu saat transaksi dibuat.
  * **Alur Kerja `urlcallback.php`:**
    1. Menerima notifikasi pembayaran (status berhasil/pending/expired) dari server iPaymu.
    2. Mencari dan membaca file `<SessionID>.json` yang sesuai di dalam `modules/basecheckout/`.
    3. Menggabungkan status transaksi dari iPaymu dengan data asli `dataset` milik transaksi tersebut.
    4. Mengirimkan ulang (*forwarding*) seluruh gabungan payload JSON tersebut via `cURL` POST ke URL yang Anda daftarkan pada `$_SESSION["dataset"]["dataurlcallback"]["notifyurl"]` (misalnya `https://duitaku.com/hookku`).
    5. Membersihkan file sementara di `modules/basecheckout/` jika status transaksi sudah final.

---

## 6. Ringkasan Alur Kerja End-to-End

1. **Inisiasi (`testorder.php`):** Sistem mengisi `$_SESSION["dataset"]` dan memanggil `integrationpagepayipaymu()`.
2. **Kredensial & Proses API (`configkey.php` + `.configkey` → `modulesmodel.php`):** Sistem membaca VA & API Key, menyimpan snapshot data ke `modules/basecheckout/<SessionID>.json`, dan menghubungi API iPaymu.
3. **Pembayaran (`router.php`):** Pembeli diarahkan ke halaman pembayaran dan menyelesaikan transaksi.
4. **Webhook & Forwarding (`urlcallback.php` → `hookku.php`):** iPaymu mengirim notifikasi ke `urlcallback.php` → `urlcallback.php` mengambil data dari `basecheckout/` → meneruskan JSON lengkap ke `notifyurl` (`hookku.php`) → `hookku.php` memvalidasi JSON dan memproses pesanan Anda.