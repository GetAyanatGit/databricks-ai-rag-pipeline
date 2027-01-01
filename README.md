# databricks-ai-rag-pipeline

# End-to-End Cloud RAG Pipeline on Databricks

A production-style Retrieval-Augmented Generation (RAG) pipeline built on **Databricks Free Edition (Serverless)** using the **Medallion Architecture** (`Bronze` → `Silver` → `Gold`), **Delta Change Data Feed (CDF)**, **Delta Sync Vector Search**, and **Databricks Foundation Model APIs**.

---

## Architecture Overview

![End-to-End Cloud RAG Pipeline in Databricks](Assets/rag_architecture.png)

---

## Pipeline Stages

| Stage | Layer / Component | What It Does |
| :--- | :--- | :--- |
| **1. Raw Ingestion** | Unity Catalog Volume (`/Volumes/workspace/default/raw_docs/`) | Governed landing zone for raw unstructured `.txt` documents (3 HR, 3 Legal). |
| **2. Bronze Layer** | `workspace.default.bronze_docs` | Loads full raw text into an immutable Delta table with audit metadata (`file_name`, `file_path`, `doc_type`, timestamp). |
| **3. Silver Layer** | `workspace.default.silver_chunks` | Scrubs PII (emails & phone numbers) via regex, splits text into overlapping ~500-character chunks, and generates deterministic `chunk_id`s. |
| **4. Gold Layer** | `workspace.default.gold_chunks` | Deduplicates and merges clean chunks via idempotent `MERGE` with **Change Data Feed (`delta.enableChangeDataFeed = true`)** enabled. |
| **5. Vector Search** | `rag_demo_endpoint` & `gold_chunks_index` | Managed Delta Sync Vector Search index using `databricks-bge-large-en` for automatic embedding generation and incremental CDF syncing. |
| **6. Retrieval** | Semantic Similarity Search | Embeds user queries, applies metadata filtering (e.g., `doc_type = "legal"`), and retrieves the top-K relevant chunks. |

---

## Next Steps / Roadmap

- [ ] **Step 7 — LLM Generation:** Pass retrieved chunks into Databricks Foundation Model API (`databricks-meta-llama-3-1-70b-instruct`) for grounded answers with source file citations.
- [ ] Expose retrieval & generation as a REST API using **FastAPI**.
- [ ] Add automated incremental testing for `index.sync()` after editing a source document.
- [ ] Optional: Layer **LlamaIndex** on top of the FastAPI serving layer for multi-turn chat memory and query routing.
