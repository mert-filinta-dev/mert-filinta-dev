# Hi, I'm Mert Buğra Filinta

Computer Engineering student at **Malatya Turgut Özal University**. I work mostly in **Python** on computer vision, classical ML, Turkish text classification, and small command-line tools.

I prefer projects where I can measure a concrete tradeoff on real data: accuracy, CPU latency, model size, and where a simpler baseline breaks down.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&l=pytest&logoColor=white)](https://docs.pytest.org/)

---

## Featured Projects

### [steel-surface-inspector](https://github.com/mert-filinta-dev/steel-surface-inspector) · Computer Vision & ML

Classifies and localizes surface defects on hot-rolled steel strips (NEU-CLS) using handcrafted texture/gradient features (uniform LBP, gradient orientation histograms, intensity statistics) with an RBF-SVM, compared directly against a fine-tuned ResNet18 baseline.

| On NEU-CLS (1,800 images) | LBP + Gradient + SVM | ResNet18 (fine-tuned) |
|---|---:|---:|
| Macro-F1 | 0.989 | 0.994 |
| CPU latency / image | **6 ms** | 20 ms |
| Artifact size | **0.28 MB** | ~45 MB |

Includes a feature ablation study and a sliding-window region detector evaluated against ground-truth bounding boxes (localization F1 0.03 → 0.39, with failure cases documented).

### [turkce-destek-siniflandirici](https://github.com/mert-filinta-dev/turkce-destek-siniflandirici) · Turkish NLP

Classifies Turkish customer-support tickets into 6 categories and flags urgency. Implements Multinomial Naive Bayes from scratch with Laplace smoothing, Turkish-specific `İ/ı` case folding, and lightweight prefix stemming — motivated by a year of working bilingual customer support at a crypto exchange.

---

## Other Repositories

| Repository | Description |
|---|---|
| [Algorithm-Analysis-2025](https://github.com/mert-filinta-dev/Algorithm-Analysis-2025) | Sorting, graph, and dynamic-programming implementations in Python with unit tests and empirical runtime benchmarks |
| [python-log-analyzer](https://github.com/mert-filinta-dev/python-log-analyzer) | CLI log parser reporting severity distribution, error rates, top error signatures, and client IPs, with CI threshold exit codes |
| [readme-radar](https://github.com/mert-filinta-dev/readme-radar) | Standard-library Python CLI that audits repository hygiene (README, license, tests, CI workflows, topics) locally or via GitHub API |
| [bbc-turkce-scraper](https://github.com/mert-filinta-dev/bbc-turkce-scraper) | Scraper that collects BBC Türkçe articles into structured JSON/CSV datasets for text experiments |
| [yildiz-avcisi](https://github.com/mert-filinta-dev/yildiz-avcisi) · [Demo](https://mert-filinta-dev.github.io/yildiz-avcisi/) | Small HTML5 Canvas arcade experiment ([neon-merge-defense](https://github.com/mert-filinta-dev/neon-merge-defense) is a second Canvas + CrazyGames SDK prototype) |

Python repositories use `pytest` on GitHub Actions.

---

**Contact:** `24242401032@ozal.edu.tr`