[English](README.md) · **Bahasa Indonesia**

# 🐾 Kitten AI Academy — Notebook Pendamping (`KittenAI-Notebooks`)

Repositori pendamping publik resmi untuk **Kitten AI Academy** oleh [Roy Philip](https://royphilip.xyz) ([@royphilip_](https://x.com/royphilip_)).

- **Baca buku lengkap gratis secara daring (Bahasa Indonesia):** https://kittenai.royphilip.xyz/id
- **Edisi Web Bahasa Inggris:** https://kittenai.royphilip.xyz

---

## Isi Repositori

### 1. Tier 1 — Micro-Notebook Opsional (`micro-notebooks/`)
Latihan singkat 10–30 menit yang ramah CPU dan terhubung langsung ke tiap bab (tanpa unduhan internet atau API key berbayar):

- `micro-notebooks/phase01_ch01_svd_pca_intuition.ipynb` — Intuisi SVD & PCA pada data sintetis 2D
- `micro-notebooks/phase01_ch02_bayes_update.ipynb` — Pembaruan keyakinan Bayesian secara sekuensial
- `micro-notebooks/phase01_ch03_gradient_descent_momentum.ipynb` — Gradient Descent, Momentum & jadwal Learning Rate
- `micro-notebooks/phase01_ch04_scaling_leakage.ipynb` — Feature scaling & mencegah *data leakage*
- `micro-notebooks/phase03_ch08_forward_backprop_tiny_net.ipynb` — Forward pass & Backpropagation 2-layer dengan NumPy
- `micro-notebooks/phase03_ch09_convolution_sliding_dot.ipynb` — Konvolusi 2D sebagai *sliding dot product*
- `micro-notebooks/phase03_ch11_attention_heatmap.ipynb` — Peta panas (*heatmap*) scaled dot-product self-attention
- `micro-notebooks/phase03_ch12_prefill_decode_timing.ipynb` — Tren latensi fase *prefill* vs. *decode*

### 2. Tier 2 — Notebook Checkpoint per Fase (`appendix-repo/`)
Uji kesiapan tiap fase secara mandiri dengan fungsi validasi deterministik `run_validation()`:

- `appendix-repo/01_checkpoint_foundations.ipynb` — Fase I: Fondasi (Matematika & Data)
- `appendix-repo/02_checkpoint_classical_ml.ipynb` — Fase II: Classical Machine Learning
- `appendix-repo/03_checkpoint_deep_learning.ipynb` — Fase III: Deep Learning & Transformer
- `appendix-repo/04_checkpoint_reinforcement.ipynb` — Fase IV: Reinforcement Learning
- `appendix-repo/05_checkpoint_safety.ipynb` — Fase V: AI Safety & Alignment
- `appendix-repo/06_checkpoint_engineering.ipynb` — Fase VI–VII: Scaling, Inference & MLOps

---

## Cara Menjalankan

### Lewat Google Colab (Tanpa Instalasi)
Buka notebook mana saja langsung di Google Colab lewat format URL resmi `https://colab.research.google.com/github/royphilip/KittenAI-Notebooks/blob/main/<path-to-notebook>.ipynb`, atau klik lencana **Open in Colab** di bagian atas setiap notebook checkpoint.

### Di Komputer Lokal (Ramah CPU, Offline Setelah Instalasi)

```bash
git clone https://github.com/royphilip/KittenAI-Notebooks.git
cd KittenAI-Notebooks
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook
```

---

## Koreksi Teknis & Masukan (Errata)

Menemukan *bug* pada notebook atau kesalahan teknis/ketik di edisi buku mana pun? Silakan buka laporan di tab [Issues](https://github.com/royphilip/KittenAI-Notebooks/issues) repositori ini!

## Lisensi

Seluruh notebook pendamping dan kode Python di repositori ini dirilis di bawah **Lisensi MIT** (lihat [`LICENSE`](LICENSE)).  
Teks buku, terjemahan/transkreasi, ilustrasi, serta edisi PDF dan EPUB tetap **© 2026 Roy Philip — Hak Cipta Dilindungi Undang-Undang**.
