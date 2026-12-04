# AI Personal Debt Finance Advisor

**A Streamlit app (with an alternative FastAPI + HTML front end) that analyzes your debts, generates optimized repayment plans, and gives personalized financial guidance through a conversational AI advisor.**

## Problem

People juggling several loans and credit cards often do not know which debt to pay first, how long it will take to become debt-free, or how much an extra payment would actually save. Spreadsheets get this wrong or take too long, and generic advice ignores the person's actual balances, APRs and budget. This app runs the repayment math on your real debt profile and explains the results in plain language.

## What it does

### Debt repayment engine
- **Three strategies:** Avalanche (lowest total interest), Snowball (fastest motivation), and Mathematical Optimal (linear programming).
- **Month-by-month schedules:** full repayment timelines with principal vs. interest breakdowns per debt.
- **Budget validation:** checks that your budget covers all minimum payments before running plans.
- **Multi-debt support:** handles any number of debts simultaneously with configurable APR and minimum payments.

### AI financial advisor
- Conversational chat backed by **Groq's Llama 3.3 70B** model via LangChain.
- Slash commands for quick structured actions:
  ```
  /plan strategy=avalanche budget=15000
  /whatif extra=3000
  /rag question="explain debt consolidation"
  ```
- **RAG knowledge module:** vector store retrieval for financial education queries.
- Session-based chat history so context carries across turns.

### Scenario modeling
- What-if analysis for extra monthly payments, lump-sum windfalls, and strategy switches.
- Interactive Matplotlib charts comparing debt trajectory across scenarios.
- Side-by-side interest and timeline comparisons.

### Document intelligence
- Upload PDFs, CSVs, Excel, or TXT bank statements for automated parsing.
- Extracts balances, rates, and transaction summaries without manual entry.
- Powered by `core/docsum.py` with multi-format support.

### Credit optimization
- Personalized credit utilization recommendations.
- Score improvement timelines based on your current debt profile.
- Actionable steps ranked by estimated impact.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Streamlit (`app3.py`); static HTML page served by FastAPI (`app2.py` + `static/index.html`) |
| Backend API | FastAPI, Uvicorn (`app2.py`) |
| AI / LLM | LangChain + Groq API (Llama 3.3 70B) |
| Knowledge retrieval | Vector store (RAG): FAISS with Ollama embeddings (`nomic-embed-text`) |
| Financial algorithms | Python: NumPy, Pandas; PuLP for the linear-programming "optimal" strategy |
| Data validation | Pydantic v2 |
| Visualization | Matplotlib |
| File parsing | PyPDF2 / pdfplumber / openpyxl / csv; python-docx and Pillow + pytesseract (OCR) in the FastAPI app |

Key dependencies listed in the original README:

```
streamlit
langchain
groq
pydantic>=2.0
pandas
numpy
matplotlib
pypdf2
openpyxl
python-dotenv
```

The full list derived from the code's imports is in `requirements.txt`.

## Project structure

```
Personal-Finance-Advisor/
├── app3.py                   # Streamlit application (main entry point)
├── app2.py                   # FastAPI backend serving static/index.html and /api/* endpoints
├── static/
│   ├── index.html            # Static HTML/JS frontend for app2.py
│   └── a.txt                 # Placeholder file
├── core/
│   ├── schemas.py            # Pydantic v2 models: Debt, UserProfile, RepaymentPlan
│   ├── optimization.py       # Avalanche, snowball & optimal repayment algorithms
│   ├── scenarios.py          # What-if scenario analysis engine
│   ├── recommendations.py    # Personalized advice generator
│   ├── education.py          # Financial literacy content module (FAISS + Ollama embeddings)
│   ├── education_rag.py      # RAG-based knowledge retrieval (streaming RetrievalQA)
│   ├── chat_tools.py         # Slash command processors
│   ├── docsum.py             # Document upload & summarization
│   ├── llm_explainer.py      # LLM explanation wrapper
│   ├── memory.py             # Chat history management
│   ├── plan_utils.py         # Chart & visualization helpers
│   ├── engine.py             # Total-balance-over-time helper
│   ├── prompts.py            # AI prompt templates
│   ├── utils.py              # Shared utilities
│   └── av.txt                # Placeholder file
├── tests/
│   ├── test_optimization.py  # Unit tests for repayment algorithms
│   └── avv.txt               # Placeholder file
├── requirements.txt          # Python dependencies
├── .env.example              # Template for environment variables
├── .gitignore
├── LICENSE
└── README.md
```

## Setup

### Prerequisites

- Python 3.8+
- A [Groq API key](https://console.groq.com) (free tier available)
- Optional, for the RAG education features: a local [Ollama](https://ollama.com) server with the `nomic-embed-text` embedding model
- Optional, for image OCR in the FastAPI app: the Tesseract OCR binary

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/anveshavyas/Personal-Finance-Advisor.git
   cd Personal-Finance-Advisor
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the project root (copy `.env.example`):

   ```env
   GROQ_API_KEY=your_groq_api_key_here
   LLM_MODEL=llama-3.3-70b-versatile
   DEBUG_MODE=false
   ```

   | Variable | Description | Default |
   |---|---|---|
   | `GROQ_API_KEY` | Groq API authentication key | **Required** |
   | `LLM_MODEL` | Language model to use | `llama-3.3-70b-versatile` |
   | `DEBUG_MODE` | Enable verbose debug output (Streamlit app) | `false` |
   | `OLLAMA_BASE_URL` | Ollama server used for RAG embeddings | `http://localhost:11434` |
   | `EMBEDDING_MODEL` | Ollama embedding model for the knowledge base | `nomic-embed-text` |

### Running the Streamlit app

```bash
streamlit run app3.py
```

Open [http://localhost:8501](http://localhost:8501) in your browser.

### Running the FastAPI version (optional)

From the project root (it serves `static/index.html` relative to the current directory):

```bash
uvicorn app2:app --reload --port 8000
```

Open [http://localhost:8000](http://localhost:8000).

### Testing

```bash
# Full test suite
python -m pytest tests/ -v

# Optimization logic only
python -m pytest tests/test_optimization.py -v
```

## Usage

### Streamlit app (`app3.py`)

Enter your monthly income, monthly expenses and extra budget for debt in the **Settings** sidebar, then work through the tabs:

| Tab | What you do there |
|---|---|
| Chat Advisor | Talk to the advisor or use slash commands (see below) |
| Repayment Plans | Enter debts, pick a strategy and budget, view month-by-month schedules and charts |
| What-If Scenarios | Compare a base strategy against extra payments, lump sums or strategy switches |
| Educational Hub | Ask financial-literacy questions answered from the knowledge base |
| Document Analyzer | Upload `pdf`, `txt`, `csv` or `xlsx` statements for summarization |
| Credit Score Tips | Credit utilization advice and score-improvement guidance |

### Command reference

#### `/plan`: generate repayment plan

Runs the selected strategy against your current debt profile.

```
/plan strategy=avalanche budget=15000
/plan strategy=snowball budget=12000
/plan strategy=optimal budget=20000
```

**Response:** full month-by-month schedule with total interest paid and months to debt-free.

#### `/whatif`: scenario analysis

Models the impact of additional payments or windfalls.

```
/whatif extra=3000
/whatif lumpsum=50000
```

**Response:** updated payoff timeline and interest savings vs. baseline plan.

#### `/rag`: educational query

Retrieves and explains financial concepts from the knowledge base.

```
/rag question="explain debt consolidation benefits"
/rag question="what is credit utilization"
```

**Response:** LLM-generated explanation grounded in the vector knowledge store.

### Debt scoring inputs

| Feature | Description |
|---|---|
| `apr` | Annual percentage rate normalized to decimal |
| `balance` | Current outstanding balance |
| `min_payment` | Required minimum monthly payment |
| `interest_rate` | Display rate (percent); normalized from APR automatically |
| `limit` | Optional credit card limit (for utilization scoring) |
| `monthly_income` | User's gross monthly income |
| `monthly_expenses` | Fixed monthly expenses |
| `extra_payment` | Available monthly surplus beyond minimums |

### FastAPI endpoints (`app2.py`)

| Method | Route | Description |
|---|---|---|
| `GET` | `/` | Serves `static/index.html` |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/debts/validate` | Validate debts against the budget |
| `POST` | `/api/plans/generate` | Generate an avalanche / snowball / optimal plan |
| `POST` | `/api/scenarios/whatif` | What-if scenario analysis |
| `POST` | `/api/education/ask` | Educational (RAG) question |
| `POST` | `/api/documents/analyze` | Analyze uploaded documents |
| `POST` | `/api/test-upload` | Debug endpoint for file uploads |
| `POST` | `/api/chat` | Chat with the advisor |
| `POST` | `/api/credit/assess` | Credit score improvement assessment |
| `GET` | `/api/defaults/debts` | Sample debts |
| `GET` | `/api/system/info` | System information for debugging |
| `POST` | `/api/documents/supported-formats` | Supported document formats |

## How it works

1. **Profile and debts.** Income, expenses and each debt (balance, APR, minimum payment) are validated into Pydantic models (`core/schemas.py`).
2. **Budget check.** The planner verifies the budget covers all minimum payments before simulating anything.
3. **Repayment plans** (`core/optimization.py`):
   - *Avalanche:* after minimums, surplus goes to the highest-APR debt.
   - *Snowball:* after minimums, surplus goes to the smallest balance.
   - *Optimal:* a PuLP linear program allocates the month's budget to minimize interest (falls back to avalanche if PuLP is unavailable).
4. **Scenarios** (`core/scenarios.py`) re-run all strategies with extra payments or a consolidation APR and compare interest and payoff time.
5. **Recommendations** (`core/recommendations.py`) score debts by priority and estimate 12-month interest savings from extra payments.
6. **Advisor chat.** Messages go to a Groq-hosted LLM with an advisor system prompt (`core/prompts.py`); slash commands are parsed (`core/chat_tools.py`) and routed to the planning, scenario or RAG tools.
7. **Education RAG** (`core/education.py`): `.md`/`.txt` files from the knowledge-base folder are split, embedded with Ollama, indexed in FAISS, and retrieved to ground answers.

```mermaid
flowchart LR
    U[Profile + debts] --> V[Pydantic validation]
    V --> P[Avalanche / Snowball / LP optimal]
    P --> S[Schedules + charts]
    P --> W[What-if scenarios]
    C[Chat + slash commands] --> P
    C --> R[RAG: FAISS + Ollama embeddings]
    C --> L[Groq LLM]
    R --> L
```

## Notes

- **Local calculations:** all debt math runs entirely on your machine; no financial data is sent to external servers.
- **Groq API:** only your chat messages are transmitted; Groq's free tier is sufficient for normal usage.
- **Session-only storage:** no financial data persists between sessions.
- **Customization:** to customize AI responses, edit `core/prompts.py`. To expand the educational knowledge base, add text files to `data/financial_kb/`. Note that the code currently loads `.md`/`.txt` files from a `kb/` folder by default (`get_or_build_vectorstore(kb_dir="kb")`); neither folder is in the repo yet.
- **Model defaults:** `app2.py` and `app3.py` default `LLM_MODEL` to `llama-3.3-70b-versatile`; `core/education.py`, `core/education_rag.py` and `core/llm_explainer.py` fall back to `Gemma2-9b-It` if it is unset, so set `LLM_MODEL` explicitly.
- `app2.py` also has a `python app2.py` entry point, but it passes the app object to `uvicorn.run(..., reload=True)`; use the `uvicorn app2:app --reload` command above instead.
- Recommended `.gitignore` entries (already included in the repo's `.gitignore`):

  ```
  venv/
  __pycache__/
  *.pyc
  .env
  ```

- **Disclaimer:** FinanceBrew provides educational financial guidance only and is not a substitute for advice from a qualified financial advisor.

## License

MIT. See [LICENSE](LICENSE).
