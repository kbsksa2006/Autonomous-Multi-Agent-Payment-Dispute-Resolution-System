# Autonomous Multi-Agent Payment Dispute Resolution System

A multi-agent system that investigates payment disputes and suggests resolutions with human-in-the-loop approval for sensitive cases.

## Agents

| Agent                    | Responsibility                              |
|--------------------------|---------------------------------------------|
| Customer Query Agent     | Understands the complaint & categorizes it  |
| Transaction Analysis Agent | Retrieves transaction details             |
| Policy Agent             | Checks refund / dispute policies            |
| Investigation Agent      | Summarizes available evidence               |
| Resolution Agent         | Prepares a suggested resolution             |
| Human Approval           | Required for high-risk or high-value cases  |

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Demo (CLI)
python scripts/run_demo.py

# API
uvicorn src.api.main:app --reload --port 8001
```

API docs → http://localhost:8001/docs

## Example Request

```bash
curl -X POST http://localhost:8001/dispute \
  -H "Content-Type: application/json" \
  -d '{
    "customer_message": "I did not authorize TXN1001, please refund!",
    "customer_id": "CUST001",
    "transaction_id": "TXN1001"
  }'
```

## Tech Stack

Python · LangGraph / custom agents · FastAPI · SQLAlchemy · PostgreSQL / SQLite
