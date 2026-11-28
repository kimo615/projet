# Activité Pratique N°4 — Agentic AI et MCP (LangChain, LangGraph & MCP)

**Module** : IA Générative Multi-Modale (5 IADADA — EMSI)  
**Encadrant** : Pr. Mohamed YOUSSFI

## Structure du dépôt
- `partie-a-langchain/` : Agent simple, mémoire (`InMemorySaver`), tools personnalisés & prédéfinis (DuckDuckGo, Tavily, PythonREPL), middlewares (`dynamic_model`, `dynamic_prompt`, `tool_error_handling`, Guardrails, Human-in-the-loop) et Agentic RAG.
- `partie-b-langgraph/` : Concepts de base (`State`, `Nodes`, `Edges`, boucles, mémoire), graphe Agentic RAG (`agentic_rag_graph.py`), configuration **LangGraph Studio** (`langgraph.json`) et interface **Streamlit** (`app_streamlit.py`).
- `partie-c-mcp/` :
  - `mcp_server.py` : Serveur FastMCP (`streamable-http`, port `23000`) exposant 2 tools (`get_employee_infos` et `consulter_garantie`).
  - `mcp_client_agent.py` : Agent LangChain/LangGraph consommant le serveur MCP via `MultiServerMCPClient`.
  - `n8n_mcp_workflow.json` : Workflow n8n prêt à importer pour connecter un AI Agent n8n au serveur MCP.

## Commandes de test
```bash
# 1. Lancer le serveur MCP
python partie-c-mcp/mcp_server.py

# 2. Tester avec MCP Inspector (dans un autre terminal)
npx @modelcontextprotocol/inspector

# 3. Lancer l'agent client MCP
python partie-c-mcp/mcp_client_agent.py

# 4. Lancer le chatbot LangGraph Streamlit
streamlit run partie-b-langgraph/app_streamlit.py

# 5. Lancer LangGraph Studio
cd partie-b-langgraph && langgraph dev
```
