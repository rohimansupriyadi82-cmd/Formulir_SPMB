# Formulir_SPMB

Formulir SPMB SDN Muara Bakti 01. Isian masuk otomatis ke Google Spreadsheet.

## A. Siapkan spreadsheet (sekali saja)
1. Masuk dengan akun sekolahkuid@gmail.com, buat Spreadsheet baru, beri nama `DATA SPMB`.
2. Buka **Ekstensi > Apps Script**, hapus isi yang ada, tempel seluruh isi `Code.gs`, lalu Simpan.
3. Pilih fungsi **setup** di bagian atas, klik **Jalankan**, lalu izinkan aksesnya. Sheet `DATA` dan `REKAP` terbentuk.
4. Klik **Deploy > Deployment baru > Aplikasi web**.
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
5. Salin URL yang berakhiran `/exec`.

## B. Hubungkan formulir
1. Buka `index.html`, cari `SCRIPT_URL: ""` dan tempel URL di antara tanda kutip.
2. Unggah ke GitHub, satu folder: `index.html`, `dapodik.png`, `tutwuri.png`, `gambar.png`, `kop.png`, `README.md`.
   `Code.gs` cukup ditempel di Apps Script.
3. Buka halaman GitHub Pages, isi satu data percobaan, pastikan muncul di sheet `DATA`, lalu hapus barisnya.

## Jika Code.gs diubah
**Deploy > Kelola deployment > ikon pensil > Versi: Versi baru > Deploy.** URL tetap sama.

## Keamanan data
Sheet berisi NIK dan No. KK anak. Jangan bagikan spreadsheet ke publik; beri akses hanya kepada panitia.
