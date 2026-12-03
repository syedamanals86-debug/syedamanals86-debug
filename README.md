<div align="center">

# Syeda Rana Manal

**AI Solutions & LLM Evaluation Engineer**  
LLM Evaluation · Agentic AI (MCP) · Retrieval-Augmented Generation (RAG) · Applied Computer Vision

[![LinkedIn](https://shields.io)](https://linkedin.com)
[![Email](https://shields.io)](mailto:syedamanals86@gmail.com)
[![GitHub](https://shields.io)](https://github.com)

</div>

---

## Overview

Computer Science graduate (B.E., VTU, 2026) focused on designing, evaluating, and deploying reliable AI systems. My work centers on **Large Language Model (LLM) evaluation, Retrieval-Augmented Generation (RAG), and multi-agent workflows**—with an emphasis on measuring retrieval faithfulness, refusal accuracy, and latency on constrained hardware before shipping containerized solutions.

- **Core Focus:** LLM Evaluation Harnesses, Multi-Agent Systems (MCP), Local RAG Pipelines, Applied Computer Vision
- **Experience:** AI/ML Intern at Era Foundation (ComedKares) — dataset curation, CNN modeling, evaluation, and multilingual web deployment
- **Location:** Dammam, Saudi Arabia · Open to Remote Roles

---

## Selected Projects

### 1. [Private PDF Chatbot (RAG) & Automated Evaluation Harness](https://github.com/RAG-Private-pdf-chatbot)
A fully local document Q&A system enabling offline PDF querying with page-level citations and automated regression testing.
- **Architecture:** Sentence-aware chunking (1,000 chars, 200-char overlap), 384-dim `all-MiniLM-L6-v2` embeddings, dual query rewriting, and Qdrant vector retrieval exposed via a 7-endpoint FastAPI service and Streamlit UI.
- **Evaluation & Optimization:** Built an automated evaluation harness tracking retrieval hit rate, answer keyword score, faithfulness, refusal accuracy, and latency; benchmarked three local LLMs (`llama3.2:3b`, `llama3.2:1b`, `gemma3:1b`) on 2 GB VRAM to achieve a **2.7x inference speedup** (8.13 tokens/sec).
- **Stack:** `Python` · `FastAPI` · `Qdrant` · `Ollama` · `Sentence-Transformers` · `Streamlit` · `Docker Compose`

---

### 2. [Agentic AI Codex Workflows — Multi-Agent Job & Company Research Pipeline](https://github.com/agent-ai-codex-workflows)
A collaborative two-agent workflow (Company Research Agent + Job Application Agent) built with Gemini API, Codex CLI, and Model Context Protocol (MCP) servers.
- **Workflow Automation:** Connects Firecrawl, Notion, and Gmail MCP servers to scrape live job postings, verify active openings, log structured descriptions and statuses in Notion, draft and send company outreach emails, and monitor incoming replies.
- **Guardrails & Reliability:** Implemented human-in-the-loop approval gates before external tool execution and enforced strict primary-source grounding to eliminate fabricated company details.
- **Stack:** `Gemini API` · `Codex CLI` · `Model Context Protocol (MCP)` · `Notion MCP` · `Firecrawl MCP` · `Gmail MCP`

---

### 3. [PlateScope — Automated License Plate Detection & OCR Pipeline](https://github.com/License_plate_recg)
An end-to-end computer vision pipeline for detecting vehicle license plates and extracting plate numbers from uploaded video streams.
- **Model Performance:** Fine-tuned a custom YOLOv11n detector paired with EasyOCR, achieving **97.5% mAP@50** (98.4% precision, 95.2% recall) across video uploads up to 500 MB.
- **Deployment:** Built a modular CLI and Flask web application backed by MySQL with tunable OCR confidence thresholds, plate deduplication, and CSV export.
- **Stack:** `Python` · `YOLOv11` · `EasyOCR` · `OpenCV` · `Flask` · `MySQL`

---

### 4. [Cryptocurrency Risk Management & Price Prediction System](https://github.com/crypto-risk-management-and-prediction)
A multi-asset market analytics and risk-modeling dashboard tracking the top 100 cryptocurrencies in real time.
- **Forecasting & Risk Metrics:** Trained a 100-tree Random Forest Regressor on 17 lagged and technical features (SMAs, RSI) evaluated via RMSE, MAE, and R², alongside portfolio risk analytics for 95% Value at Risk (VaR), Sharpe Ratio, and Maximum Drawdown.
- **Data Ingestion:** Engineered a resilient multi-API ingestion layer (CoinGecko, CryptoCompare, Fear & Greed Index) with rate-limit fallback handling.
- **Stack:** `Python` · `Scikit-learn` · `Pandas` · `NumPy` · `Streamlit` · `Plotly`

---

### 5. [Plant Disease Diagnosis System](https://github.com/Plant_disease_diagnosis_system)
A deep learning diagnostic application trained on 60,000+ leaf images to identify crop diseases and recommend treatments.
- **Modeling & Interface:** Built and evaluated a TensorFlow/Keras CNN achieving **~90% validation accuracy**, deployed via a Flask web interface supporting English, Hindi, Urdu, and Kannada.
- **Stack:** `Python` · `TensorFlow` · `Keras` · `NumPy` · `Flask`

---

## Technical Skills

| Domain | Technologies & Methods |
| :--- | :--- |
| **LLMs & Agentic AI** | Gemini API, Ollama, RAG, Model Context Protocol (MCP), Codex CLI, Prompt Engineering, Sentence-Transformers |
| **Evaluation & Guardrails** | Automated Evaluation Harnesses, Faithfulness, Retrieval Hit Rate, Refusal Accuracy, Latency Benchmarking, WER/CER, Human-in-the-Loop Guardrails |
| **Machine Learning & Vision** | PyTorch, TensorFlow, Keras, Scikit-learn, OpenCV, YOLOv11, EasyOCR, Pandas, NumPy |
| **Backend, Databases & MLOps** | FastAPI, Flask, Streamlit, Qdrant, MySQL, Docker, Docker Compose, Git, Linux, pytest |
| **Languages** | Python, SQL, C++, C, Java, JavaScript |

---

## Education & Certifications

- **B.E. in Computer Science and Engineering** · Visvesvaraya Technological University *(2022 – 2026 · CGPA: 8.85)*
- **Certifications:** Agentic AI (Internshala) · Python Programming (Udemy)
