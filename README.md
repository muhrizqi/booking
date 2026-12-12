# Guest House Masjid Jogokariyan

Aplikasi web ringan untuk melihat tanggal kosong dan booking guest house. Dibuka dari HP Android maupun iPhone tanpa instal apa pun.

**Alur**

1. Calon penyewa melihat kalender kosong, memilih tanggal, mengisi nama dan nomor WhatsApp.
2. Admin menerima pesan WhatsApp berisi detail booking dan link ke panel admin.
3. Admin mengecek DP, lalu memilih **Terima** atau **Tolak** di panel.
4. Penyewa menerima WhatsApp: booking dikonfirmasi, beserta jam check-in, check-out, dan aturan menginap.

Tanggal yang sudah diterima otomatis tertutup di kalender. Booking yang belum diproses menahan tanggal selama 24 jam (bisa diubah), supaya tidak terjadi dua orang memesan tanggal yang sama.

## Menjalankan di komputer

Butuh Node.js 22.13 atau lebih baru.

```bash
npm install
cp .env.example .env      # lalu isi ADMIN_PASSWORD
npm start
```

Windows PowerShell:

```powershell
npm install
$env:ADMIN_PASSWORD="passwordku"; npm start
```

Buka http://localhost:3000 (publik) dan http://localhost:3000/admin (admin). Data tersimpan di folder `data/` (SQLite, tanpa instal database).

## Deploy dengan Coolify

1. Unggah proyek ini ke GitHub.
2. Di Coolify: **New Resource**, pilih repository, **Build Pack: Dockerfile**.
3. **Ports Exposes**: `3000`. Isi domain, misalnya `guesthouse.lewat.web.id`.
4. **Environment Variables** (lihat `.env.example`):
   - `ADMIN_PASSWORD` (wajib)
   - `BASE_URL` (alamat domain lengkap dengan https, dipakai untuk link di pesan WhatsApp)
   - `PORT` (sesuai Ports Exposes di Coolify)
   - Jangan isi `DATA_DIR`. Di Docker sudah otomatis `/data`.
   - Pengaturan WhatsApp tidak perlu lewat environment variable, atur dari menu Pengaturan di panel admin.
5. **Persistent Storage**: tambahkan volume yang dipasang ke `/data`. Tanpa ini, data booking hilang setiap kali redeploy.
6. Deploy. Health check: `/healthz`.

Setelah login admin, buka **Pengaturan** dan isi informasi rekening DP, jam check-in dan check-out, serta aturan menginap.

## WhatsApp otomatis

Semua diatur dari **Admin, menu Pengaturan**, tanpa mengubah environment variable atau redeploy:

- **Nomor admin**: satu nomor per baris (maksimal 5). Semua nomor menerima pemberitahuan booking baru.
- **Penyedia**: WAHA, Fonnte, atau belum aktif.
- **WAHA**: alamat WAHA, nama sesi, dan API key. API key tersimpan di server dan tidak pernah ditampilkan kembali di browser.
- **Cek koneksi** menampilkan status sesi WAHA dan nomor akun pengirim. **Kirim pesan uji** mengirim pesan ke semua nomor admin dan menampilkan hasil per nomor.

Catatan penting: nomor admin harus berbeda dari nomor akun yang terhubung ke WAHA. Pesan dari sebuah nomor ke nomor itu sendiri tidak muncul sebagai notifikasi. Aplikasi memberi peringatan bila keduanya sama.

Jika `WA_PROVIDER`, `WAHA_URL`, `WAHA_API_KEY`, `WAHA_SESSION`, atau `FONNTE_TOKEN` sudah ada di environment saat database pertama kali dibuat, nilainya dipakai sebagai nilai awal. Setelah itu menu Pengaturan yang berlaku.

Dengan penyedia "belum aktif", pesan tidak dikirim otomatis tetapi tetap dicatat di menu **Pesan** dan bisa dikirim lewat tombol WhatsApp. Pesan yang gagal bisa dikirim ulang dari menu **Pesan**.

## Harga

Harga dihitung **per malam menginap**, dengan urutan prioritas:

1. **Harga khusus tanggal** (menu Harga): nama, rentang tanggal, harga per malam, dan minimal menginap. Untuk tanggal merah, libur sekolah, Tahun Baru, Idul Fitri, Idul Adha, dan sejenisnya. Bila dua aturan tumpang tindih, aturan dengan rentang paling sempit yang dipakai (misalnya "Malam Tahun Baru" mengalahkan "Libur Natal dan Tahun Baru").
2. **Harga akhir pekan**, untuk malam yang Anda pilih (bawaan Jumat dan Sabtu). Kosongkan bila sama dengan hari biasa.
3. **Harga hari biasa**.

Contoh: menginap Jumat sampai Senin berarti 3 malam: Jumat dan Sabtu memakai harga akhir pekan, Minggu memakai harga hari biasa, kecuali ada aturan khusus.

Aturan "minimal menginap" berlaku bila ada satu malam dalam masa menginap yang tercakup aturan itu. Tamu yang melebihi kapasitas normal dikenai biaya tambahan per orang per malam (bila diisi). Perubahan harga tidak memengaruhi booking yang sudah dibuat, karena total dikunci saat booking dikirim. Tanggal merah tidak diisi otomatis; masukkan sendiri dari kalender resmi pemerintah setiap tahun.

## Mode PJ (tanpa harga)

Untuk dipakai para PJ, harga bisa disembunyikan: **Admin → Pengaturan → Tampilan harga**, hilangkan centang "Tampilkan harga di halaman publik".

- Kalender dan hero tidak lagi menampilkan harga. Server juga tidak mengirim harga ke browser.
- Di form booking, harga total diisi sendiri (DP dihitung dari angka itu sesuai persen DP).
- PJ wajib dipilih. Kelola daftar di **Admin → PJ**; tiap PJ punya tautan pribadi `/?p=kode` yang mengunci namanya.
- Nama PJ tampil di bawah tanggal yang sudah terboking; ketuk tanggalnya untuk melihat keterangan.
- PJ yang sudah punya booking tidak bisa dihapus (nonaktifkan saja). Mengganti nama ikut memperbarui riwayat.
- Konfirmasi WhatsApp (diterima/ditolak/dibatalkan) bawaannya dikirim ke PJ saja; ubah ke "PJ dan tamu" di Pengaturan → Konfirmasi WhatsApp. Tanpa PJ atau tanpa nomor HP PJ, konfirmasi dikirim ke tamu.
- **Komisi PJ:** persen komisi diatur di Pengaturan → Komisi PJ (bawaan 10%). Komisi baru bisa dibayar setelah tamu check-out, karena booking bisa dibatalkan sebelumnya. Tiap pagi (mulai 08.00 WIB) admin dapat pengingat WhatsApp bila ada komisi siap dibayar.
- Tiap PJ bisa diisi rekening (bank, nomor, atas nama); tampil di kartu komisi dan di pengingat WhatsApp admin. Rekening hanya terlihat di panel admin.
- **Tab Tindak lanjut** (lencana merah = ada yang perlu diurus): komisi siap dibayar (tombol "Sudah dibayar"), booking menunggu konfirmasi, tamu check-in hari ini dan besok, dan komisi yang masih menunggu check-out. Total komisi per PJ tampil di tab PJ.
- Menyalakan kembali tampilan harga mengembalikan perilaku semula.

## Pembayaran, edit data, dan keuangan

- **Catat pembayaran** (kartu booking): catat DP, tambahan DP, atau pelunasan dengan tanggal dan catatan. Customer yang membayar lebih dari DP yang diminta cukup dicatat sesuai jumlah sebenarnya. Kartu menampilkan "Diterima" dan "sisa". Saat booking diterima tanpa pembayaran tercatat, DP yang diminta otomatis dicatat.
- **Batal atau tolak booking yang sudah dibayar**: muncul jendela untuk mengisi jumlah yang dikembalikan ke customer (0 = DP tidak dikembalikan, ada tombol cepat untuk kembalikan semua atau separuh). Pengembalian dicatat sebagai uang keluar dan jumlahnya ikut dikirim di WhatsApp pembatalan. Pengembalian juga bisa dicatat menyusul lewat "Uang masuk dan pengembalian" di kartu booking. DP yang ditahan masuk laporan sebagai "DP hangus" (pemasukan, tanpa komisi PJ).
- **Pengeluaran** (tab Keuangan, bagian bawah): catat "Bagian PJ dari DP hangus" (pilih booking batal yang DP-nya ditahan; PJ terisi otomatis; jumlah ditentukan admin dan tidak boleh melebihi sisa DP hangus) atau "Pengeluaran lain" (wajib diberi keterangan). Laporan menampilkan bagian PJ per PJ, pengeluaran lain di total, dan "Perkiraan bersih" = uang diterima + DP hangus - komisi - bagian PJ - pengeluaran lain.
- **Ubah data**: nama, WhatsApp, jumlah tamu, PJ, total, DP yang diminta, dan catatan. Tanggal tidak diubah di sini (batalkan lalu buat baru).
- **Perpanjang tahan**: pada booking yang menunggu, tambah masa tunggu DP (jam) dari batas sekarang. Bila masa tunggu sudah habis, bisa diperpanjang selama tanggalnya belum diambil orang lain.
- **Tab Keuangan**: per bulan check-in (atau semua waktu): nilai booking, uang diterima, belum dibayar, komisi, dan nilai setelah komisi, dipisah per PJ dan "Tanpa PJ". Uang yang masuk dari booking batal atau ditolak ditandai terpisah.

## Buku kas, edit transaksi, dan jadwal kebersihan

- **Buku kas riil** (tab Keuangan): menggabungkan semua uang masuk (pembayaran booking, pemasukan kas lain) dan uang keluar (pengembalian dana, pengeluaran, bagian PJ, komisi dibayar) secara kronologis, lengkap dengan saldo berjalan. Dihitung menurut tanggal transaksi, berbeda dengan laporan per PJ yang menurut bulan check-in.
- **Pemasukan kas lain**: modal awal atau dana tambahan di luar booking (wajib ada keterangan).
- **Edit transaksi**: pembayaran dan pengeluaran bisa diedit nominal, tanggal, dan catatannya langsung dari buku kas atau jendela pembayaran booking. Bila booking hanya punya satu pembayaran DP, DP booking ikut tersinkron.
- **Salin jadwal kebersihan dan extra bed (WA)** (tab Kalender): membuat pesan WhatsApp berisi jadwal siap sebelum check-in, jumlah extra bed (kapasitas ranjang normal 7 orang), dan jadwal bersih setelah check-out untuk booking diterima mendatang.

## Panel admin

- **Booking**: daftar menunggu, diterima, ditolak atau batal. Terima, tolak, atau batalkan dengan satu ketukan.
- **Kalender**: lihat isi tiap malam, blokir tanggal (perbaikan, acara masjid), dan tambah booking manual untuk tamu dari WhatsApp, telepon, atau OTA.
- **Harga**: harga hari biasa, harga akhir pekan, harga khusus tanggal (tanggal merah, Tahun Baru, hari raya, libur sekolah), dan pratinjau 28 malam ke depan. Lihat bagian "Harga" di bawah.
- **Pengaturan**: nomor WhatsApp admin dan koneksi WAHA, rekening DP, persentase DP, jam check-in dan check-out, daftar aturan, kapasitas, dan isi rumah.
- **Pesan**: log semua pesan WhatsApp.

Alamat panel bisa diganti dengan `ADMIN_PATH`, misalnya `/atur`.

## Struktur

```
server.js            API dan penyajian halaman
src/db.js            skema SQLite dan data awal
src/wa.js            pengiriman WhatsApp (Fonnte, WAHA)
src/messages.js      isi pesan WhatsApp
src/util.js          tanggal, nomor telepon, pembatas laju
public/              halaman publik (index.html, css, js)
views/admin.html     halaman admin (tidak disajikan sebagai file statis)
Dockerfile           untuk Coolify
```

## Persiapan pengembangan berikutnya

Database sudah memakai tabel `units`: setiap booking dan blokir terikat ke `unit_id`, dan API menerima parameter `unit`. Menambah unit guest house atau kamar hotel tinggal menambah antarmuka pemilih unit di halaman publik dan admin. Fitur lain (channel manager OTA, payment gateway, housekeeping, POS, laporan) bisa ditambahkan sebagai tabel dan menu baru tanpa mengubah alur yang ada.

## Cadangan dan pemulihan (di panel admin)

Admin → Pengaturan → **Cadangan data**:
- **Unduh cadangan sekarang**: mengunduh file `.db` yang utuh (salinan konsisten, aman walau ada yang sedang memesan).
- **Pulihkan dari file**: unggah file `.db`; diperiksa dulu (bukan file rusak/asing), lalu harus mengetik PULIHKAN. Data sekarang otomatis disimpan sebagai `sebelum-restore-*` sehingga pemulihan bisa dibatalkan. File dari versi aplikasi yang lebih lama juga bisa dipulihkan.
- Aplikasi membuat cadangan otomatis tiap hari di `DATA_DIR/backups` (7 terakhir), tampil di daftar "Cadangan di server" lengkap dengan Unduh, Pulihkan, dan Hapus.
- Cadangan memuat semua data, termasuk kunci WhatsApp. Simpan di tempat aman. Cadangan di server ikut volume, jadi tetap unduh ke komputer untuk jaga-jaga bila volume hilang.

## Backup (manual lewat server)

Seluruh data ada di `/data/guesthouse.db`. Gunakan fitur backup volume Coolify, atau salin file tersebut (beserta `guesthouse.db-wal` bila ada) secara berkala.

## Istilah PJ dan DP di pesan WhatsApp

- Istilah "pemasar" di seluruh tampilan, pesan WA, dan dokumen ini diganti menjadi **PJ (penanggung jawab)**. Hanya istilahnya yang berubah: nama tabel, kolom, alamat API (`/marketers`), dan data lama tetap sama.
- Pesan konfirmasi ke customer/PJ kini memuat **DP yang sudah diterima** dan **sisa pembayaran** (atau "lunas"). Pesan pembatalan/penolakan memuat DP yang sudah diterima sebelum pengembalian, lalu jumlah pengembalian bila ada.
