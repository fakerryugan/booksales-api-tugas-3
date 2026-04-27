# Tugas 3: Migrasi ke API & Output JSON

**Nama:** Fatkur Rohman Irham  
**Kampus:** Politeknik Negeri Banyuwangi  

## Detail Tugas & Instruksi yang Dikerjakan

Berikut adalah instruksi tugas yang telah diselesaikan dalam repositori ini:
1. **Menggunakan API**: Mengubah arsitektur project untuk berfokus sebagai REST API.
2. **Memindahkan Routing**: Semua rute (routes) yang berinteraksi dengan data telah dipindahkan ke file `routes/api.php`.
3. **Konfigurasi Controller**: Mengatur ulang struktur Controller (`BookController`, `AuthorController`, dll.) agar menampilkan output berupa JSON.
4. **Testing Postman**: Implementasi pengujian endpoint menggunakan aplikasi POSTMAN.
5. **Menghapus File Views**: Menghapus file view (Tampilan UI) sebelumnya karena fokus pembelajaran diarahkan sepenuhnya ke API.

---

## Dokumentasi Hasil Code

### 1. File `routes/api.php`
<img width="498" height="328" alt="Screenshot 2026-04-27 080024" src="https://github.com/user-attachments/assets/bd8b4dd9-f34d-40d6-adea-c96ec60b2963" />


### 2. File `BookController.php`
<img width="504" height="495" alt="Screenshot 2026-04-27 080055" src="https://github.com/user-attachments/assets/c9931de3-0e9c-4c1f-be18-9f6a9326af3a" />


### 3. File `AuthorController.php`
<img width="526" height="467" alt="Screenshot 2026-04-27 080040" src="https://github.com/user-attachments/assets/a3e5789b-fd42-4bb3-a71a-6479e0e6f0e8" />


---

## Dokumentasi Testing POSTMAN


### 1. Endpoint Get Books (`GET /api/book`)
<img width="710" height="431" alt="image" src="https://github.com/user-attachments/assets/b451c60c-4b29-4079-ad93-617f95ba4cdc" />


### 2. Endpoint Get Authors (`GET /api/authors`)
<img width="720" height="423" alt="image" src="https://github.com/user-attachments/assets/3788bb23-862a-4f8c-be95-8a8a1b819cbe" />

---

## Cara Menjalankan Project (Local)

1. Clone repositori ini.
2. Buka terminal/CMD, lalu jalankan perintah instalasi dependency:
   ```bash
   composer install
   ```
3. Copy file konfigurasi environment:
   ```bash
   cp .env.example .env
   ```
   *(Lalu sesuaikan konfigurasi database jika diperlukan memuat dari Database).*
4. Generate *application key*:
   ```bash
   php artisan key:generate
   ```
5. Jalankan lokal server:
   ```bash
   php artisan serve
   ```
6. Buka Postman dan lakukan test menggunakan `http://127.0.0.1:8000/api/{endpoint}`.
