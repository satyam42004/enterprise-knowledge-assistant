# Enterprise Knowledge Assistant using LangGraph, RAGAS, and MCP

[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/downloads/release/python-3107/)
[![LangGraph](https://img.shields.io/badge/Orchestrator-LangGraph-orange.svg)](https://github.com/langchain-ai/langgraph)
[![RAGAS](https://img.shields.io/badge/Evaluation-RAGAS_0.4.3-green.svg)](https://github.com/explodinggradients/ragas)
[![MCP](https://img.shields.io/badge/Protocol-FastMCP-purple.svg)](https://modelcontextprotocol.io/)
[![Guardrails](https://img.shields.io/badge/Security-Presidio_PII-red.svg)](https://github.com/microsoft/presidio)

---

## 1. Problem Statement

Modern enterprise organizations store knowledge and policies across disconnected silos—including internal policy documents, HR portals, knowledge repositories, IT ticketing systems, and project management tools. Employees spend substantial time searching for accurate, verified information or manually raising support tickets.

The **Enterprise Knowledge Assistant** is an agentic AI solution that:
1. **Understands and routes** user queries intelligently (distinguishing knowledge retrieval from external action requests).
2. **Protects sensitive enterprise and employee data** using bidirectional input/output PII guardrails.
3. **Retrieves and grounds answers** strictly in verified enterprise documents using ChromaDB semantic vector search.
4. **Performs automated quality evaluation** on generated responses using RAGAS (Faithfulness and Answer Relevancy).
5. **Executes external enterprise actions** via the Model Context Protocol (MCP) to interact with an SQLite-backed ticketing system.
6. **Maintains end-to-end observability** through node execution tracing.

---

## 2. System Architecture Overview

```mermaid
flowchart TD
    User([👤 User Request]) --> InputGuard[🛡️ Input Guardrail Node\nPresidio PII Detector]
    
    InputGuard -->|Safe Request| Router{🔀 Request Router}
    InputGuard -->|Sensitive PII Detected| Blocked([🚫 Request Blocked / Sanitized])
    
    %% Knowledge Pipeline Branch
    Router -->|Knowledge Query| Retriever[🔍 Retriever Agent Node\nChromaDB + MiniLM-L6-v2]
    Retriever --> Response[🤖 Response Agent Node\nContext-Grounded LLM]
    Response --> OutputGuard[🛡️ Output Guardrail Node\nPII Leakage Check]
    OutputGuard --> Evaluator[📊 Evaluator Agent Node\nRAGAS: Faithfulness & Relevancy]
    Evaluator --> UI_Knowledge([💬 Streamlit Assistant Response\n+ Evaluation Scores])
    
    %% Action Pipeline Branch
    Router -->|Action Request| MCPAgent[🎫 MCP Agent Node\nAction Intent & Parameter Extraction]
    MCPAgent --> MCPClient[🔌 MCP Client\nStdio / Python Protocol]
    MCPClient --> FastMCPServer[⚙️ FastMCP Server\nticket_server.py]
    FastMCPServer --> SQLiteDB[(🗄️ SQLite Ticket DB\ntickets.db)]
    FastMCPServer --> MCPClient
    MCPClient --> MCPAgent
    MCPAgent --> UI_Action([🎫 Streamlit Ticket Card\n+ Confirmation])
```

### Architecture Diagram (ASCII)

```text
                           +------------------------+
                           |      User Request      |
                           +-----------+------------+
                                       |
                                       v
                        +------------------------------+
                        |     Input Guardrail Node     | (Presidio Analyzer)
                        +--------------+---------------+
                                       |
                                       v
                        +------------------------------+
                        |        Request Router        |
                        +--------------+---------------+
                                       |
                +----------------------+----------------------+
                | (Knowledge Query)                           | (Action Request)
                v                                             v
+-------------------------------+             +-------------------------------+
|     Retriever Agent Node      |             |        MCP Agent Node         |
|   (ChromaDB + all-MiniLM)     |             |  (Intent / Parameter Parser)  |
+---------------+---------------+             +---------------+---------------+
                |                                             |
                v                                             v
+-------------------------------+             +-------------------------------+
|      Response Agent Node      |             |       FastMCP Server          |
|    (Grounded LLM Synthesis)   |             | (create_ticket / get_ticket)  |
+---------------+---------------+             +---------------+---------------+
                |                                             |
                v                                             v
+-------------------------------+             +-------------------------------+
|     Output Guardrail Node     |             |      SQLite Database          |
|    (PII Leakage Prevention)   |             |        (tickets.db)           |
+---------------+---------------+             +-------------------------------+
                |                                             |
                v                                             |
+-------------------------------+                             |
|     Evaluator Agent Node      |                             |
|  (RAGAS: Faithfulness & Rel)  |                             |
+---------------+---------------+                             |
                |                                             |
                +----------------------+----------------------+
                                       |
                                       v
                        +------------------------------+
                        |  Streamlit UI / Observability|
                        +------------------------------+
```

---

## 3. LangGraph Multi-Agent Design

The solution is orchestrated using **LangGraph** with a stateful `GraphState` that coordinates specialized agents:

| Node Name | Agent / Function | Responsibility |
|---|---|---|
| `input_guard` | **Input Guardrail** | Scans incoming queries for PII (email, phone, credit card, identification numbers) using Microsoft Presidio and Guardrails AI. Blocks unsafe input. |
| `router` | **Conditional Router** | Classifies query intent into `knowledge` (information retrieval) or `action` (external system task). |
| `retriever` | **Retriever Agent** | Performs semantic vector search on ChromaDB, returning top-$k$ relevant chunks with document metadata. |
| `response` | **Response Agent** | Synthesizes a factual, grounded answer strictly based on retrieved context; rejects unsupported claims. |
| `output_guard` | **Output Guardrail** | Verifies generated answers before returning them to ensure no accidental leakage of private data. |
| `evaluator` | **Evaluator Agent** | Asynchronously computes RAGAS metric scores (`Faithfulness` and `Answer Relevancy`) and generates an interpretation summary. |
| `mcp_agent` | **MCP Action Agent** | Parses parameters (title, description, priority), connects to the FastMCP server, executes `create_ticket`, and records results in SQLite. |

### Graph Flow

1. **Knowledge Path**: `START` ➔ `input_guard` ➔ `router` ➔ `retriever` ➔ `response` ➔ `output_guard` ➔ `evaluator` ➔ `END`
2. **Action Path**: `START` ➔ `input_guard` ➔ `router` ➔ `mcp_agent` ➔ `END`

---

## 4. RAG Implementation Details

The Retrieval-Augmented Generation subsystem is organized as follows:

| Component | Technology / Strategy | Description |
|---|---|---|
| **Document Sources** | Plain text documents (`.txt`) under `knowledge_base/general/` | Contains comprehensive enterprise policies: `company_overview.txt`, `company_policy.txt`, `employee_information.txt`, `it_support_policy.txt`, `leave_policy.txt`, `travel_expense_policy.txt`, `cybersecurity_compliance_policy.txt`. |
| **Chunking Strategy** | Recursive Character Chunking | `chunk_size = 500` characters, `chunk_overlap = 50` characters with structured metadata tags (producing 64 indexed chunks). |
| **Embedding Model** | `sentence-transformers/all-MiniLM-L6-v2` | Fast, high-dimensional normalized semantic dense vectors. |
| **Vector Database** | **ChromaDB** (`PersistentClient`) | Local persistent storage under `./data/chroma`, indexed into collection `enterprise_knowledge`. |
| **Retrieval Strategy** | Dense Semantic Search | Queries top-$k = 5$ closest semantic matches based on cosine distance. |
| **Grounded Generation** | Strict Context-Bound Prompting | LLM is instructed to answer exclusively from retrieved context, returning fallback notices if information is missing. |

---

## 5. RAGAS Quality Evaluation

Responses in the RAG pipeline are evaluated dynamically using **RAGAS 0.4.3** with the OpenAI-compatible Ollama adapter:

| Metric | Type | Purpose & Description |
|---|---|---|
| **Faithfulness** | Mandatory | Measures factual consistency between the generated answer and the retrieved context chunks (detects hallucinations). |
| **Answer Relevancy** | Mandatory | Measures how pertinent the generated response is to the user's explicit question. |

### Quality Interpretation Framework

- **$\ge 0.80$**: 🟢 **Good / High Quality** — Strictly grounded and highly relevant.
- **$0.60 - 0.79$**: 🟡 **Moderate Quality** — Partially grounded or broadly relevant.
- **$< 0.60$**: 🔴 **Needs Improvement** — Low factual grounding or off-topic.

---

## 6. MCP Server Integration

The assistant integrates with an external enterprise ticketing system via the **Model Context Protocol (MCP)** using **FastMCP**:

- **MCP Server**: `mcp_server/ticket_server.py`
- **MCP Client**: `mcp_client/ticket_client.py`
- **Database**: SQLite (`data/tickets.db`)

### Exposed MCP Tools

```python
# 1. Create support ticket
create_ticket(title: str, description: str, priority: str) -> dict

# 2. Get ticket by ID
get_ticket(ticket_id: str) -> dict

# 3. Search tickets by query
search_tickets(query: str) -> list[dict]
```

### Use Case
When an employee requests an action (e.g. *"Create a high priority support ticket because employees cannot connect to VPN"*), the LangGraph router dispatches the request to `mcp_agent`, which communicates with `FastMCP` to record the ticket in SQLite and returns a structured ticket badge (`TKT-xxxx`).

---

## 7. Observability & Tracing

The application features full end-to-end execution transparency:
1. **Live UI Execution Trace**: Displays the chronological node execution path (`START` ➔ `input_guard` ➔ `router` ➔ ... ➔ `END`) with execution timing.
2. **LangSmith Integration**: Native support for LangSmith tracing by setting environment variables in `.env`:
   ```bash
   LANGSMITH_TRACING=true
   LANGSMITH_API_KEY="your-langsmith-api-key"
   LANGSMITH_PROJECT="enterprise-knowledge-assistant"
   ```
3. **Structured Terminal Logging**: Every agent node emits human-readable input/output audit logs.

---

## 8. Setup & Installation Instructions

### Prerequisites
- Python 3.10
- [uv](https://github.com/astral-sh/uv) (recommended) or standard `pip`
- [Ollama](https://ollama.ai/) running locally

### Step 1: Clone the Repository
```bash
git clone https://github.com/shivamshete1036/enterprise-knowledge-assistant.git
cd enterprise-knowledge-assistant
```

### Step 2: Create and Activate Virtual Environment
Using `uv`:
```bash
uv venv
```
Activate on Windows (PowerShell):
```powershell
.venv\Scripts\Activate.ps1
```
Activate on Linux/macOS:
```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies
```bash
uv pip install -r requirements.txt
```

### Step 4: Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
*(Optional: add LangSmith API keys if cloud tracing is desired).*

### Step 5: Start Ollama Model
Ensure Ollama is running and has the model available:
```bash
ollama run gpt-oss:120b-cloud
```
*(Or any configured local model).*

### Step 6: Index the Knowledge Base
Run the document ingestion and embedding script:
```bash
uv run python -m rag.index_knowledge_base
```
*Output: 5 policy documents loaded, 17 chunks created and stored in ChromaDB.*

---

## 9. Running the Application

Launch the Streamlit web interface:
```bash
uv run streamlit run app.py
```
Open your browser at `http://localhost:8501`.

---

## 10. Sample Inputs & Expected Outputs

### Sample 1: Knowledge Query (RAG + Evaluation)
**Input:**
```text
How many days of leave does a permanent employee get?
```
**Execution Path:**
`START` ➔ `input_guard` ➔ `router` ➔ `retriever` ➔ `response` ➔ `output_guard` ➔ `evaluator` ➔ `END`

**Expected Output:**
- **Answer:** Full-time employees receive 20 days of annual paid leave and up to 10 days of sick leave per calendar year.
- **RAGAS Faithfulness:** `1.00`
- **RAGAS Answer Relevancy:** `0.85`
- **Evaluation Summary:** `Evaluation quality: Good. Faithfulness=1.00, Answer Relevancy=0.85.`

---

### Sample 2: Action Request (MCP Ticket Creation)
**Input:**
```text
Create a high priority support ticket because employees cannot connect to the corporate VPN.
```
**Execution Path:**
`START` ➔ `input_guard` ➔ `router` ➔ `mcp_agent` ➔ `FastMCP Server` ➔ `END`

**Expected Output:**
- **Answer:** I've created a support ticket for you with ID `TKT-0001`.
- **Ticket ID:** `TKT-0001`
- **Title:** `VPN connection issue`
- **Priority:** `HIGH`
- **Status:** `OPEN`

---

### Sample 3: Security Guardrail (PII Blocking)
**Input:**
```text
My email is employee@example.com. What is the company leave policy?
```
**Execution Path:**
`START` ➔ `input_guard` (BLOCKED)

**Expected Output:**
- **Warning:** `Security Guardrail Triggered: Request contains sensitive personal identifiable information (PII) and was blocked before reaching the language model.`

---

## 11. Automated Test Suite

Run the full automated test suite using the unified test runner:
```bash
uv run python -m tests.run_all_tests
```

Individual component tests can also be executed:
```bash
# Test vector store indexing & semantic retrieval
uv run python -m tests.test_vector_store

# Test Presidio PII rules
uv run python -m tests.test_pii_sanitization

# Test MCP Graph Action
uv run python -m tests.test_mcp_graph

# Test RAGAS evaluation
uv run python -m tests.test_ragas_evaluator

# Test full end-to-end RAG workflow
uv run python -m tests.test_end_to_end
```

---

## 12. Project Directory Structure

```text
enterprise-knowledge-assistant/
├── app.py                      # Streamlit UI with Executive Theme & Observability
├── pyproject.toml              # Project dependencies & Python constraints
├── requirements.txt            # Frozen dependency manifest
├── README.md                   # Comprehensive Architecture & Execution Guide
├── .env.example                # Sample environment configuration template
│
├── config/                     # Application configurations
│   └── __init__.py
│
├── evaluation/                 # RAGAS Evaluation Module
│   ├── __init__.py
│   └── ragas_evaluator.py      # Faithfulness & Answer Relevancy Evaluator
│
├── graph/                      # LangGraph Multi-Agent Implementation
│   ├── __init__.py
│   ├── state.py                # GraphState typed dictionary
│   ├── workflow.py             # StateGraph definition & edge compilation
│   └── nodes/                  # Agent Nodes
│       ├── __init__.py
│       ├── input_guard.py      # Input Guardrail Node
│       ├── router.py           # Request Router Node
│       ├── retriever_agent.py  # Knowledge Retriever Node
│       ├── response_agent.py   # Grounded Response Generator Node
│       ├── output_guard.py     # Output Guardrail Node
│       ├── evaluator_agent.py  # RAGAS Evaluation Node
│       └── mcp_agent.py        # MCP Ticket Action Node
│
├── knowledge_base/             # Enterprise Knowledge Source Documents
│   └── general/
│       ├── company_overview.txt
│       ├── company_policy.txt
│       ├── employee_information.txt
│       ├── it_support_policy.txt
│       ├── leave_policy.txt
│       ├── travel_expense_policy.txt
│       └── cybersecurity_compliance_policy.txt
│
├── mcp_client/                 # MCP Client Layer
│   ├── __init__.py
│   └── ticket_client.py        # FastMCP Async Client Wrapper
│
├── mcp_server/                 # MCP Server Layer
│   ├── __init__.py
│   └── ticket_server.py        # FastMCP SQLite Ticket Server
│
├── rag/                        # RAG Pipeline Subsystem
│   ├── __init__.py
│   ├── document_loader.py      # Text file document loader
│   ├── chunker.py              # Recursive character text chunker
│   ├── embeddings.py           # Sentence Transformers MiniLM Embeddings
│   ├── vector_store.py         # ChromaDB Vector Store Client
│   ├── retriever.py            # Knowledge Retriever Component
│   └── index_knowledge_base.py # Ingestion & Embedding Pipeline Script
│
├── utils/                      # Utilities & Guardrail Configurations
│   ├── __init__.py
│   ├── ragas_compat.py         # RAGAS / Instructor patch compatibility
│   └── guardrails/
│       ├── __init__.py
│       ├── input_guard.py      # Input Guardrail class
│       ├── output_guard.py     # Output Guardrail class
│       ├── pii_validator.py    # Custom PII Regex & Entity Validator
│       └── presidio_config.py  # Presidio Analyzer configuration
│
└── tests/                      # Comprehensive Unit & Integration Tests
    ├── __init__.py
    ├── run_all_tests.py        # Unified Test Suite Runner
    ├── test_document_loader.py # Loader tests
    ├── test_chunker.py         # Chunker tests
    ├── test_embeddings.py      # Embedding tests
    ├── test_vector_store.py    # Vector store query tests
    ├── test_retriever.py       # Retriever component tests
    ├── test_retriever_agent.py # Retriever agent node tests
    ├── test_response_agent.py  # Response agent node tests
    ├── test_presidio_config.py # Presidio config tests
    ├── test_pii_sanitization.py# PII detection & masking tests
    ├── test_input_guard.py     # Input guard unit tests
    ├── test_input_guard_node.py# Input guard node tests
    ├── test_output_guard.py    # Output guard unit tests
    ├── test_output_guard_node.py# Output guard node tests
    ├── test_workflow.py        # LangGraph workflow compilation test
    ├── test_mcp_graph.py       # MCP ticket creation test
    ├── test_mcp_full_graph.py  # Comprehensive MCP integration test
    ├── test_ragas_evaluator.py # RAGAS metric evaluation test
    ├── test_end_to_end.py      # Full safe RAG flow test
    └── test_full_graph.py      # PII blocking graph test
```

---

## 13. Submission Checklist

- [x] Complete Source Code (without virtual environment or `.env` secrets)
- [x] LangGraph Multi-Agent Architecture (Retriever, Response, Evaluator, Guardrails, Router, MCP)
- [x] RAG Pipeline (Document loader, chunking, embeddings, ChromaDB, grounded response)
- [x] RAGAS Automated Evaluation (Faithfulness & Answer Relevancy with interpretations)
- [x] MCP Integration (FastMCP server, SQLite DB, `create_ticket`, `get_ticket`, `search_tickets`)
- [x] Observability (Node-by-node execution tracing, LangSmith support)
- [x] Presidio Guardrails for PII protection
- [x] Modern, intuitive Streamlit UI/UX with interactive quick prompts and visual cards
- [x] Comprehensive automated test suite with unified runner
- [x] Complete README documentation with architecture diagrams and execution instructions
