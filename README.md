# Autonomous Traders

**Week 6 capstone** from the [ed-donner/agents](https://github.com/ed-donner/agents) course.

An equity trading simulation with four AI traders, a researcher, and six MCP servers. Demonstrates context engineering, multi-agent architecture, and production-grade frontend design.

## Architecture

```
4 Traders (Warren, Cathie, Ben, Lily)
  each has: Accounts MCP + Push MCP + Market Data MCP
  each calls: Researcher (as tool)

Researcher
  has: Fetch MCP + Tavily Search MCP + Qdrant Memory MCP

FastAPI backend  <--  Dashboard polls /api/*  -->  Vite + TypeScript frontend
```

## What this project covers

- MCP protocol: MCPServerStdio, MCPServerStreamableHttp
- Building your own MCP server (accounts_server.py)
- Context engineering: 4 patterns (knowledge graph, web search, agentic RAG, live data)
- Researcher-as-tool pattern (as_tool() vs handoffs)
- MCP resources vs tools
- Custom observability (LogTracer writes spans to SQLite)
- FastAPI + Vite + TypeScript production frontend
- Agent feedback loop: strategy self-improvement
- Multi-model support: GPT-5.5, DeepSeek, Gemini, Grok

## Key files

| File/Dir | Purpose |
|----------|---------|
| `backend/` | FastAPI API, trading floor, MCP servers, accounts, market data |
| `frontend/` | Vite + TypeScript dashboard |
| `1_lab1.ipynb` | MCP basics: fetch, Playwright, filesystem servers |
| `2_lab2.ipynb` | Building your own MCP server |
| `3_lab3.ipynb` | Context engineering: memory, Tavily, Qdrant, market data |
| `4_lab4.ipynb` | Trading floor: full multi-agent + MCP system |
| `5_lab5.ipynb` | Production frontend: FastAPI + Vite |

## Run

**API + Trading Engine:**
```bash
cp .env.example .env    # OPENAI_API_KEY + TAVILY_API_KEY + PUSHOVER_*
uv sync
uv run uvicorn backend.api:app --port 8000
uv run -m backend.trading_floor
```

**Frontend:**
```bash
cd frontend && npm install && npm run dev
# Opens http://localhost:5173
```

---

My notes on every concept in this project: `private-rima/mcp.html` (open locally in browser).
