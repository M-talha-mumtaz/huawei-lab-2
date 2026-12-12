# HCCDA-AI Final Lab 2 — Campus Mart Assistant

- **Name:** Muhammad Talha Mumtaz
- **Roll Number:** N/A
- **Class:** HCCDA-AI Evening

## Overview
A supermarket customer assistant built with LangChain, RAG (`search_policy` over `data/store_policy.txt`), and an MCP server (`stock_server.py` exposing `check_stock`).

## Files
- `agent.py` — RAG vector store (`InMemoryVectorStore` + `nomic-embed-text`), `search_policy` tool, MCP client, and grounded agent (`qwen2.5:3b`).
- `stock_server.py` — FastMCP server exposing `check_stock`.
- `data/store_policy.txt` — Store policy source document.
- `screenshots/` — Output screenshots (`01.png`, `02.png`).

## Run
```bash
python agent.py
```
