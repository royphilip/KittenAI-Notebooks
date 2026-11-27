**English** · [Bahasa Indonesia](README.id.md)

# 🐾 Kitten AI Academy — Companion Notebooks (`KittenAI-Notebooks`)

Official public companion repository for **Kitten AI Academy** by [Roy Philip](https://royphilip.xyz) ([@royphilip_](https://x.com/royphilip_)).

- **Read the full book free online (English):** https://kittenai.royphilip.xyz
- **Indonesian Web Edition:** https://kittenai.royphilip.xyz/id

---

## What's Inside

### 1. Tier 1 — Optional Micro-Notebooks (`micro-notebooks/`)
Short, 10–30 minute CPU-friendly exercises paired directly with individual chapters (no internet downloads or paid API keys required):

- `micro-notebooks/phase01_ch01_svd_pca_intuition.ipynb` — SVD & PCA on 2D synthetic data
- `micro-notebooks/phase01_ch02_bayes_update.ipynb` — Sequential Bayesian belief updates
- `micro-notebooks/phase01_ch03_gradient_descent_momentum.ipynb` — Gradient Descent, Momentum & LR schedules
- `micro-notebooks/phase01_ch04_scaling_leakage.ipynb` — Feature scaling & preventing data leakage
- `micro-notebooks/phase03_ch08_forward_backprop_tiny_net.ipynb` — Tiny 2-layer NumPy forward & backprop
- `micro-notebooks/phase03_ch09_convolution_sliding_dot.ipynb` — 2D convolution as sliding dot products
- `micro-notebooks/phase03_ch11_attention_heatmap.ipynb` — Scaled dot-product self-attention heatmap
- `micro-notebooks/phase03_ch12_prefill_decode_timing.ipynb` — Prefill vs. decode latency trends

### 2. Tier 2 — Phase Checkpoint Notebooks (`appendix-repo/`)
Self-check phase readiness milestones with deterministic `run_validation()` assertions:

- `appendix-repo/01_checkpoint_foundations.ipynb` — Phase I: Foundations (Math & Data)
- `appendix-repo/02_checkpoint_classical_ml.ipynb` — Phase II: Classical Machine Learning
- `appendix-repo/03_checkpoint_deep_learning.ipynb` — Phase III: Deep Learning & Transformers
- `appendix-repo/04_checkpoint_reinforcement.ipynb` — Phase IV: Reinforcement Learning
- `appendix-repo/05_checkpoint_safety.ipynb` — Phase V: AI Safety & Alignment
- `appendix-repo/06_checkpoint_engineering.ipynb` — Phases VI–VII: Scaling, Inference & MLOps

---

## Quickstart

### Run in Google Colab (No Setup)
Open any notebook directly in Google Colab using the official URL format `https://colab.research.google.com/github/royphilip/KittenAI-Notebooks/blob/main/<path-to-notebook>.ipynb`, or click the **Open in Colab** badge at the top of each checkpoint notebook.

### Run Locally (CPU-Friendly, Offline After Setup)

```bash
git clone https://github.com/royphilip/KittenAI-Notebooks.git
cd KittenAI-Notebooks
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook
```

---

## Errata & Feedback

Found a bug in a notebook or a typo/technical erratum in either edition of the book? Open an issue in this repository's [Issues](https://github.com/royphilip/KittenAI-Notebooks/issues) tab!

## License

All companion notebooks and Python code in this repository are licensed under the **MIT License** (see [`LICENSE`](LICENSE)).  
Book prose, translations, illustrations, and compiled PDF/EPUB editions remain **© 2026 Roy Philip — All Rights Reserved**.
