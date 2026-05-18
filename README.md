# anime-sequel-predictor

**Local PoC for predicting anime sequel release windows** (quarterly), based on AniList structured data + RAG (Retrieval-Augmented Generation) resolver.

> **Personal Learning / Research PoC** — Not intended for commercial use.

---

## Status

**Core development complete** — the main features and framework foundation are essentially in place; occasional maintenance from here on. Last release 2026/05.

---

## Tech Stack

- **Language**: Python 3.11
- **ML**: CatBoost (5-class multi-class classifier)
- **RAG**: Chroma (vector DB) + `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (embedder) + `cross-encoder/ms-marco-MiniLM-L-12-v2` (reranker)
- **Data Source**: AniList GraphQL API
- **UI**: Streamlit (i18n: en / jp / zh)
- **Infrastructure**: Docker Compose (PostgreSQL 16 + Python / Jupyter container)
- **MLOps**: MLflow (experiment tracking + model registry) + Dagster (pipeline orchestration)

---

## 🔒 Visibility

This repository is a **public placeholder with README only** — no source code is hosted here.

The **complete PoC implementation** (source code + design documents + test evidence) is maintained in a separate **private invite-only repository**:

- **Code repository**: <https://github.com/newtech-kingself/anime-sequel-predictor> (Private + invite only)

If you'd like access for academic / research purposes, please reach out via the contact channels below.

---

## 📜 License

The source code is licensed under the **PolyForm Noncommercial License 1.0.0**.
See the [LICENSE](https://github.com/newtech-kingself/anime-sequel-predictor/blob/main/LICENSE) in the source repository for the full text.

- ✅ Noncommercial use (personal study, research, education) permitted
- 🔴 No commercial use
- ✅ Required Notice: `Copyright Yushi Wang (https://github.com/newtech-kingself)`

---

## 🙏 Attribution

### AniList GraphQL API

Primary data source: [AniList](https://anilist.co) GraphQL API (`https://graphql.anilist.co`).

- Official docs: <https://docs.anilist.co>
- Terms of Service: <https://anilist.co/terms>

No bulk AniList data is redistributed; this project is a third-party application that consumes the public API.

### Pretrained Models

- `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Apache 2.0) — embedder
- `cross-encoder/ms-marco-MiniLM-L-12-v2` (Apache 2.0) — reranker
- `microsoft/MiniLM-L12-H384-uncased` (MIT) — CE base model

---

## ⚠️ Disclaimer

Provided **"AS IS"** without warranty of any kind.

ML predictions are statistical estimates with limited accuracy: Top-1 ≈ 26.2% on a 5-class classification task (random baseline = 20.0%, i.e., the score you would get by guessing one out of five evenly). The model adds about **+6.2 percentage points** of signal over pure guessing — a meaningful but limited improvement.

Not to be relied upon for any business-critical or commercial decision-making.

---

## 💬 Contact

For invite requests or questions:

- Open a GitHub issue in this repository
- Or @mention `@pioneerkingwang` on GitHub

---

## 🌐 Other Languages

- [日本語版 README (Japanese)](./README_jp.md)
- [中文版 README (Chinese)](./README_zh.md)

---

© 2026 Yushi Wang. This README is provided for informational purposes only.
Source code in the linked repository is licensed under PolyForm Noncommercial 1.0.0.
