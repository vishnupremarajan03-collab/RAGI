# RAGI - Agentic Document Intelligence Platform

**RAGI** (Retrieval-Augmented Generation Interface) is a bleeding-edge, high-performance platform designed for seamless interaction with a wide array of document formats. Powered by the **STCA-RAG** (Semantic + Temporal + Confidence + Agentic) architecture and orchestrated via **LangGraph**, it transforms passive documents into highly precise, queryable APIs.

---

## 🌟 The "Main Event": STCA-RAG Architecture
RAGI relies on a meticulously engineered 12-step **LangGraph Agentic Pipeline**. It goes beyond simple semantic search by employing a multi-agent workflow:
1. **Query Analyzer Agent**: Extracts semantic intent, keywords, and time sensitivity.
2. **Task Planner Agent**: Subdivides complex queries into specific retrieval heuristics.
3. **Semantic Retrieval**: Powered by FastEmbed and MongoDB Atlas Vector Search.
4. **Temporal Reranking (DW-RAG)**: Integrates document age via the rigorous decay formula `S_final = S_sim × exp(-λ × Δt)` to prioritize chronologically relevant data.
5. **Context Builder**: Intelligently limits context windows and dedupes sources.
6. **LLM Generator**: Grounded inference using Llama 3.3 (via Groq API).
7. **Confidence Scorer**: Algorithmically determines confidence via `0.5(CS) + 0.3(EC) + 0.2(AA)`.
8. **Validation Agent**: Post-generation hallucination checks and score penalization.

### System Architecture Flowchart
```mermaid
graph TD
    %% Client Layer
    User((User)) -->|Upload Document / Query| UI[Vite + React Frontend]
    UI -->|REST API Calls| API[FastAPI Backend]

    %% Backend Layer
    subgraph Backend[Backend Infrastructure]
        API --> DocProc[Document Processor]
        API --> Graph[STCA-RAG LangGraph Pipeline]

        %% Document Processing
        subgraph Ingestion[Document Ingestion]
            DocProc -->|Parse via MarkItDown| Text[Raw Markdown]
            Text -->|Chunking| Chunks[Text Chunks]
            Chunks -->|Vectorize via FastEmbed| Embeddings[ONNX Embeddings]
        end
        Embeddings -->|Store| DB[(MongoDB Atlas <br> Vector Search & GridFS)]

        %% Query Pipeline
        subgraph Pipeline[Agentic Query Flow]
            Graph --> QA[1. Query Analyzer Agent]
            QA --> TP[2. Task Planner Agent]
            TP --> SemSearch[3. Semantic Retrieval]
            SemSearch <-->|Query Vectors| DB
            SemSearch --> Temporal[4. Temporal Reranking]
            Temporal --> Context[5. Context Builder]
            Context --> LLM[6. Llama-3.3 Generator <br> via Groq]
            LLM --> CS[7. Confidence Scorer]
            CS --> Val[8. Validation Agent]
        end
        
        Val -->|Final Synthesized Answer| API
    end
    
    API -->|Response + Confidence| UI
```

---

## 🚀 Key Features

- **Agentic Pipeline**: Unparalleled accuracy driven by the STCA-RAG LangGraph orchestration.
- **Contextual API Keys**: Generate per-document REST APIs to integrate the agentic knowledge base into your own third-party apps.
- **Universal Extraction**: Intelligent parsing from PDF, DOCX, XLSX, PPTX, CSV, and HTML using **Microsoft MarkItDown**.
- **Ultra-Light Embeddings**: FastEmbed (ONNX) generates optimized, low-memory vector embeddings.
- **Temporal Vectors**: First-class MongoDB Atlas Vector integration with native chronological ranking.
- **Glassmorphism UI**: A stunning, modern interface built in React/Vite showcasing real-time agentic reasoning and confidence scoring.
- **Flexible Access**: Instant guest modes (currently 5 free queries) alongside permanent premium persistence.
  - *Developer Note:* The free trial limit configuration can be modified in `frontend/src/App.jsx` and `backend/main.py`.

---

## 🛠️ How It Works

### 1. Intelligent Document Processing
Upload any supported document. RAGI utilizes `MarkItDown` for flawless markdown conversion, filters digital noise, calculates dense metadata (timestamps), and vectorizes chunks into MongoDB Atlas limits using `FastEmbed`.

### 2. Multi-Agent Querying
Querying a document invokes the LangGraph. The Query Analyzer and Task Planner collaboratively identify exactly what to fetch. Temporal decaying re-ranks the vector hits, generating an intricately synthesized LLM response validated against hallucination thresholds. 

### 3. Developer Integration
Navigate to your document dashboard, click **"Generate Key"**, and query the LangGraph pipeline externally via a dedicated `/api/v1/query` REST endpoint alongside exact confidence scores.

---

## 💻 Tech Stack

### Backend
- **Framework**: FastAPI (High-performance Python routing)
- **Agent Orchestration**: LangGraph & LangChain ecosystem
- **Embeddings**: FastEmbed (Optimized ONNX Runtime)
- **LLM**: Groq (Llama-3.3-70B-Versatile)
- **Database**: MongoDB (Motor async driver / GridFS / Atlas Vector Search)
- **Document Processing**: Microsoft MarkItDown

### Frontend
- **Framework**: Vite + React
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Styling**: Native CSS tokens leveraging translucent Glassmorphism principles

---

## 📂 Project Structure

```text
├── backend/                  
│   ├── app/
│   │   ├── api/              # Authentication & REST Routes
│   │   ├── core/             # JWT Security 
│   │   ├── db/               # MongoDB GridFS & Vector DB logic
│   │   ├── models/           # Pydantic schemas
│   │   └── services/         # LangGraph Nodes
│   │       ├── stca_graph.py     # Main LangGraph Pipeline
│   │       ├── query_analyzer.py # Intent parsing agent
│   │       ├── task_planner.py   # Multi-step query subdivision 
│   │       ├── rag_service.py    # Temporal DW-RAG logic
│   │       └── llm_service.py    # Generative interfaces
│   ├── main.py               # FastAPI entry point
│   └── requirements.txt
└── frontend/                 
    ├── src/
    │   ├── components/       # Interface modals
    │   ├── pages/            # View specific routing modules
    │   └── App.jsx           # Global state & API consumption
    ├── package.json
    └── vite.config.js
```

---

## ⚙️ Configuration & Local Deployment

### 1. Environment Variables
Create a `.env` file in the `backend/` directory:

```env
GROQ_API_KEY=your_groq_api_key
MONGODB_URL=your_mongodb_atlas_connection_string
SECRET_KEY=your_jwt_secret
```

### 2. Setup Instructions

#### Backend Terminal
```bash
cd backend
python -m venv venv
# On Windows: venv\Scripts\activate | On Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
python main.py
```

#### Frontend Terminal
```bash
cd frontend
npm install
npm run dev
```

---

## 🔗 Developer API Example (Python)

```python
import requests

API_KEY = "YOUR_RAGI_DOCUMENT_KEY"
URL = "http://localhost:8000/api/v1/query"

response = requests.post(
    URL, 
    headers={"X-API-Key": API_KEY},
    params={"query": "Summarize the overarching technical strategy here."}
)

data = response.json()
print(f"Answer: {data['answer']}")
print(f"Agent Confidence: {data['confidence_score']}%")
print(f"Agent Reasoning: {data['reasoning']}")
```

---

## 🛡️ License
Distributed under the MIT License. See `LICENSE` for more information.
