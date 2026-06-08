# Semantic PDF Search (Mini Version)

## Overview

This project implements a **Semantic PDF Search Engine** using **Sentence Transformers** and **FAISS**. The system indexes a subset of the *Hands-On Large Language Models* book (pages 25–57) and retrieves the most relevant text chunks based on the semantic meaning of a user query.

Unlike traditional keyword search, semantic search finds information based on context and meaning rather than exact word matches.

---

## Objective

Build a mini retrieval system that demonstrates the core concepts behind modern Retrieval-Augmented Generation (RAG) systems.

### Pipeline

```text
PDF Pages (25–57)
        ↓
Text Extraction
        ↓
Sentence Tokenization
        ↓
Chunking with Overlap
        ↓
Embeddings
        ↓
FAISS Vector Index
        ↓
Semantic Search
        ↓
Top Relevant Chunks
```

---

## Technologies Used

- Python
- Sentence Transformers
- FAISS
- PyPDF
- NLTK
- NumPy

---

## Concepts Covered

- Semantic Search
- Vector Embeddings
- Sentence Transformers
- Cosine Similarity
- FAISS Vector Indexing
- Document Chunking
- Information Retrieval
- Foundations of RAG

---

## Dataset

The project uses pages **25–57** from the book:

**Hands-On Large Language Models**

The smaller subset was chosen to:

- Reduce embedding generation time
- Simplify debugging
- Validate retrieval quality before scaling to the full 430-page book

---

## Project Workflow

### 1. PDF Text Extraction

The PDF is loaded using PyPDF and text is extracted from selected pages.

```python
reader = PdfReader(pdf_path)
```

---

### 2. Sentence Tokenization

The extracted text is split into individual sentences using NLTK.

```python
sentences = sent_tokenize(text)
```

This helps create more meaningful chunks.

---

### 3. Chunking

The text is divided into overlapping chunks.

```python
chunk_size = 800
overlap = 200
```

Example:

```text
Chunk 1
-------------------
Introduction to transformers...
Attention mechanism...
Self-attention...

Chunk 2
-------------------
Self-attention...
Multi-head attention...
Encoder architecture...
```

The overlap preserves context between neighboring chunks.

---

### 4. Embedding Generation

Each chunk is converted into a dense vector representation using:

```python
SentenceTransformer(
    "all-MiniLM-L6-v2"
)
```

Output shape:

```text
(number_of_chunks, 384)
```

Each chunk is represented as a point in a 384-dimensional vector space.

---

### 5. Vector Normalization

Embeddings are normalized before indexing.

```python
faiss.normalize_L2(embeddings)
```

This allows Inner Product similarity to behave like Cosine Similarity.

---

### 6. FAISS Index Creation

The embeddings are stored in a FAISS index.

```python
index = faiss.IndexFlatIP(
    dimension
)
```

```python
index.add(embeddings)
```

FAISS enables efficient nearest-neighbor search in vector space.

---

### 7. Semantic Search

When a query is entered:

```text
What is self-attention?
```

the system:

1. Converts the query into an embedding
2. Searches the FAISS index
3. Retrieves the most similar chunks

```python
scores, indices = index.search(
    query_embedding,
    k=5
)
```

---

## Example Query

### User Query

```text
What is self-attention?
```

### Retrieved Chunk

```text
Self-attention can attend to different positions
within a single sequence.

Instead of processing one token at a time,
it can be used to look at the entire sequence
in one go.
```

### Similarity Score

```text
0.57
```

This demonstrates that the retriever understands semantic meaning rather than relying solely on keyword matching.

---

## Results

Example retrieval quality for:

```text
What is self-attention?
```

| Rank | Similarity Score | Relevance |
|--------|--------|--------|
| 1 | 0.57 | Highly Relevant |
| 2 | 0.52 | Highly Relevant |
| 3 | 0.44 | Relevant |
| 4 | 0.44 | Moderately Relevant |
| 5 | 0.42 | Moderately Relevant |

The top results consistently retrieved chunks discussing self-attention, attention mechanisms, and transformers.

---

## Key Learnings

This project helped understand:

- How embeddings represent text as vectors
- How semantic similarity works
- Why vector databases are needed
- How FAISS performs nearest-neighbor search
- The retrieval component of RAG systems
- Foundations of modern AI search engines

---

## Future Improvements

### Full Book Indexing

Scale from:

```text
Pages 25–57
```

to:

```text
Entire 430-page book
```

---

### Better Chunking

Replace manual chunking with:

- Recursive Character Text Splitter
- Semantic Chunking

---

### Metadata Storage

Store:

- Page numbers
- Chapter names
- Section titles

along with each chunk.

---

### RAG Integration

Extend the pipeline:

```text
User Query
      ↓
Embedding
      ↓
FAISS Search
      ↓
Top Chunks
      ↓
LLM
      ↓
Generated Answer
```

This transforms the project into a complete Retrieval-Augmented Generation (RAG) system.

---

## Conclusion

This project demonstrates the complete retrieval pipeline behind modern AI applications. By combining Sentence Transformers and FAISS, the system retrieves document content based on meaning rather than exact keyword matches.

It serves as a practical introduction to semantic search, vector databases, and the retrieval layer of RAG-based AI systems.