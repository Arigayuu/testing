# SLIDE 2: FITUR UTAMA ADMIN PANEL

## Judul Slide
**Key Features & Main Functionalities**

---

## Konten Slide

### Bagian 1: 4 Modul Utama Admin Panel

---

#### MODUL 1: LAPORAN POHON
**Tujuan:** Mengelola semua laporan pohon dari masyarakat

**Fitur-fitur:**
- Nomor Tiket Otomatis (DLH-XXXX-XXXX) - Setiap laporan mendapat nomor unik
- Status Workflow - Status laporan berubah dari Menunggu → Diproses → Selesai atau Ditolak
- Kategori Laporan - 3 kategori: Tumbang, Rawan, Kabel
- Koordinat Lokasi - Latitude/Longitude dari lokasi pohon yang dilaporkan
- Upload Bukti Foto Selesai - Admin dapat upload foto hasil penanganan dengan auto compression
- Alasan Penolakan - Jika laporan ditolak, admin dapat memberi alasan penolakan
- Search & Filter - Pencarian berdasarkan nomor tiket, nomor HP, kategori, status
- Color-coded Badges - Visual indicators untuk setiap kategori dan status
- Tabel Management - Daftar semua laporan dengan kolom nomor tiket, no HP, kategori, status, tanggal
- Bulk Actions - Delete multiple laporan sekaligus

**Data yang Dikelola:**
- Nomor Tiket (auto-generated, unique)
- Nomor HP Pelapor (no edit, dari form publik)
- Kategori (no edit, dari form publik)
- Deskripsi Laporan (no edit, dari form publik)
- Koordinat GPS (no edit, dari form publik)
- Status (editable oleh admin)
- Bukti Foto Selesai (upload oleh admin)
- Alasan Penolakan (optional, jika ditolak)
- Timestamp (created_at, updated_at)

---

#### MODUL 2: TRACKING ARMADA SAMPAH
**Tujuan:** Monitoring lokasi dan status kendaraan sampah secara real-time

**Fitur-fitur:**
- Interactive Map Display - Peta interaktif menggunakan Leaflet.js menampilkan semua armada
- Real-time Location Update - Posisi kendaraan diupdate real-time dari GPS device
- Color-coded Markers - Marker hijau untuk kendaraan aktif (mesin ON), gray untuk parkir (mesin OFF)
- Search by Vehicle - Pencarian berdasarkan nama kendaraan atau IMEI number
- Status Filter - Filter untuk menampilkan kendaraan aktif, parkir, atau semua
- Vehicle Statistics - Widget menampilkan total kendaraan, jumlah aktif, jumlah parkir
- Speed Information - Menampilkan kecepatan kendaraan dalam km/h
- Direction Indicator - Menampilkan arah hadap kendaraan (0-360 derajat)
- Last Sync Info - Timestamp kapan data terakhir tersinkronisasi dari GPS device
- Timezone Support - Format waktu menggunakan timezone WITA (Waktu Indonesia Tengah)

**Data yang Dipantau:**
- IMEI Number (unique identifier kendaraan)
- Nama/ID Kendaraan
- Tipe Kendaraan
- Latitude & Longitude (real-time position)
- Kecepatan (speed)
- Arah Hadap (angle)
- Status Mesin (ACC: Off/Parkir atau On/Aktif)
- Server Timestamp (waktu data dari GPS device)

---

#### MODUL 3: RESPONDEN IKM (Indeks Kepuasan Masyarakat)
**Tujuan:** Menampilkan dan memantau data survey kepuasan pelayanan masyarakat

**Fitur-fitur:**
- Data View-Only - Admin dapat melihat semua respons survey tapi tidak dapat edit (data hanya dari publik)
- 7 Indikator Penilaian - Setiap responden menilai 7 aspek pelayanan DLH
- Skala Penilaian 1-4 - 1=Tidak Puas, 2=Kurang Puas, 3=Puas, 4=Sangat Puas
- Saran Masyarakat - Menampilkan saran/komentar dari responden
- List Responden - Tabel lengkap semua responden dengan detail penilaian
- Filtering by Date - Filter responden berdasarkan tahun dan bulan
- View Detail Responden - Lihat detail lengkap penilaian individual responden
- Timestamp Recording - Mencatat kapan responden mengisi survey

**7 Indikator yang Diukur:**
1. Prosedur dan Persyaratan Layanan
2. Kecepatan Waktu Petugas dalam Penanganan
3. Biaya dan Tarif Layanan
4. Kualitas Sarana dan Prasarana
5. Kompetensi dan Perilaku Petugas
6. Penanganan Pengaduan Masyarakat
7. Hasil Layanan (Produk/Output)

---

#### MODUL 4: DASHBOARD IKM (Analytics & Insights)
**Tujuan:** Analisis mendalam terhadap kepuasan masyarakat dengan visualisasi data

**Fitur-fitur:**

**Filtering:**
- Filter by Tahun - Pilih tahun untuk melihat data tahun tertentu
- Filter by Bulan - Pilih bulan spesifik atau "Semua Bulan"
- Dynamic Filters - Filter otomatis update semua widget secara real-time

**4 Statistics Cards:**
1. Total Responden - Menampilkan berapa banyak masyarakat yang survey
2. Nilai Indeks IKM - Nilai rata-rata kepuasan (skala max 4.00)
3. Mutu Pelayanan - Grade A/B/C/D dengan deskripsi kualitas
4. Konversi Persentase - Nilai IKM dikonversi ke skala 0-100%

**Grading System:**
- Grade A (3.26-4.00) = Sangat Baik (warna hijau)
- Grade B (2.51-3.25) = Baik (warna hijau)
- Grade C (1.76-2.50) = Kurang Baik (warna kuning)
- Grade D (1.00-1.75) = Tidak Baik (warna merah)

**Visualisasi Data:**
- Bar Chart - Perbandingan nilai rata-rata 7 indikator pelayanan
- Trend Chart - Perkembangan IKM dari waktu ke waktu (line chart)
- Distribution Widget - Distribusi responden dan penilaian
- Responsive Charts - Semua chart responsive dan bisa di-hover untuk detail

**Analytics Features:**
- Kalkulasi Otomatis - Nilai rata-rata dihitung otomatis dari 7 indikator
- Caching - Data di-cache 10 menit untuk performance optimization
- Export Data - Admin bisa export semua responden IKM ke Excel

---

### Bagian 2: Fitur-Fitur Tambahan (Cross-Module)

**Search & Filter Functionality:**
- Pencarian global di setiap modul
- Multiple filter criteria
- Sortable columns
- Responsive filter interface

**Image Management:**
- Automatic Image Compression - Foto bukti selesai otomatis dikompres sebelum storage
- Storage Optimization - Menjaga ukuran file agar efisien
- Image Validation - Validasi format dan ukuran sebelum upload

**Data Export:**
- Export to Excel - Admin dapat export data laporan dan IKM ke format .xlsx
- Batch Export - Export multiple records sekaligus
- Filtered Export - Export hanya data yang di-filter

**User Interface Features:**
- Responsive Design - Admin panel fully responsive (desktop, tablet, mobile)
- Sidebar Navigation - Menu sidebar untuk navigasi antar modul
- Dark/Light Theme Support - (future implementation)
- Real-time Updates - Livewire untuk instant update tanpa refresh

**Security Features:**
- User Authentication - Login required untuk akses admin panel
- Session Management - Session otomatis expired setelah periode idle
- CSRF Protection - Protection against cross-site attacks
- Role-based Access - (future implementation untuk multi-role)

---

### Bagian 3: Navigation Menu Struktur

**Admin Panel Sidebar (urutan navigasi):**
1. Dashboard - Overview keseluruhan sistem
2. Pelacakan Armada - Real-time tracking kendaraan
3. Laporan Pohon - Manage semua laporan masyarakat
4. Responden IKM - View data survey kepuasan
5. Dashboard IKM - Analytics dan insights kepuasan

---

### Bagian 4: Workflow Proses

**Workflow Laporan Pohon:**
1. Masyarakat submit laporan via /lapor
2. Laporan masuk ke status "Menunggu"
3. Admin review laporan di modul Laporan Pohon
4. Admin ubah status menjadi "Diproses" saat sedang ditangani
5. Admin upload bukti foto selesai dan ubah status "Selesai"
   ATAU jika tidak valid, admin ubah status "Ditolak" + alasan
6. Masyarakat dapat melihat update status via /lacak

**Workflow IKM:**
1. Masyarakat isi survey via /survei
2. Data tersimpan di database
3. Admin dapat lihat responden di modul "Responden IKM"
4. Dashboard IKM otomatis generate analytics berdasarkan data
5. Admin gunakan insights untuk improve pelayanan

**Workflow Tracking:**
1. GPS Device setiap armada send lokasi real-time
2. Data tersinkronisasi ke database (gps_vehicle_cache)
3. Admin buka modul Tracking Armada
4. Map otomatis display lokasi semua kendaraan
5. Admin dapat filter by status (aktif/parkir) atau search by nama

---

## Catatan Presentasi
- Slide ini fokus pada APA saja yang bisa dilakukan (features & capabilities)
- Jelaskan 4 modul utama dengan memberikan gambaran lengkap fitur masing-masing
- Highlight fitur unik seperti real-time tracking, IKM analytics, image compression
- Gunakan sub-heading untuk memudahkan audience mengikuti alur
- Bisa tambahkan screenshots/mockup dari masing-masing modul jika ada
- Tekankan bagaimana fitur-fitur ini membantu admin dalam daily operations
