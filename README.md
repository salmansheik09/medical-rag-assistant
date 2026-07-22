<h1 align="center">🩺 Medical RAG Assistant</h1>
<h3 align="center">A local, explainable Retrieval-Augmented Generation system for healthcare Q&A</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dataset-50k%2B%20Medical%20Q%26A-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Retrieval-FAISS%20Semantic%20Search-9cf?style=flat-square"/>
  <img src="https://img.shields.io/badge/Inference-Local%20%26%20Private-brightgreen?style=flat-square"/>
</p>

---

## 📌 Overview

The **Medical RAG Assistant** is a domain-specific Question Answering system designed to provide accurate, trustworthy, and explainable answers to medical queries. It pairs a **local Large Language Model** with a **vector-based retrieval system** to ground responses in verified medical sources — reducing the hallucinations and misinformation common in general-purpose AI.

---

## 🚀 Problem Statement

Accessing reliable, structured medical information is difficult for patients and professionals alike, and general AI models can produce misleading or hallucinated answers to medical questions.

**Goal:** build a domain-specific assistant that uses verified, up-to-date medical datasets, provides explainable and context-grounded answers, and runs locally for data privacy and fast response times.

---

## 💡 Solution

A **Retrieval-Augmented Generation (RAG)** pipeline that:

1. Loads and preprocesses a **Medical QA dataset** from Hugging Face.
2. Ingests the latest **Clinical Practice Guidelines (CPGs)**, medical journals, and peer-reviewed research papers (PDF).
3. Generates **semantic embeddings** with SentenceTransformers.
4. Stores embeddings in a **FAISS** index for fast similarity search.
5. Retrieves relevant context for each query.
6. Passes context + query to a **local LLM (Med-Qwen2-7B-GGUF)** for answer generation.
7. Delivers results through a **Streamlit** web interface.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| **Data & Sources** | Hugging Face Medical QA · Clinical Practice Guidelines · Journals & research papers (PDF) |
| **Embeddings** | SentenceTransformers |
| **Vector Store** | FAISS |
| **LLM** | Med-Qwen2-7B-GGUF (local via llama-cpp / transformers) |
| **Frontend** | Streamlit |
| **Backend** | Python · pandas · transformers · sentence-transformers · faiss · pypdf |

---

## 📂 System Architecture

- **Data Layer** – Medical QA dataset + latest CPGs, journals, and research papers.
- **Embedding & Retrieval Layer** – SentenceTransformers + FAISS.
- **LLM Layer** – Med-Qwen2-7B-GGUF.
- **Application Layer** – Streamlit frontend with adjustable parameters (Top-k, temperature, max tokens).

---

## 📊 Results

- 📚 Processed **50,000+ medical Q&A pairs** plus multiple up-to-date CPGs and research publications.
- ⚡ Delivered **real-time, context-grounded answers** based on current medical knowledge.
- 🔍 Provided **explainable and relevant** responses across a wide range of medical questions.

---

## 📦 Installation & Usage

```bash
# Clone the repository
git clone https://github.com/Salmansk1201/medical-rag-assistant.git
cd medical-rag-assistant

# Install dependencies
pip install -r requirements.txt

# Run the Streamlit app
streamlit run app.py
```

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use and modify it for your own work.
