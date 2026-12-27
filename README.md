# SIMAI - Sistem Inventaris Aset SDN 1 Garawangi

Website untuk mengelola inventaris aset sekolah. Dibuat sebagai tugas mata kuliah Web Design.

## Versi

| Folder | Teknologi |
|---|---|
| `SIMAI-NATIVE` | HTML, CSS, JavaScript |
| `SIMAI-BOOTSTRAP` | HTML, CSS, JavaScript, Bootstrap 5 |

## Fitur

**Admin**
- Melihat statistik aset
- Mengelola data aset, kategori, lokasi, dan akun pengguna
- Mencatat laporan kerusakan
- Mengajukan pembelian aset baru

**Kepala Sekolah**
- Menyetujui atau menolak pengajuan pembelian
- Menindaklanjuti laporan kerusakan
- Mencetak laporan inventaris

**Sekretaris Sekolah**
- Menyalurkan dana pembelian
- Melihat riwayat penyaluran dana

## Cara Menjalankan

1. Clone atau unduh repository ini.
2. Buka folder salah satu versi di VS Code.
3. Klik kanan `index.html`, lalu pilih **Open with Live Server**.

## Akun Demo

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Kepala Sekolah | `kepsek` | `kepsek123` |
| Sekretaris | `sekretaris` | `sekretaris123` |

## Catatan

Data disimpan di **localStorage** browser, tanpa database. Login hanya simulasi untuk keperluan pembelajaran.
