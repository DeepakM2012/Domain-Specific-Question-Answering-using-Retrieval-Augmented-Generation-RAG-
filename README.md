# Domain-Specific Question Answering using Retrieval-Augmented Generation (RAG)

This project implements a domain-specific Question Answering system using Retrieval-Augmented Generation (RAG).  
The system retrieves relevant information from technical PDF documents and generates grounded answers using a transformer-based language model.

---

## Project Overview

Traditional language models often generate generic or hallucinated responses.  
This project improves factual accuracy by combining:

- Document Retrieval (from PDFs)
- Semantic Embeddings
- Vector Similarity Search (FAISS)
- Instruction-tuned Language Model (FLAN-T5)

The system answers user questions using only relevant content from the provided domain documents.

---

## System Pipeline
PDF Documents
↓
Text Extraction & Cleaning
↓
Semantic Chunking
↓
Sentence-BERT Embeddings
↓
FAISS Vector Index
↓
User Query → Embedding
↓
Top-K Chunk Retrieval
↓
Prompt Construction
↓
FLAN-T5 Answer Generation
↓
RAG vs Baseline Comparison


---

## Technologies Used

- Python
- HuggingFace Transformers
- Sentence-Transformers (MiniLM)
- FAISS Vector Database
- FLAN-T5 Language Model
- PDFPlumber
- ROUGE Score Evaluation

---

## Features

- ✅ PDF-based knowledge base
- ✅ Slide-friendly text preprocessing
- ✅ Semantic chunking strategy
- ✅ Vector search using FAISS
- ✅ Retrieval-Augmented Generation pipeline
- ✅ Baseline vs RAG answer comparison
- ✅ ROUGE evaluation metric
- ✅ Notebook-based implementation

---

## Objectives

- Build a domain-specific QA system
- Reduce hallucination in LLM responses
- Improve answer grounding using retrieval
- Demonstrate effectiveness of RAG vs non-RAG models
- Provide a scalable architecture for document-based AI assistants

---

## Example Output

**Question:**  
What is overfitting in machine learning?

**RAG Answer:**  
Generated using relevant chunks from the document.

**Baseline Answer:**  
Generated directly from the model without document context.

The results demonstrate improved factual grounding when retrieval is used.

---

## Repository Structure
  NLP-RAG-Project
┣ NLP_Project.ipynb
┣ Machine Learning.pdf
┣ README.md
┗ requirements.txt (optional)


---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies

```bas
pip install pdfplumber sentence-transformers faiss-cpu transformers accelerate rouge-score
```
3. Open the notebook and run all cells.

## Evaluation

The system compares:

- Answer generated without retrieval

- Answer generated using RAG

Metrics used:

- ROUGE score

- qualitative comparison

- hallucination reduction

## Future Improvements

- Multi-document knowledge base

- Interactive user interface (Streamlit)

- Highlighting answer source chunks

- Advanced retrieval tuning

- Hybrid search (BM25 + embeddings)

## Authors

Developed as part of an academic NLP project on Retrieval-Augmented Generation.

## License

This project is for educational and research purposes.

---
