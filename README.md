





# Pyamp - Pemutar Musik Retro Bergaya Winamp untuk Linux

**Pyamp** adalah aplikasi pemutar musik ringan untuk sistem operasi Linux (khususnya distro berbasis Debian seperti Ubuntu, Kali Linux, atau Mint) yang dirancang untuk menghadirkan kembali estetika klasik dan fungsionalitas dari pemutar media legendaris, **Winamp 2.x**.

Aplikasi ini dibangun menggunakan bahasa pemrograman **Python 3** dengan antarmuka grafis **PyQt5** dan *engine* pemutaran audio berbasis **Pygame**.

---

## 📸 Fitur Utama

1. **LCD Display (Bagian Atas):** Menampilkan nomor urutan track, durasi lagu yang sedang berjalan (*elapsed time*), serta nama/judul file lagu.
2. **Spectrum Analyzer (Kiri Tengah):** Simulasi indikator visual spektrum batang (*bar visualizer*), penanda puncak (*peak indicator*), serta VU meter untuk saluran kiri dan kanan (L/R) yang aktif bergerak selaras dengan irama musik.
3. **Volume Slider (Kanan Tengah):** Slider horizontal untuk menyesuaikan tingkat kekerasan suara secara langsung.
4. **Presets Dropdown (Kanan Tengah):** Menu dropdown efek suara standar (*Rock, Pop, Classical, dll.*) yang akan memancarkan visualisasi teks konfirmasi preset secara interaktif di layar LCD.
5. **Tombol Kontrol Klasik:** Navigasi standar pemutaran audio (`PREV`, `PLAY`, `PAUSE`, `STOP`, `NEXT`).
6. **Tombol Toggle Khusus:** 
   * **SHUFFLE:** Untuk memutar daftar lagu secara acak jika aktif.
   * **REP (Repeat):** Untuk mengulang daftar putar lagu dari awal secara otomatis.
7. **Integrasi CLI:** Mendukung pembukaan file audio langsung dari *command line* atau melalui fitur klik-ganda (*double-click*) file di pengelola berkas Linux.

---

## 🛠️ Prasyarat & Instalasi Dependensi

Sebelum menjalankan aplikasi, pastikan sistem Linux Anda telah memiliki dependensi yang diperlukan. 

### Pilihan 1: Instalasi Melalui Manajer Paket Sistem (Direkomendasikan)
Gunakan perintah ini pada terminal distro berbasis Debian/Ubuntu/Kali Linux agar instalasi berjalan aman secara sistem global:
```bash
sudo apt update
sudo apt install python3-pyqt5 python3-pygame
```
### Pilihan 2: Menggunakan Virtual Environment (venv)
Jika Anda lebih memilih mengisolasi instalasi paket Python:
# Instal paket venv jika belum ada
```
sudo apt install python3-venv python3-full
```
# Buat dan aktifkan lingkungan virtual
```
python3 -m venv winamp_env
source winamp_env/bin/activate
```
# Instal pustaka via pip
```
pip install PyQt5 pygame

```
# 🚀 Kode Sumber Lengkap (pyamp.py)
Kunjungi link untuk lihat kode di bawah ini dengan nama file pyamp.py:
```
https://github.com/rielinux/Pyamp/blob/733bf30b3cbf60dfadc2cb89cdb7e78f467509ec/pyamp.py
```



