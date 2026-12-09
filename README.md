<div align="center">

# Enterprise Document Intelligence

### AI-Powered Document Processing, Semantic Search & Intelligent Knowledge Retrieval

*Transforming unstructured documents into searchable, context-aware knowledge.*

<br/>

![Status](https://img.shields.io/badge/status-active-success)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/backend-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/frontend-React-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/language-TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/build-Vite-646CFF?logo=vite&logoColor=white)
![LangChain](https://img.shields.io/badge/orchestration-LangChain-1C3C3C)
![FAISS](https://img.shields.io/badge/vector%20store-FAISS-0467DF)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?logo=google&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[Live Demo](https://ai-document-chat-rag.vercel.app) · [Report a Bug](../../issues) · [Request a Feature](../../issues)

</div>

---

## Table of Contents

1. [Overview](#1-overview)
2. [Key Features](#2-key-features)
3. [System Architecture](#3-system-architecture)
4. [RAG Pipeline](#4-rag-pipeline)
5. [Document Ingestion Flow](#5-document-ingestion-flow)
6. [Question-Answering Lifecycle](#6-question-answering-lifecycle)
7. [Tech Stack](#7-tech-stack)
8. [Project Structure](#8-project-structure)
9. [Getting Started](#9-getting-started)
10. [Configuration](#10-configuration)
11. [API Reference](#11-api-reference)
12. [Usage Examples](#12-usage-examples)
13. [Design Decisions](#13-design-decisions)
14. [Deployment](#14-deployment)
15. [Roadmap](#15-roadmap)
16. [Contributing](#16-contributing)
17. [Security & Privacy](#17-security--privacy)
18. [License](#18-license)
19. [Author](#19-author)

---

## 1. Overview

**Enterprise Document Intelligence** is an AI-powered document intelligence platform built on **Retrieval-Augmented Generation (RAG)**. It lets users upload documents, such as PDFs, and then ask questions in natural language. The system finds the most relevant passages using **semantic search** over **vector embeddings** and uses a **Large Language Model** to produce accurate, grounded answers.

### Problem Statement

- Organizations hold large volumes of unstructured documents: contracts, reports, policies, manuals, and research papers.
- Keyword search misses meaning, and reading long documents is slow.
- Plain LLMs can hallucinate because they do not know your private documents.

### Solution

The platform combines document parsing, chunking, **embeddings**, a **FAISS vector database**, and **Google Gemini** inside a **LangChain** pipeline. Answers are generated only from retrieved document context, which keeps responses relevant and traceable. A **FastAPI** backend serves the pipeline to a **React + TypeScript** frontend.

---

## 2. Key Features

| Capability | Description |
|---|---|
| **Document Upload** | Upload PDF documents and process them automatically. |
| **Chat with Documents** | Ask natural-language questions and get answers grounded in your files. |
| **Semantic Search** | Finds passages by meaning, not just matching keywords. |
| **RAG Pipeline** | Retrieval plus generation reduces hallucinations and improves accuracy. |
| **Vector Search with FAISS** | Fast similarity search over document embeddings. |
| **Model Fallback Handling** | Resilient LLM calls with fallback behavior for Gemini models. |
| **Source-Aware Answers** | Responses are based on retrieved chunks from the uploaded content. |
| **Modern Web UI** | Responsive React + TypeScript interface built with Vite. |
| **REST API** | FastAPI endpoints with automatic OpenAPI documentation. |

---

## 3. System Architecture

### 3.1 High-Level Block Diagram

```mermaid
flowchart LR
    U([👤 User]) --> FE

    subgraph PRES [Presentation Layer]
        FE[React + TypeScript Frontend<br/>Upload · Chat · Answer Viewer]
    end

    subgraph APP [Application Layer]
        API[FastAPI Backend<br/>Routing · Validation · CORS]
        PIPE[RAG Pipeline<br/>LangChain]
    end

    subgraph AI [Intelligence Layer]
        EMB[Embedding Model]
        LLM[(Google Gemini LLM)]
    end

    subgraph DATA [Data Layer]
        VS[(FAISS Vector Store)]
        DOCS[(Uploaded Documents)]
    end

    FE <-->|HTTPS / JSON| API
    API --> PIPE
    PIPE <--> EMB
    PIPE <--> VS
    PIPE <--> LLM
    API --> DOCS
```

### 3.2 Layered View (Text Diagram)

```text
┌──────────────────────────────────────────────────────────────────┐
│                        PRESENTATION LAYER                        │
│    React  ·  TypeScript  ·  Vite  ·  Upload  ·  Chat Interface   │
└───────────────────────────────┬──────────────────────────────────┘
                                │  REST / JSON
┌───────────────────────────────▼──────────────────────────────────┐
│                         APPLICATION LAYER                        │
│     FastAPI  ·  Pydantic Validation  ·  Error Handling  ·  CORS  │
└───────────────────────────────┬──────────────────────────────────┘
                                │
┌───────────────────────────────▼──────────────────────────────────┐
│                          RAG PIPELINE LAYER                      │
│   Loader → Splitter → Embedder → Retriever → Prompt → LLM        │
└───────────────┬──────────────────────────────────┬───────────────┘
                │                                  │
┌───────────────▼──────────────┐   ┌───────────────▼───────────────┐
│        VECTOR STORE          │   │          LLM PROVIDER         │
│        FAISS Index           │   │          Google Gemini        │
└──────────────────────────────┘   └───────────────────────────────┘
```

### 3.3 Component Responsibilities

| Component | Responsibility |
|---|---|
| **Frontend** | File upload, chat UI, and rendering of answers. |
| **FastAPI Backend** | Exposes endpoints, validates input, manages the pipeline. |
| **Document Loader** | Extracts raw text from uploaded files. |
| **Text Splitter** | Breaks text into overlapping, context-preserving chunks. |
| **Embedding Model** | Converts chunks and queries into numerical vectors. |
| **FAISS Vector Store** | Stores vectors and performs fast similarity search. |
| **Gemini LLM** | Generates the final answer from the retrieved context. |

---

## 4. RAG Pipeline

Retrieval-Augmented Generation grounds the model in your own data instead of relying on its memory.

```mermaid
flowchart TD
    A([User Question]) --> B[Embed Question]
    B --> C[Similarity Search in FAISS]
    C --> D[Retrieve Top-K Relevant Chunks]
    D --> E[Build Prompt:<br/>Question + Retrieved Context]
    E --> F[Gemini LLM Generates Answer]
    F --> G{Answer Grounded<br/>in Context?}
    G -->|Insufficient context| H[Respond: Information not found in document]
    G -->|Grounded| I([Final Answer to User])
```

### Pipeline Stages

```text
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   1. Embed   │ → │  2. Search   │ → │ 3. Retrieve  │ → │  4. Prompt   │ → │  5. Generate │
│ ──────────── │   │ ──────────── │   │ ──────────── │   │ ──────────── │   │ ──────────── │
│ Convert the  │   │ Compare with │   │ Select the   │   │ Combine the  │   │ LLM writes a │
│ question to  │   │ stored chunk │   │ most relevant│   │ question and │   │ grounded     │
│ a vector     │   │ vectors      │   │ chunks       │   │ context      │   │ answer       │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

---

## 5. Document Ingestion Flow

```mermaid
flowchart LR
    A([Upload PDF]) --> B[Validate File]
    B --> C[Extract Text]
    C --> D[Clean & Normalize]
    D --> E[Split into Chunks<br/>with Overlap]
    E --> F[Generate Embeddings]
    F --> G[(Store in FAISS Index)]
    G --> H([Ready for Questions])
```

| Stage | Purpose |
|---|---|
| **Validate** | Check file type and size before processing. |
| **Extract** | Read raw text from the document. |
| **Chunk** | Split into overlapping segments so context is not lost at boundaries. |
| **Embed** | Convert each chunk into a dense vector representation. |
| **Index** | Store vectors in FAISS for fast retrieval. |

---

## 6. Question-Answering Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant F as React Frontend
    participant A as FastAPI Backend
    participant R as RAG Pipeline
    participant V as FAISS Index
    participant L as Gemini LLM

    U->>F: Upload document
    F->>A: POST /api/upload
    A->>R: Parse, chunk, embed
    R->>V: Store vectors
    A-->>F: Upload complete

    U->>F: Ask a question
    F->>A: POST /api/chat
    A->>R: Run retrieval chain
    R->>V: Similarity search
    V-->>R: Top-K chunks
    R->>L: Question + context
    L-->>R: Grounded answer
    R-->>A: Answer
    A-->>F: JSON response
    F-->>U: Display answer
```

---

## 7. Tech Stack

| Layer | Technology |
|---|---|
| **Backend Language** | Python |
| **Backend Framework** | FastAPI, Uvicorn |
| **AI Orchestration** | LangChain |
| **LLM Provider** | Google Gemini |
| **Embeddings** | Gemini / sentence embedding model |
| **Vector Database** | FAISS |
| **Frontend** | React, TypeScript, Vite |
| **Validation** | Pydantic |
| **Hosting** | Vercel (frontend), configurable for backend |

---

## 8. Project Structure

```text
enterprise-document-intelligence/
│
├── backend/                  # FastAPI application and RAG pipeline
│   ├── main.py               # App entry point
│   ├── rag/                  # Loading, chunking, embeddings, retrieval
│   ├── routes/               # API route handlers
│   ├── requirements.txt      # Python dependencies
│   └── .env                  # Environment variables (not committed)
│
├── frontend/                 # React + TypeScript + Vite application
│   ├── src/
│   │   ├── components/       # Upload, chat, and message components
│   │   ├── services/         # API client
│   │   └── App.tsx
│   ├── index.html
│   └── package.json
│
├── .gitignore
└── README.md
```

> **Note:** Adjust the names above to match your actual folders and files.

---

## 9. Getting Started

### Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.10 or higher |
| Node.js | 18 or higher |
| npm | 9 or higher |
| Gemini API Key | [Google AI Studio](https://aistudio.google.com/) |

### 9.1 Clone the Repository

```bash
git clone https://github.com/Mymudh/enterprise-document-intelligence.git
cd enterprise-document-intelligence
```

### 9.2 Backend Setup

```bash
cd backend

# Create and activate a virtual environment
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Create a `.env` file in `backend/` (see [Configuration](#10-configuration)), then start the server:

```bash
uvicorn main:app --reload --port 8000
```

API available at `http://localhost:8000` · Interactive docs at `http://localhost:8000/docs`.

### 9.3 Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend available at `http://localhost:5173`.

---

## 10. Configuration

### Backend `.env`

```env
# LLM provider
GOOGLE_API_KEY=your_gemini_api_key_here
MODEL_NAME=gemini-1.5-flash
FALLBACK_MODEL_NAME=gemini-1.5-flash-8b

# RAG settings
CHUNK_SIZE=1000
CHUNK_OVERLAP=200
TOP_K=4

# Server
HOST=0.0.0.0
PORT=8000
ALLOWED_ORIGINS=http://localhost:5173,https://ai-document-chat-rag.vercel.app
```

### Frontend `.env`

```env
VITE_API_BASE_URL=http://localhost:8000
```

| Variable | Description | Required |
|---|---|---|
| `GOOGLE_API_KEY` | Google Gemini API key | Yes |
| `MODEL_NAME` | Primary Gemini model | No |
| `FALLBACK_MODEL_NAME` | Model used if the primary fails | No |
| `CHUNK_SIZE` | Characters per text chunk | No |
| `CHUNK_OVERLAP` | Overlap between chunks | No |
| `TOP_K` | Number of chunks retrieved per question | No |
| `ALLOWED_ORIGINS` | Allowed CORS origins | Yes |
| `VITE_API_BASE_URL` | Backend URL used by the frontend | Yes |

> Never commit `.env` files. They are excluded through `.gitignore`.

---

## 11. API Reference

> Endpoint names are illustrative. Update them to match your routes. Full interactive docs are available at `/docs` (Swagger UI) and `/redoc`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health check |
| `POST` | `/api/upload` | Upload and index a document |
| `POST` | `/api/chat` | Ask a question about the indexed documents |

### Example Request

```http
POST /api/chat
Content-Type: application/json
```

```json
{
  "question": "What are the termination clauses in this contract?"
}
```

### Example Response

```json
{
  "status": "success",
  "answer": "The contract allows termination with 30 days written notice by either party, or immediately in case of material breach.",
  "sources": [
    { "page": 7, "snippet": "Either party may terminate this agreement upon thirty (30) days written notice..." }
  ]
}
```

---

## 12. Usage Examples

| Use Case | Example Question |
|---|---|
| **Contracts** | "What are the payment terms and penalties?" |
| **Policies** | "What is the leave policy for new employees?" |
| **Research Papers** | "Summarize the methodology and key findings." |
| **Technical Manuals** | "How do I reset the device to factory settings?" |
| **Reports** | "List the main risks mentioned in this report." |

---

## 13. Design Decisions

| Decision | Reason |
|---|---|
| **RAG instead of fine-tuning** | No retraining needed; documents can be updated instantly. |
| **FAISS vector store** | Fast, lightweight, and runs locally without extra infrastructure. |
| **Overlapping chunks** | Preserves context across chunk boundaries for better retrieval. |
| **Grounded prompts** | The model is instructed to answer only from retrieved context to limit hallucination. |
| **Model fallback** | Keeps the service responsive if the primary model fails or is rate-limited. |
| **Separate frontend and backend** | Independent scaling and deployment of each tier. |

---

## 14. Deployment

```mermaid
flowchart LR
    DEV[Developer Push] --> GH[(GitHub Repository)]
    GH --> VCL[Vercel<br/>Frontend Hosting]
    GH --> BE[Backend Host<br/>Render / Railway / Cloud Run]
    VCL <-->|REST API| BE
    BE --> GEM[(Google Gemini API)]
    BE --> VS[(FAISS Index)]
```

| Component | Suggested Platform |
|---|---|
| Frontend | Vercel (live deployment configured) |
| Backend | Render, Railway, Google Cloud Run, or any container host |
| Vector Store | Local FAISS index; consider a managed vector DB at scale |

### Optional: Docker

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 15. Roadmap

- [x] PDF upload and processing
- [x] RAG-based document chat
- [x] FAISS semantic search
- [x] React + TypeScript web interface
- [ ] Support for DOCX, TXT, and web page sources
- [ ] Multi-document and workspace management
- [ ] Citations with page-level highlighting
- [ ] Streaming responses
- [ ] Persistent vector storage and managed vector DB support
- [ ] User authentication and per-user document access
- [ ] Evaluation dashboard for retrieval and answer quality

---

## 16. Contributing

Contributions are welcome.

1. **Fork** the repository
2. **Create** a feature branch
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit** your changes
   ```bash
   git commit -m "feat: add your feature"
   ```
4. **Push** to your branch
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open** a Pull Request

Please follow [Conventional Commits](https://www.conventionalcommits.org/) and keep pull requests focused.

---

## 17. Security & Privacy

- API keys are loaded from environment variables and never hard-coded.
- Uploaded documents may contain sensitive data; deploy with access controls and HTTPS in production.
- Document text is sent to the LLM provider as context. Review your provider's data policy before processing confidential files.
- Always verify critical answers against the source document.

To report a vulnerability, open a private security advisory under the **Security** tab of this repository.

---

## 18. License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## 19. Author

**Mymudh**

- GitHub: [@Mymudh](https://github.com/Mymudh)

<div align="center">

If you find this project useful, please consider giving it a ⭐

</div>
