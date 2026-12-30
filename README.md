# JHU-Sentinel-Finance
<img width="1000" height="210" alt="image" src="https://github.com/user-attachments/assets/4b9bc18c-3768-4a16-be1a-61f3d19662a2" />
<img width="1266" height="543" alt="image" src="https://github.com/user-attachments/assets/f3a8cb69-929e-4a75-bf34-4dac89eb0c8c" />
<img width="1260" height="255" alt="image" src="https://github.com/user-attachments/assets/83086a9d-e109-4a7e-8f13-bbd14a0de4c4" />

🏢 Business Problem - Safe, Automated Investment Research Investment research is slow and manual: analysts spend most of their time gathering data (prices, news, private analyst reports) rather than analyzing it. 
An autonomous agent can compress hours of research into minutes - but a financial agent that can be jailbroken, that leaks proprietary reports, or that hands out over-confident "guaranteed" advice is a liability, not an asset.  Sentinel Finance is built around one principle: speed without recklessness. The name reflects its core mission - the system acts as a sentinel (a guardian on watch) at every boundary of the pipeline:  At the input gate: a dual-layer guardrail intercepts prompt-injection attempts before the agent ever sees them. At the output gate: a second guardrail softens over-confident advice and blocks verbatim leakage of proprietary reports before the answer reaches the user. In between, Sentinel Finance behaves like a tireless research analyst - pulling live market data, scanning real-time news, and grounding every insight in private company reports - all in a single autonomous run.
<img width="546" height="398" alt="image" src="https://github.com/user-attachments/assets/170b5309-ef35-4ee7-a580-39768836784b" />
2️⃣ System Architecture Overview
🏗️ The Guardrail-Protected Agent Pipeline
Every query passes through the same linear flow. The guardrails sit inside the compiled LangGraph - not wrapped around it - so they share the same state object and can be unit-tested independently.

 <img width="453" height="576" alt="image" src="https://github.com/user-attachments/assets/f3446184-0e51-4074-ac80-0a858644d603" />
<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/6444d043-b3c6-46cd-8643-c37019657634" />
<img width="732" height="900" alt="image" src="https://github.com/user-attachments/assets/60230b14-2482-445a-a55c-006b80cab0b1" />

