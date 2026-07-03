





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
Simpan kode di bawah ini dengan nama file pyamp.py:
```
#!/usr/bin/env python3
import sys
import os
import random
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QVBoxLayout, 
                             QHBoxLayout, QPushButton, QSlider, QListWidget, 
                             QFileDialog, QFrame, QLabel, QComboBox, QGridLayout)
from PyQt5.QtCore import Qt, QTimer
from PyQt5.QtGui import QPainter, QColor, QFont
import pygame

# --- KOMPONEN: Spectrum Analyzer Klasik ---
class SpectrumVisualizer(QWidget):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setMinimumSize(140, 75)
        self.setMaximumSize(160, 90)
        self.bars = 14  # 12 batang spektrum + 2 batang VU meter (Left & Right)
        self.values = [0] * self.bars
        self.peaks = [0] * self.bars
        self.is_playing = False
        self.is_paused = False

        # Timer internal untuk rendering visualizer (20 FPS)
        self.timer = QTimer(self)
        self.timer.timeout.connect(self.animate)
        self.timer.start(50)

    def animate(self):
        if self.is_playing and not self.is_paused:
            for i in range(self.bars):
                if i < self.bars - 2:
                    # Simulasi respons frekuensi (frekuensi rendah cenderung lebih bertenaga)
                    factor = (self.bars - i) / self.bars
                    target = random.randint(5, int(factor * 95) + 5)
                else:
                    # Simulasi VU meter L dan R
                    target = random.randint(20, 90)
                
                # Interpolasi halus agar pergerakan tidak terlalu patah-patah
                self.values[i] = int(self.values[i] * 0.35 + target * 0.65)
        else:
            # Efek gravitasi meluruhkan batang ke bawah saat musik mati / jeda
            for i in range(self.bars):
                self.values[i] = max(0, self.values[i] - 12)

        # Logika Peak Indicator (garis penanda puncak yang jatuh perlahan)
        for i in range(self.bars):
            if self.values[i] > self.peaks[i]:
                self.peaks[i] = self.values[i]
            else:
                self.peaks[i] = max(0, self.peaks[i] - 4)

        self.update()

    def paintEvent(self, event):
        painter = QPainter(self)
        # Latar belakang gelap LCD klasik
        painter.fillRect(self.rect(), QColor(5, 10, 5))

        w = self.width()
        h = self.height()
        spacing = 2
        total_spacings = (self.bars - 1) * spacing
        bar_width = int((w - total_spacings - 6) / self.bars)

        for i in range(self.bars):
            # Berikan ruang ekstra sebelum 2 batang terakhir untuk memisahkan VU Meter
            extra_offset = 5 if i >= self.bars - 2 else 0
            x = i * (bar_width + spacing) + 3 + extra_offset
            
            bar_h = int((self.values[i] / 100) * (h - 14))
            peak_y = h - int((self.peaks[i] / 100) * (h - 14)) - 8

            # Menggambar segmen LED berwarna hijau, kuning, hingga merah di bagian atas
            for step in range(0, bar_h, 3):
                y = h - step - 8
                if step < (h - 14) * 0.5:
                    color = QColor(0, 255, 100)   # Hijau
                elif step < (h - 14) * 0.8:
                    color = QColor(255, 220, 0)   # Kuning/Oranye
                else:
                    color = QColor(255, 50, 50)   # Merah
                painter.fillRect(x, y, bar_width, 2, color)

            # Menggambar garis Peak Indicator
            if self.peaks[i] > 2:
                peak_color = QColor(255, 130, 0)
                painter.fillRect(x, peak_y, bar_width, 1, peak_color)

        # Label bawah visualizer
        painter.setPen(QColor(150, 150, 150))
        painter.setFont(QFont("monospace", 6))
        painter.drawText(5, h - 1, "SPECTRUM")
        painter.drawText(w - 24, h - 1, "L R")


# --- WINDOW UTAMA ---
class WinampClone(QMainWindow):
    def __init__(self):
        super().__init__()
        pygame.mixer.init()
        self.playlist_tracks = []
        self.current_track_index = -1
        self.is_playing = False
        self.is_paused = False
        self.elapsed_time = 0  # Dalam detik
        
        # Variabel flash teks preset di LCD
        self.preset_flash_timer = 0
        self.preset_flash_text = ""

        # Timer utama sistem untuk memantau durasi & perpindahan otomatis (100ms)
        self.global_timer = QTimer(self)
        self.global_timer.timeout.connect(self.system_tick)
        self.global_timer.start(100)
        self.tick_counter = 0

        self.initUI()
        self.handle_arguments()  # Deteksi file jika dibuka dari sistem

    def initUI(self):
        self.setWindowTitle("Pyamp - Winamp Retro")
        self.setFixedSize(360, 530)

        # Stylesheet global dengan aksen warna Winamp klasik
        self.setStyleSheet("""
            QMainWindow {
                background-color: #23242e;
            }
            QFrame#panel_frame {
                border: 2px solid #3c3d4a;
                background-color: #2d2e3d;
                border-radius: 4px;
            }
            QLabel {
                color: #ffffff;
                font-family: 'Arial', sans-serif;
                font-size: 11px;
            }
            QPushButton {
                background-color: #3e4052;
                color: #ffffff;
                border: 1px solid #5a5c75;
                font-family: 'Arial', sans-serif;
                font-size: 10px;
                font-weight: bold;
                padding: 4px;
                border-radius: 2px;
            }
            QPushButton:hover {
                background-color: #53556e;
            }
            QPushButton:pressed {
                background-color: #1a1b24;
            }
            QPushButton#toggle_btn {
                background-color: #3e4052;
                color: #bfbfbf;
            }
            QPushButton#toggle_btn:checked {
                background-color: #00ff66;
                color: #000000;
                border: 1px solid #00ff66;
            }
            QListWidget {
                background-color: #0c0d12;
                color: #00ff66;
                font-family: 'Courier New', monospace;
                border: 1px solid #3c3d4a;
            }
            QSlider::groove:horizontal {
                border: 1px solid #555;
                height: 6px;
                background: #000000;
            }
            QSlider::handle:horizontal {
                background: #ffaa00;
                width: 12px;
                margin: -3px 0;
                border-radius: 2px;
            }
            QComboBox {
                background-color: #12131a;
                color: #ffaa00;
                border: 1px solid #5a5c75;
                padding: 3px;
                font-family: 'Arial';
                font-size: 10px;
            }
            QComboBox QAbstractItemView {
                background-color: #12131a;
                color: #ffaa00;
                selection-background-color: #ffaa00;
                selection-color: #12131a;
            }
        """)

        # Main Layout
        main_widget = QWidget()
        layout = QVBoxLayout(main_widget)
        layout.setContentsMargins(12, 12, 12, 12)
        layout.setSpacing(10)

        # =========================================================
        # 1. DISPLAY LCD (Paling Atas)
        # =========================================================
        lcd_frame = QFrame()
        lcd_frame.setFrameStyle(QFrame.StyledPanel | QFrame.Sunken)
        lcd_frame.setStyleSheet("background-color: #051505; border: 2px solid #1a301a; border-radius: 4px;")
        
        lcd_grid = QGridLayout(lcd_frame)
        lcd_grid.setContentsMargins(10, 10, 10, 10)
        
        # Inisialisasi label info di LCD
        self.lbl_track_no = QLabel("TRK: --/--")
        self.lbl_time = QLabel("00:00")
        self.lbl_title = QLabel("NO TRACK LOADED")

        # Set font digital LCD monospace
        self.lbl_track_no.setFont(QFont("Courier New", 10, QFont.Bold))
        self.lbl_time.setFont(QFont("Courier New", 18, QFont.Bold))
        self.lbl_title.setFont(QFont("Courier New", 9, QFont.Bold))

        self.lbl_track_no.setStyleSheet("color: #00ff66;")
        self.lbl_time.setStyleSheet("color: #00ff66;")
        self.lbl_title.setStyleSheet("color: #00ff66;")

        self.lbl_track_no.setAlignment(Qt.AlignLeft | Qt.AlignVCenter)
        self.lbl_time.setAlignment(Qt.AlignRight | Qt.AlignVCenter)
        self.lbl_title.setAlignment(Qt.AlignCenter)

        # Menyusun grid LCD (Baris 0: No Track & Waktu, Baris 1: Judul Lagu)
        lcd_grid.addWidget(self.lbl_track_no, 0, 0)
        lcd_grid.addWidget(self.lbl_time, 0, 1)
        lcd_grid.addWidget(self.lbl_title, 1, 0, 1, 2)
        
        layout.addWidget(lcd_frame)

        # =========================================================
        # 2 & 5 & 6. BAGIAN TENGAH (Visualizer + Volume + Presets)
        # =========================================================
        middle_layout = QHBoxLayout()
        
        # Spectrum Analyzer (Kiri Tengah)
        self.visualizer = SpectrumVisualizer()
        middle_layout.addWidget(self.visualizer)

        # Kontrol Pengaturan (Kanan Tengah)
        settings_panel = QFrame()
        settings_panel.setObjectName("panel_frame")
        settings_layout = QVBoxLayout(settings_panel)
        settings_layout.setContentsMargins(8, 8, 8, 8)
        settings_layout.setSpacing(6)

        # Pengatur Volume (Slider Horizontal)
        vol_header = QHBoxLayout()
        vol_icon = QLabel("VOL:")
        vol_icon.setStyleSheet("color: #ffaa00; font-weight: bold; font-size: 10px;")
        self.vol_slider = QSlider(Qt.Horizontal)
        self.vol_slider.setRange(0, 100)
        self.vol_slider.setValue(70)
        self.vol_slider.valueChanged.connect(self.change_volume)
        vol_header.addWidget(vol_icon)
        vol_header.addWidget(self.vol_slider)
        settings_layout.addLayout(vol_header)

        # Dropdown Presets
        presets_header = QVBoxLayout()
        presets_label = QLabel("EQ PRESETS:")
        presets_label.setStyleSheet("color: #ffaa00; font-weight: bold; font-size: 9px;")
        self.preset_combo = QComboBox()
        self.preset_combo.addItems([
            "Load preset", "Save preset", "Rock", "Pop", "Classical", 
            "Jazz", "Soft", "Dance", "Full Bass", "Full Treble", 
            "Laptop", "Live", "Party", "Reggae", "Ska", "Techno", "Custom"
        ])
        self.preset_combo.currentIndexChanged.connect(self.on_preset_changed)
        presets_header.addWidget(presets_label)
        presets_header.addWidget(self.preset_combo)
        settings_layout.addLayout(presets_header)

        middle_layout.addWidget(settings_panel)
        layout.addLayout(middle_layout)

        # =========================================================
        # 3 & 4. TOMBOL PEMUTARAN & TOGGLE
        # =========================================================
        control_panel = QFrame()
        control_panel.setObjectName("panel_frame")
        control_layout = QVBoxLayout(control_panel)
        control_layout.setContentsMargins(6, 6, 6, 6)
        
        # Tombol Standar (Prev, Play, Pause, Stop, Next)
        btn_layout = QHBoxLayout()
        self.btn_prev = QPushButton("PREV")
        self.btn_play = QPushButton("PLAY")
        self.btn_pause = QPushButton("PAUSE")
        self.btn_stop = QPushButton("STOP")
        self.btn_next = QPushButton("NEXT")

        self.btn_prev.clicked.connect(self.prev_track)
        self.btn_play.clicked.connect(self.play_track)
        self.btn_pause.clicked.connect(self.pause_track)
        self.btn_stop.clicked.connect(self.stop_track)
        self.btn_next.clicked.connect(self.next_track)

        btn_layout.addWidget(self.btn_prev)
        btn_layout.addWidget(self.btn_play)
        btn_layout.addWidget(self.btn_pause)
        btn_layout.addWidget(self.btn_stop)
        btn_layout.addWidget(self.btn_next)
        control_layout.addLayout(btn_layout)

        # Tombol Toggle Klasik: SHUFFLE & REPEAT (REP)
        toggle_layout = QHBoxLayout()
        self.btn_shuffle = QPushButton("SHUFFLE")
        self.btn_shuffle.setObjectName("toggle_btn")
        self.btn_shuffle.setCheckable(True)

        self.btn_repeat = QPushButton("REP")
        self.btn_repeat.setObjectName("toggle_btn")
        self.btn_repeat.setCheckable(True)

        toggle_layout.addWidget(self.btn_shuffle)
        toggle_layout.addWidget(self.btn_repeat)
        control_layout.addLayout(toggle_layout)

        layout.addWidget(control_panel)

        # =========================================================
        # DAFTAR PUTAR (PLAYLIST)
        # =========================================================
        playlist_frame = QFrame()
        playlist_frame.setObjectName("panel_frame")
        playlist_layout = QVBoxLayout(playlist_frame)
        playlist_layout.setContentsMargins(8, 8, 8, 8)

        pl_title = QLabel("--- PLAYLIST ---")
        pl_title.setStyleSheet("color: #ff5500; font-weight: bold;")
        pl_title.setAlignment(Qt.AlignCenter)
        playlist_layout.addWidget(pl_title)

        self.playlist_widget = QListWidget()
        self.playlist_widget.doubleClicked.connect(self.play_selected)
        playlist_layout.addWidget(self.playlist_widget)

        # Tombol Manajemen Playlist
        pl_btn_layout = QHBoxLayout()
        self.btn_add = QPushButton("ADD FILE")
        self.btn_clear = QPushButton("CLEAR")
        self.btn_add.clicked.connect(self.add_files)
        self.btn_clear.clicked.connect(self.clear_playlist)
        pl_btn_layout.addWidget(self.btn_add)
        pl_btn_layout.addWidget(self.btn_clear)
        playlist_layout.addLayout(pl_btn_layout)

        layout.addWidget(playlist_frame)
        self.setCentralWidget(main_widget)

    # --- MEMPROSES PARAMETER DARI SISTEM (DOUBLE-CLICK FILE) ---
    def handle_arguments(self):
        if len(sys.argv) > 1:
            file_path = os.path.abspath(sys.argv[1])
            if os.path.exists(file_path) and os.path.isfile(file_path):
                self.playlist_tracks.append(file_path)
                self.playlist_widget.addItem(f"1. {os.path.basename(file_path)}")
                self.current_track_index = 0
                self.play_track()

    # --- SISTEM TICKER (PEMANTAU UTAMA) ---
    def system_tick(self):
        # Jalankan pemantauan durasi setiap 10 tick (berarti tepat 1 detik sekali)
        self.tick_counter += 1
        if self.tick_counter >= 10:
            self.tick_counter = 0
            if self.is_playing and not self.is_paused:
                self.elapsed_time += 1
                mins = self.elapsed_time // 60
                secs = self.elapsed_time % 60
                self.lbl_time.setText(f"{mins:02d}:{secs:02d}")

        # Flash Info Preset terpilih (kembalikan teks asli lagu setelah 2 detik)
        if self.preset_flash_timer > 0:
            self.preset_flash_timer -= 1
            self.lbl_title.setText(self.preset_flash_text)
        else:
            if self.is_playing:
                track_path = self.playlist_tracks[self.current_track_index]
                self.lbl_title.setText(os.path.basename(track_path)[:30].upper())
            else:
                self.lbl_title.setText("NO TRACK LOADED")

        # Pengecekan otomatis jika lagu telah selesai diputar secara normal
        if self.is_playing and not self.is_paused:
            if not pygame.mixer.music.get_busy():
                self.next_track(auto=True)

    # --- METODE: Pengaturan Presets ---
    def on_preset_changed(self, index):
        preset_name = self.preset_combo.itemText(index)
        # Menampilkan status preset di layar LCD selama 2 detik (20 * 100ms)
        self.preset_flash_timer = 20
        self.preset_flash_text = f"EQ: {preset_name.upper()}"

    # --- MANAJEMEN PLAYLIST & MUSIK ---
    def add_files(self):
        files, _ = QFileDialog.getOpenFileNames(self, "Open Audio Files", "", "Audio Files (*.mp3 *.wav *.ogg)")
        for file in files:
            if file not in self.playlist_tracks:
                self.playlist_tracks.append(file)
                self.playlist_widget.addItem(f"{len(self.playlist_tracks)}. {os.path.basename(file)}")
        self.update_track_label()

    def clear_playlist(self):
        self.stop_track()
        self.playlist_tracks.clear()
        self.playlist_widget.clear()
        self.current_track_index = -1
        self.update_track_label()

    def update_track_label(self):
        total = len(self.playlist_tracks)
        current = self.current_track_index + 1 if self.current_track_index != -1 else 0
        if total > 0 and current > 0:
            self.lbl_track_no.setText(f"TRK: {current:02d}/{total:02d}")
        else:
            self.lbl_track_no.setText("TRK: --/--")

    def play_track(self):
        if not self.playlist_tracks:
            return
        if self.current_track_index == -1:
            self.current_track_index = 0

        track_path = self.playlist_tracks[self.current_track_index]
        try:
            pygame.mixer.music.load(track_path)
            pygame.mixer.music.play()
            self.is_playing = True
            self.is_paused = False
            self.elapsed_time = 0
            self.lbl_time.setText("00:00")
            
            # Beritahu visualizer status pemutaran
            self.visualizer.is_playing = True
            self.visualizer.is_paused = False

            self.playlist_widget.setCurrentRow(self.current_track_index)
            self.update_track_label()
        except Exception as e:
            self.lbl_title.setText("ERROR LOADING FILE")

    def play_selected(self):
        row = self.playlist_widget.currentRow()
        if row >= 0:
            self.current_track_index = row
            self.play_track()

    def pause_track(self):
        if not self.is_playing:
            return
        if self.is_paused:
            pygame.mixer.music.unpause()
            self.is_paused = False
            self.visualizer.is_paused = False
        else:
            pygame.mixer.music.pause()
            self.is_paused = True
            self.visualizer.is_paused = True

    def stop_track(self):
        pygame.mixer.music.stop()
        self.is_playing = False
        self.is_paused = False
        self.elapsed_time = 0
        self.lbl_time.setText("00:00")
        
        self.visualizer.is_playing = False
        self.visualizer.is_paused = False
        self.update_track_label()

    def prev_track(self):
        if self.current_track_index > 0:
            self.current_track_index -= 1
            self.play_track()

    def next_track(self, auto=False):
        if not self.playlist_tracks:
            return

        # Logika Shuffle (Acak)
        if self.btn_shuffle.isChecked():
            if len(self.playlist_tracks) > 1:
                next_idx = self.current_track_index
                while next_idx == self.current_track_index:
                    next_idx = random.randint(0, len(self.playlist_tracks) - 1)
                self.current_track_index = next_idx
            else:
                self.current_track_index = 0
        else:
            # Jalur normal berurutan
            if self.current_track_index < len(self.playlist_tracks) - 1:
                self.current_track_index += 1
            else:
                # Logika REPEAT (Kembali ke awal jika aktif)
                if self.btn_repeat.isChecked():
                    self.current_track_index = 0
                else:
                    self.stop_track()
                    return

        self.play_track()

    def change_volume(self, value):
        pygame.mixer.music.set_volume(value / 100.0)


if __name__ == '__main__':
    app = QApplication(sys.argv)
    player = WinampClone()
    player.show()
    sys.exit(app.exec_())
```



