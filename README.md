<div align="center">

<img src="assets/ResearchIntelAI_Banner.svg" alt="ResearchIntel AI — Project 17" width="100%" />

# 📊 ResearchIntel AI
### Multi-Agent Investment Research & Financial Intelligence Platform

**PROJECT 17 / 92 · GENAI & AGENTIC AI 02 / 15 · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-CPU-3776AB?style=for-the-badge&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-Native_PASS-7C3AED?style=for-the-badge&logo=langchain&logoColor=white) ![Qwen 0.5B](https://img.shields.io/badge/Qwen_0.5B-Inference_PASS-EA580C?style=for-the-badge) ![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?style=for-the-badge&logo=pandas&logoColor=white)

![NumPy](https://img.shields.io/badge/NumPy-Calculations-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Tests](https://img.shields.io/badge/Tests-84_PASS-16A34A?style=for-the-badge) ![Failures](https://img.shields.io/badge/Failures-0-16A34A?style=for-the-badge) ![Optional](https://img.shields.io/badge/Optional-2_SKIP-D97706?style=for-the-badge)

![Audits](https://img.shields.io/badge/Audits-18%2F18-059669?style=for-the-badge) ![Claims](https://img.shields.io/badge/Claims-72-2563EB?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-2_routes-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-6_tabs-EA580C?style=for-the-badge&logo=gradio&logoColor=white)

![Former Service](https://img.shields.io/badge/Former_Service-Govt_of_India-FF9933?style=for-the-badge) ![Former Service](https://img.shields.io/badge/Former_Service-Ordnance_Factories-138808?style=for-the-badge)

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**  
Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Chennai (Pursuing)**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp) [![Repository](https://img.shields.io/badge/Project_17-ResearchIntel_AI-7C3AED?style=for-the-badge&logo=github)](https://github.com/narenmrkp/nn-MCA-92Projects-Project17-ResearchIntelAI)

</div>


> Independent personal portfolio; former government service is biographical, not official endorsement. Author emblem images use the exact Project 91 reference URLs, inspected on 15 December 2026; GitHub proxy rendering has not been verified. The emblems identify former employment only. Actual Colab execution: 15 December 2026 (IST), 84 PASS / 0 FAIL / 2 SKIP.

---
## 🟣 Executive summary & business requirements
ResearchIntel AI orchestrates a bounded multi-role research workflow using native LangGraph. It analyzes fictional quarterly statements and price series, applies transparent risk rules, simulates revenue shocks, checks evidence and publishes source-cited research briefs. Local Qwen selects report emphasis; financial claims are computed deterministically and preserved. No real securities, trade execution or financial recommendations are provided.

| Requirement | Implemented approach |
|---|---|
| Financial intelligence | Revenue, YoY growth, margins, debt/equity and free cash flow |
| Market intelligence | Price return, annualized sample volatility and maximum drawdown |
| Peer comparison | Same-sector financial fundamentals |
| Scenario analysis | Static 40% fixed / 60% variable cost assumption; 5%, 15%, 30% revenue shocks |
| Evidence assurance | Scoped citations, reconciled values, conditional quarantine |
| Delivery | FastAPI TestClient and six-tab Gradio dashboard |

## 🔵 System architecture
```mermaid
flowchart TD
 A[Research request] --> P[Planner]
 P --> F[Financial Analyst]
 F --> M[Market Analyst]
 M --> R[Risk Analyst]
 R --> E[Evidence Auditor]
 E -->|PASS| W[Research Writer / Qwen emphasis]
 E -->|FAIL| Q[Quarantine / Withhold report]
 W --> U[Gradio / FastAPI]
 Q --> U
 classDef purple fill:#e9ddff,stroke:#7c3aed,color:#171717;
 classDef gold fill:#ffe6a5,stroke:#d97706,color:#171717;
 classDef green fill:#c7f9de,stroke:#059669,color:#171717;
 classDef red fill:#ffd4d4,stroke:#dc2626,color:#171717;
 class A,P gold;
 class F,M,R,E purple;
 class W,U green;
 class Q red;
```
[Native graph export](evidence/architecture.mmd)

## 🟢 Actual Colab execution
| Metric | Result |
|---|---:|
| Fictional companies / sectors | 6 / 3 |
| Quarterly financial rows | 48 |
| Price observations | 600 |
| Native research runs audited | 18/18 |
| Cited claims | 72 |
| Automated tests | 84 PASS / 0 FAIL / 2 SKIP |
| Executed tests pass rate | 100% (84/84) |
| Full suite pass proportion | 97.67% (84/86) |
| Recorded elapsed time | 76.2 s |
| Deterministic graph mean / median | 17.12 / 14.53 ms |
| Qwen writer node example | 6.79 s |
| Evidence manifest | 14/14 SHA-256 matches |

## 🟠 Financial intelligence & scenario results
Amounts are fictional INR millions; data as of 2026-09-30. Risk counts are heuristic indicators, not probabilities.

| Company | YoY growth % | Margin % | Volatility % | Risk flags | Mild NI | Moderate NI | Severe NI |
|---|---:|---:|---:|---:|---:|---:|---:|
| NOVA-LAB | 16.00 | 18.38 | 23.16 | 0/5 | 28.30 | 19.17 | 5.49 |
| ORBIT-LAB | 10.00 | 12.37 | 33.97 | 0/5 | 12.22 | 6.43 | -2.27 |
| CEDAR-LAB | 6.00 | 15.38 | 42.57 | 2/5 | 23.95 | 14.82 | 1.13 |
| VOLT-LAB | -2.00 | 6.38 | 63.48 | 4/5 | 4.98 | -0.23 | -8.05 |
| ATLAS-LAB | 12.00 | 20.38 | 15.31 | 0/5 | 25.18 | 17.78 | 6.67 |
| PULSE-LAB | 3.99 | 9.38 | 42.11 | 1/5 | 7.27 | 2.60 | -4.41 |

The severe shock produces simulated losses for ORBIT, VOLT and PULSE. VOLT also has negative net income in the moderate scenario. These are sensitivity experiments, not forecasts. The simple cost model excludes dynamic financing, tax and operational responses.

## 🟡 Evidence auditor and local LLM
- Invalid citation fixture: `UNKNOWN` rejected; graph reached Quarantine and withheld normal research report (T070–T071 PASS).
- Local Qwen: T082–T084 PASS; constrained emphasis engine selected, claims equal to deterministic example.
- Groq and Tavily: T085–T086 SKIP, disabled by default; no live provider call made.
- External web context, if enabled, remains separate from synthetic calculations.

## 🔐 REST API contract
| Method / endpoint | Observed behavior |
|---|---|
| GET `/health` | Synthetic engine health |
| POST `/research` | Authorized audited report; missing/wrong token 401; invalid symbol/scenario 422 |

FastAPI tests ran in-process with TestClient, not on a separately deployed production API. Demo token is runtime-only; Gradio share is temporary.

## ✅ Automated test evidence
| Test range | Scope | Result |
|---|---|---|
| T001–T015 | Data integrity, native graph, known market fixtures | 15 PASS |
| T016–T069 | Six company-specific reconciliation groups | 54 PASS |
| T070–T081 | Quarantine, focus, API and disabled context | 12 PASS |
| T082–T084 | Local Qwen | 3 PASS |
| T085–T086 | Optional live Groq / Tavily | 2 SKIP |

[All 86 test records](evidence/tests/test_results.csv) · [Independent reconciliation](evidence/independent_verification.json) · [Benchmark](evidence/metrics/benchmark.csv) · [Report exports](evidence/metrics/benchmark_reports.json) · [Local Qwen](evidence/models/local_example.json) · [Quarantine](evidence/tests/quarantine_example.json) · [API examples](evidence/api/response_examples.json) · [OpenAPI](evidence/api/openapi.json) · [Run summary](evidence/metrics/run_summary.json)

## 🟣 Gradio screenshot gallery — actual user execution
All six tabs are demonstrated across seven screenshots. Local Qwen inference is evidenced by the JSON export and tests rather than a dedicated UI screenshot.

### 01 · NOVA-LAB moderate scenario, research brief and charts

![NOVA-LAB moderate scenario, research brief and charts](Project-17-Screenshots/Project-17.1.webp)

### 02 · API schema, run summary and native graph

![API schema, run summary and native graph](Project-17-Screenshots/Project-17.2.webp)

### 03 · Automated tests and evidence download

![Automated tests and evidence download](Project-17-Screenshots/Project-17.3.webp)

### 04 · Source data inventory

![Source data inventory](Project-17-Screenshots/Project-17.4.webp)

### 05 · Agent trace and 18 research benchmarks

![Agent trace and 18 research benchmarks](Project-17-Screenshots/Project-17.5.webp)

### 06 · Financial and risk analytics, peer comparison

![Financial and risk analytics, peer comparison](Project-17-Screenshots/Project-17.6.webp)

### 07 · CEDAR-LAB severe stress scenario

![CEDAR-LAB severe stress scenario](Project-17-Screenshots/Project-17.7.webp)

## 🟢 Repository contents & reproducibility
- `assets/` — project banner; author emblems are loaded from the Project 91 image URLs.
- `Project-17-Screenshots/` — all seven supplied images.
- `evidence/` — original exported data, benchmark, reports, API, tests, graph and integrity manifest plus independent verification.
- `Project17_ResearchIntelAI_Execution_Report.html` — standalone visual report.
- Original Python and single-cell Colab notebook remain private and available for recruiter review on request. Run in Colab CPU with default local model enabled; optional external providers require explicit opt-in and credentials.

## 🔴 Scope and limitations
Controlled research workflow, not autonomous securities research or a financial advisory product. Fictional six-company dataset, short price history, simplified static cost model, deterministic report text with optional LLM emphasis. No production authentication, live market feed, broker integration or validated external provider calls. Independent review recomputed arithmetic and checked exported citations and hashes, not a second model or graph execution.
