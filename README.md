# 🏥 Apotek App — Aplikasi Manajemen Apotek Mobile

Aplikasi mobile berbasis **Flutter + Supabase** untuk manajemen apotek yang mencakup Manajemen Obat, Transaksi Penjualan, dan Pencatatan Resep Dokter.

---

## 📋 Fitur Aplikasi

| Fitur | Deskripsi |
|-------|-----------|
| 🔐 **Login & Role** | 3 role: Admin, Kasir, Apoteker |
| 💊 **Manajemen Obat** | CRUD obat, kategori, stok, harga |
| 🛒 **Transaksi Penjualan** | Kasir POS + struk PDF |
| 📋 **Pencatatan Resep** | Workflow resep dengan status |
| 📊 **Laporan** | Grafik penjualan & statistik |
| 🔔 **Notifikasi Stok** | Badge alert stok menipis |

---

## 🚀 Cara Setup

### 1. Setup Supabase

1. Buka [supabase.com](https://supabase.com) → buat project baru
2. Pergi ke **SQL Editor** → klik **New Query**
3. Copy-paste seluruh isi file [`supabase/schema.sql`](supabase/schema.sql) dan klik **Run**
4. Pergi ke **Authentication → Users** → klik **Add User**, buat 3 akun:
   - `admin@apotek.com` / `password123`
   - `kasir@apotek.com` / `password123`
   - `apoteker@apotek.com` / `password123`
5. Pergi ke **SQL Editor** lagi, jalankan:
   ```sql
   UPDATE public.profiles SET role = 'admin' WHERE email = 'admin@apotek.com';
   UPDATE public.profiles SET role = 'kasir' WHERE email = 'kasir@apotek.com';
   UPDATE public.profiles SET role = 'apoteker' WHERE email = 'apoteker@apotek.com';
   ```
6. Ambil **Project URL** dan **anon public key** dari **Settings → API**

### 2. Konfigurasi `.env`

Edit file `.env` di root project:
```env
SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
SUPABASE_ANON_KEY=eyJhbGci...
```

### 3. Install & Jalankan

```bash
# Install dependencies
flutter pub get

# Generate code (Riverpod)
dart run build_runner build --delete-conflicting-outputs

# Jalankan di emulator / device
flutter run
```

---

## 🗂️ Struktur Proyek

```
lib/
├── main.dart                     # Entry point
├── app.dart                      # Root widget
├── core/
│   ├── constants/app_constants.dart
│   ├── theme/app_theme.dart       # Warna & tema
│   ├── router/app_router.dart     # GoRouter config
│   ├── shell/main_shell.dart      # Bottom nav shell
│   └── utils/app_utils.dart       # Helper functions
│
└── features/
    ├── auth/                      # Login, Splash, Auth Provider
    ├── medicines/                 # Obat: List, Form, Detail
    ├── transactions/              # Transaksi: POS, History, Detail
    ├── prescriptions/             # Resep: List, Form, Detail
    └── reports/                   # Laporan & Grafik

supabase/
└── schema.sql                    # SQL setup database
```

---

## 🔑 Role & Akses

| Fitur | Admin | Kasir | Apoteker |
|-------|-------|-------|---------|
| Lihat Obat | ✅ | ✅ | ✅ |
| Tambah/Edit/Hapus Obat | ✅ | ❌ | ❌ |
| Transaksi Penjualan | ✅ | ✅ | ✅ |
| Pencatatan Resep | ✅ | ✅ | ✅ |
| Update Status Resep | ✅ | ✅ | ✅ |
| Laporan | ✅ | ✅ | ✅ |

---

## 🛠️ Tech Stack

- **Flutter** ^3.0.0 — Mobile UI Framework
- **Supabase** — Backend as a Service (PostgreSQL + Auth + Realtime)
- **Riverpod** — State Management
- **GoRouter** — Navigation
- **fl_chart** — Grafik Penjualan
- **printing + pdf** — Cetak Struk
- **google_fonts** — Typography (Poppins)

---

## 📱 Screenshots Alur Aplikasi

```
Splash Screen
    └──> Login Screen
            ├──> [Tab] Manajemen Obat
            │       ├── List Obat (Search + Filter Kategori)
            │       ├── Detail Obat
            │       └── Form Tambah/Edit (Admin only)
            │
            ├──> [Tab] Transaksi Penjualan
            │       ├── POS Screen (Keranjang + Pembayaran)
            │       ├── Riwayat Transaksi (Filter Tanggal)
            │       └── Detail Transaksi + Cetak Struk PDF
            │
            ├──> [Tab] Resep Dokter
            │       ├── List Resep (Filter Status)
            │       ├── Form Catat Resep Baru
            │       └── Detail Resep + Update Status
            │
            └──> [Tab] Laporan
                    ├── Ringkasan Hari Ini
                    ├── Grafik Penjualan Mingguan
                    ├── Obat Terlaris
                    └── Daftar Stok Menipis
```

---

## ⚠️ Catatan Penting

- Pastikan `flutter_dotenv` sudah terdaftar di `pubspec.yaml` bagian `assets` (sudah disertakan)
- Jika menggunakan **iOS**, tambahkan `NSPhotoLibraryUsageDescription` di `Info.plist`
- Untuk build release Android, tambahkan signing config di `android/app/build.gradle`

---

*Dibuat untuk tugas kuliah Pemrograman Mobile — Flutter + Supabase*
