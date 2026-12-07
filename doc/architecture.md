# Virtual Research Assistant

## 1. System Overview
The **Virtual Research Assistant** is an evidence-grounded, web-based research workspace built for undergraduate/postgraduate students, scholars, and academic supervisors to ingest, analyze, search, and compare academic literature. 

Unlike general-purpose "chat with your PDF" tools that act as thin wrappers around generative AI, this system centers on a **deterministic NLP, Information Retrieval (IR), and Machine Learning pipeline**. Every core capability—document parsing, selective OCR, section detection, entity extraction, topic classification, extractive summarization, hybrid retrieval, and paper comparison—operates independently without a Large Language Model (LLM). Generative AI is integrated strictly as an optional synthesis layer.

**Core System Capabilities:**
* **Multi-Format Ingestion:** Processes digital PDFs, scanned PDFs, DOCX, and TXT files with page-level parser selection.
* **Research Paper Intelligence:** Extracts bibliographic metadata, structural sections, domain entities (algorithms, datasets, metrics), and classifies papers by research domain.
* **Hybrid Evidence Retrieval:** Combines lexical (BM25) and dense (Sentence-BERT) search via Reciprocal Rank Fusion (RRF) and cross-encoder reranking.
* **Dual-Mode Question Answering:** Supports both **No-LLM Extractive Mode** and **LLM-Assisted RAG Mode**, enforcing page-level citations and explicit "insufficient evidence" refusals.
* **Cross-Paper Synthesis:** Generates metric-aware paper comparisons, editable literature review matrices, thematic clusters, research gap explorations, knowledge graphs, and formatted bibliographies (BibTeX, IEEE, APA).

---

## 2. Architectural Style
The system follows a **Layered Modular Monolith architecture with Asynchronous Background Processing**.

* **Modular Monolith:** All domain logic resides within a single FastAPI codebase organized into strictly decoupled internal service modules (`document`, `research`, `retrieval`, `assistant`, `comparison`). For a small engineering team, this enforces clean separation of concerns without the network, deployment, and distributed-transaction overhead of microservices.
* **Asynchronous Task Execution:** Compute-intensive operations (OCR, embedding generation, classification, and K-Means clustering) are offloaded from the HTTP request/response cycle to Celery workers via a Redis message broker. Web API nodes and worker nodes can be scaled independently.
* **Shared Knowledge Base Pattern:** Each paper is ingested, parsed, and indexed once into a unified PostgreSQL + `pgvector` knowledge base. All downstream modules (chat, comparison, review matrix, gap exploration, knowledge graph) read from this single source of truth.

---

## 3. System Components

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         PRESENTATION LAYER                              │
│  [ Next.js + TypeScript UI ]   [ PDF.js Viewer ]   [ Cytoscape.js ]     │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ REST API (/api/v1/...) + JWT
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     APPLICATION API LAYER (FastAPI)                     │
│  [ Auth & RBAC ]   [ Pydantic Validation ]   [ Rate Limiter & Audit ]   │
└──────────┬──────────────────────────────────────────────────┬───────────┘
           │ Synchronous Queries / Commands                   │ Enqueue Tasks
           ▼                                                  ▼
┌──────────────────────────────────────┐   ┌──────────────────────────────┐
│     SERVICE LAYER (Domain Logic)     │   │    BACKGROUND PROCESSING     │
│ 1. Workspace & Reference Service     │   │  [ Redis Broker & Cache ]    │
│ 2. Document Processing Service       │   │              │               │
│ 3. Paper Intelligence Service        │   │              ▼               │
│ 4. Retrieval & Response Router       │   │  [ Celery Worker Pool ]      │
│ 5. Comparison & Discovery Service    │   │  • Parsing & Selective OCR   │
└──────────┬───────────────────────────┘   │  • NLP / SVM / Embeddings    │
           │                               │  • Clustering & Synthesis    │
           ▼                               └──────────────┬───────────────┘
┌─────────────────────────────────────────────────────────┴───────────────┐
│                         DATA & MODEL LAYER                              │
│  [ PostgreSQL + pgvector ]   [ Private File Storage ]   [ ML / LLM ]    │
│  • Relational Entities       • Original PDFs/DOCX       • spaCy / SVM   │
│  • Structure-Aware Chunks    • Exported Reports         • SBERT / Rerank│
│  • Vector Embeddings & Graph                            • Ollama / API  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Component Responsibilities

| Component / Module | Backend Path | Core Responsibilities |
| :--- | :--- | :--- |
| **Presentation Layer** | `frontend/` | Three-panel research workspace, scope selector, interactive PDF.js page viewer, editable literature review tables, and Cytoscape.js knowledge graphs. |
| **API Gateway Layer** | `app/api/v1/` | Exposes versioned REST endpoints, enforces JWT authentication, validates request/response schemas via Pydantic, and applies rate limiting. |
| **Workspace & Reference Service** | `app/services/workspace/` | Manages user accounts, research projects, collections, tags, notes, reference extraction, DOI/title deduplication, and BibTeX/IEEE/APA exports. |
| **Document Processing Service** | `app/services/document/` | Validates uploaded files; runs page-level character/image heuristics to route digital pages to PyMuPDF/pdfplumber and scanned pages to Tesseract/PaddleOCR; normalizes output into pages, blocks, and offsets. |
| **Paper Intelligence Service** | `app/services/research/` | Detects canonical headings via font/layout rules; extracts metadata and domain entities (algorithms, datasets, metrics) via regex and spaCy NER; classifies research domains using TF-IDF + linear SVM; extracts structured fields with page citations. |
| **Retrieval & Response Router** | `app/services/retrieval/`<br>`app/services/assistant/` | Performs section-aware chunking; executes BM25 lexical search and `pgvector` cosine search; merges results via RRF; reranks via cross-encoder; enforces evidence threshold ($\tau$); routes responses to Extractive (TextRank/Passages) or LLM RAG engines. |
| **Comparison & Discovery Service** | `app/services/comparison/` | Aligns structured fields and section embeddings across papers; triggers comparability warnings when datasets/splits/metrics differ; clusters limitations/future work via K-Means (silhouette-optimized) for research gap exploration. |
| **Background Worker Pool** | `app/tasks/` | Executes asynchronous ingestion, OCR, embedding, and clustering jobs via Celery + Redis with retry mechanisms and pipeline version tracking. |

---

## 5. System Data Flow

### A. Document Ingestion & Indexing Flow (Asynchronous)
1. **Upload & Validation:** User uploads a file via `POST /api/v1/projects/{id}/papers`. FastAPI validates MIME type, file size, and magic bytes, saves the original file to private storage, creates a `processing_job` record, and enqueues a Celery task.
2. **Page-Level Extraction:** Worker evaluates character count ($T_{\text{text}}$) and image area ratio ($T_{\text{img}}$) per page. Digital pages use PyMuPDF/pdfplumber; scanned pages route to Tesseract/PaddleOCR.
3. **Normalization & Structure:** Extracted text is normalized into a unified representation preserving page numbers and character offsets. Layout and font rules detect sections (`Abstract`, `Introduction`, `Methodology`, `Results`, `Conclusion`, `References`).
4. **Intelligence & Chunking:** spaCy NER and regex extract metadata, entities, and structured fields (marking absent fields as `"not stated"`). TF-IDF + SVM assigns the research domain. Text is split into structure-aware chunks along section and paragraph boundaries.
5. **Vector Indexing:** Sentence-BERT encodes chunks into dense vectors stored in PostgreSQL (`pgvector`), and the paper status updates to `analyzed`.

### B. Multi-Document Query & Citation Flow (Synchronous)
1. **Scoped Hybrid Search:** User submits a question restricted to a selected set of papers ($S$). The retrieval engine runs parallel BM25 keyword search and `pgvector` cosine similarity search over chunks belonging to $S$.
2. **Fusion & Reranking:** Top-$N$ candidates from both branches are merged using Reciprocal Rank Fusion (RRF) and rescored by a cross-encoder model.
3. **Evidence Gate ($\tau$):** If the highest cross-encoder score falls below threshold $\tau$, the system immediately returns an `"insufficient evidence"` response.
4. **Response Generation & Grounding:** Depending on the active response mode, the router either formats ranked extractive passages/TextRank summaries or passes strictly delimited chunks to the LLM. A post-processor verifies every cited `chunk_id` against $S$ and maps it to `(paper_id, page_number, section)` for clickable PDF navigation.

---

## 6. Response Modes
The assistant explicitly separates retrieval and extraction from generative synthesis through user-selectable modes:

| Mode | LLM Required? | Mechanism | Output & Guarantees |
| :--- | :--- | :--- | :--- |
Use code with caution.
| 1. Retrieval-Only Mode | No | Hybrid search (BM25 + Dense + RRF) + Cross-Encoder reranking. | Returns ranked verbatim passages from selected papers with relevance scores, paper titles, section names, and clickable page numbers. |
| 2. Extractive Analysis Mode | No | TextRank sentence centrality + rule-based/spaCy structured field extraction. | Generates extractive summaries composed strictly of original document sentences and displays structured comparison tables with "not stated" markers for missing data. |
| 3. LLM-Assisted RAG Mode | Yes (Optional) | Evidence-gated prompt construction over top-$K$ reranked chunks + citation verification. | Synthesizes natural-language answers grounded solely in retrieved chunks, attaches inline clickable source citations, or refuses to answer when evidence is below threshold $\tau$. |
Provenance Rule: Across all modes, explicitly stated facts, repeated cross-paper patterns, and system/LLM-generated hypotheses are visually labeled and stored separately.

7. Technology Stack


Layer	Technologies	Architectural Role
Frontend	Next.js, TypeScript, Tailwind CSS, shadcn/ui	Web workspace UI, state management, and responsive layouts.
Visualization	PDF.js, Cytoscape.js, Recharts	In-browser PDF page jumping, entity-relation knowledge graphs, and analytics.
Backend API	Python 3.11+, FastAPI, Pydantic, SQLAlchemy	High-performance async REST API, schema validation, and ORM.
Database & Search	PostgreSQL, pgvector	ACID relational storage, full-text/BM25 support, vector similarity, and graph edges.
Task Queue	Celery, Redis	Distributed background job execution, retries, and caching.
Parsing & OCR	PyMuPDF (fitz), pdfplumber, python-docx, Tesseract / PaddleOCR	Digital text/table extraction and scanned page optical character recognition.
NLP & ML	spaCy, scikit-learn, PyTorch, Sentence Transformers	Custom NER, TF-IDF + SVM classification, TextRank, embeddings, cross-encoder reranking, and K-Means clustering.
LLM Runtime	Ollama (local quantized models) or Configurable External API	Swappable generative backend for privacy-preserving local deployment or API inference.
DevOps & Testing	Docker, Docker Compose, Pytest, Playwright, GitHub Actions	Containerized single-machine portability, automated unit/E2E testing, and CI.


8. Database Architecture

The persistence layer uses PostgreSQL with the pgvector extension. Storing relational metadata, vector embeddings, and entity-relation graph tables in a single database eliminates cross-database synchronization complexity while maintaining transactional integrity.
text [ USERS ] 1──N [ RESEARCH_PROJECTS ] 1──N [ PAPERS ] │                    │                    ├── 1──N [ DOCUMENT_PAGES ] │                    │                    │              └── 1──N [ DOCUMENT_CHUNKS (vector) ] │                    │                    ├── 1──N [ PAPER_ANALYSES ] │                    │                    ├── 1──N [ PAPER_ENTITIES ] │                    │                    └── 1──N [ REFERENCES / PAPER_CITATIONS ] │                    │ │                    └── 1──N [ CHAT_SESSIONS ] 1──N [ CHAT_MESSAGES ] 1──N [ MESSAGE_SOURCES ] └── 1──N [ RESEARCH_NOTES ] 
Key Schema Entities:
• Workspace & Identity: users, research_projects, research_notes, processing_jobs.
• Document & Provenance Chain: papers (file path, status, domain class) $\rightarrow$ document_pages (page number, extraction method, raw page text) $\rightarrow$ document_chunks (section name, chunk index, text, character offsets, vector embedding). Preserving document_pages guarantees exact page-level citation mapping.
• Structured Intelligence & Graph: paper_analyses (JSON/structured fields with evidence chunk IDs), paper_entities (algorithms, datasets, metrics, relations), references & paper_citations (deduplicated bibliographic records).
• Interaction & Synthesis: chat_sessions, chat_messages (stores response_mode and insufficient_evidence flag), message_sources (links messages to document_chunks), literature_reviews, and comparison_reports.

9. Security and Privacy

Because researchers upload unpublished manuscripts and proprietary drafts, security and data isolation are enforced by design:
1. Authentication & Authorization: Passwords are hashed using Argon2 or bcrypt. Endpoints are protected via JWT/secure-session tokens and Role-Based Access Control (RBAC). Every query filters strictly by user_id and project_id ownership so users cannot access unauthorized documents.
2. Local-First Privacy: The entire stack (including local Sentence-BERT models and quantized LLMs via Ollama) runs inside Docker Compose on local or institutional servers without requiring external cloud APIs.
3. File Upload Hardening: Uploaded files undergo strict extension, MIME-type, and size validation and are stored outside the web root directory.
4. Indirect Prompt Injection Defense: Uploaded documents are treated as untrusted input. Retrieved chunks are wrapped in explicit data delimiters inside LLM prompts with system instructions to ignore directives embedded inside paper text. Post-generation grounding checks verify that all cited chunk IDs exist within the user's active paper scope.
5. Abuse Prevention & Auditing: Rate limiting protects authentication and upload endpoints, while security-relevant actions are recorded in audit logs.

10. Non-Functional Requirements


Quality Attribute	Architectural Enforcement
Performance	File uploads return immediately (202 Accepted); heavy parsing, OCR, and embedding execute asynchronously in Celery workers. Batch encoding is used on CPU/GPU.
Reliability	Celery tasks are idempotent and support manual/automatic retries without corrupting existing database records. Failed jobs surface clear error states in the UI.
Explainability	Every extracted attribute, comparison row, and chat response links to verifiable (paper_id, page_number, section, chunk_id) evidence. Missing fields default to "not stated".
Reproducibility	Every generated analysis, vector index, and LLM response persists the pipeline_version, model_name, and hyperparameters used during execution.
Maintainability	Strict separation between API routers, domain services, ML/NLP algorithms, and SQLAlchemy models, supported by automated Pytest and Playwright test suites.
Scalability & Portability	Stateless FastAPI web workers and Celery background workers can be scaled independently via Docker Compose on a single workstation or server.


