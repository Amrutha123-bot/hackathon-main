# PolicyWise AI — Intelligent Insurance Policy Assistant

\<p align="center">   \<strong>Turning complex insurance documents into clear, grounded, and traceable answers.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Status-Version%201%20Deployed-success](https://img.shields.io/badge/Status-Version%201%20Deployed-success)" />   \<img src="[https://img.shields.io/badge/AI-RAG-blueviolet](https://img.shields.io/badge/AI-RAG-blueviolet)" />   \<img src="[https://img.shields.io/badge/Python-FastAPI-009688](https://img.shields.io/badge/Python-FastAPI-009688)" />   \<img src="[https://img.shields.io/badge/Frontend-React-61DAFB](https://img.shields.io/badge/Frontend-React-61DAFB)" />   \<img src="[https://img.shields.io/badge/Database-Supabase-3ECF8E](https://img.shields.io/badge/Database-Supabase-3ECF8E)" /> \</p>

---

## About the Project

**PolicyWise AI** is an AI-powered insurance policy assistant designed to make lengthy and complicated insurance documents easier to understand.

Insurance policies often contain extensive terms, conditions, exclusions, coverage details, waiting periods, and claim procedures. Finding a specific piece of information across multiple documents can be time-consuming.

PolicyWise AI addresses this problem using **Retrieval-Augmented Generation (RAG)**.

Users can upload one or multiple insurance documents, select the documents they want to query, and ask questions in natural language. The system retrieves relevant document chunks, supplies them as context to an LLM, and generates answers grounded in the uploaded material.

The application also provides document and page-level citations to help users trace answers back to their original sources.

**Our objective is not just to build another AI chatbot. It is to engineer a reliable, explainable, and progressively optimized document intelligence system.**

## The Journey: From Scratch to an Evolving AI System

This project is being developed incrementally, with each version focused on understanding and solving a specific engineering problem.

### Version 1 — The Working Foundation

\<kbd>COMPLETED · DEPLOYED\</kbd>

The first version focused on building a complete end-to-end RAG application.

**What we built:**

- User authentication using Supabase Auth.
- Multiple document uploads with support for PDF, DOCX, and TXT.
- Private document storage using Supabase Storage.
- Document metadata management in PostgreSQL.
- Document loading and text extraction.
- Text chunking for retrieval.
- Semantic embeddings using Google's Gemini embedding model.
- Vector storage and similarity search using PostgreSQL and pgvector.
- Document-level filtering for multi-document questioning.
- Context construction and LLM-based answer generation.
- Source and page metadata tracking for citations.
- React-based chat interface.
- FastAPI backend and deployed frontend.

**Version 1 architecture:**

```text
                  USER
                   |
                   v
             React Frontend
                   |
                   v
                FastAPI
                   |
             Supabase Auth
                   |
                   v
               RAGService
                   |
          +--------+--------+
          |                 |
          v                 v
    RetrievalService   PromptService
          |                 |
          v                 |
      VectorService         |
          |                 |
          v                 |
    EmbeddingService        |
          |                 |
          v                 |
   PostgreSQL + pgvector    |
          |                 |
          +--------+--------+
                   |
                   v
               LLMService
                   |
                   v
                 Gemini
                   |
                   v
           Answer + Citations
                   |
                   v
             React Frontend
```

**The major milestone:** We successfully connected the entire pipeline, from document upload to grounded question answering, and deployed the working application.

### Version 2 — Retrieval Optimization & Production Engineering

\<kbd>PLANNED · IN PROGRESS\</kbd>

Version 2 focuses on moving beyond basic RAG functionality and understanding how to make retrieval systems faster, more accurate, measurable, and scalable.

Rather than introducing technologies just to expand the tech stack, every improvement will be based on an identified problem and evaluated through testing.

**Planned improvements:**

| Area                | Planned enhancement                                        |
| ------------------- | ---------------------------------------------------------- |
| Vector search       | HNSW indexing with pgvector                                |
| Caching             | Redis-based caching                                        |
| Retrieval           | Similarity thresholds and improved context selection       |
| Multi-document RAG  | Better evidence distribution across selected documents     |
| Reranking           | Reordering retrieved chunks by relevance                   |
| Retrieval diversity | MMR and duplicate-context reduction                        |
| Evaluation          | Retrieval and answer quality benchmarks                    |
| Citations           | Improved source attribution and clickable references       |
| Frontend            | Better Markdown and responsive table rendering             |
| Reliability         | Better error handling, logging, and performance monitoring |

**Proposed Version 2 retrieval architecture:**

```text
                 USER QUESTION
                       |
                       v
                 Query Processing
                       |
                       v
                 Embedding Model
                       |
                       v
              PostgreSQL + pgvector
                       |
                       v
                  HNSW Search
                       |
                       v
               Candidate Chunks
                       |
                       v
                   Reranking
                       |
                       v
              Relevant Context
                       |
                       v
                 Prompt Builder
                       |
                       v
                    Gemini
                       |
                       v
              Answer + Citations
                       |
                       v
                  Frontend
```

Redis will be introduced as a complementary caching layer after identifying suitable caching opportunities.

### Version 3 — Toward a Production-Grade AI Platform

\<kbd>FUTURE ROADMAP\</kbd>

Version 3 aims to evolve the application into a more robust and scalable document intelligence platform.

Potential enhancements include:

- Background document ingestion and asynchronous processing.
- Conversation history and contextual follow-up questions.
- Advanced hybrid retrieval combining semantic and keyword search.
- More sophisticated reranking strategies.
- Improved cache invalidation and distributed caching.
- Document lifecycle management.
- Stronger prompt-injection protection.
- Comprehensive automated testing.
- Docker-based deployment.
- CI/CD pipelines.
- Monitoring, tracing, and performance analytics.
- Better scalability and infrastructure management.

These are future engineering goals, not features currently claimed as implemented.

---

## How It Works

The core RAG pipeline follows these stages:

**1. Document Upload**

Users authenticate and upload one or multiple supported documents.

**2. Document Processing**

Uploaded files are stored securely, downloaded temporarily for processing, and passed through the document loader.

**3. Chunking**

Documents are split into smaller text segments to make retrieval more effective.

**4. Embedding Generation**

The Gemini embedding model converts text chunks into numerical vector representations.

**5. Vector Storage**

Embeddings and associated metadata are stored in PostgreSQL using pgvector.

**6. Similarity Retrieval**

The user's question is embedded and compared against stored document vectors. Only chunks belonging to the selected documents are considered.

**7. Prompt Construction**

Retrieved chunks are assembled into a context containing source information, page numbers, and relevant text.

**8. LLM Generation**

Gemini generates an answer using the retrieved context and grounding instructions.

**9. Citation Generation**

The backend tracks the retrieved document IDs, filenames, and page numbers and returns citation metadata with the answer.

**10. Frontend Rendering**

The React application displays the generated answer and its available citations.

---

## Technology Stack

| Layer               | Technologies                                   |
| ------------------- | ---------------------------------------------- |
| Frontend            | React, JavaScript, CSS                         |
| Backend             | Python, FastAPI                                |
| Authentication      | Supabase Auth                                  |
| Database            | PostgreSQL                                     |
| Vector Search       | pgvector                                       |
| File Storage        | Supabase Storage                               |
| Embeddings          | Google Gemini Embeddings                       |
| LLM                 | Google Gemini                                  |
| Document Processing | LangChain document utilities                   |
| Deployment          | Vercel (frontend), backend deployment platform |

*Redis and HNSW optimization are planned for Version 2 and are not represented as completed features.*

---

## Project Structure

The backend follows a modular, service-oriented architecture.

```text
PolicyWise-AI/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   │
│   └── package.json
│
├── backend/
│   ├── auth/
│   ├── config/
│   ├── schema/
│   ├── services/
│   │   ├── document_loader_service.py
│   │   ├── chunk_service.py
│   │   ├── embedding_service.py
│   │   ├── vector_service.py
│   │   ├── chunk_repository.py
│   │   ├── retrieval_service.py
│   │   ├── prompt_service.py
│   │   ├── llm_service.py
│   │   ├── ingestion_service.py
│   │   ├── rag_service.py
│   │   ├── document_service.py
│   │   ├── storage_service.py
│   │   └── supabase_service.py
│   │
│   ├── app.py
│   └── requirements.txt
│
└── README.md
```

---

## Key Engineering Concepts Explored

This project is also a hands-on learning journey through modern AI engineering.

- **Retrieval-Augmented Generation:** Grounding LLM responses in external knowledge.
- **Semantic Search:** Retrieving information based on meaning rather than exact keyword matching.
- **Vector Embeddings:** Representing text as numerical vectors.
- **Vector Databases:** Storing and searching high-dimensional embeddings.
- **Multi-document Retrieval:** Restricting retrieval to user-selected documents.
- **Context Engineering:** Building relevant prompts from retrieved evidence.
- **Source Attribution:** Connecting generated answers to their supporting document chunks.
- **Backend Architecture:** Separating responsibilities through reusable services.
- **Authentication and Data Isolation:** Managing user-specific resources.

The Version 2 roadmap will extend this learning into approximate nearest-neighbor search, HNSW, Redis caching, reranking, and systematic RAG evaluation.

---

## Running the Project Locally

### Prerequisites

- Python 3.10+
- Node.js and npm
- A Supabase project
- A Google Gemini API key

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd PolicyWise-AI
```

### 2. Backend setup

```bash
cd backend

python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your backend environment variables in a `.env` file:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_KEY=your_service_role_key
GEMINI_API_KEY=your_gemini_api_key
```

Run the backend:

```bash
uvicorn app:app --reload
```

Backend: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 3. Frontend setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local frontend URL displayed by Vite.

**Security note:** Never commit `.env` files, API keys, or Supabase service-role credentials to GitHub. Configure production environment variables in the deployment platform.

*Note: Local setup instructions and environment variable names should be checked against the current repository configuration before use.*

---

## What Makes This Project Different?

The goal is to go beyond building a basic chatbot.

We are approaching the project as an evolving AI engineering system:

- Build the complete application before optimizing it.
- Understand the underlying algorithms instead of blindly using libraries.
- Identify performance bottlenecks before introducing optimization tools.
- Benchmark changes rather than assuming they improve the system.
- Track where generated information originates.
- Design each version around real engineering problems.

**The focus is on understanding not just how to build an AI application, but how to make one reliable and efficient.**

---

## Future Vision

Our long-term vision is to create an intelligent document assistant that can:

- Understand multiple complex documents.
- Retrieve accurate information across different sources.
- Produce grounded answers with traceable citations.
- Handle large document collections efficiently.
- Minimize unnecessary LLM calls and response latency.
- Provide a reliable and intuitive user experience.
- Scale toward real-world document intelligence applications.

---

## Acknowledgements

This project is being developed through continuous experimentation, implementation, debugging, and learning.

Every version represents a new stage of engineering growth — from building a functional RAG application to understanding the systems and algorithms required to optimize it.

**Built with curiosity. Improved through engineering. Evolving with every version.**

---

\<p align="center">
&#x20; \<strong>PolicyWise AI\</strong>\<br/>
&#x20; Making complex policy documents easier to understand.
\</p>
