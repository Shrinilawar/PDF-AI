# PDF AI – Retrieval-Augmented Chat over Documents

## Overview

PDF AI is a Retrieval-Augmented Generation (RAG) system that enables natural-language interaction with PDF documents. It extracts content from PDFs, builds a vector index, retrieves the most relevant context for a query, and generates grounded answers using a transformer-based model.

This project focuses on correctness, reproducibility, and performance rather than just a demo UI.

---

## Key Capabilities

* End-to-end RAG pipeline (parse → chunk → embed → index → retrieve → generate)
* Semantic search over long documents
* Works with multi-page and noisy PDFs
* Fast similarity search via FAISS
* Simple web interface using Gradio

---

## Architecture

1. **Parsing**: Extract text using PyMuPDF / pdfplumber
2. **Chunking**: Split text with overlap to preserve context
3. **Embedding**: Encode chunks using Sentence Transformers
4. **Indexing**: Store vectors in FAISS for efficient retrieval
5. **Retrieval**: Top-k nearest neighbors for a given query
6. **Generation**: LLM composes the final answer from retrieved context

---

## Tech Stack

* Python
* PyMuPDF, pdfplumber (document parsing)
* sentence-transformers (embeddings)
* FAISS (vector index)
* transformers, accelerate, unsloth (LLM inference)
* gradio (UI)

---

## Project Structure

```
PDF-AI/
│── PDF_AI.ipynb          # Main notebook (pipeline + UI)
│── data/                # Input PDFs
│── artifacts/           # Optional: cached embeddings / index
│── README.md
```

---

## Setup

For Colab:

```bash
pip install pymupdf==1.23.7 pdfplumber==0.10.3 Pillow==10.0.1 \
            transformers==4.40.0 sentence-transformers==2.6.1 \
            faiss-cpu==1.7.4 accelerate==0.29.3 unsloth gradio uvicorn==0.20.0
```

For local (recommended):

```bash
python -m venv venv
source venv/bin/activate   # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

---

## Usage

1. Open `PDF_AI.ipynb` in Colab or Jupyter
2. Run all cells in order
3. Upload a PDF
4. Ask questions about the document

---

## Important Design Choices

* **Chunking with overlap** improves retrieval quality on long passages
* **Vector search (FAISS)** ensures sub-linear retrieval time
* **Separation of retrieval and generation** reduces hallucination risk

---

## Limitations

* Requires internet for first-time model downloads
* Performance depends on hardware (GPU improves latency)
* Very large PDFs can increase indexing time

---

## Possible Improvements

* Multi-document querying with metadata filtering
* Source citations in responses
* Persistent vector store
* Streaming responses
* Deployment (FastAPI + Docker)

---

