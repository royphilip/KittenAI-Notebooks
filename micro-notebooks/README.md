# Micro-Notebooks (Tier 1)

This directory contains optional chapter-level micro-notebooks.

## Purpose
- Tier 1 micro-notebooks are confidence-building and hands-on.
- They are intentionally small (10-30 minutes each) and CPU-friendly.
- They complement, but do not replace, phase checkpoint notebooks.

## Tier 1 vs Tier 2
- Tier 1 (this folder): chapter-aligned, tiny experiments, lightweight self-checks.
- Tier 2 (`appendix-repo/`): phase checkpoint notebooks used as primary exit-criteria artifacts.
- Tier 1 notebooks are optional; Tier 2 checkpoints remain checkpoint-first.

## Location and Naming
- Location: `micro-notebooks/` at repo root.
- Naming: `phase{PH:02d}_ch{CH:02d}_{short_topic}.ipynb`
- Examples:
  - `phase01_ch03_gradient_descent_momentum.ipynb`
  - `phase03_ch11_attention_heatmap.ipynb`

## Current Exemplar Set
- `phase01_ch01_svd_pca_intuition.ipynb` (Phase I, Chapter 1)
- `phase01_ch02_bayes_update.ipynb` (Phase I, Chapter 2)
- `phase01_ch03_gradient_descent_momentum.ipynb` (Phase I, Chapter 3)
- `phase01_ch04_scaling_leakage.ipynb` (Phase I, Chapter 4)
- `phase03_ch08_forward_backprop_tiny_net.ipynb` (Phase III, Chapter 8)
- `phase03_ch09_convolution_sliding_dot.ipynb` (Phase III, Chapter 9)
- `phase03_ch11_attention_heatmap.ipynb` (Phase III, Chapter 11)
- `phase03_ch12_prefill_decode_timing.ipynb` (Phase III, Chapter 12)

## Required Header Contract
Each notebook should start with:
1. Markdown title cell including:
   - notebook title
   - chapter mapping
   - type (`🐾 Evergreen` or `⏳ Edition-specific`)
   - last verified date
2. Code setup cell with:
   - deterministic seeds
   - minimal imports

## Required Section Order
Use this exact order:
1. `🎯 Goal`
2. `🧠 Concept in 10 lines`
3. `🔧 Setup`
4. `🧪 Experiment`
5. `✅ Self-checks`
6. `🐾 Paws & Reflect`
7. `➡️ Extensions (optional)`

## Scope and Reliability Rules
- Runtime: under 2 minutes on CPU (target under 45s).
- Data preference:
  1. synthetic data
  2. tiny built-in datasets
  3. small local bundled data
- Avoid default internet downloads.
- Keep dependencies minimal (`numpy`, `matplotlib`, and `torch` only when chapter-relevant).
- No API keys by default.

## Self-Check Philosophy
- Use sanity checks, not hard pass/fail gates.
- Good checks: tensor/array shapes, probability normalization, simple monotonic trends.
- Avoid brittle thresholds and hardware-sensitive checks.
- Preferred check pattern:

```python
def check():
    assert ...
    assert ...
    return "OK"

check()
```

## Linking Convention for Book Chapters
When linking from a chapter, use:

```md
**Micro-notebook (optional):** `micro-notebooks/phase03_ch11_attention_heatmap.ipynb`  
*Time:* ~20 minutes. *Goal:* visualize attention weights and confirm Q/K/V shapes.
```

## Evergreen vs Edition-Specific
- `🐾 Evergreen`: core math and algorithmic concepts.
- `⏳ Edition-specific`: tooling/API workflows with explicit version/date notes.
- For edition-specific notebooks, include a note that APIs evolve while core concepts remain.
