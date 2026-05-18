# anime-sequel-predictor

**アニメ続編の放送開始時期 (四半期粒度) を予測するローカル PoC**。AniList の構造化データ + RAG (Retrieval-Augmented Generation) Resolver ベース。

> **個人学習・研究用 PoC** — 商用利用は意図していません。

---

## ステータス

**主要開発は一段落** — 主な機能と基盤フレームワークの開発はおおむね完了し、以降は不定期メンテナンス。最新リリース 2026/05。

---

## 技術スタック

- **言語**: Python 3.11
- **ML**: CatBoost (5 クラス多クラス分類器)
- **RAG**: Chroma (ベクトル DB) + `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Embedder) + `cross-encoder/ms-marco-MiniLM-L-12-v2` (Reranker)
- **データソース**: AniList GraphQL API
- **UI**: Streamlit (i18n: en / jp / zh)
- **インフラ**: Docker Compose (PostgreSQL 16 + Python / Jupyter コンテナ)
- **MLOps**: MLflow (実験追跡 + モデルレジストリ) + Dagster (パイプライン オーケストレーション)

---

## 🔒 可視性

本リポジトリは **README のみの公開プレースホルダー** です — ソースコードはここにはありません。

**完全な PoC 実装** (ソースコード + 設計文書 + テスト Evidence) は別の **Private + invite only リポジトリ** に保管されています:

- **コードリポジトリ**: <https://github.com/newtech-kingself/anime-sequel-predictor> (Private + invite only)

学術・研究目的でのアクセス希望は、下記の連絡先までお問い合わせください。

---

## 📜 ライセンス

ソースコードは **PolyForm Noncommercial License 1.0.0** のもとで公開されています。
全文はソースリポジトリの [LICENSE](https://github.com/newtech-kingself/anime-sequel-predictor/blob/main/LICENSE) を参照してください。

- ✅ 非商用利用 (個人学習・研究・教育) 可
- 🔴 商用利用不可
- ✅ Required Notice: `Copyright Yushi Wang (https://github.com/newtech-kingself)`

---

## 🙏 帰属表記

### AniList GraphQL API

主要データソース: [AniList](https://anilist.co) GraphQL API (`https://graphql.anilist.co`)。

- 公式ドキュメント: <https://docs.anilist.co>
- 利用規約: <https://anilist.co/terms>

AniList のバルクデータは再配布していません。本プロジェクトは公開 API を消費するサードパーティアプリケーションです。

### 学習済みモデル

- `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (Apache 2.0) — Embedder
- `cross-encoder/ms-marco-MiniLM-L-12-v2` (Apache 2.0) — Reranker
- `microsoft/MiniLM-L12-H384-uncased` (MIT) — CE base model

---

## ⚠️ 免責事項

**「AS IS (現状有姿)」** で提供され、いかなる保証もありません。

ML 予測は精度に限界のある統計的推定値です: 5 クラス分類タスクで Top-1 ≈ 26.2% (Random baseline = 20.0%、つまり 5 つの選択肢から完全にランダムに当てた場合のスコア)。モデルは Random 比で **+6.2 ポイント** の予測力を提供します — 意味のある改善ではあるものの限定的。

業務クリティカルな判断や商用判断には利用しないでください。

---

## 💬 お問い合わせ

Invite 申請やご質問は:

- 本リポジトリで GitHub Issue を作成
- または GitHub 上で `@pioneerkingwang` を @mention

---

## 🌐 他言語版

- [English README](./README.md)
- [中文版 README (Chinese)](./README_zh.md)

---

© 2026 Yushi Wang. 本 README は情報提供のみを目的としています。
リンク先リポジトリのソースコードは PolyForm Noncommercial 1.0.0 でライセンスされています。
