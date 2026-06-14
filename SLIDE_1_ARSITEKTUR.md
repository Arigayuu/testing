# SLIDE 1: ARSITEKTUR ADMIN PANEL

## Judul Slide
**Admin Panel Architecture & System Overview**

---

## Konten Slide

### Bagian 1: Pengantar (Paragraf singkat)
Admin Panel adalah central command center yang memungkinkan administrator DLH Kota Palu untuk mengelola seluruh sistem operasional dari satu dashboard terpadu. Admin Panel dibangun menggunakan teknologi modern dan menyediakan akses ke keempat modul utama sistem.

---

### Bagian 2: Arsitektur Sistem (3 Layer)

**LAYER 1: PUBLIC INTERFACE (Antarmuka Publik)**
- Form Pelaporan Pohon (/lapor) - Masyarakat dapat melapor pohon tumbang/rawan
- Tracking Laporan (/lacak) - Masyarakat dapat melacak status laporan mereka
- Survey IKM (/survei) - Masyarakat dapat mengisi survey kepuasan pelayanan

**LAYER 2: DATABASE (Penyimpanan Data)**
- Tabel Laporans - Menyimpan semua laporan pohon dari masyarakat
- Tabel Laporan Fotos - Menyimpan foto/bukti laporan
- Tabel IKM Responses - Menyimpan respons survey kepuasan masyarakat
- Tabel GPS Vehicle Cache - Menyimpan data lokasi real-time armada sampah
- Tabel Users - Menyimpan data pengguna admin dan sistem

**LAYER 3: ADMIN PANEL (Dashboard Administrator)**
- Dashboard Utama - Overview keseluruhan sistem
- Modul Laporan Pohon - Manage status dan tindak lanjut laporan
- Modul Responden IKM - Lihat data responden survey
- Dashboard IKM - Analytics dan insights kepuasan pelayanan
- Modul Tracking Armada - Monitor lokasi kendaraan real-time

---

### Bagian 3: Teknologi Utama

**Framework & Backend:**
- Framework Admin: Filament v3 (Admin Panel Framework modern)
- Backend: Laravel 13 dengan PHP 8.4
- Database: MySQL
- Frontend: Livewire v3 (real-time updates) + Blade Templates + Tailwind CSS

**Tools & Libraries:**
- Maps: Leaflet.js untuk interactive mapping
- Charts: Chart.js/Recharts untuk data visualization
- Image Processing: Image Compression Service untuk optimisasi foto
- Export: Laravel Excel untuk export data ke format .xlsx
- Caching: Redis/File caching untuk performance optimization

---

### Bagian 4: Alur Data (Data Flow)

1. MASYARAKAT mengisi form di interface publik
2. DATA disimpan ke DATABASE (MySQL)
3. ADMIN PANEL mengakses dan mengelola data di database
4. ADMIN membuat keputusan dan update status
5. DATABASE diotomasi untuk sync dengan armada dan system external

---

### Bagian 5: Keamanan & Integrasi

**Security:**
- Custom Login Page dengan autentikasi user
- Session management dan CSRF protection
- Middleware security stack untuk proteksi endpoint
- User authentication required untuk akses admin panel

**Integrasi:**
- GPS Device Integration - Real-time sync lokasi armada
- Image Compression Service - Otomatis compress foto sebelum storage
- Notification System - Future implementation untuk notify pelapor

---

## Catatan Presentasi
- Slide ini fokus pada BAGAIMANA sistem bekerja (architecture)
- Jelaskan 3 layer utama dari perspective data flow
- Gunakan visual diagram jika memungkinkan
- Highlight teknologi Filament sebagai core framework
- Jangan masuk detail teknis kode, tapi cukup untuk dipahami non-technical person
