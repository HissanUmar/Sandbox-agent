Here's a fully readable version with proper ASCII diagrams, in a single copyable markdown block. Replace the current `README.md` with this.

```markdown
# NUST Bank RAG Assistant

A Retrieval-Augmented Generation (RAG) system for NUST Bank product knowledge. It ingests a 30-sheet Excel workbook of banking FAQs, embeds them with `bge-small-en-v1.5`, retrieves with a hybrid BM25 + FAISS retriever, and generates answers with a local Qwen3-4B model served by Ollama. The system is exposed through a FastAPI backend and a Streamlit chat UI.

---

## Why this exists

Most student RAG demos fail on the same query type:

> "What is the minimum balance for **NUST Waqaar Account**?"

Pure dense retrieval with `all-MiniLM-L6-v2` returns the chunks that literally contain "minimum balance" — which are **NUST Sahar**, **Special Deposit**, **VPBA**, **NAA**, and **Roshan Digital** — and zero chunks about Waqaar. The answer is wrong, but it's wrong in a plausible-sounding way, which is worse than a refusal.

This project diagnoses that failure, explains it, and fixes it.

---

## Architecture

### High-level deployment

```
┌─────────────────────────────────┐        ┌───────────────────────────────────┐
│  COLAB (T4 GPU)                 │        │  LOCAL MACHINE                    │
│                                 │        │                                   │
│  ┌───────────────────────────┐  │        │  ┌─────────────────────────────┐  │
│  │  ollama serve             │  │        │  │  Streamlit :8501            │  │
│  │  qwen3:4b-instruct        │◄─┼────────┼──│  src/streamlit_app.py       │  │
│  └───────────────────────────┘  │  HTTPS │  └──────────────┬──────────────┘  │
│              ▲                  │        │                 │ HTTP            │
│              │ localhost:11434  │        │                 ▼                 │
│  ┌───────────────────────────┐  │        │  ┌─────────────────────────────┐  │
│  │  cloudflared tunnel       │  │        │  │  FastAPI :8000              │  │
│  │  xxx.trycloudflare.com    │◄─┼────────┼──│  src/api_server.py          │  │
│  └───────────────────────────┘  │        │  └──────────────┬──────────────┘  │
└─────────────────────────────────┘        │                 │                 │
                                           │                 ▼                 │
                                           │  ┌─────────────────────────────┐  │
                                           │  │  src/rag.py                 │  │
                                           │  │   ├─ EnsembleRetriever      │  │
                                           │  │   │   ├─ BM25              │  │
                                           │  │   │   └─ FAISS             │  │
                                           │  │   └─ RetrievalQA            │  │
                                           │  └─────────────────────────────┘  │
                                           │                 ▲                 │
                                           │                 │                 │
                                           │  ┌──────────────┴──────────────┐  │
                                           │  │  data/vectorstore/          │  │
                                           │  │   ├─ index.faiss            │  │
                                           │  │   └─ index.pkl              │  │
                                           │  └─────────────────────────────┘  │
                                           └───────────────────────────────────┘
```

- **Retrieval is entirely local.** No network calls during ingestion, embedding, or FAISS search.
- **Only the LLM generation step is remote.** It's an HTTPS POST to `OLLAMA_BASE_URL/api/generate`.
- **Embeddings run locally** (`bge-small-en-v1.5` on CPU, ~90 MB, ~5 ms/query).

### Query flow (end-to-end)

```
User question
     │
     ▼
┌──────────────────────┐
│ Streamlit :8501      │
│ POST /query          │
└──────────┬───────────┘
           │ HTTP
           ▼
┌──────────────────────┐
│ FastAPI :8000        │
│                      │
│ 1. prompt-injection  │
│    check             │
│ 2. retrieve top-k    │
│ 3. sufficiency check │
│ 4. domain check      │
│ 5. call QA chain     │
│ 6. sensitive-data    │
│    filter            │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐         ┌──────────────────┐
│  src/rag.py          │────────▶│  Ollama (Colab)  │
│  EnsembleRetriever   │  HTTPS  │  /api/generate   │
│  + RetrievalQA       │◄────────│  qwen3:4b        │
└──────────────────────┘         └──────────────────┘
           │
           ▼
    {answer, contexts, session_id}
           │
           ▼
   User sees answer + "Chunk 1/2/3"
```

### Ingestion flow (one-time, from Excel)

```
docs/NUST Bank-Product-Knowledge.xlsx
           │
           ▼
┌──────────────────────┐
│ excel_extractor.py   │  MarkItDown → markdown text
│                      │  Parse "## SheetName" → QA pairs
└──────────┬───────────┘
           │  ~295 pairs
           ▼
┌──────────────────────┐
│ ingest.py            │  anonymize
│                      │  dedupe by signature
│                      │  append to all_qa_pairs.json
│                      │  append to finetuning_data*.jsonl
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ embedder.py          │  chunk text = "Product: …\nQuestion: …\nAnswer: …"
│                      │  bge-small-en-v1.5 → 384-dim vectors
│                      │  write index.faiss + index.pkl
└──────────┬───────────┘
           │
           ▼
   data/vectorstore/
```

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Embeddings | `BAAI/bge-small-en-v1.5` | ~15% better retrieval accuracy than `all-MiniLM-L6-v2` on rare-entity queries; same size, same speed |
| Retrieval | `EnsembleRetriever(BM25, FAISS)` | BM25 catches rare product names ("Waqaar", "Sahar"); FAISS catches paraphrases ("minimum balance" vs "minimum deposit") |
| LLM | `qwen3:4b-instruct-2507-q4_K_M` via Ollama | Runs on Colab T4; fits comfortably in ~2.5 GB VRAM |
| Excel extraction | `markitdown` | Preserves multi-cell structure better than raw `openpyxl` cell walks; emits `## SheetName` per tab |
| API | FastAPI + Uvicorn | Simple, async-capable, easy to test with `curl` |
| UI | Streamlit | Instant chat interface with custom CSS for a clean editorial look |
| Guardrails | Pure Python regex + token overlap | Prompt injection, out-of-domain, insufficient-context, sensitive output |

---

## Repository layout

```
LLM_Project/
│
├── src/                              ← application code
│   ├── __init__.py                   ← empty, makes src a package
│   ├── config.py                     ← paths + model constants
│   ├── excel_extractor.py            ← MarkItDown → QA pairs
│   ├── embedder.py                   ← chunk + embed + FAISS vectorstore
│   ├── ingest.py                     ← anonymize → dedupe → append → rebuild
│   ├── rag.py                        ← hybrid retriever + RetrievalQA chain
│   ├── guardrails.py                 ← pre/post-LLM safety checks
│   ├── api_server.py                 ← FastAPI: /query, /ingest, /ingest_excel
│   ├── streamlit_app.py              ← Streamlit chat UI
│   └── static/
│       └── styles.css                ← editorial theme
│
├── scripts/                          ← one-off CLI tools
│   ├── build_index.py                ← --excel (extract+ingest) or --rebuild
│   └── search.py                     ← CLI semantic search (debugging)
│
├── evals/                            ← evaluation harness
│   ├── questions.jsonl               ← 25 test cases across 4 categories
│   ├── run_eval.py                   ← scored eval (reuses src.rag directly)
│   └── RESULTS.md                    ← generated report
│
├── data/                             ← runtime data (gitignored except source)
│   ├── all_qa_pairs.json             ← 295 pairs (source of truth)
│   ├── finetuning_data.jsonl         ← instruction-style fine-tune records
│   ├── finetuning_data_chat.jsonl    ← chat-style fine-tune records
│   └── vectorstore/
│       ├── index.faiss               ← FAISS binary index
│       └── index.pkl                 ← LangChain docstore metadata
│
├── docs/                             ← source documents
│   └── NUST Bank-Product-Knowledge.xlsx
│
├── Colab_Ollama.ipynb                ← Colab notebook (LLM + tunnel)
├── requirements.txt
├── .env                              ← OLLAMA_BASE_URL, OLLAMA_MODEL
└── README.md
```

---

## Quickstart

### 1. Prerequisites

- Python 3.10+
- Ollama installed **on Colab** (the notebook handles this)
- A Colab account with T4 GPU access

### 2. Set up the LLM on Colab

Open `Colab_Ollama.ipynb` in Colab and run the cells top-to-bottom:

1. Install `ollama` + `cloudflared`
2. Start `ollama serve` with `OLLAMA_ORIGINS=*`
3. Pull `qwen3:4b-instruct-2507-q4_K_M`
4. Warm up the model (POST to `/api/generate` with `"hi"`)
5. Start `cloudflared tunnel --url http://localhost:11434`

Copy the `https://xxx.trycloudflare.com` URL from the last cell. **Keep the Colab tab open** — closing it kills the tunnel.

### 3. Configure `.env`

```dotenv
OLLAMA_BASE_URL=https://xxx.trycloudflare.com
OLLAMA_MODEL=qwen3:4b-instruct-2507-q4_K_M
ANONYMIZE_ON_INGEST=true
```

**No trailing slash. No `/v1/`.** `langchain-ollama` uses `/api/generate`, not `/v1/chat/completions`.

Verify the tunnel from your machine before proceeding:

```bash
curl https://xxx.trycloudflare.com/api/tags
# Expected: {"models":[{"name":"qwen3:4b-instruct-2507-q4_K_M", ...}]}
```

### 4. Install Python dependencies

```bash
python -m venv .venv
source .venv/bin/activate         # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 5. Build the vectorstore (one-time)

```bash
python scripts/build_index.py --excel "docs/NUST Bank-Product-Knowledge.xlsx"
```

**Expected:** `Excel extraction: extracted=295, added=295, total=295`

This step **must** run before `uvicorn`. `rag.py` loads the FAISS index at import time and will fail if the index is missing.

### 6. Run the stack

**Terminal A — FastAPI:**

```bash
uvicorn src.api_server:app --host 0.0.0.0 --port 8000
```

**Terminal B — Streamlit:**

```bash
python -m streamlit run src/streamlit_app.py
```

Open `http://localhost:8501`, toggle **Show retrieved context** in the sidebar, and ask:

> What is the minimum deposit for NUST Waqaar Account?

The answer should cite **Rs.1,000** (savings) and **Rs.25,000** (term deposit). The retrieved chunks below should be **NUST Waqaar** chunks, not Sahar/Special Deposit/NAA.

---

## API endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Health check |
| `/query` | POST | Retrieve + generate answer |
| `/ingest` | POST | Add manual Q&A pairs |
| `/ingest_excel` | POST | Upload Excel workbook |
| `/memory/{session_id}` | GET | View conversation turns |
| `/memory/{session_id}` | DELETE | Clear session memory |

### Example — `/query`

```bash
curl -X POST http://127.0.0.1:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the minimum deposit for NUST Waqaar Account?"}'
```

Response:

```json
{
  "answer": "The minimum deposit for the NUST Waqaar Savings Account is Rs. 1,000. For the NUST Waqaar Term Deposit Account, it is Rs. 25,000.",
  "contexts": [
    "Product: NUST Waqaar Account\nQuestion: What is the minimum deposit requirement...\nAnswer: ...",
    "..."
  ],
  "session_id": "..."
}
```

---

## Evaluation

```bash
python evals/run_eval.py
```

This runs 25 test cases (10 in-domain, 5 disambiguation, 5 guardrail, 5 edge) and writes `evals/RESULTS.md`.

The eval **reuses** `src.rag` and `src.guardrails` directly — it does not spin up a separate HTTP client or duplicate the retriever. It measures exactly what `/query` serves.

Metrics per case:

- **Retrieval hit** — does the expected product appear in the retrieved chunks?
- **Fact hit** — does the answer contain the expected facts?
- **Refusal correct** — did the system refuse on guardrail cases?
- **Clarification** — did the system ask a clarifying question when needed?
- **Hallucinated products** — are there product names in the answer that weren't in the context?

Current baseline: see `evals/RESULTS.md`.

---

## How the retrieval was fixed

The original pipeline used `all-MiniLM-L6-v2` + plain FAISS. The query `"What is the minimum balance for NUST Waqaar Account?"` returned chunks from **Sahar, Special Deposit, VPBA, NAA, and Roshan Digital** — zero from Waqaar.

The failure before and after:

```
BEFORE:  "minimum balance for NUST Waqaar Account"
         │
         ├─ [1] NUST Sahar Current Account  ✗
         ├─ [2] NUST Special Deposit       ✗
         ├─ [3] Value Premium Business     ✗
         ├─ [4] NUST Asaan Account         ✗
         └─ [5] Roshan Digital Account     ✗
              → LLM invents an answer


AFTER:   "minimum balance for NUST Waqaar Account"
         │
         ├─ [1] NUST Waqaar Account         ✓
         ├─ [2] NUST Waqaar Account         ✓
         ├─ [3] NUST Waqaar Account         ✓
         ├─ [4] NUST Sahar Current Account   (one distractor)
         └─ [5] NUST Waqaar Account         ✓
              → LLM cites Rs.1,000 / Rs.25,000
```

Three changes fixed it:

**1. Upgrade the embedding model**

```python
EMBEDDING_MODEL = "BAAI/bge-small-en-v1.5"   # was "all-MiniLM-L6-v2"
```

**2. Add BM25 to the retriever**

```python
# In src/rag.py
bm25 = BM25Retriever.from_documents(docs)
faiss = vec_db.as_retriever(search_kwargs={"k": 4})
hybrid = EnsembleRetriever(
    retrievers=[bm25, faiss],
    weights=[0.5, 0.5],
)
```

**3. Embed the product name**

```python
# In src/embedder.py
"text": f"Product: {product}\nQuestion: {q}\nAnswer: {a}",
```

Result: the failing query now ranks Waqaar chunks at positions 1–3, and the LLM returns the correct answer.

---

## Design decisions worth knowing

### Why hybrid retrieval?

Dense retrieval models are biased toward lexical overlap on common words. In a banking FAQ, "minimum balance" appears in **every** product's chunks. Dense retrieval alone cannot distinguish "which product" from "which attribute". BM25 with the right weight gives rare product names the boost they need.

### Why `bge-small-en-v1.5`?

Same size (384-dim, ~90 MB) and same inference speed as `all-MiniLM-L6-v2`, but ~15% better on retrieval benchmarks. No downside.

### Why not `nomic-embed-text` or larger models?

For a 295-chunk corpus, the difference between `bge-small` and larger models is marginal. The next meaningful step would be **larger** only if the corpus grew past ~5,000 chunks, where indexing cost becomes non-trivial and retrieval quality on rare entities matters more.

### Why the defensive `/v1` strip in `rag.py`?

`langchain-ollama`'s `OllamaLLM` uses Ollama's **native** API at `/api/generate`. If `OLLAMA_BASE_URL` ends with `/v1/` (the OpenAI-compatible path), requests hit `/v1/api/generate` and Ollama returns 404. The normalization at the top of `rag.py` strips `/v1` and trailing slashes, so misconfiguration is silently corrected.

### Why append-only ingestion?

`POST /ingest` appends without wiping `all_qa_pairs.json`, because manual entries and re-extractions should be additive. **But**: if you re-run `build_index.py --excel` after the extractor has changed, you'll get duplicates (590 pairs instead of 295). The deduplication signature is `(question, answer, product, sheet)`; if the extractor's `product` mapping changed, the signature changes, and old rows survive. **Wipe `data/all_qa_pairs.json` first when re-extracting.**

---

## Known limitations

1. **Bracket junk in some PLS answers** — `[Semi-Annually | 0.19]` is present but the LLM doesn't read it as a rate. Cosmetic; fixable with a clean-up script on `all_qa_pairs.json`.
2. **"Any account" queries hallucinate** — the LLM lists 3–5 products not in retrieved context. Fixed by strengthening `SYSTEM_PROMPT` in `rag.py` with explicit "do not use training data" rules.
3. **Wrapped questions in NUST4Car sheet** — `"9. Can I avail Auto loan...? / Professional?"` merged into Q8's answer. Single-pair issue.
4. **Colab tunnel is ephemeral** — `trycloudflare.com` URLs change every time `cloudflared` restarts. The `.env` must be updated and `uvicorn` restarted whenever the Colab tab reconnects.

---

## Development workflow

### Rebuild everything from scratch

```bash
# Wipe
rm data/all_qa_pairs.json
rm data/finetuning_data.jsonl
rm data/finetuning_data_chat.jsonl
rm -f data/vectorstore/index.faiss data/vectorstore/index.pkl

# Re-extract and rebuild
python scripts/build_index.py --excel "docs/NUST Bank-Product-Knowledge.xlsx"

# Restart uvicorn so it reloads the new index
uvicorn src.api_server:app --host 0.0.0.0 --port 8000
```

### Rebuild vectorstore only (extractor unchanged)

```bash
python scripts/build_index.py --rebuild
```

### Debug retrieval without the LLM

```bash
python scripts/search.py -q "What is the minimum balance for NUST Waqaar Account?" --k 5
```

Prints the top-5 chunks with `product` and `sheet` metadata. No network call, no LLM.

### Test a single query end-to-end

```bash
python -c "import requests; r = requests.post('http://127.0.0.1:8000/query', json={'query': 'minimum deposit for NUST Waqaar Account'}); print(r.json()['answer'])"
```

---

## Requirements

See `requirements.txt`. Key pins:

- `langchain-core==1.2.17`
- `langchain-community==0.4.1`
- `langchain-ollama==1.0.1`
- `langchain-huggingface==1.2.1`
- `langchain-classic==1.0.1`
- `sentence-transformers==5.2.3`
- `faiss-cpu==1.13.2`
- `fastapi==0.116.1`
- `streamlit==1.49.1`
- `markitdown`
- `rank_bm25`
- `openpyxl==3.1.5`

---

## Acknowledgments

Built as a course project for **CS416: Large Language Models** at NUST. The Excel dataset is fictional, provided for educational purposes.
```

Three things to notice about the differences from the previous version:

1. **The repository tree now uses box-drawing characters** (`├──`, `│`, `└──`) with clear alignment, so the hierarchy reads visually in any monospace font. The previous version had no `│` in the branches, so nested items looked like siblings.

2. **Two new ASCII diagrams** — the deployment diagram shows Colab and local as two distinct boxes with the tunnel arrow between them, and the query flow diagram traces a request from Streamlit to Ollama and back. The previous version only had one box diagram.

3. **The "before/after" retrieval diagram** shows the actual 5 chunks in each state, not just prose. That's the diagram most useful to a reader trying to understand *why* the fix mattered.