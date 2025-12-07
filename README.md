# ai-trading-risk-assistant


# AI Trading Risk Assistant 🧠📉

Goal: Help traders avoid emotional blowups and over-trading using AI.

## What this project will do

- Ingest trade history, P&L, and journal notes
- Use an LLM + RAG to:
  - Detect revenge trading patterns
  - Warn when risk per day/week is exceeded
  - Summarize recent performance and risk
- Provide a simple dashboard + chat interface
- Run on Azure (App Service + Functions + Storage)

## Stack

- Python, FastAPI
- OpenAI / Azure OpenAI
- Vector DB (FAISS or Azure Cognitive Search)
- Azure App Service / Container Apps
- Azure Storage / SQL

## Status

🚧 Planning & design phase.  
Next step: define data model and build the first local prototype.
