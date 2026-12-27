# Agentic Chatbot on AWS: Docker, GitHub Actions and EC2

A LangGraph agentic chatbot, packaged and shipped by me: a Docker image built and pushed by GitHub Actions, then deployed to AWS EC2 through a self-hosted runner.

The application code follows **entbappy's public tutorial** ([entbappy/agentic-chatbot-using-LangGraph](https://github.com/entbappy/agentic-chatbot-using-LangGraph)): a LangGraph agent with PDF retrieval, web search, a calculator and stock/weather tools, plus human-in-the-loop approval before it "places" a stock order. My work on top of it is the delivery side, which is what I would want a reviewer to look at.

## What I built on top

- **`Dockerfile`**: the app containerised, with the FAISS index and SQLite checkpoint file living outside the image.
- **`.github/workflows/cicd.yaml`**: a three-stage pipeline on every push to `main`.
  1. `integration`: lint and test gate.
  2. `push_to_registry`: Buildx build, then push `main` and `sha-<commit>` tags to Docker Hub with the GitHub Actions layer cache.
  3. `continuous_deployment`: pull the new image on a self-hosted runner and restart the container on EC2.
- **Secret handling**: the workflow fails fast with a named error if a required secret is missing, instead of deploying a container that boots and dies.
- **Concurrency**: a workflow-level concurrency group cancels superseded deploys so two runs cannot fight over the same container.

## What the app does

- **Tool-calling agent** (`backend.py`): a LangGraph `StateGraph` with `ToolNode` and `tools_condition` routing, backed by Groq `qwen/qwen3.8-27b`.
- **RAG over PDFs**: `PyPDFLoader` into 1000-character chunks with 200 overlap, embedded with Gemini `gemini-embedding-001` into a FAISS index; the retriever returns the top 4 chunks with source file and page number.
- **Tools**: Tavily web search, a calculator restricted to an allow-list, Alpha Vantage stock quotes, WeatherAPI conditions.
- **Human-in-the-loop**: `purchase_stock` calls `interrupt()` and waits for a yes/no from the UI, then resumes with `Command(resume=...)`.
- **Threads**: `SqliteSaver` checkpoints, one thread per conversation.

## Run locally

```bash
pip install -r requirements.txt
```

Create a `.env` with `GROQ_API_KEY`, `GOOGLE_API_KEY`, `TAVILY_API_KEY`, `WEATHERAPI_KEY` and `ALPHAVANTAGE_API_KEY` (the stock tool needs an Alpha Vantage key, which whoever runs the app has to supply), then:

```bash
streamlit run app.py
```

Upload a PDF in the sidebar to build the index, then ask questions about it.

## Deploy

Point the workflow at your own Docker Hub account and EC2 runner, then set these repository secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `IMAGE_NAME`, `GROQ_API_KEY`, `GOOGLE_API_KEY`, `TAVILY_API_KEY`, `WEATHERAPI_KEY`, `ALPHAVANTAGE_API_KEY` and the LangSmith keys. A push to `main` does the rest.

## Credit

Application code: entbappy's LangGraph agentic chatbot tutorial, Apache-2.0.
