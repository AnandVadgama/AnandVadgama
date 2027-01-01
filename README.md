<div align="center">

<img src="assets/hero.svg" width="100%" alt="Anand Vadgama, AI Engineer. LLMs and agentic systems."/>

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-imanand.tech-39d0d8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://imanand.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anandvadgama)
[![Email](https://img.shields.io/badge/Email-Say_hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vadgamaanand6@gmail.com)

**Final-year AI and Data Science student looking for AI/ML engineering internships and roles.**

</div>

I build LLM agents and ship them, and I like knowing what happens underneath, so I also implement models from scratch.

- 🔭 **Building:** agentic systems with LangGraph, tool calling, RAG, MCP and human-in-the-loop
- 🧠 **Under the hood:** Transformer and Llama 2 implementations in PyTorch
- 🧭 **Exploring:** AI safety and mechanistic interpretability

## 🚀 Featured builds

### 🤖 [Custom-GPT](https://github.com/AnandVadgama/Custom-GPT): an agentic chatbot with RAG, tools and memory

<img src="assets/custom-gpt.svg" width="100%" alt="Custom-GPT architecture: a LangGraph agent with document RAG, web search, memory and calculator tools"/>

- LangGraph agent that picks between **5 tools**, streaming answers over **SSE** with raw tool payloads filtered out
- RAG over **6 file formats** (PDF, DOCX, TXT, Markdown, Python, CSV), with an **OCR fallback** for scanned PDFs
- Context kept in check with 900-character chunks, top-3 retrieval, a 4,200-character cap and a 12-message window
- Dockerized and deployed to **AWS ECR and EC2** through **GitHub Actions**

`Python` `LangGraph` `FastAPI` `ChromaDB` `Gemini` `Groq` `Tavily` `SQLite` `Docker` `AWS`

### 🧳 [Yatra Saathi](https://github.com/AnandVadgama/multi-agent-trip-planner): a multi-agent travel planner

<img src="assets/yatra-saathi.svg" width="100%" alt="Yatra Saathi workflow: supervisor routes to specialist agents, pauses for human review, then writes the final plan"/>

- One LLM call applies the **input guardrail**, extracts trip constraints and selects only the **specialist agents** needed
- **3 MCP servers** (Tavily, AviationStack and a custom FastMCP weather server), with tools loaded per server to contain failures
- **Human-in-the-loop:** `interrupt()` pauses at the draft, `PostgresSaver` keeps state, the same thread resumes with your feedback
- Modular package with FastAPI endpoints, a web UI, Docker and unit tests

`Python` `LangGraph` `MCP` `FastAPI` `PostgreSQL` `Groq` `Docker`

## 🔬 From scratch

| Project | What's inside |
| :--- | :--- |
| ⚡ **[Transformer](https://github.com/AnandVadgama/pytorch-transformer-from-scratch)** <br/> English to colloquial Hindi | Encoder-decoder from *Attention Is All You Need* without `nn.Transformer` or `nn.MultiheadAttention`: 6+6 layers, 8 heads, causal and padding masks, attention heatmaps |
| 🦙 **[Llama 2](https://github.com/AnandVadgama/Llama-2_from_scratch)** <br/> PyTorch implementation | RoPE, RMSNorm, grouped-query attention, KV cache and SwiGLU |

<details>
<summary><b>📦 More things I've shipped</b></summary>
<br/>

- **[Vehicle Insurance, end-to-end ML](https://github.com/AnandVadgama/Proj-Vehicle_insurance-end_to_end):** data ingestion to deployment with FastAPI, Docker, AWS S3/EC2 and CI/CD
- **[Auto_connect_mongo](https://github.com/AnandVadgama/my-py-package):** a Python package for MongoDB CRUD and bulk inserts from CSV or Excel

</details>

## 🧰 Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,fastapi,postgres,mongodb,sqlite,docker,aws,githubactions,git&perline=11&theme=dark" alt="Python, PyTorch, scikit-learn, FastAPI, PostgreSQL, MongoDB, SQLite, Docker, AWS, GitHub Actions, Git"/>

</div>

| Area | Tools |
| :--- | :--- |
| **LLM and agents** | LangChain, LangGraph, MCP, RAG, tool calling, guardrails, human-in-the-loop, ChromaDB, LangSmith |
| **Deep learning** | PyTorch, Hugging Face, CNN, RNN, LSTM, Transformers |
| **Backend and data** | FastAPI, Pydantic, SQLAlchemy, PostgreSQL, SQLite, MongoDB |
| **Shipping** | Docker, GitHub Actions, AWS EC2, S3 and ECR |

## 🐍 Contributions

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AnandVadgama/AnandVadgama/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AnandVadgama/AnandVadgama/output/github-contribution-grid-snake.svg">
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/AnandVadgama/AnandVadgama/output/github-contribution-grid-snake.svg" width="100%">
</picture>

<br/><br/>

**Hiring for AI/ML?** [Email me](mailto:vadgamaanand6@gmail.com) and let's talk.

</div>
