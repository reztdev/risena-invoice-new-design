<div align="center">

# 🧾 Risena Generate Invoice

**Buat nota rapi, simpan riwayat, pantau omzet, dan dapat semangat setiap hari.**
Aplikasi invoice untuk usaha kecil, tersedia sebagai **aplikasi Android (APK)** dan **web**.

![Android](https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white)
![Web](https://img.shields.io/badge/Web-HTML-2B5CE6)
![Capacitor](https://img.shields.io/badge/Capacitor-6-119EFF?logo=capacitor&logoColor=white)
![Tema](https://img.shields.io/badge/Tema-Terang%20%26%20Gelap-0F1320)
![Bahasa](https://img.shields.io/badge/Bahasa-Indonesia-D4351C)

</div>

---

## ✨ Tampilan

<table>
  <tr>
    <td align="center"><img src="docs/home.jpg" width="230" alt="Home"><br><sub><b>Home</b><br>Omzet bulan ini, menu cepat, barang keluar</sub></td>
    <td align="center"><img src="docs/home-dark.jpg" width="230" alt="Home tema gelap"><br><sub><b>Tema gelap</b><br>Satu ketukan di pojok kanan atas</sub></td>
    <td align="center"><img src="docs/hasil.jpg" width="230" alt="Hasil invoice"><br><sub><b>Hasil Invoice</b><br>Nota A4 siap simpan atau kirim</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/laporan.jpg" width="230" alt="Laporan"><br><sub><b>Laporan</b><br>Grafik omzet, barang terlaris, pelanggan teratas</sub></td>
    <td align="center"><img src="docs/riwayat.jpg" width="230" alt="Riwayat"><br><sub><b>Riwayat</b><br>Lihat, simpan, bagikan, hapus</sub></td>
    <td align="center"><img src="docs/pengingat.jpg" width="230" alt="Pengingat harian"><br><sub><b>Pengingat harian</b><br>Kata semangat jam 09.00 dan 22.00</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="docs/form.jpg" width="230" alt="Form invoice"><br><sub><b>Form Buat Invoice</b><br>Penerima, barang, catatan, tanda tangan</sub></td>
    <td align="center"><img src="docs/pin.jpg" width="230" alt="Kunci PIN"><br><sub><b>Kunci PIN</b><br>Dibuat saat pertama kali dibuka</sub></td>
    <td align="center"><img src="docs/cari.jpg" width="230" alt="Cari invoice"><br><sub><b>Cari di Riwayat</b><br>Jendela hasil dengan latar blur</sub></td>
  </tr>
</table>

> Gambar Laporan dan Riwayat memakai **data contoh** agar grafiknya terlihat.

---

## 🚀 Fitur

| | Fitur | Keterangan |
|---|---|---|
| 🏠 | **Home** | Omzet bulan ini dengan persen naik atau turun, menu cepat, dan 3 barang yang paling banyak keluar |
| 📝 | **Buat invoice** | Nama, nomor HP, dan alamat penerima, daftar barang dengan subtotal langsung, catatan opsional. Nomor invoice otomatis `RSN-INV-tanggal/bulan/tahun` |
| ⚡ | **Isi otomatis** | Saran nama pelanggan (alamat dan HP terisi sendiri) dan saran barang (harga terakhir terisi sendiri) dari nota lama |
| 📑 | **Duplikat nota** | Satu ketukan di Riwayat membuat nota baru dari nota lama, tinggal ubah qty |
| ✍️ | **Tanda tangan interaktif** | Gambar langsung di layar, tersimpan untuk invoice berikutnya |
| 📄 | **Nota A4** | Tampilan profesional dengan watermark. Nama file PDF mengikuti nomor invoice dan nama penerima, misalnya `RSN-INV-28-11-2026-PT-CINTA-SEJATI.pdf` |
| 🕘 | **Riwayat** | Lihat, simpan, bagikan, dan hapus invoice yang pernah dibuat |
| 📊 | **Laporan** | Grafik garis omzet per hari atau bulan, barang terlaris, pelanggan teratas |
| 🌤️ | **Ikon waktu 3D** | Di pojok kanan kartu Total Omzet, gaya 3D lembut: pagi (matahari dan awan), siang (matahari penuh), sore (matahari senja), malam (bulan dan bintang). Berganti otomatis mengikuti jam HP |
| 💸 | **Pengeluaran dan laba** | Catat pengeluaran (Bahan, Packing, Ongkir, Iklan, Gaji, Lainnya) dari kartu "Laba bulan ini" di Home. Laba = total invoice dikurangi pengeluaran. Grafik Laporan menggabungkan omzet, pengeluaran, dan laba dalam satu grafik |
| 🗂️ | **Riwayat dua tab** | Riwayat berisi tab Invoice dan Pengeluaran. Tab Pengeluaran punya pencarian dengan filter 6 kategori |
| 📊 | **Backup Excel dan JSON** | Invoice diekspor ke satu file .xlsx (lembar Per Toko, Matriks Toko x Barang, Per Barang, Daftar Invoice, Detail Barang, Per Bulan) dan bisa diimpor kembali. Pengeluaran dibackup ke .json. File dibagikan lewat menu Android |
| 🌗 | **Tema terang dan gelap** | Pilihan tema tersimpan otomatis |
| 🔒 | **Kunci PIN dan sidik jari** | PIN 4 angka saat pertama dibuka. Diminta lagi kalau aplikasi ditinggalkan lebih dari 3 menit. Sidik jari bisa diaktifkan sebagai cara masuk yang lebih cepat |
| 🔍 | **Cari di Riwayat** | Ikon cari di pojok kanan atas Riwayat. Cari nama penerima, nomor, tanggal, atau nama barang |
| ⬅️ | **Tombol kembali** | Dari menu mana pun kembali ke Home. Di Home, tekan dua kali untuk keluar |
| 🔔 | **Pengingat harian** | Notifikasi semangat jam 09.00 dan 22.00, 30 kalimat berbeda untuk pagi dan malam |
| 📱 | **Mobile dan desktop** | Tampilan menyesuaikan layar, di desktop form dan nota berdampingan |

---

## 📲 Memasang di Android (APK)

Tidak perlu Android Studio. APK dibangun otomatis oleh GitHub.

1. Buat repository baru di GitHub, lalu upload **semua isi** folder proyek ini (termasuk folder `.github`).
2. Buka tab **Actions**, pilih **Build APK**, lalu klik **Run workflow**. Tunggu sekitar 5 menit.
3. Buka run yang sudah selesai, lalu unduh artifact **risena-generate-invoice-apk**.
4. Unzip, kirim `app-debug.apk` ke HP, lalu install. Izinkan *install dari sumber tidak dikenal* jika diminta.

> Saat memperbarui, install APK baru **langsung di atas** versi lama supaya riwayat tidak hilang.

---

## 🌐 Menjalankan di Web

Versi web hanya satu file, yaitu `index.html`.

- Buka langsung di browser, atau
- Upload ke **Netlify Drop**, **GitHub Pages**, atau **Vercel** untuk mendapat link.

Di web, tombol **Simpan PDF** mengunduh file, dan pengingat hanya muncul saat halaman terbuka.

---

## 🔔 Pengingat Harian

1. Di Home, ketuk ikon **lonceng** di kanan atas.
2. Nyalakan saklar **Aktifkan pengingat**, lalu izinkan notifikasi dan alarm tepat waktu.
3. Atur jam pagi dan malam sesuai keinginan. Bawaannya 09.00 dan 22.00.
4. Ketuk **Coba notifikasi** untuk melihat hasilnya dalam 3 detik.

Kalimatnya berurutan dan berganti setiap hari. Jadwal 60 hari ke depan diperbarui otomatis setiap aplikasi dibuka.

**Tips Samsung Galaxy dan HP lain yang hemat baterai**

- Pengaturan, Aplikasi, Risena Generate Invoice, Baterai, pilih **Tanpa batasan**.
- Perawatan perangkat, Baterai, Batas penggunaan latar belakang, pastikan aplikasi ini **tidak** ada di daftar *Aplikasi tidur*.

---

## 🔒 Kunci PIN

- Saat pertama dibuka, kamu membuat PIN 4 angka dan mengulanginya sekali.
- Kalau aplikasi **ditinggalkan atau ditutup lebih dari 3 menit**, PIN diminta lagi. Kalau kembali **dalam 3 menit**, aplikasi langsung terbuka.
- Salah PIN 5 kali, input dikunci 30 detik.
- Ikon **gembok** di kanan atas Home: matikan PIN, ubah PIN, kunci sekarang, dan aktifkan **sidik jari**.
- **Sidik jari** (hanya di aplikasi Android): saat dibuka, sidik jari langsung diminta. Kalau gagal atau dibatalkan, PIN tetap bisa dipakai.
- **Tidak ada reset PIN** dari dalam aplikasi, karena data hanya ada di perangkat. Aktifkan sidik jari supaya kalau lupa PIN kamu tetap bisa masuk lalu memilih **Ubah PIN** (verifikasinya memakai sidik jari).

---

## 🗂️ Struktur Proyek

```
risena-generate-invoice-app/
├── .github/workflows/build-apk.yml   # build APK otomatis di GitHub
├── www/
│   └── index.html                    # seluruh aplikasi (tampilan dan logika)
├── docs/                             # gambar untuk README ini
├── capacitor.config.json             # pengaturan aplikasi dan ikon notifikasi
├── package.json                      # daftar plugin
├── .gitignore
└── README.md
```

Folder `www/lib/` dibuat otomatis saat build (berisi library PDF dan font Quicksand), dan plugin sidik jari (kode Java) dibuat oleh workflow, jadi keduanya tidak perlu diupload.

---

## 🔒 Data dan Privasi

- Semua data (riwayat, tanda tangan, pengaturan, tema) **tersimpan di perangkat kamu**, tidak dikirim ke server mana pun.
- Riwayat hilang jika aplikasi di-uninstall, data aplikasi dihapus, atau data browser dibersihkan.
- Pembuatan PDF berjalan di perangkat, tanpa mengunggah data invoice.
- PIN disimpan dalam bentuk hash, bukan teks asli. PIN berfungsi mengunci layar, bukan mengenkripsi isi data.

---

## 🧰 Teknologi

- HTML, CSS, dan JavaScript murni dalam satu file
- Font [Quicksand](https://fontsource.org/fonts/quicksand) (dibundel lewat `@fontsource/quicksand`, jadi tampil juga saat offline)
- [ExcelJS](https://github.com/exceljs/exceljs) untuk membuat dan membaca file Excel (dibundel ke `www/lib/` saat build)
- [Capacitor 6](https://capacitorjs.com/) untuk aplikasi Android
- Plugin: Share, Filesystem, App, Local Notifications
- [html2canvas](https://html2canvas.hertzen.com/) dan [jsPDF](https://github.com/parallax/jsPDF) untuk membuat PDF

---

<div align="center">

Dibuat untuk **Risena Collection** 💙

</div>
