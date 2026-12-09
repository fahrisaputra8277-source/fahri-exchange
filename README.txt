FAHRI EXCHANGE V4.7 — PREMIUM + TRADE-STREAM UPDATE

CARA MEMASANG
1. Ekstrak ZIP ke folder baru.
2. Buka Acode > Open Folder, pilih folder Fahri Exchange V4.7.
3. Buka index.html dan jalankan Preview dengan internet aktif.
4. Gunakan Preview/browser yang sama seperti versi sebelumnya agar localStorage V3 tetap terbaca.

FILE
- index.html: struktur halaman dan komponen.
- style.css: tema premium midnight sapphire, violet, dan champagne gold; layout responsif.
- script.js: market stream, portfolio, transaksi, OHLC, order book, dan penyimpanan.

PERUBAHAN V4.7
- Format Rupiah memakai standar Indonesia tanpa pecahan desimal: Rp72.805.360. Titik memisahkan ribuan; koma hanya dipakai untuk desimal bila memang diperlukan.
- Harga market utama menggunakan Binance WebSocket @trade untuk menerima harga pada setiap transaksi yang dipublikasikan, bukan menunggu interval polling.
- Stream @ticker tetap dipakai untuk perubahan 24 jam, high, low, dan volume.
- Render UI dijadwalkan lebih responsif (80 ms debounce) agar update stream segera terlihat tanpa merender DOM untuk setiap pesan bertubi-tubi.
- Tema visual diperkuat: latar berlapis biru sapphire dan violet, kartu saldo dengan gradasi lebih kaya, kartu aset terpisah dengan border dan depth, aksen champagne gold, dan navigasi lebih tegas.
- Struktur serta key localStorage V3 dipertahankan: fahri_exchange_v3_account. Tidak ada reset saldo otomatis.

PORTOFOLIO DAN MARKET
- Target awal yang dipakai saat akun benar-benar baru: Rp83.563.457; alokasi BTC 50%, ETH 35%, USDT 15%.
- AVG BTC 49.725,23 USDT; AVG ETH mengikuti harga saat inisialisasi; AVG USDT 1 USD.
- Aset: BTC, ETH, BNB, XRP, SOL, DOGE, ADA, TRX, LINK, LTC, BCH, DOT, AVAX, SHIB, NEAR, SUI, APT, UNI, XLM, ETC, FIL, ATOM, OP, ARB, PEPE, dan USDT.
- Nilai total adalah kuantitas aktual yang tersimpan dikali harga market aktual dan kurs USD/IDR. Nilai tidak dipaksa kembali ke target awal; harga market, transaksi, dan penarikan dapat mengubah total.
- Jika akun lama sudah memiliki holdings/initialised, V4.7 tidak menimpa kuantitas atau saldo tersebut.

PENTING
- Harga Binance dan kurs memerlukan internet serta dukungan WebSocket/fetch pada browser Android.
- Jika koneksi gagal, data tidak boleh dianggap sebagai harga live; aplikasi menggunakan mekanisme fallback yang sudah ada dan menampilkan status koneksi.
- Saldo, order, deposit, dan withdraw tetap pencatatan lokal prototype. Tidak ada pengiriman uang, koneksi bank, atau transaksi blockchain sungguhan.
- Jangan menghapus data situs/browser atau localStorage jika ingin mempertahankan akun lama.
- Pengujian sintaks JavaScript dan integritas ZIP dilakukan. Koneksi live dan sentuhan Android belum dapat diuji dari lingkungan pembuatan ZIP.


PAKET PWA UNTUK DIPASANG SEPERTI APLIKASI ANDROID
File tambahan: manifest.webmanifest, sw.js, icons/icon-192.png, icons/icon-512.png.

PENTING: ZIP ini belum menjadi APK. Agar tombol "Install app" muncul, host seluruh isi folder ini pada alamat HTTPS (contoh GitHub Pages). Service worker/PWA tidak dapat dipasang dari file:// atau Preview lokal Acode.

LANGKAH RINGKAS GITHUB PAGES
1. Buat repository GitHub baru dan upload seluruh ISI folder ini (bukan ZIP-nya).
2. Repository > Settings > Pages > Deploy from a branch.
3. Pilih branch main dan folder /(root), lalu Save.
4. Tunggu alamat https://...github.io/... aktif. Buka alamat itu di Chrome Android.
5. Menu Chrome (tiga titik) > Install app atau Add to Home screen.

PERHATIAN DATA
Alamat HTTPS mempunyai penyimpanan localStorage yang berbeda dari Preview Acode/file://. Jangan menganggap saldo/riwayat otomatis ikut pindah. Cadangkan data akun dari aplikasi terlebih dahulu jika fitur ekspor tersedia; jika tidak ada, jangan hapus atau menimpa data Preview lama.

Aplikasi tetap memerlukan internet untuk harga market live. Cache hanya menyimpan file aplikasi; data market tidak dibuat-buat dan tidak dijamin tersedia offline.
