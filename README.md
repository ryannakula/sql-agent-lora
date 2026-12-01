# SQL Agent LoRA

An AI-powered SQL assistant that converts natural-language questions into safe, explainable SQL, executes queries against a database, and summarizes the results.

## Project goals

- Understand questions written in plain English.
- Retrieve relevant database schema and documentation using RAG.
- Generate SQL with an LLM and validate it before execution.
- Execute read-only queries against a sample database.
- Explain query results in clear language.
- Evaluate SQL accuracy, safety, and answer quality.
- Explore agentic workflows and LoRA fine-tuning as later milestones.

## Planned technology

- **Language:** Python
- **Data:** SQLite initially; PostgreSQL as a later target
- **Data handling:** pandas
- **LLM/RAG:** To be selected and documented as implementation progresses
- **Development:** VS Code, Jupyter

## Repository structure

```text
sql-agent-lora/
├── data/
│   ├── db/       # Sample databases and schema
│   └── eval/     # Evaluation questions and expected SQL/results
├── notebooks/    # Experiments and learning notebooks
├── src/          # Application source code
├── .env.example  # Configuration template (no secrets)
├── .gitignore
└── README.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/ryannakula/sql-agent-lora.git
cd sql-agent-lora
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install initial learning dependencies

```bash
python -m pip install --upgrade pip
pip install pandas jupyter python-dotenv
```

A pinned `requirements.txt` will be added as dependencies become part of the working application.

## Development roadmap

- [ ] Set up the Python environment and project structure
- [ ] Build a sample database and understand its schema
- [ ] Create a baseline natural-language-to-SQL workflow
- [ ] Add SQL validation and read-only execution safeguards
- [ ] Add schema-aware retrieval (RAG)
- [ ] Add result explanation and agentic tool workflows
- [ ] Build an evaluation dataset and benchmark
- [ ] Investigate LoRA fine-tuning where evaluation shows a clear need
- [ ] Add tests, documentation, and a demo

## Safety principles

- Never commit API keys, passwords, or private connection strings.
- Use synthetic/sample data during development.
- Validate generated SQL before execution.
- Start with read-only database access and block destructive statements.

## Status

Early setup — implementation and evaluation are in progress.
