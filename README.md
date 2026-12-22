# aiEngineeringPlay

This repository contains a twelve-day sprint for building practical agentic
AI engineering workflows in Python.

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