# DOT — Offline AI Research Assistant

> Upload any document. Ask anything. Get answers with page citations, figures, formulas, and a generated test paper — all running locally on your machine.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-REST%20API-lightgrey?style=flat-square&logo=flask)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-orange?style=flat-square)
![Render](https://img.shields.io/badge/Deployed-Render-46E3B7?style=flat-square)

---

## What is DOT?

DOT is a dual-mode AI research assistant built for students. It lets you have a natural conversation with any document you upload — getting precise answers, exact page citations, actual figures extracted from the PDF, and auto-generated practice tests.

**Two versions:**
- **Laptop** — fully offline, nothing leaves your machine, powered by Ollama
- **Mobile** — connects to a Flask server hosted on Render, same experience from your phone

---

## Features

| Feature | Description |
|---|---|
| Document Q&A | Ask questions in plain English, get answers from your document |
| Page Citations | Every answer cites the exact page it came from — e.g. `[p3]` |
| Figure Extraction | Actual diagrams and images from the PDF displayed in the response |
| Formula Rendering | Mathematical expressions detected and rendered in clean math blocks |
| Test Generator | One click generates MCQ, short answer, true/false, and fill-in-the-blank question papers with answer key |
| Live TTS | Text-to-speech starts within 500ms of the first token, speaks continuously sentence by sentence |
| Persistent Memory | Normal Chat mode remembers things across sessions |
| Persistent Storage | Uploaded documents survive server restarts automatically |

---

## Supported File Types

`PDF` · `DOCX` · `PPTX` · `IPYNB` · `TXT`

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Backend | Flask, REST API, Server-Sent Events (SSE) |
| LLM Runtime | Ollama (local) |
| Embeddings | SentenceTransformers — `all-MiniLM-L6-v2` |
| Vector DB | ChromaDB |
| PDF Parsing | pypdf, pdf2image, Pillow |
| Document Parsing | python-docx, python-pptx |
| Frontend | HTML5, CSS3, JavaScript, Web Speech API |
| Cloud Deployment | Render |

---

## How It Works

```
User uploads document
        ↓
Parse page-by-page → extract text + figures
        ↓
Chunk text (600-word overlapping chunks with page tags)
        ↓
Embed each chunk → store in ChromaDB with page metadata
        ↓
User asks a question
        ↓
Embed question → semantic search → retrieve top-k chunks
        ↓
Build prompt with chunks + page context → send to Ollama
        ↓
Stream response token-by-token via SSE
        ↓
Frontend renders text + figures + TTS simultaneously
```

---

## Getting Started (Laptop Version)

### Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com) installed and running
- Poppler (for pdf2image)

```bash
# Install Poppler
# macOS
brew install poppler

# Ubuntu/Debian
sudo apt install poppler-utils

# Windows — download from https://github.com/oschwartz10612/poppler-windows
```

### Installation

```bash
# Clone the repo
git clone https://github.com/yourusername/DOT.git
cd DOT

# Install dependencies
pip install -r requirements_fast.txt

# Pull the model
ollama pull llama3.2

# Run the server
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

---

## Modes

### Normal Chat
Conversational AI with long-term persistent memory. Remembers facts you tell it across sessions.

### Document Research
Upload documents and query them. Responses include page citations, figures from the document, and formula blocks. Powered by RAG.

### Test Generator
Select question types and count, click generate. Produces a formatted printable question paper with answer key from your uploaded documents.

---

## Project Structure

```
DOT/
├── app.py                  # Flask server — API routes
├── rag_engine.py           # RAG pipeline — parsing, chunking, embedding, retrieval
├── memory_system.py        # Persistent memory for Normal Chat
├── requirements_fast.txt   # Dependencies
├── templates/
│   └── index.html          # Frontend — HTML, CSS, JS
├── dot_data/               # Uploaded documents (gitignored)
├── chroma_db/              # Vector store (gitignored)
└── image_store.json        # Extracted figures cache (gitignored)
```

---

## Mobile Version

The mobile version runs the same Flask backend deployed on [Render](https://render.com). The phone connects to the Render URL — all AI processing happens server-side, the browser just displays the result.

---

## License

MIT

---

*Built by Jayavardhan — Raghu Engineering College*
