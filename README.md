# Twiggy Genie — AI Food Ordering over MCP

An end-to-end AI food ordering platform for Twiggy (120 restaurants, 3,000 dishes across 6 cities) exposing a Commerce API, a remote Streamable HTTP MCP server (`/mcp`), and the **Genie** web agent.

## Live Links
- **Genie Web App (Vercel):** https://accio-twiggy-one.vercel.app/
- **Backend API & MCP Server (Render):** https://accio-twiggy-n3ma.onrender.com
- **API Docs (Swagger):** https://accio-twiggy-n3ma.onrender.com/docs
- **MCP Endpoint (Streamable HTTP):** `https://accio-twiggy-n3ma.onrender.com/mcp`

## Local Setup
1. Clone the repo and create a virtual environment:
   ```bash
   git clone [https://github.com/harshithvarma01/Accio-twiggy.git](https://github.com/harshithvarma01/Accio-twiggy.git)
   cd Accio-twiggy
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux:
   # source .venv/bin/activate
