# Tugas UAS Machine Learning: K-Means, PCA, & Q-Learning

## Identitas

- **Nama:** Luckemeraldo Jardel Frits Putra Wagania
- **NIM:** 241011400431
- **Kelas:** Reguler 05TPLM003

## Deskripsi

Model dan metrik evaluasi diimplementasikan sendiri dengan NumPy. `scikit-learn` hanya dipakai di bagian bonus sebagai pembanding. Seluruh eksperimen memakai `random_state = 31` sebagai dasar (2 digit terakhir NIM).

## Struktur File

| File | Keterangan |
|---|---|
| `tugas_UAS_241011400431.ipynb` | Notebook berisi kode, output, dan analisis |
| `Kopi_Data.csv` | Data pelanggan kedai kopi (120 baris) |
| `Smartphone_Data.csv` | Data spesifikasi smartphone (120 baris, 7 fitur) |
| `Maze_Map.csv` | Peta labirin 7 × 9 |

## Cara Menjalankan

1. Pastikan Python 3 sudah terpasang.
2. Pasang library yang dibutuhkan:

   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```

3. Letakkan notebook dan ketiga file CSV dalam satu folder.
4. Jalankan `jupyter notebook`, buka notebook, lalu pilih **Run All**.

## Ringkasan Hasil

### Bagian A: K-Means (Pelanggan Kedai Kopi)

K terbaik adalah **4** (silhouette score 0,6325; inertia 23,69), dengan segmen:

- Pelanggan Harian Hemat
- Pelanggan Loyal Royal
- Pelanggan Sultan Jarang Datang
- Pelanggan Kasual / Sesekali

### Bagian B: PCA + K-Means (Smartphone)

- Dua komponen utama menyimpan **78,95%** varians.
- K terbaik adalah **4** (silhouette score 0,7091).
- Segmen: Flagship, Baterai Jumbo / Layar Besar, Mid-range Ringkas, dan Entry-level.
- Hasil clustering dengan PCA dan dengan 7 fitur sama pada 117 dari 120 data.

### Bagian C: Q-Learning (Labirin)

- Dengan reward lumpur -10, agent menghindari lumpur dan mencapai goal dalam **10 langkah** (total reward +11).
- Dengan reward lumpur -1 atau -2, agent memilih melewati lumpur (8 langkah).
- Pada `alpha = 0,01`, agent belum berhasil mencapai goal setelah 500 episode.

### Bagian D: Pemahaman Konsep

Membahas jenis-jenis pembelajaran mesin, inertia dan silhouette score, PCA, exploration dan exploitation, serta desain reward.

### Bonus

Inertia dan silhouette score (data kopi) serta explained variance ratio (data smartphone) sama dengan hasil `scikit-learn` hingga 4 angka desimal.
