# MCP arXiv Research Server

This project provides a **Model Context Protocol (MCP)** server that allows LLMs to interact with the **arXiv research database**.  
It enables automated paper discovery, metadata extraction, and topic-organized storage for research workflows.


## 🚀 Live Deployment

The server is deployed on Render using Server-Sent Events (SSE).

- **Base URL:** `https://mcp-project-336t.onrender.com`
- **SSE Endpoint:** `https://mcp-project-336t.onrender.com/sse`


## ✨ Features

### 🛠️ Tools
- **`search_papers(topic, max_results)`**  
  Searches arXiv for papers on a given topic and stores metadata:
  - title  
  - authors  
  - summary  
  - pdf link  
  - publish date  

- **`extract_info(paper_id)`**  
  Retrieves detailed metadata for a previously saved arXiv paper ID across all topics.


### 🗂️ Resources
- **`papers://folders`**  
  Lists all available topics for which papers have been saved locally.

- **`papers://{topic}`**  
  Returns a formatted Markdown summary of all papers under a specific topic.


### 🧠 Prompts
- **`generate_search_prompt(topic, num_papers)`**  
  Produces a structured research-analysis prompt that guides an LLM to:
  - search arXiv  
  - extract key findings  
  - summarize contributions  
  - identify trends & gaps  
  - synthesize a domain overview  


## 🔌 Configuration for MCP Clients

To connect this server to an MCP-compatible client (e.g., Claude Desktop), add the following:

```json
{
  "mcpServers": {
    "arxiv-research": {
      "transport": "sse",
      "url": "https://mcp-project-336t.onrender.com/sse"
    }
  }
}
```

### 📁 Project Structure

```text
.
├── research_server.py   # Main MCP server implementation
├── requirements.txt     # Dependencies (uv-generated)
├── pyproject.toml       # Project metadata
├── runtime.txt          # Python version for deployment
├── Dockerfile           # Render deployment container
└── papers/              # Auto-created storage for topic results
```
---

### Local Development

```text
git clone https://github.com/Pratham061204/MCP-project.git
cd MCP-project
uv pip install -r requirements.txt
python research_server.py
```

## Local SSE ednpoint
http://localhost:8001/sse

