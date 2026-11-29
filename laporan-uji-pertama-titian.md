# Laporan Uji Pertama Titian Muse — Status Dualapps

Sumber: `STATUS.md` (terakhir diperbarui 2026-11-27 16:45 WIB, branch `adil`).

## Fase Terakhir & Hasilnya
- **Fase 17.1 — Diagnosis Gagal Uninstall** (*diagnosis only*, tanpa perubahan kode; commit `"docs(phase17.1): diagnose uninstall failure"`).
- **Akar masalah utama:** `targetSdk = 34` (≥ API 28), tetapi `AndroidManifest.xml` belum mendeklarasikan izin `android.permission.REQUEST_DELETE_PACKAGES`, sehingga `UninstallerActivity` langsung menutup (`RESULT_CANCELED`) tanpa menampilkan dialog sistem.
- **Dampak di kode:** `uninstallLauncher` di `ResultsActivity.kt` mengabaikan `resultCode`/`data` dan memetakan semua penolakan sistem sebagai `CancelledAtSystemDialog` → toast `"Deletion cancelled."`.
- **Temuan sekunder:** Warna kuning pada `"Delete file & uninstall app"` di `dialog_delete_options.xml` murni styling statis XML (`bg_neo_button_yellow`), bukan state terpilih default.
- **Build & test terakhir (Fase 17):** 122/122 unit test lulus, `app-debug.apk` BUILD SUCCESSFUL (~9,79 MB).

## Status Uji Perangkat Terakhir
- Reproduksi video Cak di HP RMX1971 (27 Nov 2026 16:11–16:24 WIB) mengonfirmasi dialog uninstall tidak muncul dan langsung tampil toast `"Deletion cancelled."`.
- Saat sesi Fase 17.1, `adb devices -l` kosong (HP RMX1971 tidak tersambung), sehingga **logcat langsung dari RMX1971 belum didapat**.

## Daftar Hal yang Masih Menunggu
1. Konfirmasi 1x logcat langsung dari HP RMX1971 oleh Cak untuk memastikan diagnosis Fase 17.1.
2. Persetujuan Cak/Cireng untuk menambah izin `REQUEST_DELETE_PACKAGES` di `AndroidManifest.xml` (sebelumnya dibatasi 2 izin).
3. Implementasi **Fase 17.2**: tambah `REQUEST_DELETE_PACKAGES`, perbaiki penanganan `ActivityResult` di `uninstallLauncher`, dan netralkan warna tombol `optionDeleteFileAndUninstall` (`bg_neo_button_white` & `ink_muted`).
4. Verifikasi uji perangkat di RMX1971 untuk fitur yang belum teruji penuh (Fase 12–17: `.apks`/`.xapk`, override kompatibilitas, UX pasca-clone, UI all-English & tab seragam, serta alur hapus 2-langkah).
5. Build ulang APK release (`app-release.apk`) yang belum diperbarui pasca-Fase 10/11/12.
