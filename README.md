# Context-Aware E-Commerce Shopping Assistant: A Two-Tower + RAG Hybrid Recommendation System

## Overview
This project is an Enterprise-Grade RAG (Retrieval-Augmented Generation) Recommendation System. It serves as a sophisticated backend that combines traditional recommendation algorithms with the power of LLMs. The system not only suggests products based on historical user behavior (Two-Tower Model) but also allows users to interact with an AI assistant that understands their preferences, searches the catalog, and provides personalized, context-aware explanations for its recommendations.

---

## 🏗️ System Architecture

![Logo](/docs/architecture.png)

---

## 🛠️ Tech Stack & Infrastructure

- **Data Engineering:** [Amazon Product Reviews Dataset](https://registry.opendata.aws/amazon-reviews-ml/), **Hopsworks/Feast** (Feature Store), **Apache Kafka** (Real-time Event Streaming).
- **Retrieval Engine:** **PyTorch** (Two-Tower Neural Network), **Milvus/FAISS** (Vector Database), **PostgreSQL** (Relational Metadata & Hybrid Search).
- **RAG Pipeline:** **LangChain/LlamaIndex**, `bge-reranker` (Cross-Encoder), **Llama-3/Mistral 7B** (Generation).
- **Inference & Orchestration:**
  - **Caching:** **Redis** (Semantic Caching for LLM responses).
  - **Guardrails:** **NeMo Guardrails / Llama Guard** (Output verification).
  - **API Framework:** **FastAPI** (Asynchronous).
- **MLOps & Observability:**
  - **Observability:** **LangSmith / Arize Phoenix** (Tracing & Debugging).
  - **Experiment Tracking:** **MLflow** (including A/B test routing).
  - **Testing:** **Pytest** (Unit & Integration tests).
  - **CI/CD:** **GitHub Actions**.
  - **Containerization:** **Docker** & **Docker Compose**.

---

## 📂 Project Structure

```text
├── .github/workflows/  # CI/CD (linting, testing, docker build)
├── data/               # Local data samples
├── src/
│   ├── data_ingestion.py   # Ingesting to Feature Store & SQL
│   ├── kafka_consumer.py   # Real-time user event processing
│   ├── train_two_tower.py  # training with MLflow tracking
│   ├── hybrid_search.py    # Merging BM25 (SQL) + Vector (Milvus)
│   ├── vector_db_utils.py  # Vector indexing
│   ├── rag_pipeline.py     # Reranking and LLM orchestration
│   ├── guardrails.py       # Input/Output validation
│   ├── cache_manager.py    # Redis semantic caching
│   └── app.py              # FastAPI endpoints with A/B routing
├── tests/
├── notebooks/          
├── Dockerfile          
├── docker-compose.yml  # Local services (Milvus, Redis, Kafka, Postgres)
├── requirements.txt    
└── README.md           
```

---

## MLOps & Systems Design

1. **Hybrid Search:** Combines semantic vector similarity with traditional BM25 keyword matching for maximum precision on specific product names/attributes.
2. **Real-Time Feature Updates:** Uses **Kafka** to stream live user interactions directly into the feature store for immediate personalization.
3. **Semantic Caching:** Implements **Redis** to cache LLM responses based on query intent, significantly reducing cost and latency for frequent questions.
4. **Safety & Guardrails:** Integrated guardrail layer ensures the assistant stays on-topic, avoids competitors, and maintains brand safety.
5. **A/B Testing Framework:** Infrastructure to route traffic between different models or RAG prompts to measure impact on business metrics.
6. **Observability:** Comprehensive tracing of the entire RAG chain to identify whether failures occur at the retrieval, reranking, or generation stage.

---

## 🛠️ Setup & Installation

1. **Clone the repo:**
   ```bash
   git clone <repo-url>
   cd rag-recommender
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Launch Infrastructure (Vector DB, Redis, etc.):**
   ```bash
   docker-compose up -d
   ```

---

## 📜 License
MIT
