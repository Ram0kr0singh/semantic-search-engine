# Semantic Document Search Engine

[![CI](https://github.com/Ram0kr0singh/semantic-search-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Ram0kr0singh/semantic-search-engine/actions/workflows/ci.yml)

**Search academic papers and uploaded documents with six retrieval methods, side by side.**

An NLP capstone project on information retrieval, benchmark evaluation, and serving search through a web application. It compares TF-IDF, BM25, Sentence-BERT MiniLM and MPNet, RRF hybrid retrieval, and cross-encoder reranking.

*Ram Kumar Singh, MCA (AI/ML) capstone, K.R. Mangalam University.*

![Demo of the semantic search engine](docs/images/demo.gif)

## Quick Links

- [Screenshots](#screenshots) · [Architecture](#architecture) · [Features](#features) · [Key results](#key-results) · [Statistical analysis](#statistical-analysis) · [Tech Stack](#tech-stack) · [Project Structure](#project-structure) · [Getting Started](#getting-started) · [API Reference](#api-reference) · [Reproducing the evaluation](#reproducing-the-evaluation) · [Testing](#testing) · [Security Notes](#security-notes) · [Limitations](#limitations) · [Future work](#future-work) · [Author](#author) · [Acknowledgments](#acknowledgments) · [License](#license)

## Screenshots

Screenshots in [`docs/images/`](docs/images/) are static examples; current corpus size and category wording are supplied at runtime by `/health`.

| Page | Screenshot |
| --- | --- |
| Search results curve | ![Search results curve](docs/images/search-curve.png)<br><em>Semantic search results ranked by relevance.</em> |
| Compare methods | ![Compare methods](docs/images/compare.png)<br><em>Side-by-side comparison of retrieval methods.</em> |
| Your documents | ![Your documents](docs/images/your-documents.png)<br><em>Search within uploaded documents.</em> |
| Evaluation results | ![Evaluation results](docs/images/evaluation.png)<br><em>Benchmark metrics in the evaluation view.</em> |
| Light theme search | ![Light theme search](docs/images/search-light.png)<br><em>Search interface in light mode.</em> |

## Architecture

```mermaid
flowchart LR
  HF[arXiv metadata] --> CORPUS[JSONL corpus]
  CORPUS --> TFIDF[TF-IDF]
  CORPUS --> BM25[BM25]
  CORPUS --> EMB[Sentence-BERT MiniLM or MPNet] --> FAISS[FAISS indexes]
  UI[React UI] --> API[FastAPI]
  API --> TFIDF
  API --> BM25
  FAISS --> DENSE[Dense retrieval]
  BM25 --> HYBRID[RRF hybrid]
  DENSE --> HYBRID
  HYBRID --> RERANK[Cross-encoder reranker]
  API --> WS[In-memory workspaces]
  BEIR[BEIR SciFact and FiQA] --> EVAL[Evaluation flow] --> SNAP[Evaluation snapshot] --> API
```

The offline workflow builds a local JSONL corpus and saved Sentence-BERT FAISS indexes. At startup, TF-IDF and BM25 are built and matching dense indexes loaded; the API also exposes equal-weight BM25 + MPNet RRF hybrid search and MPNet cross-encoder reranking when their models are available.

> Benchmark numbers come from SciFact and FiQA, not from the arXiv demo corpus, which has no relevance labels.

## Features

**Search.** Search with TF-IDF, BM25, Sentence-BERT cosine/FAISS retrieval, RRF hybrid retrieval, or a cross-encoder reranker.

**Compare.** The React UI includes Search, Compare, Your documents, and Evaluation views; Compare supports any two distinct available methods.

**Your documents.** Upload PDF, `.txt`, or `.md` files and search with semantic, BM25, hybrid, or reranked retrieval. Results include document names, page numbers when available, scores, safe text-span query highlighting, and expandable passages.

**Evaluation dashboard.** The harness reports Recall@1/5/10/100, MRR@10, nDCG@10, index build time, and average query latency for BEIR SciFact and FiQA.

### Semantic Score Visualization

The interface uses original overlapping Gaussian curves; height reflects scores normalized within the current results. Curves interpolate from hot pink-red (`#ff3d5a`) at Rank 1 to deep violet (`#8a2be2`) at Rank $K$, with synchronized hover, flags, a curve/list switcher, detail drawer, and low-contrast watermark.

#### Design Tokens & Customization Guide

Styling is managed in `frontend/src/index.css`, including `--bl-canvas`, `--bl-surface`, `--bl-surface-floating`, `--bl-accent-hot`, `--bl-accent-cool`, borders, and text colors. `curveMath.ts` interpolates colors; `CurveChart.tsx` uses `duration = 750`, `idx * 20ms`, and respects `prefers-reduced-motion`.

## Key results

Values below are rounded from the committed [evaluation summary](docs/results/summary.json).
These benchmark numbers come from SciFact and FiQA, not the arXiv demo corpus,
which has no relevance labels.

| Dataset | Method | nDCG@10 | Recall@100 |
| --- | --- | ---: | ---: |
| SciFact | TF-IDF | 0.6418 | 0.8916 |
| SciFact | BM25 | 0.6663 | 0.8792 |
| SciFact | MiniLM | 0.6451 | 0.9250 |
| SciFact | MPNet | 0.6557 | 0.9417 |
| SciFact | Hybrid (MiniLM) | 0.6850 | 0.9543 |
| SciFact | Hybrid (MPNet) | 0.6861 | 0.9600 |
| SciFact | Hybrid-tuned (MiniLM) | 0.6956 | 0.9153 |
| SciFact | Hybrid-tuned (MPNet) | 0.6909 | 0.9533 |
| FiQA | TF-IDF | 0.1488 | 0.4671 |
| FiQA | BM25 | 0.2223 | 0.5132 |
| FiQA | MiniLM | 0.3687 | 0.7061 |
| FiQA | MPNet | 0.4996 | 0.8197 |
| FiQA | Hybrid (MiniLM) | 0.3321 | 0.6955 |
| FiQA | Hybrid (MPNet) | 0.3991 | 0.7983 |
| FiQA | Hybrid-tuned (MiniLM) | 0.3748 | 0.7061 |
| FiQA | Hybrid-tuned (MPNet) | 0.4996 | 0.8197 |

- On SciFact, hybrid has the highest raw scores, but its nDCG@10 gain over BM25 or MPNet is not statistically distinguishable after Holm correction. Its Recall@100 gain over BM25 is significant; Hybrid (MiniLM) over MiniLM on nDCG@10 is borderline.
- On FiQA, hybrid is significantly worse than its dense component and significantly better than BM25. One untested hypothesis is that equal-weight RRF lets BM25 ranks displace more useful dense ranks for these paraphrased questions.
- Development-tuned weights remove the FiQA loss relative to the dense retrievers: the MPNet selection is 0.0 and is identical to MPNet. Neither tuned hybrid has a statistically significant nDCG@10 or Recall@100 gain over its dense retriever on FiQA.
- On SciFact, tuned hybrids are not statistically distinguishable from their equal-weight counterparts on nDCG@10. Hybrid-tuned (MiniLM) improves on MiniLM and BM25 for nDCG@10 after Holm correction, while Hybrid-tuned (MPNet) does not. Hybrid-tuned (MiniLM) has lower Recall@100 than Hybrid (MiniLM) after correction. One untested hypothesis is that its selected weight favors early ranking quality over retrieval depth.
- BM25 is the fastest method per query and cheapest to index in these runs. Sentence-BERT indexing takes longer, especially MPNet on FiQA.

The fusion design—RRF with k = 60, depth 100, and equal weights—was fixed before running the benchmarks. A separate weighted-RRF configuration tunes the BM25 weight on the FiQA `dev` split and the SciFact `train` split. It tests weights from 0.0 to 1.0 in steps of 0.1, selects by development nDCG@10, and evaluates each selected configuration once on test. The selected BM25 weights are FiQA MiniLM 0.1, FiQA MPNet 0.0, SciFact MiniLM 0.7, and SciFact MPNet 0.6.

The committed results are from one laptop run; timings vary run to run. Hardware note from the summary: **RTX 4060 Laptop GPU, single run per configuration; timings vary run to run.**

## Statistical analysis

Significance uses a two-sided paired bootstrap (10,000 resamples) with Holm correction; the headline findings are summarised under [Key results](#key-results). See the [full statistical analysis](docs/analysis/analysis.md) for paired comparisons, query-level examples, and breakdowns. The evaluation command's `--save-per-query` flag writes query-level metric inputs; regenerate analysis with `python -m scripts.analyze_results`. The hybrid uses `1 / (60 + rank)` across each component's top 100 results; tuned weights use a disjoint development split. Reranking scores the top 100 first-stage candidates and Recall@100 equals first-stage Recall@100 by construction. In the latest committed snapshot, indexing FiQA with MPNet took 422.38 seconds on the noted laptop GPU.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | FastAPI, Uvicorn, HTTPX |
| Retrieval and data | datasets 3.3.2, FAISS CPU, NumPy 2.2.6, pandas 2.2.3, scikit-learn 1.6.1, Sentence-Transformers, tqdm 4.67.1 |
| Frontend | React 19.3.1, React DOM 19.3.1, TypeScript ~7.0.2, Vite 8.3.6, Tailwind CSS 4.3.4 |
| Testing and files | pytest 8.3.5, Vitest 5.1.0, OXLint 1.90.0, pypdf 7.1.0, python-multipart 0.0.33 |

## Project Structure

```text
semantic-search-engine/
├── backend/
│   ├── Dockerfile
│   └── app/
│       ├── api/
│       │   ├── main.py                 # FastAPI application
│       │   ├── routers.py              # Search, health, documents, and evaluation routes
│       │   ├── schemas.py              # API request and response models
│       │   ├── state.py                # Shared application state
│       │   └── workspaces.py           # Private uploaded-document workspaces
│       ├── data/
│       │   ├── arxiv.py                # Demo corpus loading
│       │   ├── beir.py                 # BEIR dataset registry and loading
│       │   ├── chunking.py             # Text chunking utilities
│       │   └── scifact.py              # SciFact dataset support
│       ├── evaluation/
│       │   ├── metrics.py              # Retrieval evaluation metrics
│       │   └── runner.py               # Evaluation execution
│       └── retrieval/
│           ├── base.py                 # Shared retriever interface
│           ├── bm25.py                 # BM25 keyword retrieval
│           ├── hybrid.py               # Hybrid rank fusion
│           ├── rerank.py               # Cross-encoder reranking
│           ├── sbert.py                # Sentence-BERT retrieval
│           └── tfidf.py                # TF-IDF keyword retrieval
├── docs/
│   ├── analysis/
│   │   ├── analysis.md                # Statistical analysis and comparisons
│   │   ├── analysis.json              # Machine-readable analysis
│   │   └── tuning_*.json              # Dataset and model tuning results
│   ├── images/                         # README screenshots and demo
│   └── results/
│       ├── summary.json                # Committed benchmark summary
│       ├── fiqa_*.json                 # FiQA method-level results
│       ├── scifact_*.json              # SciFact method-level results
│       └── per_query/
│           ├── fiqa_*_perquery.json    # FiQA query-level metrics
│           └── scifact_*_perquery.json # SciFact query-level metrics
├── frontend/
│   ├── public/                         # Static public assets
│   ├── src/
│   │   ├── assets/                     # Bundled UI assets
│   │   ├── components/
│   │   │   ├── brandlove/              # Search curves, results, and detail panel
│   │   │   ├── evaluation/             # Evaluation dashboard and charts
│   │   │   ├── EvaluationView.tsx
│   │   │   ├── FilePreviewModal.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── OfflineView.tsx
│   │   │   ├── ResultCard.tsx
│   │   │   ├── ResultColumn.tsx
│   │   │   ├── SearchControls.tsx
│   │   │   └── WorkspaceView.tsx
│   │   ├── App.tsx                     # Main application UI
│   │   ├── api.ts                      # Backend API client
│   │   ├── comparison.ts               # Compare-view logic
│   │   ├── config.ts                   # Frontend configuration
│   │   ├── evaluation.ts               # Evaluation data handling
│   │   ├── main.tsx                    # Frontend entry point
│   │   ├── theme.ts                    # Theme management
│   │   ├── urlState.ts                 # Search URL state helpers
│   │   ├── workspaceStorage.ts         # Workspace token storage
│   │   └── workspaceUtils.tsx          # Workspace UI utilities
│   ├── index.html
│   ├── nginx.conf
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.ts
├── scripts/
│   ├── analyze_results.py              # Generate statistical analysis
│   ├── build_corpus.py                 # Build the arXiv demo corpus
│   ├── evaluate.py                     # Run retrieval benchmarks
│   ├── export_results.py               # Export validated evaluation results
│   ├── search_demo.py                  # Run a search demo
│   └── tune_hybrid.py                  # Tune hybrid retrieval weights
├── tests/                              # Backend API, retrieval, and evaluation tests
├── .github/workflows/ci.yml            # Continuous integration workflow
├── .env.example                        # Example environment settings
├── docker-compose.yml                  # Default Docker setup
├── docker-compose.gpu.yml              # Optional GPU Docker setup
├── pytest.ini
├── requirements.txt
├── LICENSE
└── README.md
```

Local generated folders such as `data/` and `results/`, along with virtual
environments and dependency caches, are not part of the tracked source tree.

## Getting Started

Two ways to run the project. **Option A (Docker)** is the shortest; **Option B (manual)** is best for development. Both need the demo corpus and search indexes built first (step 3), because they are not stored in the repository.

### Requirements

| Tool | Version | Notes |
| --- | --- | --- |
| Python | 3.11 or 3.12 | 3.12 is what the project was developed and tested on. Very new Python releases may not have PyTorch wheels yet. |
| Node.js + npm | current LTS | Only for the frontend (Option B). |
| Git | any | To clone the repository. |
| Disk space | about 1.5 GB | Corpus, indexes and model cache (the report measured about 1.3 GB of generated data, plus the model downloads). |
| GPU | optional | Only speeds up building the embeddings. Searching works on a CPU. |

An internet connection is needed on the first run to download the arXiv metadata and the Hugging Face models.

### 1. Clone the repository

```bash
git clone https://github.com/Ram0kr0singh/semantic-search-engine.git
cd semantic-search-engine
```

### 2. Create a virtual environment and install dependencies (Option B)

Install PyTorch **before** `requirements.txt`, so pip does not pick a different build.

**Windows (PowerShell or cmd)**

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

For an NVIDIA GPU, replace the CPU index URL with a CUDA index that matches your driver, for example `https://download.pytorch.org/whl/cu128`.

### 3. Build the demo corpus and indexes

All commands run from the repository root with the virtual environment active. Everything is written to a local `data/` folder (ignored by Git).

**3a. Download and sample 60,000 arXiv papers** (computer-science categories, seed 42):

```bash
python -m scripts.build_corpus --size 60000
```

This creates `data/arxiv_60000_91cee96f.jsonl`. The script refuses to overwrite an existing corpus, so delete the file first if you want to rebuild it.

**3b. Build the MiniLM index** (smaller and faster):

```bash
python -m scripts.search_demo --method sbert --model sentence-transformers/all-MiniLM-L6-v2 --corpus data/arxiv_60000_91cee96f.jsonl --index-dir data/index_minilm_arxiv_60000_91cee96f --rebuild --query "how can neural networks understand human language?"
```

**3c. Build the MPNet index** (larger and more accurate; this is the slowest step, so expect a long wait on a CPU):

```bash
python -m scripts.search_demo --method sbert --model sentence-transformers/all-mpnet-base-v2 --corpus data/arxiv_60000_91cee96f.jsonl --index-dir data/index_mpnet_arxiv_60000_91cee96f --rebuild --query "how can neural networks understand human language?"
```

Each command also prints search results for the sample query, which confirms that the index works. On Windows cmd, use `data\...` paths if forward slashes cause trouble.

### 4. Start the backend (terminal 1)

```bash
python -m uvicorn backend.app.api.main:app --port 8000
```

Do **not** add `--reload`: it reloads the models on every change. The first start loads the models and builds the TF-IDF and BM25 indexes, so wait for the "Application startup complete" line.

### 5. Start the frontend (terminal 2)

```bash
cd frontend
npm install
npm run dev
```

### 6. Open the app

| URL | What |
| --- | --- |
| http://localhost:5173 | The web application (Search, Compare, Your documents, Evaluation) |
| http://127.0.0.1:8000/docs | Interactive API documentation |
| http://127.0.0.1:8000/health | Health check; the document count should be `60000` |

Quick API check without the UI:

```bash
curl -X POST http://127.0.0.1:8000/search -H "Content-Type: application/json" -d '{"query": "making models smaller without losing accuracy", "k": 5}'
```

### Option A: Docker (CPU)

Docker does not build the corpus or indexes for you. Complete **steps 1, 2 and 3** on the host first so that `data/` exists, then:

```bash
docker compose up --build
```

The web app is on http://localhost:8080 and the API on http://127.0.0.1:8000. The `data/` folder is mounted read-only into the API container, and the downloaded models are cached in `data/huggingface-home`. For NVIDIA GPU support:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build
```

### Configuration (optional)

The defaults work without a `.env` file. To override anything, copy the example file and edit it:

```bash
cp .env.example .env
```

| Variable | Description |
| --- | --- |
| `API_PORT`, `WEB_PORT`, `VITE_API_BASE_URL`, `API_CORS_ORIGINS` | Ports, API base URL for the frontend, and allowed origins. |
| `ARXIV_CORPUS_PATH`, `ARXIV_MINILM_INDEX_DIR`, `ARXIV_MPNET_INDEX_DIR` | Corpus and index locations. |
| `ARXIV_MINILM_MODEL`, `ARXIV_MPNET_MODEL`, `RERANK_MODEL`, `RERANK_ENABLED` | Models, and a switch to turn the cross-encoder off. |
| `WORKSPACES_ENABLED`, `WORKSPACE_TTL_MINUTES`, `MAX_WORKSPACES`, `MAX_UPLOAD_MB`, `MAX_FILES_PER_WORKSPACE`, `MAX_PDF_PAGES`, `MAX_CHARS_PER_DOCUMENT`, `MAX_PASSAGES_PER_WORKSPACE` | Upload and workspace limits. |
| `TORCH_INDEX_URL`, `TORCH_CUDA_INDEX_URL` | PyTorch wheel indexes used by the Docker builds. |

### Troubleshooting

| Problem | Fix |
| --- | --- |
| The page loads but shows an offline message or no results | The backend is not running or has not finished starting. Check http://127.0.0.1:8000/health. |
| `/health` reports fewer methods or a different document count | A corpus or index path is wrong. Make sure steps 3a to 3c finished and the paths in `.env` (if used) match the files in `data/`. |
| Browser CORS error on a custom port | Add your frontend origin to `API_CORS_ORIGINS`. |
| `Refusing to overwrite an existing corpus` | The corpus already exists. Keep it, or delete the file and its `.stats.json` to rebuild. |
| `pip` installs a different `torch` or `requirements.txt` fails | Install PyTorch first (step 2), inside the active virtual environment. |
| Very slow first start or index build | Normal on a CPU. Models are downloaded once and then cached. |
| Docker API container is unhealthy | The `data/` folder is missing or incomplete on the host. Finish step 3, then run `docker compose up --build` again. |

## API Reference

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health`, `/methods`, `/evaluation` | Health/configuration, methods, and committed results. |
| `POST` | `/search` | Search with optional method and `k`. |
| `GET` | `/documents/{id}` | Full arXiv record. |
| `POST` | `/workspaces` | Create a temporary workspace. |
| `GET`, `DELETE` | `/workspace` | Read or delete a workspace. |
| `POST` | `/workspace/documents` | Upload a document. |
| `GET`, `DELETE` | `/workspace/documents/{document_id}` | Read or delete a document. |
| `POST` | `/workspace/search` | Search a workspace. |

## Reproducing the evaluation

Run `python -m scripts.evaluate --dataset all --method all --save-per-query`, then the registered BM25, MPNet, hybrid, rerank, and `scripts.tune_hybrid` runs. Export with `python -m scripts.export_results --hardware-note "RTX 4060 Laptop GPU, single run per configuration; timings vary run to run" --markdown`.

## Testing

Run `python -m pytest tests` (with the virtual environment active); from `frontend/`, run `npm test`, `npm run build`, and `npm run lint`. The verified results are 142 passing backend tests and 98 passing frontend tests.

## Security Notes

Workspaces and indexes are in memory, uploaded originals and extracted text are not saved to disk, and workspaces expire after 60 minutes of inactivity by default. Use the random `X-Workspace-Token` header only; it never appears in URLs. Multipart buffering is cleaned up at request end. Defaults are 20 workspaces, 10 files per workspace, 10 MB per file, 200 PDF pages, 1,000,000 extracted characters, and 3,000 passages. There is no rate limiting yet.

## Limitations

Keyword, dense, fused RRF, and cross-encoder scores are not comparable across methods. The default corpus has 60,000 papers sampled with seed `42`, rather than the full 817,961-row source; benchmarks are independent SciFact/FiQA results. General-purpose embeddings can return topical matches. The API exposes fixed equal-weight MPNet hybrid and MPNet-first-stage reranking, not tuned hybrid. Docker defaults to CPU, timings vary, PostgreSQL is not used, and UI corpus metadata comes from `/health`.

## Future work

- Evaluate score-normalised fusion as an alternative to the implemented weighted RRF.
- Add benchmark datasets such as NFCorpus.
- Add search history backed by a database if persistence becomes necessary.

## Author

Ram Kumar Singh (GitHub: [Ram0kr0singh](https://github.com/Ram0kr0singh)), MCA (AI/ML) capstone project, K.R. Mangalam University.

## Acknowledgments

This project uses the BEIR benchmark collections, Sentence-Transformers, FAISS, and Hugging Face datasets and model hosting. The arXiv demo corpus is built from [`yacud1/arxiv-bge-base-818k`](https://huggingface.co/datasets/yacud1/arxiv-bge-base-818k); the repository documents the dataset card license as CC0-1.0.

## License

MIT. See [LICENSE](LICENSE).