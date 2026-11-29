<h1 align="center">Hi, I'm Diksha 👋</h1>
<h3 align="center">C++ Developer • AI/ML Engineer</h3>

<div align="center">
  <img src="https://skillicons.dev/icons?i=cpp,py,pytorch,linux,bash,git,fastapi,sklearn" />
</div>

<p align="center">
<b>Day job:</b> C++ runtime components for Linux-based HMI display systems.<br/>
<b>Off the clock:</b> building production-structured AI/ML systems end to end — recommenders, hybrid search, CV, tensor internals — with honest baselines and real numbers.
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/diksha-innovates/diksha-innovates/main/skins/desk-scene.svg" alt="Pixel desk scene showing my latest commits and a bookshelf of languages" />
</p>
<p align="center"><sub>The monitor replays my latest commits; the shelf holds a book for each tool in my C++/AI-ML stack.</sub></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/diksha-innovates/diksha-innovates/main/skins/about-card.svg" alt="About, stats, and featured projects card" />
</p>

---

### ⚙️ About Me

<ul>
  <li>🔭 By day: C++ runtime components for HMI display systems (display manager, resolution handling), debugging Linux services at the system level.</li>
  <li>🧠 By choice: designing and shipping ML systems end-to-end — not notebooks, actual services with APIs, tests, and benchmarks.</li>
  <li>📈 I care about <b>measured</b> improvements over vibes — every side project ships with a baseline, an ablation, and a number that survives an interview question.</li>
  <li>🌱 Currently sharpening: ML system design, retrieval & ranking at scale, and the production side of applied ML (serving, evaluation, pgvector).</li>
  <li>🎯 Targeting <b>C++ Developer</b> and <b>AI/ML Engineer</b> roles (systems-level C++, recsys, search, applied CV/NLP) — this profile is the paper trail for that move.</li>
</ul>

<p align="center">
  <a href="https://github.com/diksha-innovates/project-index">
    <img src="https://img.shields.io/badge/%F0%9F%93%82_Project_Index-All_36_repos_%C2%B7_tech_stack_%C2%B7_links-38BDF8?style=for-the-badge" alt="Project Index — all repos, tech stack, links" />
  </a>
</p>

---

### 🚀 Featured Builds

**[🎯 ReelRank](https://github.com/diksha-innovates/reelrank)** — Two-tower short-video recommender, pure NumPy (hand-written backprop), from scratch.

- Recall@10: **0.012 → 0.080** (+558%) via logQ bias correction + a tuned popularity prior
- Beats a popularity baseline by **+21%**
- 82-case test suite, 3-seed ablation, served through a tested API with a cold-start endpoint

![Python](https://img.shields.io/badge/python-3.10+-blue) ![Tests](https://img.shields.io/badge/tests-82%20passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-green)

**[⚙️ tensor-graph-engine](https://github.com/diksha-innovates/tensor-graph-engine)** — A CPU tensor library + computation-graph executor built from scratch in C++20: the pieces that sit underneath a framework like PyTorch/NumPy.

- Zero-copy `reshape`/`transpose` via real shape/stride views; cache-blocked matmul is **6–10x faster** than the naive loop at every size tested
- Honestly benchmarked against NumPy/Accelerate BLAS, gap and all — no inflated comparisons
- 64 GoogleTest cases + independent NumPy cross-checks, clean under ASan/UBSan

![C++20](https://img.shields.io/badge/C%2B%2B-20-blue) ![Tests](https://img.shields.io/badge/tests-64%20passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-green)

**[🧠 Harmful-Content-Identifier](https://github.com/diksha-innovates/Harmful-Content-Identifier)** — Multi-class harmful-content image classifier (PyTorch), rebuilt from a notebook into a real training pipeline.

- Per-class precision/recall/F1, macro-F1, and a confusion matrix computed every epoch — not just loss/accuracy
- Class-weighted loss, LR-on-plateau scheduling, and early stopping on validation macro-F1
- Added a genuine negative ("safe") class so precision/recall are actually meaningful, not just always-predict-harmful

![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?logo=pytorch&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-green)

> **🕵️ Caught & fixed:** My [Sleep-EEG analysis](https://github.com/diksha-innovates/Sleep-Analysis-Using-EEG-Signals) started as a Kaggle notebook whose "model accuracy" was fit on `np.random.randn()` and reported via `random.uniform(85, 95)`. I rebuilt it into a real, modular pipeline — genuine hypnogram labels, a real classifier, six honestly-evaluated forecasting models. Numbers you can trust beat numbers that merely look good.

### ✨ Just for fun

🔍 [Dhoondo](https://github.com/diksha-innovates/dhoondo) (ढूँढो, "go find it") — a weekend build so I could search my own saved Instagram reels, typos and all, since Instagram's Saved tab has no search box.

---

### 🤝 Connect

<div align="center">
  <a href="https://www.linkedin.com/in/diksha-creates-impact/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white&style=for-the-badge" height="25" />
  </a>
  <a href="mailto:diksha.codes.dev@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=for-the-badge" height="25" />
  </a>
  <a href="https://medium.com/@diksha-writes">
    <img src="https://img.shields.io/badge/Medium-000000?logo=medium&logoColor=white&style=for-the-badge" height="25" />
  </a>
</div>

---

### ⚡ Beyond the terminal

<p align="center">
Badminton, walking, singing, writing, and showing up to tech events.
</p>
