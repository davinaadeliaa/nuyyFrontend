# Frontend (Laravel 12)

Frontend aplikasi Inventory Management System menggunakan **Laravel 12** dan terhubung ke backend melalui REST API.

---

## 🛠️ Requirements

Pastikan sudah terinstall:

* PHP >= 8.1
* Composer
* Git (opsional)

---

## 🚀 Instalasi & Menjalankan Frontend

### 1️⃣ Masuk ke folder frontend

```bash
cd frontend_web
```

---

### 2️⃣ Install dependency

```bash
composer install
```

---

### 3️⃣ Copy file environment

```bash
cp .env.example .env
```

---

### 4️⃣ Generate application key

```bash
php artisan key:generate
```

---

### 5️⃣ Konfigurasi API URL (`.env`)

Pastikan backend sudah berjalan, lalu atur API URL:

```env
API_URL=http://localhost:8000
```

---

### 6️⃣ Jalankan server frontend

```bash
php artisan serve --port=8001
```

📌 Aplikasi frontend dapat diakses melalui:

```
http://localhost:8001
```

---

## ✨ Fitur Frontend

* Manajemen Category (CRUD)
* Manajemen Product (CRUD)
* Konsumsi REST API dari backend
* Menampilkan validasi dan error dari API

---

## 📌 Catatan

* Frontend **tidak langsung mengakses database**
* Semua data diambil dari backend API
* Backend **wajib dijalankan terlebih dahulu**

---

## 👨‍💻 Author

Nama: Davina Adelia Suhendar
Framework: Laravel 12
