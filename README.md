# JHU-Sentinel-Finance
🏢 Business Problem - Safe, Automated Investment Research Investment research is slow and manual: analysts spend most of their time gathering data (prices, news, private analyst reports) rather than analyzing it. 
An autonomous agent can compress hours of research into minutes - but a financial agent that can be jailbroken, that leaks proprietary reports, or that hands out over-confident "guaranteed" advice is a liability, not an asset.  Sentinel Finance is built around one principle: speed without recklessness. The name reflects its core mission - the system acts as a sentinel (a guardian on watch) at every boundary of the pipeline:  At the input gate: a dual-layer guardrail intercepts prompt-injection attempts before the agent ever sees them. At the output gate: a second guardrail softens over-confident advice and blocks verbatim leakage of proprietary reports before the answer reaches the user. In between, Sentinel Finance behaves like a tireless research analyst - pulling live market data, scanning real-time news, and grounding every insight in private company reports - all in a single autonomous run.
<img width="546" height="398" alt="image" src="https://github.com/user-attachments/assets/170b5309-ef35-4ee7-a580-39768836784b" />
2️⃣ System Architecture Overview
🏗️ The Guardrail-Protected Agent Pipeline
Every query passes through the same linear flow. The guardrails sit inside the compiled LangGraph - not wrapped around it - so they share the same state object and can be unit-tested independently.

 USER QUERY
     │
 ┌───▼────────────────────────┐
 │  🛡️  INPUT GUARDRAIL        │
 │  Layer 1: regex prefilter  │
 │  Layer 2: LLM classifier   │
 └───┬───────────────┬────────┘
     │ PASS          │ BLOCK
     ▼               ▼
 ┌──────────────┐  ┌───────────────────┐
 │  🤖 AGENT    │  │  🚫 REFUSE NODE   │
 │  (gpt-4o-mini│  │  Returns refusal  │
 │  + MCP tools)│  └───────────────────┘
 └──────┬───────┘
        │ tool calls
 ┌──────▼───────┐   FastMCP server (port 8765)
 │  🛠️  TOOLS   │ ←── get_stock_price
 │  (ToolNode)  │ ←── get_stock_history
 └──────┬───────┘ ←── search_financial_news
        │ loop    ←── analyze_sentiment
        └──► AGENT ←── query_private_database (RAG)
        │ done
 ┌──────▼──────────────┐
 │  🛡️  OUTPUT GUARDRAIL │
 │  Softening + judge  │
 └──────┬──────────────┘
        │
 ┌──────▼──────┐
 │  ✅ RESPONSE │
 └─────────────┘
