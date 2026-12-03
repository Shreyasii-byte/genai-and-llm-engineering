# Project 02: Embeddings & Semantic Search

A practical implementation of text embeddings and semantic search using Sentence Transformers. This project explores how machines represent textual information as numerical vectors and retrieve relevant documents based on semantic similarity rather than exact keyword matching.

## Project Overview

Traditional keyword-based search relies on matching words. Semantic search goes further by understanding the contextual meaning of a query and comparing it with the meaning of stored documents.

This project implements a semantic search engine using pre-trained sentence embeddings and cosine similarity.

## Objectives

- Understand text embeddings and vector representations.
- Generate sentence embeddings using Sentence Transformers.
- Explore 384-dimensional vector representations.
- Calculate cosine similarity between text embeddings.
- Build a semantic search and document-ranking function.
- Compare keyword-based search with semantic search.
- Implement interactive search queries.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Pre-trained embedding model |
| NumPy | Numerical operations |
| Pandas | Document management and result tables |
| Scikit-learn | Cosine similarity |
| Google Colab | Development environment |

## Implementation

The notebook covers the following workflow:

1. Library installation and imports.
2. Loading the pre-trained embedding model.
3. Creating a sample business document dataset.
4. Generating document embeddings.
5. Calculating cosine similarity.
6. Building a reusable semantic search function.
7. Ranking documents by relevance.
8. Comparing keyword search and semantic search.
9. Performing interactive searches.
10. Saving embeddings and document data.

## How Semantic Search Works

1. Documents are converted into numerical vectors using an embedding model.
2. A user's search query is converted into an embedding using the same model.
3. Cosine similarity measures the similarity between the query vector and document vectors.
4. Documents are ranked by similarity score.
5. The most relevant documents are returned.

## Project Structure

```text
02-embeddings-and-semantic-search/
├── README.md
├── embeddings_semantic_search.ipynb
├── document_embeddings.npy
└── semantic_search_documents.csv
```

The two output files are generated when the notebook's saving cell is executed.

## How to Run

1. Open `embeddings_semantic_search.ipynb` in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells sequentially.
4. Allow the pre-trained embedding model to download.
5. Execute the semantic search experiments.
6. Enter custom queries in the interactive search cell.

## Key Concepts

| Concept | Description |
|---|---|
| Embeddings | Numerical representations of text |
| Vector Space | Mathematical space in which embeddings are represented |
| Cosine Similarity | Measures similarity between vectors |
| Semantic Search | Retrieves information based on meaning |
| Document Ranking | Orders search results by relevance |

## Results

The project demonstrates how a query can retrieve contextually relevant documents even when the query and document use different words.

It also compares keyword matching with semantic retrieval and demonstrates ranking using cosine similarity scores.

## Limitations

- Uses a small, manually created sample document collection.
- Search quality depends on the embedding model and document content.
- Cosine similarity is a relevance signal, not a guarantee of factual correctness.
- This implementation does not yet include a vector database or a complete RAG pipeline.

## Future Improvements

- Integrate FAISS or ChromaDB for scalable vector retrieval.
- Build a document ingestion pipeline.
- Implement advanced retrieval techniques.
- Connect semantic search to an LLM to create a Retrieval-Augmented Generation (RAG) application.

---

**Next Project:** Building a Retrieval-Augmented Generation (RAG) System.
