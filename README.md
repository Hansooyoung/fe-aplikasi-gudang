# Antarmuka Web Inventaris & Peminjaman Barang Sekolah (Vue.js)

Antarmuka web berbasis **Vue 3**, **TypeScript**, dan **Tailwind CSS** untuk mencatat inventaris barang serta alur peminjaman dan pengembalian alat di lingkungan sekolah. Repositori ini merupakan pasangan frontend dari [`be-aplikasi-gudang`](https://github.com/Hansooyoung/be-aplikasi-gudang).

## Fitur Utama

- **Data Master Sekolah & Inventaris:** Pengelolaan daftar barang, jenis barang, vendor, kelas, jurusan, siswa, dan pengguna.
- **Peminjaman & Pengembalian:** Pencatatan barang yang dipinjam, detail transaksi peminjaman, dan proses pengembalian.
- **Laporan:** Ringkasan data barang, status peminjaman, dan laporan pengembalian.

## Cara Menjalankan

```bash
# 1. Pasang dependensi
npm install

# 2. Jalankan server pengembangan
npm run dev

# 3. Build untuk produksi
npm run build
```

---

*Catatan: Kerangka tampilan dashboard pada proyek ini menggunakan template sumber terbuka [TailAdmin Vue (Free)](https://github.com/TailAdmin/vue-tailwind-admin-dashboard).*
