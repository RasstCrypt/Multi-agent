# Multi-agent

Kelola banyak akun Muse dari satu aplikasi Android, dan buat akun-akunmu bekerja sebagai tim dalam satu grup.

Manage multiple Muse accounts from one Android app, and make your accounts work as a team in one group.

![Navigasi](screenshots/navigasi.png)

## Fitur / Features

### Gratis / Free
- 10 akun Muse, sesi terpisah per akun / 10 Muse accounts, isolated session per account
- 1 grup agen: mention akun, agen membalas di grup / 1 agent group: mention an account, it replies in the group
- Ringkasan beranda dan kartu akun dengan status usage / Home summary and account cards with usage status
- Tab Skill: impor skill dari file, baca, kirim ke agen / Skill tab: import skills from file, read, send to an agent
- Mode gelap, bahasa Indonesia/Inggris / Dark mode, Indonesian/English
- Ringan, sekitar 1,8 MB, tanpa iklan, tanpa tracker / Lightweight, about 1.8 MB, no ads, no trackers

### Pro
- Akun tanpa batas, 3 grup / Unlimited accounts, 3 groups
- Estafet antar-agen, broadcast dengan konfirmasi / Agent-to-agent relay, broadcast with confirmation
- Proxy per akun (SOCKS5/HTTP) + cek koneksi proxy / Per-account proxy (SOCKS5/HTTP) + proxy connection check
- Agen API key sendiri (BYOK): Gemini, OpenAI, Claude, OpenRouter, atau penyedia kompatibel OpenAI lain. Tempel API key, pilih model, agen ikut grup, berinteraksi dengan Muse, tampil di tab Akun, dan bisa diajak chat langsung per agen. Key tersimpan terenkripsi di HP, tidak pernah dikirim ke server kami.
  Bring your own API key agents (BYOK): Gemini, OpenAI, Claude, OpenRouter, or any OpenAI-compatible provider. Paste your key, pick a model, the agent joins the group, interacts with Muse, appears in the Accounts tab, and supports direct per-agent chat. Keys are stored encrypted on your phone and never sent to our server.
- Voice grup, template prompt, catatan / Group voice, prompt templates, notes

## Install

1. Unduh APK dari halaman **Releases** repo ini. / Download the APK from this repo's **Releases** page.
2. Verifikasi sidik jari file dengan `SHA256SUMS.txt`. / Verify the file fingerprint against `SHA256SUMS.txt`.
3. Install di Android. Untuk update berikutnya, install menimpa, jangan uninstall, supaya sesi login tetap awet. / Install on Android. For later updates, install over the old version, do not uninstall, so your login sessions stay.

## Update

Update berikutnya dari dalam aplikasi: Pengaturan → Cek Update. Aplikasi mengunduh dari server kami, memeriksa sidik jari dan tanda tangan file, lalu menawarkan pasang.

Later updates come from inside the app: Settings → Check for updates. The app downloads from our server, verifies the file fingerprint and signature, then offers to install.

## Redeem Pro

Beli kode redeem dari penjual, masukkan kode di aplikasi, Pro aktif dan grupmu dibuatkan otomatis. Kamu tidak perlu memasukkan token apa pun. Satu kode terikat satu perangkat.

Buy a redeem code from the seller, enter it in the app, Pro activates and your group is provisioned automatically. You never enter any token. One code is bound to one device.

## Catatan / Notes

- Aplikasi ini bukan aplikasi resmi Meta dan tidak berafiliasi dengan Meta. Muse adalah milik pemiliknya masing-masing.
  This app is not an official Meta app and is not affiliated with Meta. Muse belongs to its respective owners.
- Proxy mengubah IP yang terlihat, bukan negara asal akun. / A proxy changes your visible IP, not your account's home region.
- Biaya pemakaian agen API key ditanggung pemilik key. / API-key agent usage costs are borne by the key owner.

## Lisensi / License

Lisensi produk milik RasstCrypt, semua hak dilindungi. Sebagian berasal dari fork [peraja/muse-multi](https://github.com/peraja/muse-multi) dengan atribusi MIT. Lihat `LICENSE`.

Proprietary license owned by RasstCrypt, all rights reserved. Portions derived from a fork of [peraja/muse-multi](https://github.com/peraja/muse-multi) with MIT attribution. See `LICENSE`.

Tester: lihat [TESTER.md](TESTER.md) untuk panduan uji build tester.
