# Production PDF RAG Chatbot

A modular, production-structured Retrieval-Augmented Generation (RAG) service built with **FastAPI**, **ChromaDB**, **BM25 + RRF hybrid search**, **Cross-Encoder reranking**, **DeBERTa-v3 windowed NLI faithfulness verification**, **document-level ACLs**, and **atomic SHA-256 PDF syncing**.

Works out of the box with **local Ollama** (`llama3.1:8b`) or **OpenAI** (`gpt-4o-mini`) via the same OpenAI SDK.

## Architecture Overview

1. **Offline Ingestion (`app/ingestion/`)**:
   - Layout-aware Markdown extraction via `pymupdf4llm` (preserves tables & headings), repeated header/footer stripping, page validation, and optional Tesseract OCR fallback.
   - **Layout-preserving chunking**: lines are kept whole, each chunk is prefixed with the headings it sits under, and a table split across chunks repeats its header row. Chunks do not cross page boundaries.
   - **Atomic SHA-256 sync**: extracts -> validates -> embeds -> upserts new versioned chunk IDs -> deletes old chunk IDs only after the new write succeeds. Changing `CHUNK_SIZE` / `CHUNK_OVERLAP` re-indexes every PDF on the next sync.
2. **Pre-Filtered Hybrid Retrieval (`app/retrieval/`)**:
   - Enforces document freshness (`status == "current"`) and document-level ACLs (`owner_id`, `access_role`) on **both** ChromaDB and BM25 *before* RRF and reranking.
   - Merges dense + sparse rankings via Reciprocal Rank Fusion (`1 / (60 + rank)`), then reranks the top 20 candidates with a Cross-Encoder.
3. **Grounded Generation & Verification (`app/generation/`)**:
   - Follow-up query rewriting (using retrieval-cleaned queries without `[REDACTED_*]` placeholders).
   - XML `<pdf_context>` untrusted-data boundaries to resist indirect prompt injection.
   - Windowed DeBERTa-v3 NLI claim verification. Answers shorter than three words ("18 days.") must appear verbatim in the retrieved text instead.
   - Conflict detection: flags a non-current document retrieved next to a current one in the same department, and NLI contradictions between sources.
4. **Security & Governance (`app/security/`, `app/repositories/`)**:
   - JWT authentication, per-user sliding-window rate limiting, prompt-injection screening, PII masking, session-isolated memory (`InMemorySessionStore` or `RedisSessionStore`), and append-only JSONL audit logging.

## Access Rules and Defaults

- **Archived and draft documents are admin-only.** `only_current=false` and `enforce_faithfulness=false` on `/api/v1/chat` are honoured for administrators and ignored (with a warning in the response) for everyone else.
- **PDFs without a catalog entry are indexed as `draft`.** A file dropped into `data/pdfs` stays hidden from non-admins until an admin publishes it with `PATCH /api/v1/documents/{filename}/status`. Set `UNCATALOGED_DOCUMENT_STATUS=current` to publish dropped-in PDFs immediately.
- **Dev auth exists only when `APP_ENV=development`.** That covers the `/api/v1/auth/token` issuer, which signs a token for any identity including admin, and the `X-User-Id` headers, which also need `ALLOW_DEV_HEADER_AUTH=true`.
- **Staging and production refuse to start** unless `JWT_SECRET_KEY` is a unique secret of at least 32 characters. The Docker image sets `APP_ENV=production`.

## Quickstart

```bash
# 1. Create virtual environment & install dependencies
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Configure environment (leave OPENAI_API_KEY blank for local Ollama)
cp .env.example .env

# 3. Seed sample PDFs and index them into ChromaDB
python -m scripts.ingest --seed-samples

# 4. Run the FastAPI server
uvicorn app.main:app --reload --port 8000
```

Open interactive API docs at `http://localhost:8000/docs`.

## Example API Calls

```bash
# 1. Get a local dev JWT token (only available when APP_ENV=development)
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"user_id":"alice","role":"employee","allowed_roles":["employee"]}' \
  | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 2. Ask a question
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question":"How many paid leave days do employees get?","session_id":"s1"}'

# 3. Follow-up question in the same isolated session
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question":"Can unused ones carry over to next year?","session_id":"s1"}'
```

## Testing & Evaluation

```bash
# Fast deterministic unit & API integration tests (no GPU / API key needed)
pytest -v tests/unit tests/integration

# Offline RAG retrieval & abstention benchmark (Recall@K, MRR, NDCG@K, threshold calibration)
python -m tests.evaluation.evaluate_rag
```

## Docker

```bash
docker build -t rag-chatbot:latest .
docker run -p 8000:8000 --env-file .env -v $(pwd)/data:/app/data rag-chatbot:latest
```

The image defaults to `APP_ENV=production`, so it will not start without a real `JWT_SECRET_KEY`. For local use, the `APP_ENV=development` line in your `.env` overrides that.
