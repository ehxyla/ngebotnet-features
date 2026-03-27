# Fitur - ngebotnet

## Pendahuluan
Dokumen ini berisi analisis lengkap terhadap semua fitur yang tersedia dalam sistem **ngebotnet**, mencakup dashboard manajemen tenant, fitur bot WhatsApp & Telegram, manajemen produk, sistem pembayaran, dan fitur administratif lainnya.

---

## 1. Halaman Dashboard Tenant (Manajemen Web)
Halaman ini adalah pusat kendali bagi setiap tenant (pemilik toko) untuk mengelola bot dan inventaris mereka.

### A. Autentikasi dan Keanggotaan
*   **Sistem Pendaftaran & Trial**: Tenant baru mendapatkan masa percobaan (Trial) otomatis selama 7 hari.
*   **Login & Keamanan Sesi**: Akses kontrol menggunakan enkripsi password dan manajemen sesi yang aman.
*   **Manajemen Langganan (Subscription)**: 
    *   Cek status masa aktif dan tanggal kedaluwarsa.
    *   Pembayaran sewa (perpanjangan 30 hari) langsung dari dashboard menggunakan QRIS (Orkut/Pakasir/Tripay/Midtrans).

### B. Dashboard Ringkasan (Overview)
*   **Statistik Real-time**: Menampilkan jumlah penjualan, total pendapatan, total profit, dan total sisa stok.
*   **Grafik Penjualan**: Visualisasi pendapatan selama 7 hari terakhir.
*   **Audit Logs**: Log aktivitas untuk memantau perubahan penting pada sistem.

### C. Manajemen Bot
*   **WhatsApp Gateway**: 
    *   Koneksi menggunakan metode *Pairing Code*.
    *   Monitoring status koneksi real-time.
    *   Fitur diskoneksi (putuskan sesi) langsung dari web.
*   **Telegram Gateway**:
    *   Input Telegram Bot Token dengan validasi `getMe` otomatis.
    *   Pengaturan Webhook otomatis untuk menerima pesan.
    *   Fitur diskoneksi bot.

### D. Manajemen Produk
*   **Sistem Inventaris (CRUD)**: Tambah, edit, dan hapus produk dengan detail lengkap.
*   **Atribut Produk**:
    *   Kategori & Nama Produk.
    *   Kode Produk (SKU) unik per tenant.
    *   Harga Beli & Profit (Harga Jual otomatis dihitung).
    *   **Stok Multi-line**: Input stok dalam format baris teks (digital products).
    *   **Format Stok**: Kustomisasi format pengiriman stok (contoh: `email|password`).
    *   **Grup & Varian**: Fitur untuk mengelompokkan produk utama dengan varian-varian di bawahnya.
    *   **Deskripsi & SnK**: Pengaturan deskripsi produk dan syarat ketentuan pembelian.

### E. Manajemen Pelanggan (Customers)
*   Integrasi data pelanggan dari WhatsApp dan Telegram.
*   **Sistem Saldo**: Manajemen saldo pelanggan (topup, potong saldo, refund).
*   **Statistik Pelanggan**: Melihat volume transaksi per individu.

### F. Integrasi OrderKuota
*   Fitur khusus untuk mengambil Auth Token dan verifikasi OTP dari layanan OrderKuota guna integrasi pihak ketiga.

---

## 2. Fitur Bot WhatsApp
Bot WhatsApp bertindak sebagai asisten toko otomatis yang melayani pelanggan 24/7.

### A. Fitur Toko (Untuk Pelanggan)
*   `menu` / `start`: Menampilkan daftar menu utama toko.
*   `stok` atau `stock`: Menampilkan daftar kategori produk beserta jumlah stok yang tersedia.
*   `allstok`: Laporan lengkap kondisi stok (tersedia & habis).
*   `buy [kode] [jumlah]`: Membeli produk secara otomatis. Sistem akan mencadangkan (reserve) stok dan memberikan invoice pembayaran.
*   `deposit [nominal]`: Mengisi saldo akun pelanggan melalui QRIS otomatis.
*   `kontak`: Memberikan kartu kontak (VCard) Admin/Owner toko.
*   `cek [ref]`: Memeriksa status pembayaran invoice secara manual.
*   `batal`: Membatalkan antrian pesanan yang belum dibayar.
*   **Navigasi Angka**: Memilih kategori atau produk menggunakan angka di chat.

### B. Fitur Admin Grup (Moderasi)
*   `hidetag`: Melakukan mention ke seluruh anggota grup.
*   `closegroup` / `opengroup`: Menutup atau membuka pengiriman pesan di grup secara instan.
*   `kick`: Mengeluarkan anggota dari grup (dengan cara mention atau membalas chat).

### C. Fitur Owner/Tenant (Kendali Bot)
*   **Auto-Reply (List)**:
    *   `list`: Melihat daftar keyword respon otomatis.
    *   `addlist`, `updatelist`, `dellist`: Menambah, mengubah, atau menghapus respon otomatis (mendukung teks dan media gambar).
*   **Keamanan Grup**:
    *   `antilink`: Menghapus otomatis pesan yang mengandung tautan/link di grup.
*   **Customer Service**:
    *   `slowresp`: Mengaktifkan mode "sibuk" dengan pesan respon otomatis kustom.
    *   **Status Pesanan**:
        *   `setproses` & `setdone`: Mengatur template pesan untuk proses transaksi.
        *   `proses` & `done`: Mengirimkan notifikasi status ke pelanggan dengan cara membalas chat.
        *   **Placeholders Dinamis**: Mendukung tag otomatis seperti `{toko}`, `{tag}`, `{tgl}`, `{jam}`, `{note}`, dan `{desk}`.

---

## 3. Fitur Bot Telegram (Interaktif)
Berbeda dengan WhatsApp, Bot Telegram dioptimalkan untuk interaksi yang lebih kaya menggunakan berbagai jenis keyboard.

### A. Antarmuka Pengguna (UI/UX)
*   **Reply Keyboard (Navigasi Utama)**: Menu statis yang muncul di area keyboard user untuk akses cepat ke:
    *   `🛍️ Produk`: Melihat daftar barang.
    *   `📦 All Stock`: Cek seluruh ketersediaan stok.
    *   `💰 Deposit Saldo`: Topup saldo akun.
    *   `📞 Kontak`: Hubungi admin.
*   **Inline Keyboard (Interaksi Pesan)**: Tombol tombol yang menempel langsung pada pesan untuk pengalaman yang dinamis:
    *   **Navigasi Halaman (Pagination)**: Tombol `Sebelumnya` & `Berikutnya` untuk menjelajahi katalog produk yang panjang.
    *   **Kontrol Kuantitas**: Tombol `+` dan `-` untuk mengubah jumlah pembelian secara real-time tanpa mengirim pesan baru.
    *   **Pemilihan Pembayarannya**: Tombol khusus untuk memilih `Bayar via Saldo` atau `Bayar via QRIS`.
    *   **Manajemen Transaksi**: Tombol `Cek Status` dan `Batalkan` yang terintegrasi di bawah instruksi pembayaran.

### B. Fitur & Keunggulan Telegram
*   **Interaksi Dynamic (Edit Message)**: Sistem secara otomatis memperbarui isi pesan lama (misal: saat mengubah angka jumlah beli) untuk menjaga chat tetap bersih dan interaktif.
*   **Force Reply**: Digunakan untuk meminta input spesifik dari user, seperti saat memasukkan nominal deposit.
*   **Dukungan Media Kayu**: Pengiriman invoice QRIS menggunakan pesan gambar (Photo) dengan caption yang rapi dan tombol interaktif.

---

## 4. Sistem Pembayaran & Keuangan
*   **Multi-Gateway**: Dukungan integrasi dengan Orkut, Pakasir, Tripay, Midtrans, dan mode Simulator.
*   **Pembayaran QRIS**: Generate kode QR otomatis untuk setiap transaksi (Produk & Saldo).
*   **Metode Saldo**: Pelanggan dapat membayar menggunakan saldo akun yang telah didepositkan sebelumnya.
*   **Konfirmasi Otomatis**: Sistem melakukan polling di background untuk memverifikasi pembayaran tanpa intervensi manual.
*   **Keamanan Transaksi**: Stok dikunci (reserved) selama 5 menit saat invoice dibuat untuk menghindari *double-buying*.

---

## 5. Fitur Sistem & Otomatisasi
*   **Laporan Harian**: Pengiriman ringkasan penjualan harian secara otomatis (Produk, jumlah, pendapatan).
*   **Cleanup Background Jobs**:
    *   Penghapusan otomatis invoice yang kadaluarsa (+ pengembalian stok).
    *   Cek status fitur langganan tenant (auto-expire jika sudah habis masa aktifnya).
*   **Enkripsi Data SENSITIF**: Semua token API dan konfigurasi gateway disimpan dalam bentuk terenkripsi.
*   **Notifikasi Admin**: Admin menerima pesan WhatsApp setiap kali ada transaksi sukses atau perpanjangan sewa.

---
*Laporan ini dibuat secara otomatis oleh sistem analisis fitur ngebotnet.*
