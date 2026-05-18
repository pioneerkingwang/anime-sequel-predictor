# anime-sequel-predictor

**预测动漫续作放映开始时期 (季度粒度) 的本地 PoC**。基于 AniList 结构化数据 + RAG (Retrieval-Augmented Generation) Resolver 实现。

> **个人学习・研究用 PoC** — 不用于商业用途。

---

## 状态

**主要开发已告一段落** — 主要功能与框架基盘的开发已基本完成，今后不定期维护。最新发布 2026/05。

---

## 技术栈

- **语言**: Python 3.11
- **ML**: CatBoost (5 类多类分类器)
- **RAG**: Chroma (向量 DB) + `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Embedder) + `cross-encoder/ms-marco-MiniLM-L-12-v2` (Reranker)
- **数据源**: AniList GraphQL API
- **UI**: Streamlit (i18n: en / jp / zh)
- **基础设施**: Docker Compose (PostgreSQL 16 + Python / Jupyter 容器)
- **MLOps**: MLflow (实验追踪 + 模型注册表) + Dagster (流水线编排)

---

## 🔒 可见性

本仓库是**只有 README 的公开门面 (Placeholder)** — 此处不存放任何源代码。

**完整 PoC 实现** (源代码 + 设计文档 + 测试 Evidence) 保留在另一个 **Private + invite only 仓库** 中:

- **代码仓库**: <https://github.com/newtech-kingself/anime-sequel-predictor> (Private + invite only)

如有学术・研究目的的访问需求，请通过下方联系方式联系。

---

## 📜 许可证

源代码采用 **PolyForm Noncommercial License 1.0.0** 公开。
完整条款请参见源仓库的 [LICENSE](https://github.com/newtech-kingself/anime-sequel-predictor/blob/main/LICENSE)。

- ✅ 非商业用途 (个人学习、研究、教育) 允许
- 🔴 不允许商业用途
- ✅ Required Notice: `Copyright Yushi Wang (https://github.com/newtech-kingself)`

---

## 🙏 归属表记

### AniList GraphQL API

主要数据源: [AniList](https://anilist.co) GraphQL API (`https://graphql.anilist.co`)。

- 官方文档: <https://docs.anilist.co>
- 使用条款: <https://anilist.co/terms>

不再分发 AniList 的批量数据。本项目是消费公开 API 的第三方应用。

### 预训练模型

- `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Apache 2.0) — Embedder
- `cross-encoder/ms-marco-MiniLM-L-12-v2` (Apache 2.0) — Reranker
- `microsoft/MiniLM-L12-H384-uncased` (MIT) — CE base model

---

## ⚠️ 免责声明

按 **"AS IS" (原样)** 提供，不附带任何形式的保证。

ML 预测是精度有限的统计估值：在 5 类分类任务上 Top-1 ≈ 26.2% (随机基线 = 20.0%，即在 5 个选项中完全随机猜测可达到的分数)。模型相对随机基线提供约 **+6.2 个百分点** 的预测力 — 是有意义但有限的改进。

请勿用于业务关键或商业决策。

---

## 💬 联系方式

Invite 申请或咨询:

- 在本仓库创建 GitHub Issue
- 或在 GitHub 上 @mention `@pioneerkingwang`

---

## 🌐 其他语言版本

- [English README](./README.md)
- [日本語版 README (Japanese)](./README_jp.md)

---

© 2026 Yushi Wang. 本 README 仅供信息参考。
所链接仓库的源代码采用 PolyForm Noncommercial 1.0.0 许可证。
