# aiEngineeringPlay

This repository contains a twelve-day sprint for building practical agentic
AI engineering workflows in Python.

Follow [the 12-day learning plan](12-day-agentic-ai-engineering-plan.md) for
the daily objectives, study resources, exercises and deliverables.

## Python setup

Python 3.10 or newer is recommended.

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the project dependencies from
[`setup/requirements.txt`](setup/requirements.txt):

```powershell
python -m pip install --upgrade pip
python -m pip install -r setup/requirements.txt
```

The requirements include packages for LLM providers, LangGraph, MCP, FastAPI,
HTTP integrations, Qdrant retrieval, and pytest. Start by configuring one LLM
provider; installing both provider SDKs is optional in practice but supported
for the sprint.

Store provider API keys and service credentials in a local `.env` file, never
in source code or the repository. Add provider credentials only for the
services you configure.