# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama:** Muhammad Rangga Pratama Cellyanda
- **NIM:** 241011401662
- **Kelas:** 05TPLE005 (Reg C)

Semua model dan metrik (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai di soal Bonus. `RANDOM_STATE = 62` (2 digit terakhir NIM). Notebook sudah dijalankan lengkap dengan output.

## Isi repositori

| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook jawaban, sudah dijalankan (Run All) |
| `Kopi_Data.csv` | Data pelanggan kedai kopi (Bagian A) |
| `Smartphone_Data.csv` | Data spesifikasi smartphone (Bagian B) |
| `Maze_Map.csv` | Peta labirin 7 × 9 (Bagian C) |

## Ringkasan hasil

### Bagian A: K-Means (`Kopi_Data.csv`)

- Scaling diperlukan: std `Belanja` (35.1) sekitar 5× std `Kunjungan` (7.0).
- Inisialisasi acak (K=4, `random_state` 62–71): 8 percobaan mendapat inertia **23.69**, 2 percobaan **45.79** (local minimum). `kmeans_best` memilih inertia terkecil.
- **K terpilih = 4**: siku elbow di K=4 dan **silhouette tertinggi 0.6325**.

| Cluster | Kunjungan | Belanja (ribu Rp) | Jumlah | Nama |
|---|---|---|---|---|
| 0 | 4.5 | 47.4 | 30 | Pelanggan jarang / pasif |
| 1 | 13.9 | 75.8 | 31 | Pelanggan reguler menengah |
| 2 | 10.3 | 121.8 | 24 | Pelanggan premium (big spender) |
| 3 | 21.8 | 27.9 | 35 | Pelanggan setia hemat |

Pelanggan baru: P1 → setia hemat, P2 → jarang, P3 & P5 → premium, P4 → reguler. Yang paling meragukan adalah **P5** (selisih jarak ke dua centroid terdekat hanya 0.169).

### Bagian B: PCA + K-Means (`Smartphone_Data.csv`)

- Korelasi terkuat: Harga–RAM (0.78), RAM–Storage (0.78), Baterai–Berat (0.67).
- **Explained variance**: PC1 44.5%, PC2 34.4%. **2 komponen = 78.95%**, dan 80% butuh 3 komponen (85.8%).
- PC1 = kelas/harga (Harga, RAM, Storage, Kamera). PC2 = ukuran fisik (Berat, Baterai, Layar).
- **K terpilih = 4** (silhouette tertinggi **0.7101**). Dibandingkan K-Means tanpa PCA, **118/120 sama**, hanya 2 yang berbeda.
- Segmen: Compact mid-range (32), Baterai jumbo / performa (30), Flagship kamera (28), Entry-level (30).
- HP baru: H1 → Entry-level, H2 → Flagship kamera, H3 → Baterai jumbo, H4 → Compact mid-range. Tanpa scaling, keempatnya salah masuk cluster yang sama.

### Bagian C: Q-Learning (`Maze_Map.csv`)

- Jalur manual: lewat lumpur 8 langkah (reward **4**), memutar 10 langkah (reward **11**, lebih baik).
- Random agent (1000 episode): 37 goal, 931 hole, 32 time out.
- Training (α=0.1, γ=0.9, 500 episode): rata-rata reward **-47.84 → 10.44** (50 episode awal → akhir). Mulai sekitar episode 152 agent hampir selalu mencapai G.
- **Jalur yang dipelajari: 10 langkah, total reward 11, tidak lewat lumpur** (sesuai perhitungan manual).
- Eksperimen reward lumpur: -1 / -2 → lewat lumpur (8 langkah). -5 / -10 → memutar (10 langkah). Titik impas di **-3**, dan kelima `random_state` (62–66) memilih jalur memutar.
- Hyperparameter: α=0.01 gagal (time out). epsilon_decay=0.999 membuat reward training rendah (-21.44, 340 kali jatuh ke lubang) meskipun jalurnya sudah optimal.

### Bonus: scikit-learn

Scaling, PCA (explained variance & loading), serta inertia, silhouette, dan pembagian cluster Bagian A dan B semuanya identik dengan scikit-learn. Yang berbeda hanya nomor cluster.
# uas-machine-learning-241011401662
