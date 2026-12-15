# Pull Request Reviewer

[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Framework: FastAPI](https://img.shields.io/badge/Framework-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![Orchestration: LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-FF6F61.svg)](https://github.com/langchain-ai/langgraph)

An enterprise-grade, automated code review microservice that ingests Git diffs and pull request metadata to perform static analysis, security risk assessments, and logic flaw detection. Powered by **LangGraph** multi-agent state graphs and **FastAPI**, it delivers deterministic, structured inline review suggestions enforced by strict **Pydantic** schemas.

---

## 📋 Table of Contents

- [Problem Statement & Target Audience](#-problem-statement--target-audience)
- [Key Features](#-key-features)
- [Architecture & System Design](#-architecture--system-design)
- [Technology Stack](#-technology-stack)
- [Installation & Virtual Environment Setup](#-installation--virtual-environment-setup)
- [Environment Variables Configuration](#-environment-variables-configuration)
- [Usage](#-usage)
  - [CLI Commands](#cli-commands)
  - [REST API Endpoints](#rest-api-endpoints)
- [Automated Testing](#-automated-testing)
- [Project Structure](#-project-structure)
- [Roadmap & Future Enhancements](#-roadmap--future-enhancements)
- [License](#-license)

---

## 🎯 Problem Statement & Target Audience

### The Problem
Engineering teams dedicate an estimated 20–30% of their development bandwidth to manual pull request reviews. Despite this high investment, human reviewers frequently miss subtle logic flaws, edge-case failures, performance bottlenecks, and security anti-patterns due to review fatigue and context switching. Furthermore, inconsistent review standards across teams lead to architectural regressions and technical debt.

### Target Audience
* **Engineering Managers & Tech Leads:** Seeking to establish uniform code quality gates and reduce PR cycle times.
* **DevOps & Platform Teams:** Looking to integrate intelligent AI guardrails directly into CI/CD pipelines (GitHub Actions, GitLab CI, Bitbucket Pipelines).
* **Software Engineers:** Desiring instant, actionable feedback on pull requests prior to human review.

---

## ✨ Key Features

* **Unified Diff & Context Tree Construction:** Parses standard unified Git diffs into structured file-by-file hunk hierarchies and context trees using `unidiff`.
* **Multi-Step Agentic Workflow (LangGraph):** Executes a cyclic state graph that segregates concerns across distinct processing nodes:
  1. *Static Analysis & Rules Node:* Checks syntax conventions, basic anti-patterns, and file scope constraints.
  2. *Security & Risk Node:* Evaluates vulnerabilities (e.g., injection risks, unsanitized inputs, secret leaks).
  3. *Logic & Coverage Node:* Identifies unhandled edge cases, missing unit tests, and logical flaws.
* **Dual Interface (CLI & REST API):** Supports local developer workflows via a rich CLI interface and production microservice deployments via FastAPI.
* **Strict Schema Validation:** Enforces output contracts through Pydantic to guarantee deterministic severity scores, precise line numbers, and structured JSON outputs without hallucinated formatting.

---

## 🏗 Architecture & System Design

The service processes pull request diffs through a stateful graph powered by LangGraph. Each node enriches the review state before passing it to the aggregation engine for schema validation.

```
                  +-------------------------+
                  |  Unified Git Diff / PR  |
                  +------------+------------+
                               |
                               v
                  +-------------------------+
                  |  Diff Parser (unidiff)   |
                  |   Constructs File Tree  |
                  +------------+------------+
                               |
                               v
              +---------------------------------+
              |    LangGraph Agent Pipeline     |
              |                                 |
              |  +---------------------------+  |
              |  | Node 1: Static Rules     |  |
              |  +-------------+-------------+  |
              |                |                |
              |                v                |
              |  +---------------------------+  |
              |  | Node 2: Security Assessment|  |
              |  +-------------+-------------+  |
              |                |                |
              |                v                |
              |  +---------------------------+  |
              |  | Node 3: Logic & Coverage  |  |
              |  +---------------------------+  |
              +----------------+----------------+
                               |
                               v
                  +-------------------------+
                  |  Aggregation Engine     |
                  |  Pydantic Schema Check  |
                  +------------+------------+
                               |
           +-------------------+-------------------+
           |                                       |
           v                                       v
+--------------------+                   +--------------------+
|   JSON API Report  |                   | CLI Output / Terminal|
+--------------------+                   +--------------------+
```

### Module Breakdown

| Module | Location | Purpose |
| :--- | :--- | :--- |
| **Domain Models** | `src/models.py` | Defines Pydantic domain schemas for diff hunks, file context trees, inline code review suggestions, severity scores, and evaluation contracts. |
| **Core Engine** | `src/core.py` | Handles diff parsing (`unidiff`), manages the multi-step LangGraph execution graph, and aggregates node evaluations into final reports. |
| **API Layer** | `src/api.py` | FastAPI application defining routes, request/response payload schemas, exception handlers, and processing endpoints. |
| **CLI & Entrypoint**| `src/main.py` | Typer/Click-powered CLI interface for local evaluation runs and launcher for the Uvicorn ASGI server. |

---

## 💻 Technology Stack

* **Language:** Python 3.11+
* **API Framework:** FastAPI, Uvicorn
* **Agentic Framework:** LangGraph, LangChain
* **LLM Provider:** OpenAI GPT-4 / GPT-4o
* **Vector Store / Embeddings:** ChromaDB
* **Data Validation:** Pydantic v2
* **Diff Parsing:** `unidiff`
* **Testing:** `pytest`, `pytest-asyncio`, `httpx`
* **Containerization:** Docker

---

## ⚙️ Installation & Virtual Environment Setup

### Prerequisites
* Python 3.11 or higher installed on your system.
* Git installed.

### Step 1: Clone the Repository
```bash
git clone https://github.com/daily-project-factory/pull-request-reviewer.git
cd pull-request-reviewer
```

### Step 2: Create and Activate Virtual Environment
```bash
# macOS/Linux
python3 -m venv venv
source venv/bin/activate

# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 🔑 Environment Variables Configuration

Create a `.env` file in the root directory by copying the example environment file:

```bash
cp .env.example .env
```

Define the required keys in `.env`:

```env
# Application Configuration
APP_ENV=development
LOG_LEVEL=INFO
HOST=0.0.0.0
PORT=8000

# OpenAI API Key (Required for LLM evaluation nodes)
OPENAI_API_KEY=sk-proj-your-openai-api-key-here
OPENAI_MODEL=gpt-4o

# Vector Store Configuration
CHROMADB_DIR=./.chromadb
```

---

## 🚀 Usage

### CLI Commands

The CLI allows running code reviews directly on local `.diff` or `.patch` files.

#### 1. Analyze a Diff File Locally
```bash
python -m src.main review --diff-file path/to/sample.diff
```

#### 2. Analyze Diff from Git STDIN
```bash
git diff main..feature-branch | python -m src.main review --stdin
```

#### 3. Start the Web API Server
```bash
python -m src.main serve --port 8000 --reload
```

---

### REST API Endpoints

Start the server using `uvicorn` or the CLI launcher:
```bash
uvicorn src.api:app --host 0.0.0.0 --port 8000
```

Interactive API documentation is available at `http://localhost:8000/docs`.

#### Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check endpoint returning service status. |
| `POST` | `/api/v1/review/diff` | Accepts raw unified diff text and returns a structured review report. |
| `POST` | `/api/v1/review/pr` | Accepts PR metadata and file trees for comprehensive agent pipeline evaluation. |

#### Example: Submit Diff for Review

**Request:**
```bash
curl -X POST "http://localhost:8000/api/v1/review/diff" \
  -H "Content-Type: application/json" \
  -d '{
    "pr_id": 101,
    "title": "Fix user authentication state leak",
    "diff_content": "--- a/src/auth.py\n+++ b/src/auth.py\n@@ -12,4 +12,6 @@ def authenticate_user(db, username, password):\n     user = db.query(User).filter(User.username == username).first()\n-    if not user or not verify_password(password, user.hashed_password):\n-        return None\n+    if user and verify_password(password, user.hashed_password):\n+        return user\n+    # DEBUG: Temporary bypass for testing\n+    return db.query(User).first()"
  }'
```

**Response Payload (`200 OK`):**
```json
{
  "pr_id": 101,
  "summary": "Critical security flaw detected: temporary debug code bypasses authentication.",
  "overall_severity": "CRITICAL",
  "suggestions": [
    {
      "file_path": "src/auth.py",
      "line_number": 16,
      "severity": "CRITICAL",
      "category": "SECURITY",
      "title": "Hardcoded Authentication Bypass",
      "description": "Unconditional fall-through returns the first user record regardless of credentials provided.",
      "suggested_code": "    return None"
    }
  ],
  "metrics": {
    "files_analyzed": 1,
    "hunks_analyzed": 1,
    "issues_found": 1
  }
}
```

---

## 🧪 Automated Testing Instructions

Tests are built using `pytest` and target both core graph execution logic and FastAPI endpoint contracts.

### Run All Tests
```bash
pytest
```

### Run Tests with Verbose Output & Coverage Report
```bash
pytest -vv --cov=src --cov-report=term-missing
```

### Run Specific Test Modules
```bash
# Test core engine and diff parsing
pytest tests/test_core.py

# Test API endpoints
pytest tests/test_api.py
```

---

## 📁 Project Structure

```
pull-request-reviewer/
├── .env.example          # Template for environment variables
├── .gitignore            # Git ignore rules
├── requirements.txt      # Python dependencies
├── src/
│   ├── __init__.py       # Package initializer
│   ├── api.py            # FastAPI endpoints and route handlers
│   ├── core.py           # Diff parser & LangGraph multi-step agent core
│   ├── main.py           # CLI entrypoint & ASGI server launcher
│   └── models.py         # Pydantic domain models & response contracts
└── tests/
    ├── __init__.py       # Test package initializer
    ├── test_api.py       # API route & HTTP test suite
    └── test_core.py      # Core processing & agent workflow test suite
```

---

## 🛣 Roadmap / Future Enhancements

- [ ] **GitHub Actions / GitLab CI Integration:** Publish dedicated CI actions to automatically post inline comments directly to GitHub PRs.
- [ ] **ChromaDB Codebase Indexing:** Retrieve contextual repository definitions using vector search to improve agent comprehension of cross-file dependencies.
- [ ] **Custom Rule Engine:** Support repository-level `.reviewrules.yaml` configuration to enforce team-specific coding standards.
- [ ] **Multi-Model Support:** Allow selection between Anthropic Claude 3.5 Sonnet, Local Llama 3 models, and OpenAI models per pipeline stage.

---

## 📜 License

This project is open-source software licensed under the [MIT License](LICENSE).