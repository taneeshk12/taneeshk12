<p align="center">
  <img src="assets/banner.svg" alt="Taneeshk Patel: data and ML engineering. Data pipelines, knowledge graphs, ML benchmarks, AI agents." width="100%">
</p>

<h1 align="center">Hi, I'm Taneeshk 👋</h1>

<p align="center">
  <b>M.Sc. Data &amp; Knowledge Engineering student at OVGU Magdeburg.</b><br>
  I build data pipelines, AI agents and ML benchmarks in Python.
</p>

<p align="center">
  📍 Magdeburg, Germany · 🔬 Research Assistant at OVGU · 🟢 Open to Werkstudent, internship and HiWi roles in data, ML and AI
</p>

<p align="center">
  <a href="https://taneeshkportfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-taneeshkportfolio.vercel.app-ea580c?style=flat-square" alt="Portfolio"></a>
  <a href="https://taneeshkportfolio.vercel.app/Taneeshk_Patel_CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-374151?style=flat-square" alt="CV (PDF)"></a>
  <a href="https://www.linkedin.com/in/taneeshk-patel"><img src="https://img.shields.io/badge/LinkedIn-taneeshk--patel-0A66C2?style=flat-square" alt="LinkedIn"></a>
  <a href="mailto:taneeshkpatel0812@gmail.com"><img src="https://img.shields.io/badge/Email-taneeshkpatel0812%40gmail.com-374151?style=flat-square" alt="Email"></a>
</p>

---

## Highlights

- 🥈 **2nd prize, MedTech & More Hackathon Magdeburg 2026** with CohortLens (team of 5)
- 🥇 **National winner, Smart India Hackathon 2023** (1st place)
- 🥇 **1st prize, TechExhibit-25**
- 🔀 **7 merged open-source pull requests:** [6 to pytorch-ood](https://github.com/kkirchheim/pytorch-ood/pulls?q=is%3Apr+author%3Ataneeshk12+is%3Amerged), a PyTorch library for out-of-distribution detection, and [1 to dbt-utils](https://github.com/dbt-labs/dbt-utils/pull/1231), dbt Labs' utility package for dbt (NULL tests for `deduplicate`)
- 📄 **Publication:** "Optimizing ASR for Low-Resource Languages", ICON-AI-SMT'25 (top 30 of 136 teams from 8 countries)

## Experience

| Role | Where | When |
|---|---|---|
| **Research Assistant.** Out-of-distribution detection with PyTorch: benchmarking methods (AUROC, FPR95) and contributing to pytorch-ood | Otto-von-Guericke-Universität Magdeburg | Sep 2026 – now |
| **AI Engineer Intern.** Shipped 3 production AI web apps with CI/CD (TypeScript, Next.js, LLM APIs), including the [TruProMart](https://www.trupromart.com/) marketplace | TheProductWorks, India | Aug 2025 – Mar 2026 |
| **ML Research Intern.** Fine-tuned transformer models (PyTorch, Hugging Face) on 50,000+ document pairs | NTRO, Government of India | Jun – Sep 2024 |

## Featured projects

### ⚡ [Electricity Market Germany](https://github.com/taneeshk12/electricity-market-germany)

What drives electricity prices in Germany? A tested pipeline from public grid data to an AI analytics agent:
**SMARD API → Python ETL → PostgreSQL star schema → dbt → MCP server → Streamlit**

- 74 dbt tests and 58 pytest tests (85% coverage), with CI on GitHub Actions
- Text-to-SQL agent on an MCP server with 4 read-only tools and a semantic layer of 11 metrics
- 50-question benchmark: 95% correct results with the semantic layer vs. 65% without (single run, self-written questions)

`Python` `PostgreSQL` `dbt` `MCP` `Groq` `Streamlit` `GitHub Actions` `Power BI`

### 🩻 CohortLens · 2nd prize, MedTech & More Hackathon Magdeburg 2026

A privacy-first research pre-screening tool. A researcher asks a question in plain language and gets a patient list from radiology reports (RIS) and images (PACS), with each match backed by a quoted line from the source report. A doctor confirms the final list.

- Built across the full stack in a team of 5: the Python cohort pipeline with DICOM checks, the privacy layer (HMAC-SHA256 pseudonyms, date shifting, a leak check) and the React web app
- Patient data stays local: only the question goes to the cloud, and a local MedGemma model verifies each patient
- Built and demoed on a sample of hospital-system data. [More on my portfolio](https://taneeshkportfolio.vercel.app/projects)

`Python` `TypeScript` `React` `n8n` `OpenAI` `MedGemma / Ollama` `DICOM`

### More projects

| Project | What it is | Stack |
|---|---|---|
| [Aegis Intelligence](https://github.com/taneeshk12/aegis-intelligence) | Real-time geopolitical events (GDELT) streamed into a Neo4j knowledge graph, with Louvain communities, PageRank and anomaly detection | Python · Kafka · Neo4j · FastAPI · Docker Compose |
| [HedgeBench](https://github.com/taneeshk12/hedgebench) | Reproducible benchmark for option-hedging strategies, from Black-Scholes to deep hedging, on simulated and real market data. On PyPI: `pip install pyhedgebench` | Python · PyTorch · pytest |
| [Quant Projects](https://github.com/taneeshk12/quant-projects) | Deep hedging and a Monte Carlo pricing engine, tested on 20 years of SPY/VIX data and 67 real Bitcoin options. [Live demo](https://taneeshk12.github.io/quant-projects/deep_hedging/demo/) | Python · PyTorch · NumPy |
| [Hörbar](https://github.com/taneeshk12/hoerbar) | Chrome extension that turns German YouTube videos into listening quizzes and Anki-ready vocabulary (der/die/das, plurals) | JavaScript · Chrome MV3 · Groq |
| [DB Transfer Reliability](https://github.com/taneeshk12/db-transfer-reliability) | How likely am I to miss my connection? Delay and transfer risk at six major German rail hubs (work in progress) | Python · PostgreSQL · Docker |
| [OmniHealth Diagnostics](https://github.com/taneeshk12/AI_based_Hospital_Triage_System_Group-25) | Multi-agent clinical triage prototype with a RAG symptom chatbot and SHAP explanations | Python · XGBoost · FAISS · Flask · React |

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,postgres,pytorch,sklearn,fastapi,flask,react,nextjs,nodejs,supabase,docker,githubactions,aws,vercel,git&perline=9" alt="Python, TypeScript, JavaScript, PostgreSQL, PyTorch, scikit-learn, FastAPI, Flask, React, Next.js, Node.js, Supabase, Docker, GitHub Actions, AWS, Vercel, Git">
</p>

**Data:** PostgreSQL · dbt · Neo4j · Kafka · Power BI · star-schema modelling · data-quality tests<br>
**ML and AI:** PyTorch · Hugging Face Transformers · scikit-learn · XGBoost · RAG (FAISS, ChromaDB) · LangChain · text-to-SQL · MCP · Ollama · n8n<br>
**Languages I speak:** English (C1) · German (A2)

---

<p align="center">
  Hiring a Werkstudent or HiWi in Magdeburg or remote? <a href="mailto:taneeshkpatel0812@gmail.com">Email me</a> or connect on <a href="https://www.linkedin.com/in/taneeshk-patel">LinkedIn</a>.
</p>