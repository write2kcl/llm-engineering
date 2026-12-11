# LLM Engineering

A hands-on collection of Jupyter notebooks that builds up LLM application skills step by step. It starts with a single OpenAI API call, then covers vector databases, Retrieval-Augmented Generation (RAG) and tool-calling agents, and finishes with an agent that uses Model Context Protocol (MCP) servers.

Each notebook is self-contained and numbered in the order it's meant to be run.

---

## Contents

| # | Notebook | What it covers | Key tools |
|---|----------|----------------|-----------|
| 01 | [`01_openai_api_basics.ipynb`](01_openai_api_basics.ipynb) | Calling the OpenAI API, writing system and user prompts, and summarizing any web page | `openai`, `requests`, `beautifulsoup4` |
| 02 | [`02-create-index.ipynb`](02-create-index.ipynb) | Creating (or recreating) a Pinecone serverless vector index | `pinecone` |
| 03 | [`03-ingest-and-visualize-embeddings copy.ipynb`](03-ingest-and-visualize-embeddings%20copy.ipynb) | Loading company documents, splitting them into chunks, embedding them into Pinecone, and plotting the embeddings in 2D with t-SNE | `langchain`, `unstructured`, `scikit-learn`, `matplotlib` |
| 04 | [`04-retrieve-augment-generate.ipynb`](04-retrieve-augment-generate.ipynb) | A full RAG pipeline (retrieve, augment, generate), compared with a plain LLM answer and served as a Gradio chat app | `langchain`, `langchain-pinecone`, `gradio` |
| 05 | [`05-ai-agent-tools.ipynb`](05-ai-agent-tools.ipynb) | A LangChain agent that decides when to call custom Python tools (weather and current time) | `langchain.agents`, `@tool` |
| 06 | [`06-ai-agent-mcp.ipynb`](06-ai-agent-mcp.ipynb) | **iPhone Scout**: an OpenAI Agents SDK agent that browses the web through MCP servers, researches the latest iPhone models and saves a comparison report | `openai-agents`, MCP |
| 07 | [`07-api-vs-mcp-maps-agent.ipynb`](07-api-vs-mcp-maps-agent.ipynb) | **API vs. MCP**: the same Google Maps agent built twice, first with hand-written API tools and then with Google's Maps MCP server, plus a side-by-side scoreboard | `openai-agents`, `requests`, MCP |
| 08 | [`08-api-vs-mcp-osm-agent.ipynb`](08-api-vs-mcp-osm-agent.ipynb) | **API vs. MCP (no Google key)**: the same comparison using free OpenStreetMap services: hand-written Nominatim and OSRM tools vs. the `osm-mcp` server | `openai-agents`, `requests`, MCP |

### 01 – OpenAI API basics
Loads the API key from `.env`, sends a first chat completion, then builds a small `Website` class that scrapes a page with BeautifulSoup. It pairs that with a system prompt and a user prompt so `gpt-4o-mini` returns a markdown summary of any URL.

### 02 – Create the vector index
Connects to Pinecone and creates a dense index named after `INDEX_NAME`, deleting it first if it already exists. The index uses 1536 dimensions to match `text-embedding-3-small`, cosine similarity, and AWS `us-east-1`.

### 03 – Ingest and visualize embeddings
- Loads the three knowledge-base files (`employees.txt`, `products.txt`, `policy.txt`) and tags each chunk with a `doc_type`.
- Splits them into chunks of 1000 characters with a 50-character overlap.
- Embeds the chunks with `text-embedding-3-small` and writes them to Pinecone with stable IDs, so re-running the notebook overwrites the vectors instead of duplicating them.
- Fetches the vectors back, reduces them to 2D with t-SNE, and colours each point by document type.

> **Note:** this notebook sets `base_dir` to an absolute path. Change it to your own clone location before running.

### 04 – Retrieve, augment, generate (RAG)
Asks a question about the fictional company (for example, *"Who is the CEO of ACME CORPORATION?"*) twice:
1. **Without RAG:** the LLM answers from its training data alone and can't know the answer.
2. **With RAG:** the retriever pulls the top 5 matching chunks from Pinecone, and a prompt template tells the LLM to answer only from that context.

The pipeline is then wrapped in an `answer_query` function and launched as a `gr.ChatInterface` web chat.

### 05 – AI agent with tools
Defines two tools with LangChain's `@tool` decorator, `get_weather` (mock data) and `get_current_time`. It builds an agent with `create_agent` and prints every step of the run: question → tool calls → tool results → final answer.

### 06 – iPhone Scout (AI agent + MCP)
An agent built with the **OpenAI Agents SDK** gets its abilities from three local MCP servers:

| MCP server | Launched with | Role |
|------------|---------------|------|
| `mcp-server-fetch` | `uvx` | Reads product and review pages as markdown |
| `@playwright/mcp` | `npx` | Drives a real Chrome browser for pages that need clicks or JavaScript |
| `@modelcontextprotocol/server-filesystem` | `npx` | Writes files, restricted to the `sandbox/` folder |

The notebook does the following:
1. Lists each server's tools so you can see what the agent can use.
2. Runs a Playwright screenshot of apple.com as a smoke test, with no AI involved.
3. Gives all three servers to one agent and asks it to find the current iPhone lineup, with specs and prices for `COUNTRY` (default `India`).
4. The agent saves the report to `sandbox/latest-iphones.md`, and the notebook displays it.

Settings at the top of the notebook: `MODEL` (default `gpt-5.4-mini`), `MCP_TIMEOUT` (default 60 s), `COUNTRY` and `REPORT_FILE`.

The notebook also redirects MCP server logs to the null device. This avoids an `io.UnsupportedOperation: fileno` error that some Jupyter kernels (especially on Windows) raise when starting a stdio MCP server.

---

## Sample data

The RAG notebooks (03 and 04) use three text files about **Acme Corporation**, a fictional online retailer:

| File | Contents |
|------|----------|
| `employees.txt` | Company background and employee directory |
| `products.txt` | Product catalog with prices and stock |
| `policy.txt` | Customer policies (returns, refunds and so on) and employee policies |

All names, emails and domains in these files are made up (`*.example`).

---

## Project structure

```
.
├── 01_openai_api_basics.ipynb
├── 02-create-index.ipynb
├── 03-ingest-and-visualize-embeddings copy.ipynb
├── 04-retrieve-augment-generate.ipynb
├── 05-ai-agent-tools.ipynb
├── 06-ai-agent-mcp.ipynb
├── employees.txt          # RAG knowledge base
├── products.txt           # RAG knowledge base
├── policy.txt             # RAG knowledge base
├── sandbox/               # the only folder the MCP filesystem server can write to
├── pyproject.toml         # dependencies (managed with uv)
├── uv.lock                # locked dependency versions
├── .env                   # your API keys (not committed)
└── README.md
```

---

## Prerequisites

| Requirement | Needed for | Install |
|-------------|-----------|---------|
| Python 3.12+ | all notebooks | via `uv` (below) or python.org |
| [uv](https://docs.astral.sh/uv/) | dependency management, and `uvx` for the Fetch MCP server | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Node.js (LTS) and `npx` | notebook 06 (Playwright and Filesystem MCP servers) | `brew install node` (macOS) / `winget install OpenJS.NodeJS.LTS` (Windows) |
| Google Chrome | notebook 06 (Playwright) | install normally, or `npx playwright install chrome` |
| OpenAI API key | all notebooks except 02 | https://platform.openai.com/api-keys |
| Pinecone API key | notebooks 02–04 | https://app.pinecone.io |
| LangSmith API key (optional) | tracing the LangChain notebooks | https://smith.langchain.com |

---

## Setup

```bash
# 1. Clone the repository
git clone https://github.com/write2kcl/llm-engineering.git
cd llm-engineering

# 2. Create the virtual environment and install all dependencies
uv sync

# 3. Create your .env file (see below)
```

Then open the folder in VS Code, Cursor or JupyterLab and select the **`.venv`** kernel for the notebooks.

### Environment variables

Create a `.env` file in the project root:

```env
# Required
OPENAI_API_KEY=sk-...

# Pinecone (notebooks 02–04)
PINECONE_API_KEY=...
INDEX_NAME=your-index-name

# LangSmith tracing (optional)
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=...
LANGSMITH_PROJECT=llm-engineering
```

`.env` is listed in `.gitignore`, so keep your keys there and never commit them.

---

## Running the notebooks

Run them in order, top to bottom:

1. **01** runs on its own.
2. Run **02 → 03 → 04** in sequence. 02 creates the index, 03 fills it, and 04 queries it.
3. **05** runs on its own.
4. **06** runs on its own. The first run takes longer because `uvx` and `npx` download the MCP servers. Agent runs show up at https://platform.openai.com/traces.

To add a package: `uv add <package>`. Restart the notebook kernel afterwards.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ModuleNotFoundError: No module named 'agents'` | Run `uv sync` (the package is `openai-agents`) and restart the kernel |
| `node` / `npx` not found in notebook 06 | Install Node, then **fully restart the editor**; restarting only the kernel won't pick up the new `PATH` |
| Playwright says Chrome isn't found | `npx playwright install chrome` |
| MCP server times out on first launch | Packages are still downloading; re-run the cell, or raise `MCP_TIMEOUT` |
| `io.UnsupportedOperation: fileno` | Make sure the "Step 0" cell in notebook 06 ran before any MCP server starts |
| `KeyError: 'INDEX_NAME'` or `'PINECONE_API_KEY'` | Add the variable to `.env` and re-run `load_dotenv` |
| Notebook 03 can't find the `.txt` files | Update `base_dir` to your local project path |

---

## Tech stack

- **LLMs and embeddings:** OpenAI (`gpt-4o-mini`, `gpt-5.4-mini`, `text-embedding-3-small`)
- **Frameworks:** LangChain, OpenAI Agents SDK
- **Vector database:** Pinecone (serverless)
- **Agent tooling:** Model Context Protocol (Fetch, Playwright, Filesystem servers)
- **UI:** Gradio
- **Data and visualization:** Unstructured, scikit-learn (t-SNE), Matplotlib
- **Tooling:** uv, Jupyter, black, isort
