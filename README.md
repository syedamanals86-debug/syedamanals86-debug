<div align="center">

<img src="https://vercel.app" alt="Syeda Rana Manal" width="100%">

<br/>

**LLM Evaluation &nbsp;•&nbsp; Multi-Agent Systems (MCP) &nbsp;•&nbsp; Retrieval-Augmented Generation (RAG) &nbsp;•&nbsp; Computer Vision**

<br/>

[![LinkedIn](https://shields.io)](https://linkedin.com)
[![Email](https://shields.io)](mailto:syedamanals86@gmail.com)
[![GitHub](https://shields.io)](https://github.com)

</div>

---

## Overview

Computer Science graduate (**B.E., VTU, 2026**) specializing in building, evaluating, and deploying production-ready AI systems. My work focuses on **Large Language Model (LLM) evaluation, multi-agent orchestration (MCP), and local RAG architectures**—measuring retrieval faithfulness, refusal accuracy, and hardware-constrained latency rather than relying on assumptions.

| Area | Details |
| :--- | :--- |
| **Core Focus** | LLM Evaluation Harnesses · Multi-Agent Workflows (MCP) · Local RAG Systems · Applied Computer Vision |
| **Experience** | AI/ML Intern, **Era Foundation (ComedKares)** — dataset curation, CNN modeling, evaluation & multilingual web deployment |
| **Availability** | Dammam, Saudi Arabia · Open to Remote AI Solutions & LLM Evaluation Roles |

---

## Selected Projects

### 1. [Agentic AI Codex Workflows — Multi-Agent Job & Company Research Pipeline](https://github.com/agent-ai-codex-workflows)
> *Collaborative two-agent system powered by Gemini API, Codex CLI, and Model Context Protocol (MCP) servers with human-in-the-loop safety gates.*

- **Multi-Agent Orchestration:** Coordinates a **Company Research Agent** and a **Job Application Agent** across **Firecrawl**, **Notion**, and **Gmail MCP servers** to scrape live listings, verify active openings, log structured statuses in Notion, draft and dispatch outreach emails, and monitor incoming replies.
- **Guardrails & Reliability:** Enforced human-in-the-loop approval gates prior to external tool execution (email dispatch, database writes) and strict primary-source grounding to eliminate fabricated company details.
- **Stack:** `Gemini API` · `Codex CLI` · `Model Context Protocol (MCP)` · `Notion MCP` · `Firecrawl MCP` · `Gmail MCP`

---

### 2. [Private PDF Chatbot (RAG) & Automated Evaluation Harness](https://github.com/RAG-Private-pdf-chatbot)
> *Offline, privacy-first document Q&A system with page-level citations and an automated regression testing suite.*

- **RAG Architecture:** Built with sentence-aware chunking (1,000 chars, 200-char overlap), 384-dim `all-MiniLM-L6-v2` embeddings, dual query rewriting, and Qdrant vector retrieval exposed via a 7-endpoint FastAPI service and Streamlit UI.
- **Evaluation & Optimization:** Engineered an automated evaluation harness measuring retrieval hit rate, answer keyword score, faithfulness, refusal accuracy, and latency; benchmarked three local LLMs (`llama3.2:3b`, `llama3.2:1b`, `gemma3:1b`) on 2 GB VRAM to achieve a **2.7x inference speedup** (8.13 tokens/sec).
- **Stack:** `Python` · `FastAPI` · `Qdrant` · `Ollama` · `Sentence-Transformers` · `Streamlit` · `Docker Compose`

---

### 3. [PlateScope — Automated License Plate Detection & OCR Pipeline](https://github.com/License_plate_recg)
> *End-to-end computer vision pipeline for real-time license plate detection and text extraction from video streams.*

- **Model Performance:** Fine-tuned a custom YOLOv11n detector paired with EasyOCR, achieving **97.5% mAP@50** (98.4% precision, 95.2% recall) across video uploads up to 500 MB.
- **System Deployment:** Built a modular CLI and Flask web application backed by MySQL with tunable OCR confidence thresholds, plate deduplication, and one-click CSV export.
- **Stack:** `Python` · `YOLOv11` · `EasyOCR` · `OpenCV` · `Flask` · `MySQL`

---

### 4. [Cryptocurrency Risk Management & Price Prediction System](https://github.com/crypto-risk-management-and-prediction)
> *Multi-asset market intelligence, 7-day forecasting, and portfolio risk analytics dashboard tracking the top 100 cryptocurrencies.*

- **Forecasting & Risk Engine:** Trained a 100-tree Random Forest Regressor on 17 lagged and technical features (SMAs, RSI) evaluated via RMSE, MAE, and R², paired with live portfolio metrics for **95% Value at Risk (VaR), Sharpe Ratio, and Maximum Drawdown**.
- **Resilient Ingestion:** Built a fault-tolerant multi-API data pipeline (CoinGecko, CryptoCompare, Fear & Greed Index) with rate-limit fallback logic.
- **Stack:** `Python` · `Scikit-learn` · `Pandas` · `NumPy` · `Streamlit` · `Plotly`

---

### 5. [Plant Disease Diagnosis System](https://github.com/Plant_disease_diagnosis_system)
> *Deep learning crop diagnostic application trained on 60,000+ leaf images with multilingual accessibility.*

- **Modeling & Deployment:** Built and evaluated a TensorFlow/Keras CNN achieving **~90% validation accuracy**, deployed as an interactive Flask web application supporting English, Hindi, Urdu, and Kannada.
- **Stack:** `Python` · `TensorFlow` · `Keras` · `NumPy` · `Flask`

---

## Technical Stack

| Category | Tools & Methodologies |
| :--- | :--- |
| **LLMs & Agentic AI** | Gemini API, Ollama, RAG, Model Context Protocol (MCP), Codex CLI, Prompt Engineering, Sentence-Transformers |
| **Evaluation & Safety** | Automated Evaluation Harnesses, Faithfulness, Retrieval Hit Rate, Refusal Accuracy, Latency Benchmarking, WER/CER, Human-in-the-Loop Guardrails |
| **ML & Computer Vision** | PyTorch, TensorFlow, Keras, Scikit-learn, OpenCV, YOLOv11, EasyOCR, Pandas, NumPy |
| **Backend, Data & MLOps** | FastAPI, Flask, Streamlit, Qdrant, MySQL, Docker, Docker Compose, Git, Linux, pytest |
| **Languages** | Python, SQL, C++, C, Java, JavaScript |

---

## Education & Certifications

- **B.E. in Computer Science and Engineering** · Visvesvaraya Technological University *(2022 – 2026 · CGPA: 8.85)*
- **Certifications:** Agentic AI (Internshala) · Python Programming (Udemy)
