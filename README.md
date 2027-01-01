<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Utkarsh Midha, AI Engineer, Generative AI at Volkswagen" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://utkarshmidha.vercel.app"><img alt="Website and CV of Utkarsh Midha, AI Engineer" src="https://img.shields.io/badge/Website-utkarshmidha.vercel.app-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/utkarsh-midha/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-utkarsh--midha-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:utkarshmidha23@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-utkarshmidha23%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <img alt="Open to full-time AI Engineer roles in Germany and the EU" src="https://img.shields.io/badge/Open_to-AI_Engineer_roles_·_DE_%2F_EU-22C55E?style=for-the-badge">
</p>

I build LLM agents and RAG systems for Generative AI at Volkswagen and test every change with evaluations. On a multi-agent chatbot for internal manufacturing and production data, I raised answer accuracy from 52% to 79% with DSPy, prompt changes and better retrieval, cut response time from 3 min 20 s to 2 min, and built the LLM-as-a-judge suite, traced in Langfuse, that every release has to pass. That code is internal, so the work you can read here comes from open source, hackathons and research.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/metrics-dark.svg">
  <img alt="52% to 79% answer accuracy, 500+ users, 2,000+ LLM-as-a-judge test cases, 6 hackathon results in 2026" src="assets/metrics-light.svg" width="100%">
</picture>

## Open source

I fix bugs in the open-source tools that AI systems are built on. Merged so far:

| Project | What changed |
|:--|:--|
| **Mistral**<br>[![Pull request 615 in mistralai/mistral-common, merged](https://img.shields.io/github/pulls/detail/state/mistralai/mistral-common/615?style=flat-square&label=%23615)](https://github.com/mistralai/mistral-common/pull/615) | The v7 SentencePiece chat templates added a space to empty tool results, so the prompt no longer matched what the tokenizer produces. Now both agree. |
| **FastMCP**<br>[![Pull request 7674 in PrefectHQ/fastmcp, merged](https://img.shields.io/github/pulls/detail/state/PrefectHQ/fastmcp/7674?style=flat-square&label=%237674)](https://github.com/PrefectHQ/fastmcp/pull/7674) | After a session switched tools on or off, the cache could still return its old list, or one built for another session. Now lists are stored separately for each set of visibility rules. |
| **Opik**<br>[![Pull request 10439 in comet-ml/opik, merged](https://img.shields.io/github/pulls/detail/state/comet-ml/opik/10439?style=flat-square&label=%2310439)](https://github.com/comet-ml/opik/pull/10439) | Every LangChain and LangGraph error was logged as a plain `Exception`. Traces now show the real type, so a `RateLimitError` can be told from a `ValueError`. |
| **MTEB**<br>[![Pull request 6324 in embeddings-benchmark/mteb, merged](https://img.shields.io/github/pulls/detail/state/embeddings-benchmark/mteb/6324?style=flat-square&label=%236324)](https://github.com/embeddings-benchmark/mteb/pull/6324) | Added NVIDIA's `llama-nemotron-embed-1b-v2` to the embedding benchmark. My runs on three of the four datasets on its model card average 67.9% Recall@5; the card reports 68.6% for all four. |
| **Haystack**<br>[![Pull request 4475 in deepset-ai/haystack-core-integrations, merged](https://img.shields.io/github/pulls/detail/state/deepset-ai/haystack-core-integrations/4475?style=flat-square&label=%234475)](https://github.com/deepset-ai/haystack-core-integrations/pull/4475) | By default, writing to the FAISS store silently replaced documents that were already there. Now a duplicate raises an error, as in the other stores. |
| **txtai**<br>[![Pull request 2034 in neuml/txtai, merged](https://img.shields.io/github/pulls/detail/state/neuml/txtai/2034?style=flat-square&label=%232034)](https://github.com/neuml/txtai/pull/2034) | Parallel RAG requests crashed the API server. Now the searches take turns on the index, while the answers are still generated in parallel. |
| **AgentScope**<br>[![Pull request 5016 in agentscope-ai/agentscope, merged](https://img.shields.io/github/pulls/detail/state/agentscope-ai/agentscope/5016?style=flat-square&label=%235016)](https://github.com/agentscope-ai/agentscope/pull/5016) | A blank message made the Anthropic API reject the request, and every later turn failed too. Now text that is only whitespace is left out. |

More fixes are in review at vLLM, Qdrant, Sentence Transformers, LightRAG and others: [my pull requests and what each one changes](https://utkarshmidha.vercel.app/open-source/).

## Projects

Most of them start from one question: what should an agent never be allowed to do on its own?

<table>
<tr>
<td colspan="2" valign="top">

<a href="https://github.com/UtkarshMidha/sherlock"><img src="assets/projects/sherlock.png" alt="Sherlock: 99.3% of a person's records found, with zero data leaks. Finalist, Accel AI Innovate Berlin 2026" width="100%"></a>

### [Sherlock](https://github.com/UtkarshMidha/sherlock) · GDPR data-access requests, answered by agents

Reads the request, searches seven company systems, tells look-alike people apart, redacts everyone else's data and drafts the response. A person approves the requester's identity before the search and the draft before it goes out. On 654 test records it found **99.3% of the relevant records with 100% precision and zero third-party leaks** at $0.004 per request; a Presidio keyword baseline found 76.5% and leaked 113 times. Open-weight Nemotron matched closed frontier models at up to 77× lower cost.

`Nemotron` `gpt-oss judge` `FastAPI` `Postgres + pgvector` `Next.js` · [Live demo](https://sherlock-gdpr.vercel.app) · [Pitch](https://sherlock-gdpr.vercel.app/pitch.html)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/TruePay"><img src="assets/projects/truepay.png" alt="TruePay: €18,950 fake-IBAN payment blocked. Honorable Mention, DevFest Münster 2026" width="100%"></a>

### [TruePay](https://github.com/UtkarshMidha/TruePay)

Invoice agents check vendor, purchase order and bank details and can ask the vendor's own agent over A2A. None of their six MCP tools can change an IBAN or send money; a person signs off on the phone, and anything uncertain fails closed. A quarantined reader model with no tools handles raw PDF text, so hidden prompt injection has nothing to call.

`Google ADK` `MCP` `A2A` `Gemini` `Gemma`

</td>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/PreventNet"><img src="assets/projects/preventnet.png" alt="PreventNet: 0 records shared between institutions. 2nd place, Flower Labs Agent Hackathon 2026" width="100%"></a>

### [PreventNet](https://github.com/UtkarshMidha/PreventNet)

Clinic, pharmacy and lab agents answer a coordinator with short categorical facts and may refuse. A verifier in plain code checks every claim against a disclosure ledger; on stage it caught a compromised pharmacy agent and escalated to a clinician. The three sites also train a diabetes-risk model with vertical federated learning (AUC ~0.79). Built solo.

`Flower Agent` `federated learning` `Python`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/pecal-kompass"><img src="assets/projects/pecal-kompass.png" alt="PeCal Kompass: 65,282 overdue instruments surfaced. 2nd place, Hack the Lab 2026" width="100%"></a>

### [PeCal Kompass](https://github.com/UtkarshMidha/pecal-kompass)

Ranks a calibration lab's customers by expected value into a daily call list, from about half a million data rows. Demand and churn models are explained with SHAP and checked against simple baselines; the LLM only writes text around numbers the models produced. One click drafts a DIN 5008 quote.

`LightGBM` `SHAP` `Next.js` `TypeScript`

</td>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/PaperTrail"><img src="assets/projects/papertrail.png" alt="PaperTrail: ~1M ledger lines investigated. Big Berlin Hack 2026, Cortea track" width="100%"></a>

### [PaperTrail](https://github.com/UtkarshMidha/PaperTrail)

Every document request cost metered units and wrong accusations cost points, so the agent treats suspicious entries as leads, requests only the evidence that can prove a case, and separates people who committed fraud from people who only processed the entry. No names or columns are hard-coded.

`Gemini` `ClickHouse` `Python` `React`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/Tech-Europe-Hackathon"><img src="assets/projects/cortea-audit.png" alt="Cortea Audit Manager: 13 file formats read and traced back to the exact cell. Tech Europe Hackathon 2026" width="100%"></a>

### [Cortea Audit Manager](https://github.com/UtkarshMidha/Tech-Europe-Hackathon)

Reconciles ledgers, bank records, invoices and vendor masters from a messy dossier. Deterministic audit tests establish the facts; AI only maps unfamiliar tables and reads images, and its claims must pass an evidence check. Every finding links to its file, page, row or cell with a SHA-256 digest.

`FastAPI` `React` `OpenAI` `Docker`

</td>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/KI-Energie-Hackathon-Project"><img src="assets/projects/ki-pv-assistent.png" alt="KI-PV-Assistent: 20 kWp solar system sized from a roof image. Finalist, KI-Hackathon Energie 2026" width="100%"></a>

### [KI-PV-Assistent](https://github.com/UtkarshMidha/KI-Energie-Hackathon-Project)

First assessment of solar, battery, wallbox and heat-pump projects. Rule matching in code picks the regulations that apply, and the LLM answers only from those, with citations. A vision model reads the roof from satellite images and a configurator compares panel layouts.

`DeepSeek` `Qwen3-VL` `FastAPI` `Next.js`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/syncy"><img src="assets/projects/syncy.png" alt="Syncy: 4 days from idea to a working MVP. Audience Award, BCBT Hackathon 2026" width="100%"></a>

### [Syncy](https://github.com/UtkarshMidha/syncy)

Scan a LinkedIn or Xing QR code after a conversation and record a voice note. An LLM pulls out the key points, matches the contact to projects in your Notion workspace with its reasoning, and drafts a follow-up for you to review.

`LLM` `voice transcription` `Notion import`

</td>
<td width="50%" valign="top">

<a href="https://github.com/UtkarshMidha/ai-content-automation"><img src="assets/projects/research-to-reel.png" alt="Research-to-Reel: 2 LangGraph graphs, one researches with Qdrant, one writes the script" width="100%"></a>

### [Research-to-Reel](https://github.com/UtkarshMidha/ai-content-automation)

Takes a topic from a Google Sheet queue, researches it on the web and writes a short-video script. One LangGraph graph does the research and stores sources in Qdrant with Gemini embeddings; a second writes the script from them.

`LangGraph` `Qdrant` `Gemini embeddings` `SQLite`

</td>
</tr>
</table>

Research reproductions from TU Braunschweig: [BISCUIT](https://github.com/UtkarshMidha/BISCUIT) (causal representation learning, UAI 2023) and [Physics-integrated VAEs](https://github.com/UtkarshMidha/phys-vae) (NeurIPS 2021).

## Stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
  <img alt="DSPy" src="https://img.shields.io/badge/DSPy-4B5563?style=flat-square">
  <img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-0F172A?style=flat-square">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white">
  <img alt="Google ADK" src="https://img.shields.io/badge/Google_ADK-4285F4?style=flat-square&logo=google&logoColor=white">
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square">
  <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Google Cloud" src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white">
</p>

## Before this

Software engineer at Info Edge (Naukri.com), 2023–2024: made data retrieval for ML training 70% faster by moving it to Redis and cut release cycles by 30% with automated tests in Jenkins. Student assistant at TU Braunschweig in generative AI research and reinforcement learning. M.Sc. Data Science at TU Braunschweig.
