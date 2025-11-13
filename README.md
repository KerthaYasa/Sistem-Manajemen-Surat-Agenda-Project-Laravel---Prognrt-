# 📂 Sistem Manajemen Surat & Agenda Kegiatan

> 🧩 **Project UAS PROGNET - Laravel 12**  
> Dibuat oleh **I Komang Cahya Kertha Yasa**  
> Jurusan **Teknologi Informasi – Universitas Udayana**  

---

## 🧠 Deskripsi Proyek
Aplikasi ini merupakan sistem manajemen surat masuk, surat keluar, dan agenda kegiatan yang **dibangun menggunakan Laravel**.  
Proyek ini dirancang untuk memudahkan pengelolaan arsip surat serta jadwal kegiatan organisasi secara **terstruktur dan relasional**.

---

## 🚀 Fitur Utama

✅ Autentikasi & Role User (Admin, Staff)  
✅ CRUD Surat Masuk dan Surat Keluar  
✅ CRUD Kategori Surat  
✅ CRUD Jenis Agenda  
✅ CRUD Agenda Kegiatan  
✅ Upload File Lampiran (PDF/DOC)  
✅ Relasi antar entitas sesuai ERD  
✅ API berbasis Token (Laravel Sanctum)  
✅ Dashboard ringkasan data  
✅ Middleware berbasis Role (role-based access)

---

## 🧱 Struktur Database (Ringkasan)

| **Tabel** | **Deskripsi** | **Relasi Utama** |
|------------|----------------|------------------|
| `users` | Menyimpan data pengguna aplikasi | 1–∞ dengan surat & agenda |
| `kategori_surats` | Jenis kategori surat | 1–∞ dengan surat masuk & keluar |
| `jenis_agendas` | Jenis kegiatan / agenda | 1–∞ dengan agenda_kegiatans |
| `surat_masuks` | Data surat masuk | ∞–1 ke kategori, ∞–1 ke user |
| `surat_keluars` | Data surat keluar | ∞–1 ke kategori, ∞–1 ke user |
| `agenda_kegiatans` | Jadwal kegiatan terkait surat | ∞–1 ke jenis_agenda, surat_masuk/keluar, user |

📎 **ERD Project:**  
[Klik di sini untuk melihat ERD (Entity Relationship Diagram)]("D:\Documents\Downloads\image_2025-11-13_11-45-23.png") *(Tambahkan gambar ERD-mu ke folder `public/assets/` lalu sesuaikan tautan ini)*

---

## ⚙️ Teknologi yang Digunakan

| Teknologi | Versi | Keterangan |
|------------|--------|-------------|
| Laravel | 12.x | Framework utama |
| MySQL | 8.x | Database relasional |
| Laravel Breeze | - | Autentikasi Blade |
| Laravel Sanctum | - | API Token |
| Tailwind CSS | - | Desain tampilan |
| Postman | - | Testing API |
