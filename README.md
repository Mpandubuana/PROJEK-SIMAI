# SIMAI: Sistem Inventaris Aset SDN 1 Garawangi

SIMAI adalah website untuk mencatat aset sekolah, melaporkan kerusakan, mengajukan pembelian, dan mencatat penyaluran dana. Proyek ini dibuat sebagai tugas mata kuliah Web Design dan berjalan sepenuhnya di browser.

## Daftar Isi

- [Latar Belakang](#latar-belakang)
- [Dua Versi](#dua-versi)
- [Fitur per Peran](#fitur-per-peran)
- [Alur Kerja](#alur-kerja)
- [Struktur Folder](#struktur-folder)
- [Cara Menjalankan](#cara-menjalankan)
- [Akun Demo](#akun-demo)
- [Penyimpanan Data](#penyimpanan-data)
- [Keterbatasan](#keterbatasan)
- [Rencana Pengembangan](#rencana-pengembangan)

## Latar Belakang

Pencatatan aset sekolah melibatkan beberapa pihak: admin mencatat barang, kepala sekolah memberi persetujuan, dan sekretaris mengurus dana. SIMAI menyatukan alur tersebut dalam satu website dengan tampilan berbeda untuk tiap peran.

## Dua Versi

| Aspek | `SIMAI-NATIVE` | `SIMAI-BOOTSTRAP` |
|---|---|---|
| Struktur | HTML | HTML |
| Tampilan | CSS buatan sendiri | Bootstrap 5 dan CSS tambahan |
| Perilaku | JavaScript | JavaScript |
| Data | localStorage | localStorage |

Versi Bootstrap memakai komponen siap pakai untuk tombol, form, dan tabel. Tata letak dashboard masih memakai CSS sendiri.

## Fitur per Peran

### Admin
- Melihat statistik total aset, aset rusak, pengajuan, dan akun.
- Menambah aset, menambah unit, dan menghapus aset.
- Mencatat laporan kerusakan.
- Mengajukan pembelian aset baru.
- Mengelola data master kategori dan lokasi.
- Menambah, mengubah, dan menghapus akun pengguna.

### Kepala Sekolah
- Melihat statistik dan persentase aset dalam kondisi baik.
- Menyetujui atau menolak pengajuan pembelian.
- Menyetujui perbaikan, menyetujui penghapusan, atau menolak laporan kerusakan.
- Menyaring laporan inventaris berdasarkan kategori dan kondisi.
- Mencetak laporan atau menyimpannya sebagai PDF.

### Sekretaris Sekolah
- Melihat jumlah pengajuan yang siap didanai dan total anggaran cair.
- Menyalurkan dana untuk pengajuan yang sudah disetujui.
- Melihat riwayat penyaluran dana.

### Semua Peran
- Login dan logout.
- Pembatasan halaman sesuai peran.
- Mode terang dan gelap.

## Alur Kerja

### Pembelian Aset

```mermaid
flowchart LR
    A[Admin mengajukan] --> B{Keputusan Kepala Sekolah}
    B -->|Disetujui| C[Sekretaris menyalurkan dana]
    B -->|Ditolak| D[Selesai]
    C --> E[Tercatat di riwayat]
```

### Laporan Kerusakan

```mermaid
flowchart LR
    A[Admin melapor] --> B{Tindak lanjut Kepala Sekolah}
    B -->|Perbaikan| C[Unit kembali baik]
    B -->|Penghapusan| D[Jumlah aset berkurang]
    B -->|Tolak| E[Status Ditolak]
```

## Struktur Folder

```text
PROJEK-SIMAI/
├── SIMAI-NATIVE/
│   ├── css/                  # style.css, dashboard.css
│   ├── js/                   # logika aplikasi
│   ├── index.html            # halaman login
│   ├── dashboard-admin.html
│   ├── dashboard-kepsek.html
│   └── dashboard-sekretaris.html
├── SIMAI-BOOTSTRAP/
│   ├── css/
│   ├── js/
│   ├── vendor/bootstrap/     # file Bootstrap (css dan js)
│   └── (halaman HTML yang sama)
└── README.md
```

| File JavaScript | Tugas |
|---|---|
| `auth.js` | Akun, login, logout, proteksi halaman, tema |
| `data.js` | Data awal, baca dan simpan data, format rupiah |
| `admin.js` | Logika dashboard Admin |
| `kepsek.js` | Logika dashboard Kepala Sekolah |
| `sekretaris.js` | Logika dashboard Sekretaris |

## Cara Menjalankan

**Yang dibutuhkan:** browser modern. VS Code dan ekstensi Live Server disarankan.

1. Clone repository (atau unduh ZIP).

   ```bash
   git clone https://github.com/Mpandubuana/PROJEK-SIMAI.git
   ```

2. Buka salah satu folder versi di VS Code.
3. Klik kanan `index.html`, lalu pilih **Open with Live Server**.
4. Login memakai salah satu akun demo.

Bootstrap sudah disertakan di folder `vendor`, jadi tidak perlu diunduh lagi.

## Akun Demo

| Peran | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Kepala Sekolah | `kepsek` | `kepsek123` |
| Sekretaris Sekolah | `sekretaris` | `sekretaris123` |

## Penyimpanan Data

Data disimpan di **localStorage** browser.

| Kunci | Isi |
|---|---|
| `sim_users_sdn1_garawangi` | Daftar akun |
| `sim_aset_sdn1_garawangi_v2` | Aset, kerusakan, pengajuan, penyaluran, data master |
| `sesiLogin` | Akun yang sedang login |
| `temaMonochrome` | Pilihan tema |

Untuk mengembalikan data inventaris ke kondisi awal, jalankan perintah ini di Console browser. Data yang pernah ditambahkan akan terhapus.

```js
localStorage.removeItem("sim_aset_sdn1_garawangi_v2"); location.reload();
```

## Keterbatasan

- Tidak memakai database, sehingga data hanya ada di satu browser.
- Login hanya simulasi di sisi browser dan tidak aman untuk pemakaian nyata.
- Password disimpan tanpa enkripsi.
- Isian pengguna ditampilkan lewat `innerHTML` tanpa dibersihkan.

## Rencana Pengembangan

- Menambah pencarian aset.
- Memakai database dan autentikasi di server.
- Membuat menu lipat untuk layar HP.

## Pembuat

Muhammad Pandu Buana, tugas mata kuliah Web Design.
