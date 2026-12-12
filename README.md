<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Utkarsh Midha, AI Engineer, Generative AI at Volkswagen" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/utkarsh-midha/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-utkarsh--midha-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:utkarshmidha23@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-utkarshmidha23%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <img alt="Open to full-time AI Engineer roles in Germany and the EU" src="https://img.shields.io/badge/Open_to-AI_Engineer_roles_·_DE_%2F_EU-22C55E?style=for-the-badge">
</p>

I build LLM agents and RAG systems for Generative AI at Volkswagen and test every change with evaluations. On a multi-agent chatbot for internal manufacturing and production data, I raised answer accuracy from 52% to 79% with DSPy, prompt changes and better retrieval, cut response time from 3 min 20 s to 2 min, and built the LLM-as-a-judge suite, traced in Langfuse, that every release has to pass. That code is internal, so the work you can read here comes from hackathons and research.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/metrics-dark.svg">
  <img alt="52% to 79% answer accuracy, 500+ users, 2,000+ LLM-as-a-judge test cases, 6 hackathon results in 2026" src="assets/metrics-light.svg" width="100%">
</picture>

## Projects

Most of them start from one question: what should an agent never be allowed to do on its own?

<table>
<tr>
<td width="50%" valign="top">

### [Sherlock](https://github.com/UtkarshMidha/sherlock)
![Finalist](https://img.shields.io/badge/Finalist-Accel_AI_Innovate_Berlin-F59E0B?style=flat-square)

Answers GDPR data-access requests across seven company systems, with a person approving identity and the final draft. On 654 test records: **99.3% recall, 100% precision, 0 third-party leaks**, against 76.5% recall and 113 leaks for a Presidio keyword baseline, at $0.004 per request.

`Nemotron` `FastAPI` `pgvector` `Next.js` · [Live demo](https://sherlock-gdpr.vercel.app)

</td>
<td width="50%" valign="top">

### [TruePay](https://github.com/UtkarshMidha/TruePay)
![Honorable Mention](https://img.shields.io/badge/Honorable_Mention-DevFest_Münster-F59E0B?style=flat-square)

Invoice agents that check vendor, purchase order and IBAN, and have no tool that can pay. Stopped a **€18,950 payment to a fake IBAN** in about ten seconds and held up against prompt injection hidden in invoice PDFs.

`Google ADK` `MCP` `A2A` `Gemini`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [PreventNet](https://github.com/UtkarshMidha/PreventNet)
![2nd place](https://img.shields.io/badge/2nd_of_~20-Flower_Labs_Agent_Hackathon-F59E0B?style=flat-square)

Clinic, pharmacy and lab agents flag health risks without sharing patient records. A plain-code verifier checks every claim against a disclosure ledger, and **caught a compromised agent live on stage**.

`Flower` `federated learning` `Python`

</td>
<td width="50%" valign="top">

### [PeCal Kompass](https://github.com/UtkarshMidha/pecal-kompass)
![2nd place](https://img.shields.io/badge/2nd_place-Hack_the_Lab-F59E0B?style=flat-square)

Turns **~500k rows** of a calibration lab's data into a daily call list: demand and churn predictions, each explained with SHAP, plus a one-click DIN 5008 quote.

`LightGBM` `SHAP` `Next.js` `TypeScript`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [PaperTrail](https://github.com/UtkarshMidha/PaperTrail)
![Big Berlin Hack](https://img.shields.io/badge/Big_Berlin_Hack-Cortea_track-64748B?style=flat-square)

Finds who knowingly committed fraud in a **~1 million-line ledger** and backs each case with entries and documents, while spending as few metered requests as possible.

`Gemini` `ClickHouse` `React`

</td>
<td width="50%" valign="top">

### [Cortea Audit Manager](https://github.com/UtkarshMidha/Tech-Europe-Hackathon)
![Tech Europe](https://img.shields.io/badge/Tech_Europe-Cortea_challenge-64748B?style=flat-square)

Audit investigations where every finding links to the exact file, page, row or cell it came from, and an auditor confirms or dismisses it.

`FastAPI` `React` `OpenAI` `Docker`

</td>
</tr>
</table>

Also: [KI-PV-Assistent](https://github.com/UtkarshMidha/KI-Energie-Hackathon-Project) (finalist, KI-Hackathon Energie '26) · [Syncy](https://github.com/UtkarshMidha/syncy) (Audience Award, BCBT AI Entrepreneurship Hackathon) · research reproductions of [BISCUIT](https://github.com/UtkarshMidha/BISCUIT) (UAI 2023) and [Physics-integrated VAEs](https://github.com/UtkarshMidha/phys-vae) (NeurIPS 2021)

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
