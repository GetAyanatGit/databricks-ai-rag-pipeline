# Databricks AI RAG Pipelines

End-to-end Retrieval-Augmented Generation (RAG) workflows built on **Databricks Free Edition (Serverless)**. The repository includes separate pipelines for plain-text documents and PDFs, using Delta Lake, Unity Catalog, Vector Search, and Databricks Foundation Model APIs.

## Available pipelines

| Pipeline | Input | Notebook |
| :--- | :--- | :--- |
| **Text RAG** | `.txt` documents, with PII scrubbing and overlapping text chunks | [RAG Pipeline with Vector Search](Notebooks/RAG%20Pipeline%20with%20Vector%20Search.ipynb) |
| **PDF RAG** | `.pdf` documents parsed into text, tables, figures, and other structured elements | [PDF RAG Pipeline](Notebooks/PDF%20RAG%20Pipeline.ipynb) |

## Text RAG pipeline

Processes raw text through the Medallion Architecture (`Bronze` → `Silver` → `Gold`), then indexes chunks for semantic retrieval.

![End-to-End Text RAG Pipeline in Databricks](Assets/Flow_diagram.png)

| Stage | Layer / Component | What It Does |
| :--- | :--- | :--- |
| **1. Raw ingestion** | Unity Catalog Volume (`/Volumes/workspace/default/raw_docs/`) | Lands raw `.txt` documents (3 HR, 3 Legal) in a governed location. |
| **2. Bronze** | `workspace.default.bronze_docs` | Loads source text into an immutable Delta table with audit metadata (`file_name`, `file_path`, `doc_type`, timestamp). |
| **3. Silver** | `workspace.default.silver_chunks` | Scrubs email addresses and phone numbers, splits text into overlapping ~500-character chunks, and generates deterministic `chunk_id`s. |
| **4. Gold** | `workspace.default.gold_chunks` | Deduplicates and merges chunks with an idempotent `MERGE`; enables Delta Change Data Feed (CDF). |
| **5. Vector Search** | `rag_demo_endpoint` and `gold_chunks_index` | Creates a Delta Sync index with `databricks-bge-large-en` embeddings and incremental CDF syncing. |
| **6. Retrieval** | Semantic similarity search | Embeds queries, supports metadata filters (for example, `doc_type = "legal"`), and retrieves the top-K chunks. |

## PDF RAG pipeline

Parses PDFs into structured elements, creates context-aware chunks, indexes them, and generates grounded answers with page and section citations.

![PDF Parsing RAG Pipeline in Databricks](Assets/pdf_rag_flow_diagram.png)

| Stage | Layer / Component | What It Does |
| :--- | :--- | :--- |
| **1. Raw ingestion** | Unity Catalog Volume (`/Volumes/workspace/default/raw_pdfs/`) | Reads PDF files and their metadata from the governed volume. |
| **2. PDF parsing** | `ai_parse_document` and `silver_pdf_elements` | Extracts typed elements such as text, tables, and figures, retaining page numbers and parse confidence. |
| **3. Cleaning and chunking** | `gold_pdf_chunks` | Removes page noise, adds section context, keeps tables as standalone chunks, and groups nearby prose and figures. Enables CDF for incremental indexing. |
| **4. Vector Search** | `gold_pdf_chunks_index` | Creates and syncs a Delta Sync index with `databricks-bge-large-en` embeddings. |
| **5. Retrieval and generation** | `ask_pdf()` and a Databricks Model Serving endpoint | Retrieves relevant chunks and generates answers grounded in those sources, with inline page and section citations. |

## Text pipeline roadmap

- [ ] Add LLM generation to the text pipeline using a Databricks Foundation Model API, with source file citations.
- [ ] Expose text retrieval and generation as a REST API using **FastAPI**.
- [ ] Add automated incremental testing for `index.sync()` after editing a source document.
- [ ] Optionally add **LlamaIndex** for multi-turn chat memory and query routing.
