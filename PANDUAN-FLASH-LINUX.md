# PANDUAN FLASH FIRMWARE NAVER CLOVA ON+ MENGGUNAKAN LINUX

**Firmware:** MNIROY-Clova-Xiaozhi v2.0.0  
**Perangkat:** Naver Clova ON+  
**Sistem operasi:** Debian / Ubuntu Linux

## 1. PENDAHULUAN

Panduan ini menjelaskan cara memasang firmware Xiaozhi AI pada perangkat Naver Clova ON+ menggunakan komputer Linux.

Panduan ditujukan bagi pengguna pemula. Ikuti setiap tahapan secara berurutan dan jangan mencabut kabel selama proses flashing berlangsung.

### Sumber resmi

- Proyek firmware: https://github.com/mniroy/MNIROY-Clova-Xiaozhi
- Download firmware: https://github.com/mniroy/MNIROY-Clova-Xiaozhi/releases
- Aktivasi Xiaozhi: https://xiaozhi.me

## 2. PERALATAN YANG DIPERLUKAN

1. Naver Clova ON+.
2. Komputer atau laptop dengan Linux Debian atau Ubuntu.
3. Kabel USB-A ke USB-C yang mendukung transfer data.
4. Koneksi internet.
5. Jaringan Wi-Fi 2,4 GHz dengan keamanan WPA2.

**Penting:** Jangan menggunakan kabel USB yang hanya mendukung pengisian daya.

## 3. PERSIAPAN LINUX

Buka Terminal Linux.

Pada Debian atau Ubuntu, pasang kebutuhan sistem:

```bash
sudo apt update
sudo apt install -y python3 libusb-1.0-0 openssh-client unzip
```

Periksa Python:

```bash
python3 --version
```

Periksa SSH:

```bash
ssh -V
```

Jika kedua perintah menampilkan versi, lanjutkan ke tahap berikutnya.

## 4. DOWNLOAD DAN EKSTRAK FIRMWARE

Buka halaman rilis resmi:

https://github.com/mniroy/MNIROY-Clova-Xiaozhi/releases

Unduh file:

`MNIROY-ClovaON-v2.0.0.zip`

Misalnya file tersimpan di folder Downloads.

Buka Terminal dan jalankan:

```bash
cd ~/Downloads
unzip MNIROY-ClovaON-v2.0.0.zip
```

Masuk ke folder firmware:

```bash
cd MNIROY-ClovaON
```

Periksa isi folder:

```bash
ls
```

Pastikan terdapat file:

`Linux Installer.sh`

dan folder:

`firmware`

## 5. MENJALANKAN INSTALLER

Berikan izin eksekusi:

```bash
chmod +x "Linux Installer.sh"
```

Jalankan installer:

```bash
./"Linux Installer.sh"
```

Installer akan memeriksa kebutuhan sistem dan menyiapkan lingkungan instalasi.

Jika installer meminta hak administrator, jalankan sesuai instruksi yang ditampilkan.

## 6. MEMILIH JENIS FIRMWARE

Pada menu installer akan tersedia pilihan firmware.

Pilih:

**1 — Xiaozhi AI**

Tekan Enter untuk melanjutkan.

## 7. MENGHUBUNGKAN NAVER CLOVA ON+

Ikuti instruksi pada layar installer.

Saat installer meminta perangkat dihubungkan:

1. Hubungkan kabel USB ke komputer.
2. Hubungkan ujung kabel ke Clova ON+.
3. Tunggu sampai perangkat terdeteksi.
4. Jangan mencabut kabel selama proses berjalan.

Installer menjalankan lima tahapan:

| Tahap | Keterangan |
|---|---|
| 1/5 | Pemeriksaan kebutuhan sistem |
| 2/5 | Deteksi perangkat USB |
| 3/5 | Pengiriman sistem Linux sementara |
| 4/5 | Persiapan koneksi dan transfer firmware |
| 5/5 | Penulisan firmware ke NAND internal |

Tunggu sampai muncul pesan:

```text
INSTALLATION COMPLETE!
```

Setelah itu perangkat akan melakukan reboot.

### PERINGATAN PENTING

Tahap 5/5 melakukan penulisan firmware ke NAND internal Clova dan menggantikan sistem firmware sebelumnya.

Jangan:
- Mencabut kabel USB.
- Mematikan komputer.
- Memutus daya perangkat.
- Menghentikan proses installer.

Lakukan proses ini dengan risiko dan konsekuensi yang dipahami.

## 8. KONFIGURASI WI-FI PERTAMA KALI

Setelah flashing berhasil:

1. Tunggu sekitar 30 detik.
2. Dengarkan bunyi nada awal dari Clova.
3. Buka pengaturan Wi-Fi pada HP atau laptop.
4. Cari jaringan:

```text
MNIROY-Clova-Xiaozhi_ID
```

5. Hubungkan HP atau laptop ke jaringan tersebut.
6. Buka browser.
7. Masukkan alamat:

```text
http://192.168.4.1
```

Halaman konfigurasi Wi-Fi akan terbuka.

Masukkan nama Wi-Fi dan password router.

Gunakan jaringan 2,4 GHz dengan keamanan WPA2.

Klik Save & Connect.

Tunggu perangkat melakukan restart dan mencoba terhubung ke router.

## 9. AKTIVASI XIAOZHI AI

Setelah Clova berhasil tersambung ke Wi-Fi:

1. Tunggu perangkat menyelesaikan proses boot.
2. Dengarkan kode aktivasi enam digit yang diucapkan perangkat.
3. Buka https://xiaozhi.me
4. Login atau buat akun.
5. Masukkan kode aktivasi enam digit.
6. Ikuti instruksi aktivasi sampai selesai.

Jika aktivasi berhasil, Clova siap digunakan untuk berkomunikasi dengan Xiaozhi AI.

## 10. PENGGUNAAN PERANGKAT

Fungsi tombol berdasarkan konfigurasi perangkat:

| Tombol | Fungsi |
|---|---|
| Depan | Memulai percakapan |
| Belakang | Menonaktifkan mikrofon |
| Kiri | Volume turun |
| Kanan | Volume naik |

Wake word pada konfigurasi yang digunakan dalam pengujian adalah:

**Alexa**

Contoh:

"Alexa, siapa kamu?"

"Alexa, berapa hasil 25 dikali 4?"

"Alexa, jelaskan apa itu arsip inaktif."

## 11. TROUBLESHOOTING

### A. Perangkat tidak terdeteksi USB

Periksa kabel USB dan port komputer.

Pastikan kabel mendukung transfer data, bukan hanya pengisian daya.

### B. Installer gagal pada tahap koneksi jaringan

Pastikan Python, libusb, dan OpenSSH tersedia.

Periksa juga apakah perintah `sudo` tersedia jika installer menggunakannya.

Pada Debian yang dijalankan sebagai root, perintah `sudo` mungkin tidak terpasang. Jangan langsung mengulang flashing sebelum penyebab kegagalan dipahami.

### C. Wi-Fi Clova kembali ke mode Access Point

Jika jaringan `MNIROY-Clova-Xiaozhi_ID` muncul kembali, perangkat sedang menyediakan jaringan konfigurasi.

Periksa:
- Nama Wi-Fi.
- Password.
- Jaringan 2,4 GHz.
- Keamanan WPA2.
- Kualitas sinyal router.

Lakukan konfigurasi kembali melalui `http://192.168.4.1` jika diperlukan.

### D. Kode aktivasi tidak muncul

Pastikan perangkat telah berhasil tersambung ke jaringan Wi-Fi dan tunggu proses boot selesai.

Jika tetap gagal, periksa koneksi jaringan dan dokumentasi proyek asli.

## 12. SUMBER DAN LISENSI

Firmware, installer, dan kode sumber merupakan bagian dari proyek asli MNIROY.

Repositori utama:

https://github.com/mniroy/MNIROY-Clova-Xiaozhi

Dokumentasi ini disusun untuk membantu pengguna memahami proses instalasi firmware pada Naver Clova ON+.

Penghargaan dan kredit tetap diberikan kepada pengembang asli proyek.

---

**Dokumentasi:** Panduan Flash Firmware Naver Clova ON+ Menggunakan Linux  
**Versi firmware yang dibahas:** v2.0.0  
**Platform pengujian:** Debian GNU/Linux 13

Selamat mencoba!
