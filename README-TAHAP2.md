# GAFA Konveksi & Sablon: Tahap 2 (struktur project & database)

## 1. Buat project Laravel baru (kalau belum ada)
```bash
composer create-project laravel/laravel gafa-konveksi
cd gafa-konveksi
```

## 2. Salin file dari ZIP ini ke project
Salin folder `app/`, `database/`, `tests/` (timpa `app/Models/User.php`).
Migration bawaan `users` tetap dipakai; migration `add_role_to_users` menambah kolom `role`.

## 3. Konfigurasi `.env`
```env
APP_NAME="GAFA Konveksi & Sablon"
APP_URL=http://localhost:8000
APP_LOCALE=id
APP_TIMEZONE=Asia/Jakarta

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gafa_konveksi
DB_USERNAME=root
DB_PASSWORD=

ADMIN_EMAIL=admin@gafa.test
ADMIN_PASSWORD=ganti-dengan-password-kuat
```
Buat database kosong `gafa_konveksi` di MySQL dulu.

Tambahkan disk private di `config/filesystems.php` (dalam array `'disks'`), untuk file desain pelanggan:
```php
'private' => [
    'driver' => 'local',
    'root' => storage_path('app/private'),
    'serve' => false,
    'throw' => true,
],
```

## 4. Jalankan
```bash
php artisan migrate:fresh --seed
php artisan test
```

## Cara menguji
- `php artisan test` harus hijau (6 test di `DatabaseStructureTest`).
- `php artisan tinker` lalu `App\Models\Product::with('category')->get()` harus menampilkan 6 produk contoh.
- Login admin nanti (Tahap 6): email dan password dari `.env`.
