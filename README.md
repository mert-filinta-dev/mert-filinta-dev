### Mert Buğra Filinta

Computer Engineering student at Malatya Turgut Özal University. Before focusing on ML and tooling, I spent a year doing bilingual (TR/EN) customer support at a crypto exchange — most of my projects started from small problems I ran into there or in coursework.

Mostly writing Python (OpenCV, scikit-learn, PyTorch, pytest) and occasionally tinkering with browser Canvas demos.

#### Main projects
- **[steel-surface-inspector](https://github.com/mert-filinta-dev/steel-surface-inspector)** — Classical CV baseline (uniform LBP + gradient orientation + RBF-SVM) vs. fine-tuned ResNet18 on the NEU-CLS steel defect dataset. Classification holds up well (0.989 F1 at 6 ms CPU vs. 0.994 at 20 ms), while sliding-window localization still lags behind (0.39 F1).
- **[turkce-destek-siniflandirici](https://github.com/mert-filinta-dev/turkce-destek-siniflandirici)** — Naive Bayes ticket triage for Turkish crypto-support messages (6 categories + urgency), with explicit `İ/ı` folding and a simple 5-char prefix stemmer.
- **[Algorithm-Analysis-2025](https://github.com/mert-filinta-dev/Algorithm-Analysis-2025)** — Coursework implementations and timing benchmarks for sorting, Dijkstra/BFS, and dynamic programming.
- **[python-log-analyzer](https://github.com/mert-filinta-dev/python-log-analyzer)** — CLI log summary tool with IPv4 octet checks and `--max-errors` exit codes for CI.
- **[readme-radar](https://github.com/mert-filinta-dev/readme-radar)** — Small CLI that checks repo basics (README sections, tests, CI, license, topics) locally or over the GitHub API.

#### Currently working on
- Expanding the Turkish support dataset and comparing prefix stemming against a proper Turkish stemmer
- Packaging `readme-radar` for PyPI
- Contributing small bug fixes to open-source Python tools

Contact: `24242401032@ozal.edu.tr`