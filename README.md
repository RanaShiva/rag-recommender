# Context-Aware E-Commerce Shopping Assistant: A Two-Tower + RAG Hybrid Recommendation System

## Overview
This project is an Enterprise-Grade RAG (Retrieval-Augmented Generation) Recommendation System. It serves as a sophisticated backend that combines traditional recommendation algorithms with the power of LLMs. The system not only suggests products based on historical user behavior (Two-Tower Model) but also allows users to interact with an AI assistant that understands their preferences, searches the catalog, and provides personalized, context-aware explanations for its recommendations.

---

## 🏗️ System Architecture

![Logo](/docs/architecture.png)

---

## 🛠️ Tech Stack & Infrastructure

- **Data Engineering:** [Amazon Product Reviews Dataset](https://registry.opendata.aws/amazon-reviews-ml/), **Hopsworks/Feast** (Feature Store).
- **Retrieval Engine:** **PyTorch** (Two-Tower Neural Network), **Milvus/FAISS** (Vector Database).
- **RAG Pipeline:** **LangChain/LlamaIndex**, `bge-reranker` (Cross-Encoder), **Llama-3/Mistral 7B** (Generation via API/Local).
- **API Framework:** **FastAPI** (Asynchronous, Pydantic validation).
- **MLOps & DevOps:**
  - **Experiment Tracking:** **MLflow**.
  - **Testing:** **Pytest** (Unit & Integration tests).
  - **CI/CD:** **GitHub Actions** (Linting, Testing, Container build).
  - **Containerization:** **Docker** & **Docker Compose**.
  - **Deployment:** **AWS ECS** or **Google Cloud Run**.

---

## 📂 Project Structure

```text
├── .github/workflows/  # CI/CD (linting, testing, docker build)
├── data/               # Local data samples (ignored in .gitignore)
├── src/
│   ├── data_ingestion.py   # Ingesting from Amazon dataset to Feature Store
│   ├── train_two_tower.py  # PyTorch training with MLflow tracking
│   ├── vector_db_utils.py  # FAISS/Milvus indexing and ANN search
│   ├── rag_pipeline.py     # Reranking and LLM orchestration
│   └── app.py              # FastAPI endpoints and streaming logic
├── tests/
│   ├── unit/           # Data preprocessing & model utility tests
│   └── integration/    # FastAPI endpoint & end-to-end pipeline tests
├── notebooks/          # Exploratory Data Analysis & prototyping (minimal)
├── Dockerfile          # Multi-stage production build
├── docker-compose.yml  # Local services orchestration
├── requirements.txt    # Production dependencies
└── README.md           # System documentation
```

---

## MLOps & Systems Design

1. **Latency-First Design:** Implemented streaming responses for the LLM component to ensure low perceived latency for end-users.
2. **Cold Start Strategy:** Hybrid architecture that falls back to popularity-based heuristics when a user has no historical features in the feature store.
3. **Rigorous Evaluation:**
   - **Recommendation:** Evaluated using **NDCG@10** and **Hit Rate**.
   - **RAG:** Evaluated with **Ragas** for faithfulness, answer relevance, and context precision.
4. **Production Readiness:** Full containerization, environment-variable configuration, and comprehensive CI/CD pipelines with **Black/Ruff** linting.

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
