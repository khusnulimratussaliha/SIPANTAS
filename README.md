# 🏛️ SIPANTAS — Sistem Informasi Pelayanan Administrasi Warga dan Rukun Tetangga

Aplikasi mobile Android modern dan portal web administrasi terpadu untuk digitalisasi birokrasi pelayanan warga di tingkat lingkungan (**RT / RW**) dan kantor **Kelurahan Laikang, Kecamatan Biringkanaya, Kota Makassar**. 

Dengan SIPANTAS, warga dapat mengajukan permohonan berbagai jenis surat kependudukan secara mandiri dari rumah, memantau proses verifikasi berjenjang secara langsung (*real-time*), memesan nomor antrean loket pelayanan, dan menyampaikan laporan lingkungan hidup secara transparan dan bebas kertas (*paperless*).

* **Repositori Resmi GitHub:** [https://github.com/axelmlbb60-design/SIPANTAS](https://github.com/axelmlbb60-design/SIPANTAS)
* **Branch Utama:** `main`
* **Aplikasi Android:** Dibangun dari source code Android Studio / Gradle (`./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`)
* **Akses Portal Web Admin & Kelurahan:** `http://localhost/api_sipantas/admin/login.php` (atau `http://192.168.1.6/api_sipantas/admin/login.php`)

---

## 📌 Daftar Isi Dokumentasi
1. [🌟 Pembaruan & Perubahan Aplikasi Terbaru (Desember 2026)](#1-pembaruan--perubahan-aplikasi-terbaru-desember-2026)
   * [A. Perubahan Alur Registrasi Warga & Integrasi Database Kartu Keluarga (KK)](#a-perubahan-alur-registrasi-warga--integrasi-database-kartu-keluarga-kk)
   * [B. Penyempurnaan Tampilan Pemilihan Peran & Form Login Adaptif (Tanpa Pop-Up)](#b-penyempurnaan-tampilan-pemilihan-peran--form-login-adaptif-tanpa-pop-up)
   * [C. Isolasi Wilayah & Routing Notifikasi Terpadu (Hierarki Nyata RT & RW)](#c-isolasi-wilayah--routing-notifikasi-terpadu-hierarki-nyata-rt--rw)
   * [D. Tampilan Baru Portal Web Pengelolaan Data (Admin Sistem & Petugas Kelurahan)](#d-tampilan-baru-portal-web-pengelolaan-data-admin-sistem--petugas-kelurahan)
   * [E. Standarisasi Tampilan Dokumen Surat Resmi Kelurahan Laikang dengan QR Code](#e-standarisasi-tampilan-dokumen-surat-resmi-kelurahan-laikang-dengan-qr-code)
   * [F. Matriks Hasil Pengujian Fungsional Aplikasi (Quality Assurance)](#f-matriks-hasil-pengujian-fungsional-aplikasi-quality-assurance)
   * [G. Layanan Pindah Domisili Terstruktur & Mutasi Wilayah Otomatis](#g-layanan-pindah-domisili-terstruktur--mutasi-wilayah-otomatis)
   * [H. Halaman Verifikasi Warga Baru Khusus Ketua RT & RW](#h-halaman-verifikasi-warga-baru-khusus-ketua-rt--rw)
   * [I. Sinkronisasi Notifikasi Latar Belakang & Pemulihan Kata Sandi via WhatsApp](#i-sinkronisasi-notifikasi-latar-belakang--pemulihan-kata-sandi-via-whatsapp)
   * [J. Pengaturan Server Fleksibel & Akses Publik Beda Jaringan (Tunnel)](#j-pengaturan-server-fleksibel--akses-publik-beda-jaringan-tunnel)
   * [K. Peningkatan Cetak Surat Android & Portal Web Admin](#k-peningkatan-cetak-surat-android--portal-web-admin)
2. [📱 Galeri Tampilan Fitur Utama Aplikasi Mobile Android](#2-galeri-tampilan-fitur-utama-aplikasi-mobile-android)
   * [A. Beranda & Dashboard Pengawasan Petugas RT/RW](#a-beranda--dashboard-pengawasan-petugas-rtrw)
   * [B. Meja Verifikasi Surat Masuk Khusus Petugas RT & RW](#b-meja-verifikasi-surat-masuk-khusus-petugas-rt--rw)
   * [C. Fitur Tanda Tangan Digital Layar Sentuh (Canvas Digital Signature)](#c-fitur-tanda-tangan-digital-layar-sentuh-canvas-digital-signature)
   * [D. Detail Permohonan & Pelacakan Jejak Riwayat Surat (Audit Trail)](#d-detail-permohonan--pelacakan-jejak-riwayat-surat-audit-trail)
   * [E. Alur 3 Langkah Pembuatan Surat Mandiri oleh Warga](#e-alur-3-langkah-pembuatan-surat-mandiri-oleh-warga)
   * [F. Fitur Pembatalan Surat Mandiri oleh Warga](#f-fitur-pembatalan-surat-mandiri-oleh-warga)
   * [G. Halaman Profil Akun Warga & Unggah Foto Avatar](#g-halaman-profil-akun-warga--unggah-foto-avatar)
   * [H. Pusat Notifikasi & Pesan Kabar Lingkungan](#h-pusat-notifikasi--pesan-kabar-lingkungan)
3. [👥 Matriks Hak Akses Peran Pengguna (Role & Permissions)](#3-matriks-hak-akses-peran-pengguna-role--permissions)
4. [📲 Petunjuk Pengujian dan Penggunaan Aplikasi di HP Android](#4-petunjuk-pengujian-dan-penggunaan-aplikasi-di-hp-android)

---

## 1. 🌟 Pembaruan & Perubahan Aplikasi Terbaru (Desember 2026)

Tim pengembang melakukan pembaruan menyeluruh yang berfokus pada **perbaikan alur pengguna**, **ketepatan birokrasi pemerintahan lokal di Kelurahan Laikang**, **keamanan autentikasi & pemulihan akun**, **layanan pindah domisili terstruktur**, **notifikasi latar belakang real-time**, **dukungan akses server beda jaringan**, serta **portal web desktop** untuk petugas pengelola data.

---

### A. Perubahan Alur Registrasi Warga & Integrasi Database Kartu Keluarga (KK)

Sebelumnya, warga dapat langsung aktif setelah mendaftar. Pada pembaruan ini, alur disempurnakan sesuai regulasi kependudukan resmi:

1. **Pendaftaran Berbasis Database Kartu Keluarga (KK):**
   * Warga mendaftar mandiri cukup dengan memasukkan **Nomor NIK**.
   * Sistem secara otomatis mencocokkan NIK tersebut ke database master Kartu Keluarga Kelurahan Laikang untuk mendeteksi nama asli, nomor RT, dan nomor RW secara akurat.
2. **Status Akun Baru Menunggu Verifikasi:**
   * Akun baru yang didaftarkan berstatus **Menunggu Verifikasi** dan belum dapat langsung login ke aplikasi.
   * Warga diwajibkan mengirimkan foto KTP/KK ke Ketua RT setempat.
3. **Persetujuan & Penarikan Data Otomatis oleh Ketua RT:**
   * Ketua RT memeriksa keabsahan warga baru melalui menu verifikasi di aplikasi.
   * Saat Ketua RT menekan tombol **"Verifikasi & Aktifkan"**, seluruh data resmi Kartu Keluarga (No KK, nama orang tua, pekerjaan, pendidikan, tanggal lahir, dan status perkawinan) otomatis ditarik dan masuk ke profil akun warga.
   * Warga menerima notifikasi bahwa akun telah aktif dan dapat langsung menggunakan layanan persuratan.

![Database Master Kartu Keluarga](docs/screenshots/23_database_mysql_data_warga_kk.png)
*Tampilan struktur database master kependudukan Kartu Keluarga (KK) Kelurahan Laikang.*

---

### B. Penyempurnaan Tampilan Pemilihan Peran & Form Login Adaptif (Tanpa Pop-Up)

Berdasarkan masukan pengguna saat pengujian di ponsel fisik:

1. **Penghapusan Dialog Pop-Up yang Mengganggu:**
   * Pada halaman **"Masuk sebagai apa?"** (*RoleSelectionActivity*), tombol peran (*Warga*, *Ketua RT*, *Ketua RW*, *Petugas Kelurahan*, *Admin Sistem*) kini langsung membuka form login tanpa memunculkan kotak dialog konfirmasi pop-up.
2. **Form Input Login yang Menyesuaikan Peran Secara Otomatis:**
   * **Admin Sistem & Petugas Kelurahan:** Kolom input otomatis berlabel **Username** dengan petunjuk *"Masukkan username..."*, serta tautan pendaftaran mandiri disembunyikan karena akun pejabat resmi disediakan oleh sistem.
   * **Ketua RT & Ketua RW:** Kolom input otomatis berlabel **Username / NIK**, dan tautan pendaftaran mandiri disembunyikan.
   * **Warga:** Kolom input berlabel **Nomor NIK** (16 digit angka) lengkap dengan tautan *"Belum punya akun? Daftar"* untuk registrasi mandiri.

![Tampilan Form Login Adaptif](docs/screenshots/21_mobile_login_peran_username.jpg)
*Tampilan form login Android adaptif: Label kolom identifier otomatis menyesuaikan peran tanpa pop-up dialog.*

---

### C. Isolasi Wilayah & Routing Notifikasi Terpadu (Hierarki Nyata RT & RW)

Sesuai kondisi nyata di Kelurahan Laikang, **1 RW menaungi beberapa RT** (misalnya RW 03 menaungi RT 01, RT 02, RT 03, dst.). Sistem sekarang menerapkan pembatasan wilayah yang sangat ketat:

* **Saat Warga Mengajukan Surat (Status: Menunggu RT):**
  * Notifikasi permohonan baru **HANYA** masuk ke Ketua RT yang menaungi warga tersebut.
  * Ketua RT di lingkungan lain (misal RT 02) maupun Ketua RW **TIDAK AKAN** menerima notifikasi dan tidak melihat surat tersebut di antreannya.
* **Saat Ketua RT Menyetujui Surat (Status: Menunggu RW):**
  * Surat diteruskan ke tahap berikutnya. Notifikasi tanda tangan **HANYA** masuk ke Ketua RW yang menaungi RT tersebut (misal RW 03).
  * Ketua RW di wilayah lain (RW 01 atau RW 02) tidak menerima notifikasi.
  * Warga pemohon mendapatkan kabar bahwa surat telah disetujui RT dan sedang diproses RW.
* **Saat Ketua RW Menyetujui Surat (Status: Menunggu Kelurahan):**
  * Surat diteruskan ke meja Petugas Kelurahan Laikang untuk pengesahan akhir dan penerbitan stempel/QR Code resmi.

---

### D. Tampilan Baru Portal Web Pengelolaan Data (Admin Sistem & Petugas Kelurahan)

Untuk memudahkan pengelolaan data kependudukan skala besar dari laptop/komputer kantor, telah disediakan portal web terpadu dengan antarmuka modern dan responsif:

#### 1. Halaman Login Portal Web
Mendukung pemilihan tab peran antara **Administrator Sistem** dan **Petugas Kelurahan**, serta dilengkapi tombol *Quick Demo Login* untuk mempermudah demonstrasi.

![Portal Web Login](docs/screenshots/15_portal_web_admin_login.png)

#### 2. Dashboard Statistik Pelayanan
Menampilkan ringkasan metrik secara langsung: Total Pengajuan Surat, Surat Selesai Diterbitkan, Total Warga Aktif, Warga Menunggu Verifikasi, Jumlah Pejabat RT/RW, dan Total Petugas Kelurahan.

![Portal Web Dashboard](docs/screenshots/16_portal_web_admin_dashboard.png)

#### 3. Manajemen Database Warga Kartu Keluarga (KK)
Admin dapat menambah data warga baru ke dalam database master Kartu Keluarga, memperbarui data domisili, mencari warga berdasarkan NIK/Nama, serta mencetak daftar warga per wilayah.

![Portal Web Data Warga KK](docs/screenshots/17_portal_web_data_warga_kk.png)

#### 4. Manajemen Akun Pejabat RT & RW (Kemudahan Ganti Pengurus)
Admin dapat mendaftarkan akun Ketua RT atau Ketua RW baru dengan penetapan wilayah penugasan otomatis. Apabila masa bakti ketua RT/RW berganti, admin cukup menekan tombol **"Ganti Kata Sandi"** untuk pejabat baru **tanpa perlu membuat akun baru dari awal**, sehingga seluruh rekam jejak surat wilayah tetap terjaga rapi.

![Portal Web Pejabat RT RW](docs/screenshots/18_portal_web_pejabat_rtrw.png)

#### 5. Manajemen Petugas Kelurahan
Admin dapat menambah akun staf pelayanan kantor kelurahan baru dan mengelola kredensial hak akses operasional.

![Portal Web Petugas Kelurahan](docs/screenshots/19_portal_web_petugas_kelurahan.png)

#### 6. Meja Verifikasi & Pengesahan Surat Kantor Kelurahan
Petugas kelurahan dapat memeriksa berkas lampiran warga, mengesahkan surat dengan tanda tangan digital, menentukan jadwal hari/jam kedatangan pengambilan surat fisik, atau memberikan catatan penolakan resmi jika dokumen belum lengkap.

![Portal Web Pengesahan Surat](docs/screenshots/20_portal_web_pengesahan_surat.png)

---

### E. Standarisasi Tampilan Dokumen Surat Resmi Kelurahan Laikang dengan QR Code

Surat keterangan kependudukan yang selesai disahkan diterbitkan mengikuti format baku kedinasan resmi Pemerintah Kota Makassar:
* **Kop Surat Kedinasan:** Menampilkan lambang resmi Kota Makassar, Pemerintah Kota Makassar, Kecamatan Biringkanaya, dan Kelurahan Laikang.
* **Informasi Lengkap Pemohon:** Mencantumkan Nama, NIK, No. KK, Tempat/Tgl Lahir, Jenis Kelamin, Agama, Pekerjaan, dan Alamat Domisili lengkap yang ditarik dari database Kartu Keluarga.
* **Tanda Tangan Berjenjang:** Memuat kolom tanda tangan digital resmi Ketua RT, Ketua RW, dan Lurah / Kepala Seksi Pemerintahan Kelurahan Laikang.
* **QR Code Verifikasi Dokumen:** Kode batang digital yang dapat dipindai langsung menggunakan kamera HP untuk memvalidasi keaslian dokumen secara instan dan mencegah pemalsuan surat.

![Format Surat Resmi Kelurahan QR](docs/screenshots/22_format_surat_resmi_kelurahan_qr.jpg)
*Format resmi cetak surat keterangan digital Kelurahan Laikang lengkap dengan tanda tangan berjenjang dan QR Code validasi.*

---

### F. Matriks Hasil Pengujian Fungsional Aplikasi (Quality Assurance)

Seluruh fitur baru telah melalui pengujian pengoperasian fungsional:

| No | Fitur / Skenario yang Diuji | Hasil Pengujian Aplikasi | Status |
| :-: | :--- | :--- | :---: |
| 1 | **Pendaftaran Warga Baru via NIK** | Data nama dan nomor RT/RW otomatis terisi dari data Kartu Keluarga. Status awal: `Menunggu Verifikasi`. | **BERHASIL (Passed)** ✅ |
| 2 | **Pencegahan Login Akun Belum Aktif** | Warga yang belum diverifikasi RT ditolak saat login dengan pesan informatif agar menghubungi pengurus RT. | **BERHASIL (Passed)** ✅ |
| 3 | **Verifikasi Akun oleh Ketua RT** | Ketua RT membuka daftar warga baru, memeriksa berkas, dan menekan aktifkan. Profil akun warga langsung tersinkron data KK. | **BERHASIL (Passed)** ✅ |
| 4 | **Pengajuan Surat oleh Warga** | Notifikasi surat baru **hanya** berdering di HP Ketua RT tempat warga tinggal. HP RT lain tetap tenang tanpa gangguan. | **BERHASIL (Passed)** ✅ |
| 5 | **Isolasi Antrean Surat RT** | Ketua RT dari wilayah berbeda membuka aplikasi dan antreannya bersih, tidak melihat surat dari RT lain. | **BERHASIL (Passed)** ✅ |
| 6 | **Persetujuan RT & Lanjut ke RW** | Ketua RT menandatangani di layar HP. Surat otomatis berpindah ke antrean Ketua RW pembinanya saja. | **BERHASIL (Passed)** ✅ |
| 7 | **Isolasi Antrean Surat RW** | Ketua RW di luar wilayah tidak dapat melihat atau memproses surat milik RW lain. | **BERHASIL (Passed)** ✅ |
| 8 | **Pengesahan Akhir di Kelurahan** | Petugas kelurahan mengesahkan surat, jadwal pengambilan fisik ditentukan, dan status surat berubah menjadi `Selesai`. | **BERHASIL (Passed)** ✅ |
| 9 | **Ganti Pengurus RT/RW di Web Admin** | Admin mereset password akun RT ke pengurus baru; riwayat surat lama tidak hilang dan pejabat baru langsung dapat login. | **BERHASIL (Passed)** ✅ |
| 10 | **Navigasi Login Tanpa Pop-Up** | Pemilihan peran langsung membuka form login yang rapi sesuai tipe akun yang dipilih. | **BERHASIL (Passed)** ✅ |

---

### G. Layanan Pindah Domisili Terstruktur & Mutasi Wilayah Otomatis

Warga kini dapat mengajukan permohonan **Pindah Domisili** langsung melalui aplikasi Android (`PindahDomisiliActivity` / `PindahDomisiliFragment`):
* **Form Alamat Tujuan Terstruktur:** Mencakup jalan, RT tujuan, RW tujuan, Kelurahan, Kecamatan, Kota/Kabupaten, Provinsi, alasan pindah, dan unggah dokumen pendukung (maksimal 5 MB) yang disimpan ke `pengajuan_surat` (kolom migrasi pada `migration_revisi_terbaru.sql`).
* **Mutasi Wilayah Otomatis (`relocation_helper.php`):** Ketika permohonan pindah disahkan oleh Petugas Kelurahan, sistem otomatis memperbarui wilayah domisili akun warga (`wilayah_kecamatan`, `wilayah_kelurahan`, RW, dan RT tujuan) sehingga pengajuan dan pengawasan selanjutnya mengikuti wilayah baru.

---

### H. Halaman Verifikasi Warga Baru Khusus Ketua RT & RW

Ketua RT dan Ketua RW memiliki menu khusus **Verifikasi Warga** (`VerifikasiWargaActivity` / `VerifikasiWargaFragment` terhubung ke `backend_api/warga_verifikasi.php`):
* Daftar akun berstatus `menunggu_verifikasi` otomatis difilter sesuai `rt_id` / `rw_id` wilayah kerja pejabat yang login.
* Pejabat RT/RW dapat meninjau identitas pendaftar lalu mengaktifkan akun warga langsung dari perangkat Android.

---

### I. Sinkronisasi Notifikasi Latar Belakang & Pemulihan Kata Sandi via WhatsApp

* **Sinkronisasi Notifikasi Latar Belakang (`NotificationSyncService`, `NotificationSyncReceiver`, `BootCompletedReceiver`):** Menjalankan foreground service dan watchdog berkala (serta restart otomatis setelah perangkat menyala) agar notifikasi pengajuan surat, verifikasi warga, dan pengesahan tetap muncul beserta suara meskipun aplikasi ditutup.
* **Lupa & Reset Kata Sandi via Link WhatsApp (`forgot_password.php`, `reset_password.php`, `send_otp_wa.php`):** Pengguna yang lupa kata sandi cukup memasukkan NIK 16 digit. Sistem membuat token pemulihan sekali pakai (berlaku 15 menit) dan mengirim link ke WhatsApp terdaftar via Fonnte API (`FONNTE_TOKEN` pada `backend_api/config.php`) untuk membuka halaman web `reset_password.php`.

---

### J. Pengaturan Server Fleksibel & Akses Publik Beda Jaringan (Tunnel)

* **Pengaturan Server di Aplikasi (`ServerSettingsActivity` & `backend_api/ping.php`):** Tersedia preset URL cepat untuk Wi-Fi lokal (`http://192.168.1.6/api_sipantas/`), Emulator (`http://10.0.2.2/api_sipantas/`), serta URL publik HTTPS (`trycloudflare.com` / `ngrok` / `localhost.run`) lengkap dengan tombol **Uji Koneksi**.
* **Akses Internet Beda Jaringan (`start_public_tunnel.bat`):** Skrip batch siap pakai untuk mengekspos server XAMPP lokal (`localhost:80`) melalui `cloudflared`, `ngrok`, atau `ssh` (`localhost.run`) sehingga HP Android di jaringan seluler berbeda tetap dapat terhubung.

---

### K. Peningkatan Cetak Surat Android & Portal Web Admin

* **Pratinjau & Cetak Surat Resmi di Android (`OfficialLetterActivity`):** Mendukung tampilan surat dinas lengkap dengan template tanda tangan digital (`backend_api/uploads/ttd_template/`) serta QR Code validasi, dan pencetakan/ekspor PDF melalui Android `PrintManager`.
* **Portal Web Admin (`backend_api/admin/`):** Penyempurnaan halaman manajemen seluruh pengguna (`pengguna.php`), penanganan laporan pengaduan (`laporan.php`), pengelolaan antrean loket (`antrean.php`), monitoring surat (`surat.php`), dan sidebar responsif (`header.php`).

---

## 2. 📱 Galeri Tampilan Fitur Utama Aplikasi Mobile Android

Berikut adalah tampilan antarmuka visual aplikasi SIPANTAS pada perangkat ponsel cerdas (*smartphone*) Android:

### A. Beranda & Dashboard Pengawasan Petugas RT/RW
Menampilkan ringkasan kartu statistik permohonan warga yang butuh verifikasi, tombol pintasan aksi cepat, pemesanan tiket antrean kantor kelurahan, serta pemantauan laporan kebersihan dan ketertiban lingkungan.

![01 Beranda Dashboard](docs/screenshots/01_beranda_dashboard_rt.png)

---

### B. Meja Verifikasi Surat Masuk Khusus Petugas RT & RW
Sesuai aturan pemerintahan, petugas RT dan RW difokuskan untuk pelayanan dan verifikasi. Tab persuratan beralih fungsi menjadi meja verifikasi surat masuk yang mengelompokkan surat berdasarkan status penanganan berjenjang.

![02 Verifikasi Surat Masuk RT/RW](docs/screenshots/02_verifikasi_surat_rtrw.png)

---

### C. Fitur Tanda Tangan Digital Layar Sentuh (Canvas Digital Signature)
Petugas RT dan RW membubuhkan tanda tangan elektronik resmi langsung di atas layar ponsel menggunakan sentuhan jari atau stylus pen secara alami. Tanda tangan tersimpan tajam dan aman pada dokumen resmi.

![03 TTD Digital Canvas](docs/screenshots/03_ttd_digital_canvas.png)

---

### D. Detail Permohonan & Pelacakan Jejak Riwayat Surat (Audit Trail)
Setiap pengajuan surat dilengkapi buku jejak digital (*Audit Log*) yang mencatat tanggal, jam, nama petugas, dan tindakan yang diambil (pengajuan, persetujuan RT, persetujuan RW, hingga pengesahan lurah) sehingga proses birokrasi berlangsung transparan.

![04 Detail Lacak Pengajuan](docs/screenshots/04_detail_lacak_pengajuan_audit.png)

![05 Status Menunggu Kecamatan](docs/screenshots/05_detail_status_menunggu_kecamatan.png)

---

### E. Alur 3 Langkah Pembuatan Surat Mandiri oleh Warga
Warga dapat membuat surat pengantar dengan panduan wizard 3 langkah yang mudah dipahami:
1. **Langkah 1 (Data Keperluan):** Memilih tujuan wilayah pengantar (warga tetap atau tempat kos) dan mengisi maksud permohonan.
2. **Langkah 2 (Unggah Dokumen):** Melampirkan foto KTP, KK, atau bukti pendukung langsung dari galeri atau kamera HP.
3. **Langkah 3 (Tinjau & Kirim):** Memeriksa seluruh isian sebelum surat dikirimkan ke meja Ketua RT.

![06 Ajukan Surat Step 1](docs/screenshots/06_crud_ajukan_surat_step1.png)

![07 Ajukan Surat Step 2](docs/screenshots/07_crud_ajukan_surat_step2_upload.png)

![08 Ajukan Surat Step 3](docs/screenshots/08_crud_ajukan_surat_step3_tinjau.png)

---

### F. Fitur Pembatalan Surat Mandiri oleh Warga
Apabila warga menyadari ada kekeliruan data sebelum surat ditandatangani oleh Ketua RT, warga dapat membatalkan pengajuan secara mandiri melalui tombol **"Batalkan Pengajuan Ini"**.

![09 Batalkan Pengajuan](docs/screenshots/09_crud_batalkan_pengajuan.png)

---

### G. Halaman Profil Akun Warga & Unggah Foto Avatar
Menampilkan data lengkap kependudukan sesuai Kartu Keluarga resmi, tombol ubah nomor telepon/email, serta fitur penggantian foto profil pengguna.

![10 Akun dan Profil](docs/screenshots/10_crud_akun_dan_profil.png)

---

### H. Pusat Notifikasi & Pesan Kabar Lingkungan
Pusat pemberitahuan lengkap dengan tab kategori filter (*Semua*, *Surat*, *Antrean*, dan *Laporan*) yang selalu memperbarui status proses surat warga secara instan.

![11 Pusat Kabar Notifikasi](docs/screenshots/11_pusat_kabar_notifikasi.png)

---

## 3. 👥 Matriks Hak Akses Peran Pengguna (Role & Permissions)

Sistem SIPANTAS dirancang dengan pembagian kewenangan yang jelas untuk mencegah tumpang tindih birokrasi:

| Peran Pengguna | Akses Login | Hak Akses Pembuatan Surat | Hak Verifikasi & Tindak Lanjut | Menu Khusus Tambahan |
| :--- | :--- | :---: | :---: | :--- |
| **Warga** | Nomor NIK & Password | **Ya (Mandiri)** | Memantau & membatalkan surat miliknya | Booking antrean kelurahan, kirim laporan aduan lingkungan |
| **Ketua RT** | Username / NIK & Password | Tidak (Khusus Pelayanan) | Verifikasi & TTD digital surat warga di wilayah RT-nya | Verifikasi aktivasi akun warga baru di RT bersangkutan |
| **Ketua RW** | Username / NIK & Password | Tidak (Khusus Pelayanan) | Verifikasi & TTD digital surat dari seluruh RT binaan RW-nya | Monitoring rekapitulasi surat tingkat rukun warga |
| **Petugas Kelurahan** | Username & Password | Tidak (Khusus Pengesahan) | Pengesahan akhir surat, penjadwalan pengambilan, & QR Code | Pengelolaan loket tiket antrean fisik kelurahan |
| **Admin Sistem** | Username & Password (Web) | Tidak (Khusus Kelola Sistem) | Manajemen penuh database kependudukan & akun | Kelola data KK, tambah RT/RW, reset kata sandi pejabat |

---

## 4. 📲 Petunjuk Pengujian dan Penggunaan Aplikasi di HP Android

1. **Persiapan Server Lokal & Database (XAMPP):**
   * Salin/arahkan folder `backend_api/` ke `htdocs/api_sipantas/` di XAMPP lalu nyalakan **Apache** dan **MySQL**.
   * Jalankan `setup_database_xampp.bat` atau import `sipantas_db.sql` (dan jalankan `migration_revisi_terbaru.sql`) ke database `sipantas_db`.
   * *(Opsional untuk OTP & Reset Password WhatsApp)*: isi `FONNTE_TOKEN` pada `backend_api/config.php` atau variabel lingkungan server.
2. **Persiapan Koneksi (Wi-Fi Lokal atau Internet Beda Jaringan):**
   * **Satu Jaringan Wi-Fi:** Pastikan laptop (server) dan ponsel Android terhubung ke Wi-Fi yang sama. Alamat server default: `http://192.168.1.6/api_sipantas/`.
   * **Beda Jaringan / Paket Data:** Jalankan `start_public_tunnel.bat` di laptop untuk mendapatkan URL publik HTTPS (`trycloudflare.com` / `ngrok` / `localhost.run`), lalu tempel dengan akhiran `/api_sipantas/`.
3. **Build & Pemasangan Aplikasi di HP:**
   * Buka proyek di **Android Studio** atau jalankan `./gradlew assembleDebug` untuk menghasilkan `app/build/outputs/apk/debug/app-debug.apk`, lalu instal ke HP Android.
   * Apabila muncul peringatan instalasi sumber tidak dikenal, pilih *"Tetap Instal"*.
4. **Pengaturan Alamat Server di Aplikasi:**
   * Buka aplikasi SIPANTAS, masuk ke **Pengaturan Server**, masukkan alamat server aktif (misal `http://192.168.1.6/api_sipantas/` atau URL tunnel HTTPS), ketuk **Uji Koneksi**, lalu **Simpan**.
5. **Akun Uji Coba Cepat (Demo):**
   * **Warga Aktif:** NIK `7371471240100001` / Password: `password123` *(Axel Zhaesar Tandibua - RT 01 / RW 03)*
   * **Ketua RT 01:** Username `rt_01` atau NIK `7371010202020001` / Password: `password123` *(Dahlia - Ketua RT 01)*
   * **Ketua RW 03:** Username `rw_03` atau NIK `7371010202020002` / Password: `password123` *(Ir. Muh Tamrin - Ketua RW 03)*
   * **Petugas Kelurahan:** Username `kelurahan` / Password: `password123` *(Drs. H. Mulyadi)*
   * **Admin Web:** Akses melalui browser komputer di `http://localhost/api_sipantas/admin/login.php` dengan Username `admin` / Password: `admin`.
