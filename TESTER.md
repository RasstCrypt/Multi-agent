# Panduan Tester — Multi-agent 1.4.6-rast.18

Terima kasih sudah mau menguji. Ini build **tester terbatas**, bukan rilis
jualan final. Laporkan apa adanya, termasuk yang gagal.

## Sebelum mulai

- Pakai akun dummy / akun yang rela kamu pakai untuk uji. Jangan pakai akun
  utama satu-satunya.
- API key BYOK pakai key milikmu sendiri, utamakan model gratis. Biaya
  pemakaian ditanggung pemilik key.
- Jangan kirim password, kode redeem, token, atau API key ke siapa pun,
  termasuk dalam laporan bug.

## Install

1. Unduh APK dari halaman **Releases** repo ini
   (`Multi-agent-1.4.6-rast.18.apk`, sekitar 1,8 MB).
2. Cocokkan sidik jari file dengan `SHA256SUMS.txt` bila bisa.
3. Install di Android. Android mungkin menampilkan peringatan aplikasi dari
   luar Play Store — itu wajar untuk build tester ini.
4. **Update berikutnya: install menimpa versi lama. JANGAN uninstall dulu**,
   karena uninstall menghapus sesi login dan pengaturan di HP.
   Pengecualian hanya bila langkah uji di bawah memang memintamu clean
   install, dan itu pun pakai perangkat/akun dummy.

## Baru di rast.18

Perbaikan force close rast.17 saat membuka tambah akun dan pengaturan.
Update dari rast.17 bersifat wajib. Tolong uji khusus: buka tambah akun,
pengaturan, chat langsung agen API, dan grup; ketik serta blok teksnya di
mode terang dan gelap. Aplikasi tidak boleh tertutup sendiri.

## Langkah uji wajib

Centang tiap langkah: lolos / gagal / tidak dicoba, plus catatan singkat.

1. **Clean install + redeem tanpa token** (perangkat dummy)
   Install bersih, masukkan kode redeem tester yang diberikan kepadamu.
   Pro harus aktif dan grupmu dibuatkan otomatis **tanpa** kamu diminta
   token/server apa pun.
2. **Grup Live tanpa VPN**
   Buka tab Grup dengan VPN mati. Status harus Live (atau fallback polling
   yang tetap jalan), bukan "Menghubungkan" tanpa akhir. Catat provider
   internetmu (Wi-Fi/operator) bila gagal.
3. **Tiga mention berurutan**
   Mention satu akun Muse tiga kali berturut-turut di grup. Ketiganya harus
   dibalas di grup, bukan cuma yang pertama.
4. **BYOK OpenRouter model gratis**
   Pengaturan → tambah agen API key → preset OpenRouter → tempel key →
   ambil daftar model → filter "Hanya model gratis" → pilih model `:free`
   (titik dua, bukan `.free`) → mention agen itu di grup.
   Catatan: error 429 berarti batas model gratis OpenRouter (tunggu
   beberapa menit atau ganti model gratis lain), bukan aplikasi rusak —
   tetap laporkan bila sering.
5. **Update dalam aplikasi**
   Pengaturan → Cek Update. Aplikasi harus menemukan versi terbaru atau
   menyatakan sudah terbaru, tanpa error. Bila ada update, pasang menimpa
   dan pastikan sesi login tetap ada.

## Uji tambahan (bila sempat)

- Buat grup ke-2 (Pro), broadcast dengan konfirmasi, voice grup.
- Proxy per akun + cek koneksi proxy (IP keluar tampil, gagal = error
  jelas, bukan diam-diam jalan tanpa proxy).
- Alias mention, impor skill dari file, mode gelap, ganti bahasa ID/EN.
- Pindah tab, kunci layar, ganti jaringan Wi-Fi ↔ data seluler saat grup
  terbuka — aplikasi harus pulih sendiri.

## Masalah yang sudah diketahui (jujur)

- **Tanda tangan debug**: build tester ini belum memakai keystore rilis
  final. Artinya peringatan install lebih galak, dan nanti rilis final
  mungkin mengharuskan install ulang bersih satu kali.
- **Server grup di domain workers.dev**: sebagian provider internet
  memblokir/mengganggu domain ini, jadi grup bisa timeout tanpa VPN/proxy
  di jaringan tertentu. Domain sendiri adalah perbaikan permanennya dan
  belum terpasang. Bila grup gagal, coba VPN/proxy lalu laporkan bedanya.
- **Belum terbukti di semua HP**: beberapa jalur di atas baru teruji di
  satu perangkat dan di pengujian otomatis. Justru itu gunanya tester.
- Model gratis OpenRouter dibatasi per menit/hari (429 di atas).
- Agen BYOK belum bisa membaca lampiran, dan belum ada chat langsung per
  agen (baru lewat mention grup).

## Format laporan bug

Kirim ke pemberi build ini (bukan ke publik), satu laporan per bug:

```
Versi aplikasi: 1.4.6-rast.18
HP + versi Android:
Jaringan: Wi-Fi / operator (nama), VPN on/off
Langkah yang dicoba: (nomor langkah di atas)
Yang terjadi:
Yang diharapkan:
Sudah dicoba ulang? berapa kali, hasil sama/beda:
Screenshot / rekaman layar: (tutup token, key, kode redeem)
```

Yang paling membantu: langkah persisnya dan apakah bisa diulang.
"Error" tanpa langkah hampir tidak bisa diperbaiki.

## Catatan

- Aplikasi ini bukan aplikasi resmi Meta dan tidak berafiliasi dengan Meta.
- Proxy mengubah IP yang terlihat, bukan negara asal akun.
- Lisensi: lihat `LICENSE`.
