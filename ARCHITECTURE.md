# Architecture — Twiggy Genie

## System Diagram

```text
+---------------------------+        HTTPS + CORS         +---------------------------------------+
|  Genie Web App (Vercel)   | --------------------------> |  FastAPI + MCP Server (Render)        |
|  index.html (Tailwind JS) |                             |  main.py                              |
|  - Quick Demo Login       |                             |  - REST API: /api/auth/*, /api/chat   |
|  - Chat + Tool Badges     |                             |  - Eval Contract: /api/eval/token     |
|  - Live Cart & Orders     |                             |  - Remote MCP (Streamable HTTP): /mcp |
+---------------------------+                             +-------------------+-------------------+
                                                                              |
+---------------------------+    Bearer Token (JWT)                           | Shared Python tool
| External MCP Clients      | ------------------------------------------------+ functions & guardrails
| (Claude, Cursor,          |                                                 |
|  MCP Inspector)           |                             +-------------------v-------------------+
+---------------------------+                             |  SQLite (twiggy.db)                   |
                                                          |  - Auto-seeded from JSON dataset      |
                                                          |  - 120 restaurants, 3,000 dishes      |
                                                          +---------------------------------------+
                                                                              |
                                                          +-------------------v-------------------+
                                                          |  Gemini Tool-Calling Agent            |
                                                          |  2.5-flash -> 2.5-flash-lite -> 2.0   |
                                                          +---------------------------------------+
