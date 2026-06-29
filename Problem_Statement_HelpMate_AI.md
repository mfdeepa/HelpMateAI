# HelpMate AI — Intelligent Insurance Policy Search System
## Problem Statement

---

### Background

Insurance policy documents are among the most information-dense, legally precise, and difficult-to-navigate documents that individuals and organisations encounter. A standard group life insurance policy spans 60+ pages of tightly structured legal text, covering eligibility criteria, benefit schedules, coverage termination conditions, claim procedures, premium payment terms, and dependent definitions — each embedded within cross-referenced sections and policy riders.

For a policyholder, HR administrator, or insurance operations team, extracting a specific, accurate answer from such a document requires either substantial domain expertise or hours of manual reading. A single missed clause can lead to incorrect benefit claims, compliance failures, or financial loss.

---

### Problem Definition

**How can a generative AI system accurately and reliably answer natural language questions about a group life insurance policy document — without hallucinating facts, misquoting terms, or missing critical clauses?**

This question encompasses three distinct technical sub-problems:

**1. Document Intelligence Problem**
Raw insurance PDFs are unstructured — they contain a mix of continuous prose, section headers, policy riders, and cross-references. How the document is parsed, cleaned, and divided into searchable units (chunks) has a direct, measurable impact on the quality of every downstream operation. A poor chunking strategy either buries the relevant clause inside a large, noisy chunk or cuts it mid-sentence, making it unretrievable.

**2. Semantic Search Problem**
A user's natural language question ("When does my coverage end?") may share no exact keywords with the relevant policy clause ("A Member's insurance will terminate on the earliest of..."). Traditional keyword search fails here. The system must represent both questions and document chunks as dense semantic vectors and retrieve candidates by meaning, not by lexical overlap.

**3. Grounded Generation Problem**
Large language models, when asked a domain-specific question, will generate fluent-sounding answers even when the answer is uncertain or fabricated. For an insurance context, this is unacceptable — a hallucinated benefit amount or incorrect termination condition could have real legal and financial consequences. The system must constrain the model to generate answers exclusively from retrieved policy text, with mandatory citations.

---

### Scope

The system processes a single source document:
**Principal Life Insurance Company — Group Member Life Insurance Policy (Policy No. GL S655)**
This is a 64-page group insurance policy covering member life insurance, accidental death and dismemberment (AD&D), and dependent life insurance.

---

### Solution Approach: Three-Layer RAG Architecture

The project implements a **Retrieval-Augmented Generation (RAG)** pipeline structured into three layers, each with deliberate design choices validated through experimentation:

#### Layer 1 — Embedding Layer (Document Intelligence)
- **PDF parsing** using `pdfplumber` with page-level content analysis (blank page detection, boilerplate filtering, image flagging)
- **Three chunking strategies compared** quantitatively:
  - Page-based chunking
  - Global fixed-word chunking
  - Page-aware sentence-boundary chunking *(selected)*
- **Two embedding models compared**:
  - OpenAI `text-embedding-3-small` (1536-dim) *(selected)*
  - SentenceTransformers `all-MiniLM-L6-v2` (384-dim, local fallback)
- Embeddings stored in a **ChromaDB persistent vector database** with cosine similarity metric

#### Layer 2 — Search Layer (Semantic Retrieval)
- **Six domain-specific test queries** designed from the policy document
- **Query embedding with caching** (`query_cache.json`) to avoid redundant API calls
- **Top-k semantic retrieval** from ChromaDB
- **Two cross-encoder re-ranking models compared**:
  - `cross-encoder/ms-marco-MiniLM-L-6-v2` *(selected)*
  - `cross-encoder/ms-marco-MiniLM-L-12-v2`

#### Layer 3 — Generation Layer (Grounded Response Synthesis)
- **Baseline prompt** with implicit grounding instructions
- **Enhanced production-grade prompt** with:
  - Explicit role definition and domain scope
  - Six strict grounding rules
  - Mandatory structured output format (Summary / Details / Caveat / Citation)
  - Three domain-specific few-shot examples
  - Explicit handling of partial and unavailable answers
- Answers generated using **GPT-4o-mini** at low temperature (0.1) for determinism

---

### Success Criteria

The system is evaluated against six self-designed queries covering:
- Policy identification and coverage types
- Member eligibility criteria
- Dependent child qualification
- Premium grace period and termination conditions
- Coverage termination events
- Scheduled benefit amounts

A successful system must:
1. Retrieve the correct policy section in the top-3 results for each query
2. Generate an answer that is factually accurate, page-cited, and contains no hallucinated information
3. Clearly state when information is not available in the retrieved context

---

### Why This Problem Matters

Insurance document question-answering is a high-stakes, low-tolerance domain. The HelpMate AI system demonstrates how a carefully engineered RAG pipeline — with rigorous chunking, embedding model selection, semantic retrieval, reranking, and grounded generation — can make complex legal documents accessible to non-expert users while maintaining the accuracy and traceability standards required in regulated industries.

---

*Document: HelpMate AI Project — Deepa Aggarwal*
