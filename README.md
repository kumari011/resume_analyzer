# AI Resume Analyzer

An intelligent **Retrieval-Augmented Generation (RAG)** application that lets you upload any PDF resume and ask natural language questions about the candidate. Powered entirely by local AI models — no API keys, no cloud services, fully offline after initial setup.

**Built with:** [Endee](endee/) vector database abstraction | Google Flan-T5-Large | Sentence-Transformers

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Features

- **Upload any PDF resume** — handles complex layouts, columns, tables
- **Ask any question** — skills, education, experience, name, contact info, projects, certifications, etc.
- **Section-aware chunking** — automatically detects resume sections (Skills, Education, Experience...) for accurate retrieval
- **Fully local** — all AI models run on your machine, no API keys needed
- **Chat-style UI** — ask multiple questions, see conversation history
- **Drag & drop** — drag a PDF onto the upload area
- **One-click setup** — single script installs everything and starts the app

---

## Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/kumari011/resume_endee.git
cd resume_endee
```

### 2. Run the app (one command)

**Windows** — double-click `run.bat` or from PowerShell:
```powershell
.\run.bat
```

**Linux / macOS:**
```bash
chmod +x run.sh && ./run.sh
```

The browser opens automatically at **http://127.0.0.1:8000**

> **Note:** The first run downloads AI models (~3 GB). This is a one-time download; subsequent runs start instantly.

---

## How It Works

```
┌─────────────┐     ┌──────────────────┐     ┌────────────────────┐
│  Upload PDF │────►│  pdfplumber      │────►│  Clean & Normalize │
│  (Resume)   │     │  (layout-aware)  │     │  (fix spaced text) │
└─────────────┘     └──────────────────┘     └────────┬───────────┘
                                                      │
                                                      ▼
                                             ┌────────────────────┐
                                             │  Section-Aware     │
                                             │  Chunking          │
                                             │  (Skills, Edu...)  │
                                             └────────┬───────────┘
                                                      │
                                                      ▼
┌─────────────┐     ┌──────────────────┐     ┌────────────────────┐
│  User asks  │────►│  Vector Search   │────►│  Top 5 relevant    │
│  a question │     │  (cosine sim)    │     │  chunks retrieved  │
└─────────────┘     └──────────────────┘     └────────┬───────────┘
                                                      │
                                                      ▼
                                             ┌────────────────────┐
                                             │  Flan-T5-Large     │
                                             │  generates answer  │
                                             └────────┬───────────┘
                                                      │
                                                      ▼
                                             ┌────────────────────┐
                                             │  Answer displayed  │
                                             │  in chat UI        │
                                             └────────────────────┘
```

### RAG Pipeline Steps:
1. **PDF Extraction** — `pdfplumber` extracts text preserving layout structure
2. **Text Cleaning** — collapses spaced-out characters (`T E C H` → `TECH`), normalizes whitespace
3. **Section Chunking** — detects 30+ resume heading patterns and splits by section
4. **Embedding** — `sentence-transformers/all-MiniLM-L6-v2` encodes each chunk into a vector
5. **Storage** — `EndeeVectorStore` stores chunks + embeddings for fast similarity search
6. **Retrieval** — user's question is embedded, top-5 most relevant chunks retrieved via cosine similarity
7. **Generation** — `google/flan-t5-large` generates a detailed answer from the retrieved context

---

## Example Questions

| Question | What it answers |
|----------|----------------|
| What are the candidate's skills? | Lists technical and soft skills |
| What is the candidate's name? | Extracts the name from the resume header |
| Education details? | Degrees, institutions, years |
| Work experience? | Companies, roles, duration |
| Contact information? | Email, phone, address, LinkedIn |
| Projects done? | Project names and descriptions |
| What certifications does the candidate have? | Professional certifications |
| Summarize the resume | Brief overview of the candidate |

---

## Project Structure

```
resume_endee/
├── app.py                  # FastAPI server (routes: /, /upload, /ask)
├── resume_reader.py        # PDF extraction + section-aware chunking
├── vector_store.py         # EndeeVectorStore (embed, store, search)
├── qa_model.py             # Flan-T5-Large question answering
├── requirements.txt        # Python dependencies
├── run.bat                 # Windows one-click launcher
├── run.sh                  # Linux/macOS one-click launcher
├── templates/
│   └── index.html          # Chat-style web UI
├── endee/                  # Endee vector database engine (C++)
│   ├── src/                # Core source code
│   ├── docs/               # Documentation
│   ├── tests/              # Test suite
│   └── third_party/        # Dependencies (crow, json, mdbx, etc.)
├── prompt.txt              # Original project requirements
└── summary.txt             # Development history
```

---

## Tech Stack

| Component      | Technology                                    |
|---------------|-----------------------------------------------|
| **Backend**   | FastAPI + Uvicorn                             |
| **PDF Parser**| pdfplumber (layout-aware extraction)          |
| **Embeddings**| sentence-transformers / all-MiniLM-L6-v2      |
| **Vector DB** | EndeeVectorStore (Endee-inspired abstraction) |
| **QA Model**  | google/flan-t5-large (780M params, local)     |
| **Frontend**  | HTML + CSS + vanilla JavaScript               |
| **Endee**     | C++ vector database engine                    |

---

## Requirements

- **Python 3.10+** — [Download here](https://www.python.org/downloads/)
- **~4 GB disk space** — for AI models (downloaded once on first run)
- **~4 GB RAM** — for running the models

All Python packages are installed automatically by the run script.

---

## Manual Setup (if not using run script)

```bash
# Clone
git clone https://github.com/kumari011/resume_endee.git
cd resume_endee

# Install dependencies
python -m pip install -r requirements.txt

# Run
python app.py
```

Then open **http://127.0.0.1:8000** in your browser.

---

## What is Endee?

[Endee](endee/) is a high-performance vector database engine written in C++. It provides:
- HNSW-based approximate nearest neighbor search
- Filtered vector search with category and numeric indexes
- Sparse vector support
- WAL-based durability with MDBX storage
- REST API via Crow HTTP server

In this project, `EndeeVectorStore` is a Python abstraction inspired by Endee's architecture, using `sentence-transformers` for embeddings and cosine similarity for vector search.

---

## License

This project is open source. See [LICENSE](endee/LICENSE) for the Endee component.
