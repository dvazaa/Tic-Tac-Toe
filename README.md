# Tic-Tac-Toe: Minimax & Alpha-Beta Pruning

Aplikasi permainan **Tic-Tac-Toe** berbasis Python yang mengimplementasikan dan membandingkan algoritma **Minimax** serta **Alpha-Beta Pruning** (dengan urutan langkah *standard* dan *strategic*). Proyek ini dilengkapi antarmuka grafis menggunakan **Pygame**, pencatatan metrik performa, serta skrip eksperimen otomatis beserta dashboard visualisasinya.

---

## Fitur Utama

- **3 Mode Permainan (GUI)**:
  - **Human vs Human**
  - **Human vs AI**
  - **AI vs AI**
- **3 Pilihan Algoritma AI**:
  - **Minimax** (`algorithms/minimax.py`)
  - **AB Standard** — Alpha-Beta Pruning dengan urutan langkah bawaan (`move_order="standard"`)
  - **AB Strategic** — Alpha-Beta Pruning dengan prioritas posisi *Tengah → Sudut → Sisi* (`STRATEGIC_ORDER = [4, 0, 2, 6, 8, 1, 3, 5, 7]`)
- **Panel Statistik & Logging CSV**:
  - Menampilkan jumlah *node* yang dievaluasi, waktu eksekusi (ms), dan puncak penggunaan memori (KB) untuk setiap langkah AI.
  - Menyimpan riwayat metrik langkah ke file `game_metrics_log.csv`.
- **Dashboard Hasil Eksperimen**:
  - Dapat diakses langsung dari menu utama melalui tombol **HASIL EKSPERIMEN** untuk melihat ringkasan data CSV dan menjalankan ulang skenario eksperimen.

---

## Struktur Proyek

```text
Tic-Tac-Toe/
├── main.py                              # Entry point aplikasi GUI Pygame
├── algorithms/
│   ├── __init__.py
│   ├── minimax.py                       # Implementasi algoritma Minimax & metrik
│   └── alpha_beta.py                    # Implementasi Alpha-Beta Pruning (standard & strategic)
├── board/
│   ├── __init__.py
│   └── board.py                         # Logika papan 3x3 (HUMAN="O", AI="X", EMPTY=" ")
├── ui/
│   ├── __init__.py
│   ├── pygame_ui.py                     # Antarmuka permainan & panel statistik (TicTacToeUI)
│   └── experiment_viewer.py             # Dashboard penampil hasil eksperimen (ExperimentDashboard)
└── experiments/
    ├── __init__.py
    ├── run_experiment.py                # Menjalankan seluruh skenario eksperimen (1, 2, dan 3)
    ├── scenario_1.py                    # Skenario 1: Minimax vs Alpha-Beta (3 kondisi papan)
    ├── scenario_2.py                    # Skenario 2: Alpha-Beta Standard vs Strategic
    ├── scenario_3.py                    # Skenario 3: Pertandingan vs Random Agent & Head-to-Head
    ├── scenario_1_results.csv           # Hasil CSV Skenario 1
    ├── scenario_2_results.csv           # Hasil CSV Skenario 2
    ├── scenario_3_random_results.csv    # Hasil CSV Skenario 3 (vs Random Agent)
    └── scenario_3_direct_results.csv    # Hasil CSV Skenario 3 (Minimax vs Alpha-Beta)
```

---

## Prasyarat

- **Python 3.x**
- **Pygame** atau **Pygame-CE** (diperlukan untuk menjalankan GUI dan Dashboard Eksperimen)

Instalasi dependensi:

```bash
pip install pygame
```

Atau menggunakan `pygame-ce` (disarankan jika menggunakan Python versi terbaru seperti 3.14+ atau mengalami error pada `pygame.font`):

```bash
pip install pygame-ce
```

> **Catatan:**
> - Jangan menginstal `pygame` dan `pygame-ce` secara bersamaan dalam satu environment karena keduanya menggunakan nama modul `pygame`. Jika sebelumnya sudah menginstal `pygame`, hapus terlebih dahulu dengan `pip uninstall pygame`.
> - Skrip di folder `experiments/` hanya menggunakan pustaka standar Python (`csv`, `os`, `sys`, `time`, `tracemalloc`, `random`, `statistics`) sehingga dapat dijalankan tanpa `pygame`.

---

## Cara Menjalankan

### 1. Menjalankan Aplikasi GUI

Jalankan perintah berikut dari direktori root proyek:

```bash
python3 main.py
```

#### Panduan Penggunaan GUI
1. **Pilih Mode Permainan**: `Human vs Human`, `Human vs AI`, atau `AI vs AI`.
2. **Pilih Algoritma AI**:
   - Pada mode **Human vs AI**, pilih algoritma untuk AI (`X`).
   - Pada mode **AI vs AI**, pilih algoritma untuk AI 1 (`O`) dan AI 2 (`X`).
3. Klik **MULAI PERMAINAN** untuk memulai pertandingan:
   - Klik petak kuning pada papan 3x3 untuk melangkah (pada giliran Human).
   - Pantau metrik performa AI (*nodes*, waktu eksekusi, memori puncak) di panel kanan.
   - Setiap langkah AI otomatis dicatat ke `game_metrics_log.csv`.
4. Klik **HASIL EKSPERIMEN** di menu utama untuk membuka **Experiment Dashboard**, melihat tabel hasil tiap skenario, dan menjalankan ulang skenario langsung dari UI.

### 2. Menjalankan Eksperimen via Terminal

Untuk menjalankan seluruh skenario eksperimen sekaligus:

```bash
python3 experiments/run_experiment.py
```

Atau jalankan skenario tertentu secara terpisah:

```bash
python3 experiments/scenario_1.py
python3 experiments/scenario_2.py
python3 experiments/scenario_3.py
```

---

## Ringkasan Skenario Eksperimen

| Skenario | Skrip | Fokus Pengujian | Output CSV |
| :--- | :--- | :--- | :--- |
| **Skenario 1** | `experiments/scenario_1.py` | Membandingkan **Minimax** vs **Alpha-Beta** pada 3 kondisi papan (*Awal*, *Pertengahan*, *Akhir Permainan*), masing-masing diulang 10 kali (`REPEAT_TEST = 10`). | `experiments/scenario_1_results.csv` |
| **Skenario 2** | `experiments/scenario_2.py` | Membandingkan urutan langkah **Standard** vs **Strategic** pada Alpha-Beta Pruning di 3 kondisi papan yang sama, masing-masing diulang 10 kali. | `experiments/scenario_2_results.csv` |
| **Skenario 3** | `experiments/scenario_3.py` | Simulasi pertandingan 20 ronde (`TOTAL_ROUNDS = 20`, bergantian posisi `X`/`O`) antara Minimax/Alpha-Beta melawan *Random Agent*, serta duel langsung Minimax vs Alpha-Beta. | `experiments/scenario_3_random_results.csv`, `experiments/scenario_3_direct_results.csv` |
