# 🤖 RAG Chatbot

A production-ready Retrieval-Augmented Generation (RAG) chatbot built with:

- **LangChain** — orchestration & chains
- **FastAPI** — REST API
- **OpenAI** — GPT-4o-mini (LLM) + text-embedding-3-small (embeddings)
- **FAISS** — local vector store (persisted to disk)

Supports **PDF files**, **Text/Markdown files**, and **Web URLs** as knowledge sources.

---

## 📁 Project Structure

```
rag_chatbot/
├── app/
│   ├── __init__.py
│   ├── config.py          # Settings from .env
│   ├── ingestion.py       # PDF / TXT / URL loaders + chunking
│   ├── vectorstore.py     # FAISS wrapper (add, search, persist)
│   ├── rag_chain.py       # LangChain RAG pipeline
│   └── main.py            # FastAPI app + all routes
├── uploads/               # Uploaded files (auto-created)
├── vectorstore/           # FAISS index (auto-created)
├── run.py                 # Dev server entry point
├── requirements.txt
└── .env.example
```

---

## ⚙️ Setup

### 1. Clone / copy the project

```bash
cd rag_chatbot
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment

```bash
cp .env.example .env
# Open .env and set your OPENAI_API_KEY
```

### 5. Run the server

```bash
python run.py
# OR
uvicorn app.main:app --reload --port 8000
```

Server starts at **http://localhost:8000**
Swagger UI at **http://localhost:8000/docs**

---

## 🚀 API Usage

### ➕ Ingest a PDF or Text file

```bash
curl -X POST http://localhost:8000/ingest/file \
  -F "file=@/path/to/your/document.pdf"
```

### 🌐 Ingest a Web URL

```bash
curl -X POST http://localhost:8000/ingest/url \
  -H "Content-Type: application/json" \
  -d '{"url": "https://en.wikipedia.org/wiki/Retrieval-augmented_generation"}'
```

### 💬 Chat (single question)

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What is RAG?"}'
```

### 💬 Chat (with history for multi-turn)

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{
    "question": "Can you elaborate on that?",
    "history": [
      {"role": "user", "content": "What is RAG?"},
      {"role": "assistant", "content": "RAG stands for Retrieval-Augmented Generation..."}
    ]
  }'
```

### 📊 Check vector store status

```bash
curl http://localhost:8000/vectorstore/status
```

### 🗑️ Clear the knowledge base

```bash
curl -X DELETE http://localhost:8000/vectorstore
```

---

## 🔧 Configuration (via .env)

| Variable | Default | Description |
|---|---|---|
| `OPENAI_API_KEY` | *(required)* | Your OpenAI API key |
| `OPENAI_LLM_MODEL` | `gpt-4o-mini` | LLM model to use |
| `OPENAI_EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model |
| `CHUNK_SIZE` | `1000` | Characters per chunk |
| `CHUNK_OVERLAP` | `200` | Overlap between chunks |
| `RETRIEVER_K` | `4` | Top-K chunks to retrieve |

---

## 🧠 How It Works

```
User Question
     │
     ▼
[Condense with history] ──► Standalone Question
     │
     ▼
[FAISS similarity search] ──► Top-K relevant chunks
     │
     ▼
[Build prompt: system + context + history + question]
     │
     ▼
[GPT-4o-mini] ──► Answer + Sources
```

1. **Ingestion**: Documents are loaded, split into chunks, embedded via OpenAI, and stored in FAISS (persisted to disk).
2. **Retrieval**: The user's question (condensed if it's a follow-up) is embedded and used to find the most relevant chunks via cosine similarity.
3. **Generation**: The retrieved context is injected into the prompt, and GPT-4o-mini generates a grounded answer.

---

## 📦 Extending the Project

- **Add ChromaDB**: Replace FAISS in `vectorstore.py` with `Chroma` for richer metadata filtering.
- **Add streaming**: Use `chain.astream()` with FastAPI `StreamingResponse`.
- **Add a frontend**: Build a React/Vue chat UI that calls `/ingest/*` and `/chat`.
- **Add auth**: Use FastAPI's `Depends` with an API key header.
