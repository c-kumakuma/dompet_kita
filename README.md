# Dokumentasi Aplikasi Keuangan: Dompet Keluarga (V5.0)

**Dompet Keluarga** adalah aplikasi pencatatan dan manajemen keuangan rumah tangga berbasis web (*Progressive Web App / Mobile-First*) yang menggunakan **Google Sheets** sebagai basis data utama dan **Google Apps Script** sebagai *backend* API. Aplikasi ini dirancang adaptif untuk seluruh anggota keluarga (Admin/Orang Tua, Anak, hingga Lansia) dalam satu ekosistem terpadu.

---

## 1. Arsitektur & Keamanan Sistem

* **Frontend (`index.html`)**: Antarmuka responsif berbasis HTML5, Bootstrap 5.3.3, Bootstrap Icons, dan Chart.js yang dapat di-hosting gratis melalui GitHub Pages dan dipasang ke layar utama (*Add to Home Screen*) pada iOS maupun Android.
* **Backend (`Code.gs`)**: Layanan REST API berbasis Google Apps Script yang menangani validasi data, penguncian konkurensi (`LockService`), sanitasi rumus (*Anti-Formula Injection*), dan integrasi **Gemini 2.5 Flash Vision API** untuk pemindaian struk belanja.
* **Database (Google Sheets)**: Menyimpan 5 tabel (*sheet*) utama yang otomatis dibuat saat inisialisasi:
  1. `Transaksi` — Mencatat seluruh arus kas masuk, keluar, investasi, dan transfer antar rekening.
  2. `Rekening` — Menyimpan daftar dompet tunai, rekening bank, portofolio investasi, dan kartu kredit.
  3. `Tagihan` — Daftar tagihan rutin bulanan beserta tanggal jatuh tempo dan status pelunasan.
  4. `Anggota` — Profil anggota keluarga beserta peran (*Admin/Anggota*), mode usia (*Dewasa/Anak/Lansia*), avatar, dan warna lencana.
  5. `Kategori` — Daftar kategori transaksi dengan penyesuaian label bahasa antara tampilan Dewasa dan Anak.
* **Keamanan Berlapis**:
  * **Token Rahasia (`FAMILY_TOKEN`)**: Disimpan di *Script Properties* Google Apps Script; setiap permintaan baca/tulis wajib menyertakan token yang cocok.
  * **Kontrol Akses Berbasis Peran (*RBAC*)**: *Admin* dapat memantau seluruh arus kas keluarga, mengelola tagihan rutin, dan mengatur anggota. *Anggota Non-Admin* hanya melihat transaksi serta rekening milik pribadi/bersama, dan hanya dapat menghapus transaksi miliknya sendiri pada hari yang sama.
  * **Tautan Undangan Hash (`#`)**: Parameter koneksi (`api`, `token`, `user`) dikirim melalui URL *fragment* (`#`) dan langsung dibersihkan dari bilah alamat setelah tersimpan di `localStorage` perangkat.

---

## 2. Panduan Instalasi & Konfigurasi Awal

### Tahap A: Menyiapkan Google Sheets & Google Apps Script
1. Buat file **Google Sheets** baru di Google Drive (misalnya beri nama `Database Dompet Keluarga`).
2. Buka menu **Extensions > Apps Script**.
3. Hapus kode bawaan di `Code.gs`, tempelkan seluruh kode **`Code.gs` V5.0**, lalu simpan (`Ctrl + S` / `Cmd + S`).
4. Jalankan fungsi **`setupInitialSheets`** satu kali dari bilah alat atas untuk membuat 5 *sheet* beserta kategori dan rekening bawaan (berikan izin akses saat diminta).
5. Buka **Project Settings** (ikon gerigi di panel kiri) → gulir ke bagian **Script Properties** → klik **Add script property**:
   * **Property**: `FAMILY_TOKEN` → **Value**: isi kode rahasia keluarga Anda (misalnya `KeluargaBahagia2026`).
   * *(Opsional untuk fitur Scan Struk AI)* **Property**: `GEMINI_API_KEY` → **Value**: isi API Key dari Google AI Studio.
6. Klik **Deploy > New deployment**:
   * **Select type**: `Web app`
   * **Execute as**: `Me`
   * **Who has access**: `Anyone`
   * Klik **Deploy**, lalu salin **Web App URL** yang berakhiran `/exec`.

### Tahap B: Hosting Frontend (`index.html`)
1. Unggah file **`index.html`** ke repositori GitHub Anda (atau layanan *static hosting* lainnya).
2. Aktifkan **GitHub Pages** pada menu **Settings > Pages** (pilih branch `main` dan folder `/ (root)`).
3. Buka alamat situs GitHub Pages Anda di browser.

### Tahap C: Menghubungkan Aplikasi & Membagikan ke Keluarga
1. Pada tampilan awal aplikasi, pilih profil **Admin** (misalnya Bapak/Papa).
2. Ketuk ikon **Pengaturan (⚙️)** di pojok kanan atas:
   * Masukkan **URL Google Apps Script Web App** (`/exec`).
   * Masukkan **Token Rahasia Keluarga (`FAMILY_TOKEN`)**.
   * Klik **Simpan & Hubungkan**.
3. **Membagikan Akses ke HP Anggota Keluarga Lain**:
   * Buka kembali ikon **Pengaturan (⚙️)**.
   * Pada bagian **Anggota Keluarga, Avatar & Link HP Aman**, ketuk ikon rantai (**🔗**) di samping nama anggota (misalnya Ibu/Mama atau Anak).
   * Kirim tautan yang tersalin ke WhatsApp anggota keluarga tersebut. Saat dibuka di HP mereka, koneksi dan profil akan otomatis terpasang tanpa perlu mengetik URL maupun token secara manual.
   * *Tips*: Di Safari (iOS) ketuk **Share > Add to Home Screen**; di Chrome (Android) ketuk **Menu (⋮) > Add to Home Screen** agar aplikasi tampil layar penuh layaknya aplikasi native.

---

## 3. Panduan Fitur Utama

### A. Beranda (Dashboard)
* **Filter Anggota (Khusus Admin)**: Deretan tombol kapsul (*pill*) di bagian atas memungkinkan Admin melihat ringkasan keuangan gabungan (`Semua`) atau per individu.
* **Kartu Arus Kas Bulanan**: Menampilkan sisa arus kas bersih bulan berjalan beserta rincian **Pemasukan**, **Pengeluaran**, dan **Investasi**, serta lencana **Total Aset** bersih.
* **Mode Privasi (Ikon Mata 👁️)**: Menyembunyikan seluruh nominal uang dan menyamarkan nomor rekening saat aplikasi dibuka di tempat umum.
* **Indikator Kesehatan & Grafik**: Menampilkan rasio pengeluaran terhadap pemasukan, porsi tabungan/investasi (*Saving Rate*), serta diagram donat proporsi pengeluaran per kategori.

### B. Catat Transaksi & Scan Struk AI
* **3 Jenis Arus Kas**:
  * **Keluar**: Belanja dan pengeluaran konsumtif.
  * **Masuk**: Gaji, bonus, uang saku, atau pencairan dana.
  * **Investasi**: Alokasi dana darurat, emas, reksadana, atau saham (dihitung terpisah dari pengeluaran konsumtif agar tidak merusak rasio belanja).
* **Scan Struk Otomatis**: Ketuk tombol **Scan Struk** untuk memotret nota belanja; AI akan otomatis mengisi nominal total, tanggal, kategori yang paling sesuai, dan nama toko.
* **Deteksi Duplikasi**: Aplikasi memberi peringatan otomatis jika terdeteksi transaksi dengan tanggal, tipe, kategori, dan nominal yang identik pada hari yang sama.

### C. Manajemen Rekening, Investasi & Kartu Kredit
* **Multi-Akun**: Mendukung akun jenis **Tabungan/Kas**, **Investasi**, dan **Kartu Kredit** lengkap dengan nomor rekening/kartu yang bisa disalin sekali ketuk.
* **Transfer & Pembayaran Kartu Kredit**:
  * Ketuk tombol **Transfer** di tab *Rekening* untuk memindahkan saldo antar rekening tanpa menggelembungkan statistik pemasukan/pengeluaran bulanan.
  * Jika rekening tujuan adalah **Kartu Kredit**, nominal transfer otomatis mengurangi saldo tagihan kartu kredit (mendukung pelunasan penuh, angsuran cicilan 0%, maupun pembayaran minimum). Tersedia juga kolom **Biaya Admin** opsional yang otomatis dicatat sebagai pengeluaran.

### D. Tagihan Rutin Bulanan
* Admin dapat mendaftarkan tagihan rutin (listrik, internet, IPL, dll.) beserta tanggal jatuh tempo.
* Pengingat otomatis akan muncul di Beranda mulai **H-5** sebelum tanggal jatuh tempo.
* Saat mengetuk **Bayar**, pengguna dapat menyesuaikan nominal tagihan aktual bulan tersebut dan memilih rekening sumber pembayarannya.

### E. Kustomisasi Tampilan & Mode Adaptif Usia
* **5 Tema Gradasi Hangat & Mode Gelap**: Tersedia pilihan tema *Senja Terakota*, *Kopi Karamel*, *Zaitun & Sage*, *Mawar & Persik*, dan *Samudra Senja*, dilengkapi tombol mode gelap/terang di bilah atas.
* **Kustomisasi Profil**: Setiap anggota dapat mengganti nama panggilan, memilih dari 12 ikon avatar, dan mengatur warna lencana. Perubahan nama panggilan otomatis menyinkronkan seluruh riwayat transaksi dan kepemilikan rekening lama.
* **3 Mode Usia Otomatis**:
  * **Mode Dewasa**: Akses fitur penuh sesuai peran (*Admin* atau *Anggota*).
  * **Mode Anak**: Menyederhanakan istilah kategori (misalnya *Jajan & Makan*, *Uang Saku*), menyembunyikan tab tagihan rumah tangga, dan membatasi tampilan hanya pada saku pribadi.
  * **Mode Lansia**: Memperbesar ukuran huruf dan ikon, menyembunyikan grafik kompleks, serta menyediakan dua tombol aksi cepat berukuran besar (*Catat Uang Keluar* dan *Catat Uang Masuk*) di layar utama.

---

## 4. Pemeliharaan & Pemecahan Masalah

| Kendala | Penyebab Umum | Solusi |
| :--- | :--- | :--- |
| Muncul banner **Koneksi Terkunci** | `FAMILY_TOKEN` di pengaturan aplikasi belum diisi atau berbeda dengan *Script Properties* di Apps Script. | Samakan nilai `FAMILY_TOKEN` di menu **Pengaturan (⚙️)** aplikasi dengan yang ada di Google Apps Script. |
| Perubahan pada `Code.gs` tidak berpengaruh | Pembaruan kode di editor Apps Script belum dibuatkan versi *deployment* baru. | Klik **Deploy > Manage deployments > Edit (ikon pensil) > Version: New version > Deploy**. |
| Fitur **Scan Struk** gagal | `GEMINI_API_KEY` belum ditambahkan atau kuota API habis. | Pastikan properti `GEMINI_API_KEY` sudah terpasang benar di *Project Settings > Script Properties*. |
| Tampilan di HP belum berubah setelah pembaruan `index.html` | Browser menyimpan *cache* versi lama. | Tutup paksa aplikasi dari *app switcher* HP, atau lakukan *Hard Refresh* di browser sebelum membuka ulang. |
