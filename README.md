# 📄 RAG System — HMRC Tax Document Q&A

> A fully local Retrieval-Augmented Generation (RAG) system that answers questions about HMRC Self Assessment tax returns, grounded in the official HMRC guidance document with page-level citations.

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

**[Notebook](rag_system.ipynb)**

---

## Table of contents

- [Project overview](#project-overview)
- [Key results](#key-results)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Methodology](#methodology)
- [Example queries](#example-queries)
- [How to run locally](#how-to-run-locally)
- [Limitations and future work](#limitations-and-future-work)
- [Acknowledgements](#acknowledgements)

---

## Project overview

Standard LLMs hallucinate when asked about specific documents they haven't seen — they generate plausible-sounding but incorrect answers. This project implements a RAG (Retrieval-Augmented Generation) system that grounds every answer in the actual HMRC SA150 Self Assessment guidance document, citing the specific pages the answer was drawn from.

The system runs entirely locally — no data leaves the machine. This makes it suitable for sensitive document environments where sending data to external APIs is not permitted, a common constraint in financial services and the public sector.

---

## Key results

| Metric | Value |
|---|---|
| Document | HMRC SA150 Self Assessment Notes 2026 |
| Pages processed | 18 |
| Chunks created | 160 |
| Embedding dimensions | 384 |
| LLM | Mistral 7B (via Ollama, fully local) |
| Embedding model | all-MiniLM-L6-v2 (sentence-transformers) |
| Vector database | ChromaDB |

---

## Architecture

```
User question
     ↓
Embed question (sentence-transformers)
     ↓
Semantic search → ChromaDB vector store
     ↓
Retrieve top-3 relevant chunks + page numbers
     ↓
Build prompt with context
     ↓
Local Mistral 7B (Ollama) generates answer
     ↓
Return answer + page citations
```

---

## Project structure

```
rag-hmrc-qa/
│
├── rag_system.ipynb        # Full pipeline: loading, chunking, embedding, retrieval, generation
├── .gitignore
└── README.md
```

> The HMRC PDF is excluded from the repository. Download it from gov.uk — see instructions below.
> No API keys are stored in the code. Set ANTHROPIC_API_KEY as an environment variable if using the Anthropic API.

---

## Methodology

### 1. Document loading

The HMRC SA150 Self Assessment Notes PDF was loaded using LangChain's PyPDFLoader, which extracts text page by page while preserving metadata including page numbers.

### 2. Chunking

The document was split into 160 chunks of 500 characters each, with a 50-character overlap between adjacent chunks. The overlap prevents important information from being lost at chunk boundaries — without it, sentences spanning two chunks would be partially missing from both.

### 3. Embedding

Each chunk was converted into a 384-dimensional vector using the `all-MiniLM-L6-v2` sentence-transformers model. Similar chunks produce similar vectors — this is the foundation of semantic search.

### 4. Vector storage

All 160 embeddings were stored in ChromaDB, a lightweight local vector database. ChromaDB enables fast nearest-neighbour search across all embeddings.

### 5. Retrieval

When a question is asked, it is embedded using the same model. ChromaDB finds the 3 chunks whose embeddings are closest to the question embedding — these are the most semantically relevant passages from the document.

### 6. Generation

The 3 retrieved chunks are passed to Mistral 7B (running locally via Ollama) as context, along with the user's question. The model is instructed to answer only from the provided context, reducing hallucination risk.

### 7. Citations

Page numbers are extracted from chunk metadata and appended to every answer, allowing users to verify the source directly in the original document.

---

## Example queries

**Q: What is the deadline for submitting a paper tax return?**
> The deadline for receiving a paper tax return is 31 October 2026, or 3 months after the date on your notice to complete a tax return if that's later.
> Sources: Pages 1, 2

**Q: What happens if I miss the tax return deadline?**
> If you miss the tax return deadline, you'll have to pay a £100 penalty — even if you do not owe any tax. Further penalties will be charged if your return is more than 3, 6, and 12 months late.
> Sources: Pages 1, 2

**Q: What is Gift Aid?**
> Gift Aid is a tax relief for gifts of money to charities and Community Amateur Sports Clubs (CASCs).
> Sources: Pages 12, 13

---

## How to run locally

### Prerequisites

- Python 3.10+
- Anaconda recommended
- [Ollama](https://ollama.com/download) installed

### 1. Clone the repo

```bash
git clone https://github.com/emmanuellabinjo/rag-hmrc-qa.git
cd rag-hmrc-qa
```

### 2. Install dependencies

```bash
pip install langchain langchain-community langchain-text-splitters
pip install sentence-transformers chromadb ollama pypdf
```

### 3. Download the HMRC document

Download the SA150 Self Assessment Notes from:
```
https://www.gov.uk/government/publications/self-assessment-tax-return-sa150
```
Save it as `SA150-Notes-2026.pdf` in the project folder.

### 4. Pull the Mistral model

```bash
ollama pull mistral
```

### 5. Run the notebook

Open `rag_system.ipynb` and run all cells in order.

---

## Limitations and future work

### Current limitations

- **Single document**: The system only covers the SA150 Notes. A production system would index dozens of HMRC guidance documents.
- **No persistent vector store**: ChromaDB is initialised in memory each run. Adding persistence would avoid re-embedding on every session.
- **Basic chunking**: Fixed-size character chunking can split mid-sentence. Semantic chunking (splitting at paragraph or section boundaries) would improve retrieval quality.
- **No conversation memory**: Each question is answered independently. A conversational interface would allow follow-up questions.

### Planned improvements

- [ ] Add persistent ChromaDB storage so embeddings survive between sessions
- [ ] Expand document corpus to cover multiple HMRC guidance documents
- [ ] Implement semantic chunking based on document structure
- [ ] Add a Streamlit front-end for non-technical users
- [ ] Add conversation memory for multi-turn Q&A
- [ ] Evaluate retrieval quality with a benchmark set of Q&A pairs

---

## Acknowledgements

- [LangChain](https://langchain.com/) for document loading and text splitting utilities
- [sentence-transformers](https://www.sbert.net/) for the embedding model
- [ChromaDB](https://www.trychroma.com/) for the vector database
- [Ollama](https://ollama.com/) for local LLM inference
- [Mistral AI](https://mistral.ai/) for the open-source Mistral 7B model
- HMRC for publishing guidance documents under the Open Government Licence

---

## Licence

This project is licensed under the MIT Licence.

---

*Built as part of a data science portfolio. Questions or suggestions? Open an issue or connect on [LinkedIn](https://linkedin.com/in/emmanuel-labinjo).*