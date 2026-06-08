# Simulasi & Segmentasi Point Cloud Anak Tangga 3D — RANSAC + DBSCAN

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Open3D](https://img.shields.io/badge/Open3D-0.18%2B-0A7BBB)
![License](https://img.shields.io/badge/License-MIT-22C55E)
![Status](https://img.shields.io/badge/status-selesai-14B8A6)

Mini project mata kuliah **Sensor dan Sistem Pengolahan Sinyal** — Politeknik Elektronika Negeri Surabaya (PENS).

Proyek ini menyimulasikan **point cloud 3D anak tangga** (4 step + bordes) lengkap dengan derau LiDAR dan outlier, lalu menyegmentasinya menjadi tiga kelas — **tread** (pijakan horizontal), **riser** (bidang vertikal), dan **noise** — menggunakan alur hibrida **RANSAC iteratif + analisis vektor normal + DBSCAN**. Tujuannya: menilai apakah persepsi pijakan cukup andal dan aman untuk robot penjelajah tangga.

<p align="center">
  <img src="figures/fig2_segmentation.png" width="80%" alt="Hasil segmentasi point cloud">
</p>
<p align="center"><i>Hasil segmentasi: hijau = tread, merah = riser, abu-abu = noise.</i></p>

---

## ✨ Ringkasan

| Aspek | Keterangan |
|-------|------------|
| **Input** | Point cloud sintetis 4 anak tangga + bordes (15.000–25.000 titik) |
| **Gangguan** | Derau Gaussian tekstur `N(0, 0.005²)`, derau LiDAR global `N(0, 0.01²)`, 5% outlier |
| **Metode** | RANSAC iteratif (tread) · Normal vector analysis · DBSCAN (riser vs noise) |
| **Pustaka** | Open3D, NumPy, Plotly |
| **Fokus evaluasi** | Kelas *tread* (permukaan yang dapat dipijak) |

---

## 📊 Hasil

Dievaluasi pada satu eksperimen representatif (**15.182 titik**) terhadap *ground truth*:

| Metrik | Skor | Interpretasi |
|--------|------|--------------|
| Accuracy | **90.63%** | Rasio tebakan benar keseluruhan |
| Precision | **98.64%** | Kepastian deteksi pijakan (kunci keselamatan) |
| Recall | **86.75%** | Cakupan pijakan asli yang ditemukan |
| F1-Score | **92.31%** | Rataan harmonik Precision & Recall |
| IoU | **85.72%** | Overlap prediksi vs ground truth |

Confusion matrix kelas *tread*: **TP = 8.542**, **FP = 118**, **FN = 1.305**, **TN = 5.217**.

> **Catatan reproduktibilitas.** Notebook asli tidak mengunci *seed* acak, sehingga angka di atas berasal dari satu run representatif. Menjalankan modul dengan `--seed 42` menghasilkan kisaran yang konsisten (Precision ≈ 98.5%, F1 ≈ 91%, IoU ≈ 84%).

---

## 🗂️ Struktur Repository

```
.
├── notebooks/
│   └── UAS_SENSOR.ipynb              # Notebook eksperimen asli (Google Colab)
├── src/
│   └── staircase_segmentation.py     # Versi modular: generate → segment → evaluate
├── figures/
│   ├── fig1_pointcloud_raw.png       # Point cloud mentah (sebelum segmentasi)
│   └── fig2_segmentation.png         # Hasil segmentasi (sesudah)
├── paper/
│   ├── UAS_SENSOR_IEEE_Revised.pdf   # Laporan format IEEE conference
│   └── UAS_SENSOR_IEEE_Revised.tex   # Sumber LaTeX
├── docs/
│   └── Presentasi_PointCloud_Tangga.pptx
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🚀 Cara Menjalankan

### Opsi A — Modul Python
```bash
# 1. Siapkan environment
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Jalankan (sekali, tanpa seed — seperti notebook asli)
python src/staircase_segmentation.py

# 3. Jalankan reproducible
python src/staircase_segmentation.py --seed 42
```

### Opsi B — Notebook (Google Colab)
Buka `notebooks/UAS_SENSOR.ipynb`, lalu jalankan sel berurutan. Sel pertama melakukan
`!pip install open3d`. Visualisasi 3D interaktif menggunakan Plotly.

---

## 🔬 Metodologi Singkat

Alur pemrosesan bersifat sekuensial:

```
Estimasi Normal (KD-Tree)  →  Pra-filter |Nz|>0.85  →  RANSAC iteratif (5 bidang)
                                                              │  tread terkunci
                                                              ▼
            DBSCAN (ε=0.06, min=15)  ←  Pra-filter |Nz|<0.5  ←  sisa titik
```

1. **Estimasi vektor normal** — KD-Tree KNN (radius `0.1 m`, `max_nn=30`). Komponen `Nz` jadi filter orientasi.
2. **RANSAC iteratif (tread)** — model bidang `ax+by+cz+d=0`, `distance_threshold=0.025 m`, `ransac_n=3`, `1000` iterasi, validasi planar `|c|>0.8`, diulang untuk 5 bidang (4 step + bordes).
3. **DBSCAN (riser vs noise)** — `eps=0.06 m`, `min_points=15`; klaster padat → riser, titik renggang → noise.

<p align="center">
  <img src="figures/fig1_pointcloud_raw.png" width="70%" alt="Point cloud mentah">
</p>
<p align="center"><i>Point cloud mentah sebelum segmentasi (noise LiDAR + outlier).</i></p>

---

## 🤖 Apakah Aman untuk Robot?

- **Precision 98.64%** → sistem nyaris tidak pernah "berhalusinasi" menandai ruang kosong/dinding sebagai pijakan (FP hanya 118 titik). Area hijau bisa dipercaya.
- **Recall 86.75%** → titik tepi tajam sebagian hilang; secara mekanis ini *menguntungkan* karena memaksa robot melangkah ke pusat step yang paling stabil.

---

## 🧭 Keterbatasan & Pengembangan

- Data masih **sintetis** dengan model noise ideal → perlu validasi pada **LiDAR nyata**.
- Ambang algoritma masih **tetap** → sensitif terhadap perubahan densitas/noise.
- **Future work:** penalaan ambang **adaptif berbasis fuzzy** (mis. `distance_threshold` RANSAC & `eps` DBSCAN menyesuaikan densitas lokal) — *belum diimplementasikan* pada proyek ini.

---

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE).

## 👤 Penulis

**\<Wahyu Nur Hidayat\>** — NRP \<1225800001\> — \<email/institusi\>
Politeknik Elektronika Negeri Surabaya (PENS).
