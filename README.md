# Smart Job Finder & Match Assistant

A smart, automated multi-agent platform powered by **LangGraph**, **Pydantic**, **SQLAlchemy**, and **RapidFuzz**. It keeps searching for job openings, cleans up and unifies their format, removes duplicates, and compares each one with a candidate's profile, producing organized Excel match reports and automatic email alerts.

---

## Highlights

- **Multi-Platform Job Collection**: Plug-in connectors for LinkedIn, Indeed, Naukri, and company career pages, with failures in one source kept from affecting the others.
- **Standardized Job Data**: Brings inconsistent job titles, experience requirements, work modes (Remote/Hybrid/On-site), and posting dates into one common format.
- **Cross-Signal Duplicate Removal**: Combines the same job posted on different platforms by comparing URLs, source IDs, fuzzy text matching (RapidFuzz), and description similarity.
- **4-Stage Relevance Scoring**:
  1. *Stage 1 (Mandatory Filters)*: Experience range with a candidate-defined tolerance, plus location and work mode requirements.
  2. *Stage 2 (Weighted Scoring)*: Seven weighted factors (role fit, technical skill match, experience level, education, location & work mode, seniority fit, freshness).
  3. *Stage 3 (Semantic Matching)*: Embedding-based similarity hook for deeper meaning-level comparison.
  4. *Stage 4 (Grouping)*: Sorts jobs into `HIGH_MATCH` (>=85%), `GOOD_MATCH` (>=70%), `STRETCH` (>=55%), and `LOW_MATCH` (<55%).
- **Transparent Match Reasons**: Gives clear bullet-point "Why This Matches" explanations along with lists of matched and missing skills.
- **Two Database Options**: Production-grade PostgreSQL storage that automatically falls back to a no-setup SQLite file (`job_agent.db`).
- **Polished Excel Reports**: Builds formatted multi-sheet workbooks (a `Summary` dashboard and a color-coded `Job Matches` sheet with frozen panes, hyperlinks, and auto-filters).
- **Email Alerts**: Sends automatic email digests with the Excel report attached (supports local preview logs and live SMTP with TLS).
- **LangGraph Agent Workflow**: A modular, state-driven graph that coordinates the whole pipeline from start to finish.

---

## How It Works

```mermaid
graph TD
    A[Start] --> B[Load Candidate Profile]
    B --> C[Discover Jobs from Sources]
    C --> D[Normalize Job Listings]
    D --> E[Multi-Signal Deduplication]
    E --> F[Hard Filters & Relevance Scoring]
    F --> G[Rank & Categorize Opportunities]
    G --> H[Persist to Database PostgreSQL/SQLite]
    H --> I[Generate Excel & Dispatch Email]
    I --> J[End]
```

---

## Project Layout

```
AI_jobApply/
├── app/
│   ├── agents/
│   │   ├── discovery_agent.py      # Collects listings from all sources
│   │   ├── matching_agent.py       # Removes duplicates & evaluates relevance
│   │   ├── normalization_agent.py  # Cleans and unifies raw postings
│   │   ├── profile_agent.py        # Loads & validates the candidate profile
│   │   ├── ranking_agent.py        # Orders & groups the best recommendations
│   │   └── report_agent.py         # Handles Excel & email delivery
│   ├── database/
│   │   ├── connection.py           # DB engine with SQLite fallback
│   │   ├── models.py               # SQLAlchemy schema (Candidates, Jobs, Runs, Matches)
│   │   └── repository.py           # Data access layer
│   ├── graph/
│   │   ├── state.py                # LangGraph state definition
│   │   └── workflow.py             # StateGraph setup and compilation
│   ├── matching/
│   │   ├── embeddings.py           # Semantic embeddings interface
│   │   ├── rules.py                # Regex extraction, date parsing & hard filters
│   │   ├── schema.py               # Pydantic models & enums
│   │   └── scoring.py              # 7-factor scoring & match grouping
│   ├── reports/
│   │   ├── email.py                # SMTP & mock email sending service
│   │   └── excel.py                # Openpyxl styled Excel report builder
│   ├── sources/
│   │   ├── base.py                 # Abstract JobSource interface
│   │   ├── indeed.py               # Indeed source connector
│   │   ├── linkedin.py             # LinkedIn source connector
│   │   ├── mock_source.py          # Realistic career portal source
│   │   └── naukri.py               # Naukri source connector
│   ├── config.py                   # Pydantic application settings
│   ├── main.py                     # CLI pipeline entry point
│   └── run.py                      # Convenience runner script
├── config/
│   └── candidate_profile.json      # Editable candidate resume & scoring weights
├── data/
│   └── sample_jobs.json            # Handpicked cross-platform sample job listings
├── reports/                        # Folder where generated reports are saved
├── tests/                          # Full Pytest test suite (22 tests)
├── .env.example                    # Environment variable template
├── Dockerfile                      # Container definition
├── docker-compose.yml              # PostgreSQL + Job Agent compose stack
└── requirements.txt                # Python dependencies
```

---

## Getting Started

### 1. Install
Clone the repository, then set up a virtual environment and install the dependencies:
```bash
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure
Create your own local environment file:
```bash
cp .env.example .env
```
Edit `candidate_profile.json` in `config/` so it reflects the roles, skills, and experience level you are targeting.

### 3. Run the Pipeline
Start the automated job discovery and matching agent:
```bash
python -m app.main
```
When it runs, the pipeline will:
1. Pull job postings from every enabled source.
2. Standardize the listings and remove duplicates.
3. Score every job against `candidate_profile.json`.
4. Save run statistics and matched jobs to SQLite/PostgreSQL.
5. Write a formatted spreadsheet to `reports/job_matches_YYYY-MM-DD.xlsx`.
6. Send an email preview or an SMTP message.

---

## Testing

Run the complete automated test suite using `pytest`:
```bash
pytest
```
The tests cover profile loading, job normalization, multi-signal deduplication, scoring stages, ranking, Excel output, and full end-to-end integration.

---

## Docker

To run the agent together with PostgreSQL using Docker Compose:
```bash
docker-compose up --build
```
The service starts PostgreSQL, applies database migrations automatically, runs the agent workflow, and stores reports in the mounted `./reports/` folder.
