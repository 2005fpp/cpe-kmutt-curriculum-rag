# 🤖📚 Lab 1: RAG Chatbot for CPE KMUTT Curriculum

**👤 Author:** Phoorin Chinphuad (66070501043)

This project implements a **Retrieval-Augmented Generation (RAG) chatbot** designed to answer questions specifically about the **Computer Engineering (CPE)** curriculum at **King Mongkut's University of Technology Thonburi (KMUTT)**.

---

## 🛠️ Technologies Used

* 🧠 **Language Model**: Google Gemini 2.5 Flash
* 🗂️ **Vector Database**: Vertex AI RAG Engine (managed)
* 🔎 **Embeddings**:

  * `text-embedding-005`
  * `text-multilingual-embedding-002`
* ☁️ **Data Storage**: Google Cloud Storage (GCS)
* 🧩 **Frameworks**:

  * Vertex AI SDK for Python
  * Google Gen AI SDK

---

## 🏗️ System Architecture

The project follows a standard **RAG workflow**:

### 1️⃣ Document Ingestion 📥

PDF files are uploaded to a **GCS bucket** and imported into a **Vertex AI RAG Corpus**.

### 2️⃣ Chunking ✂️

Documents are split into:

* 📏 **1024-token chunks**
* 🔁 **100-token overlap** (to preserve contextual continuity)

### 3️⃣ Retrieval 🔍

When a user submits a query:

* The system retrieves the **Top 10 most relevant chunks**
* Ranking is based on **vector similarity search**

### 4️⃣ Generation ✨

* Retrieved context + user query are passed to **Gemini 2.5 Flash**
* A strict system instruction ensures the model answers **ONLY based on the provided documents**
* ❌ No hallucinations
* ✅ Grounded responses

---

## ⚙️ Setup Instructions

### ✅ Prerequisites

* A **Google Cloud Platform (GCP)** project
* Vertex AI API enabled
* Curriculum PDF files uploaded to a GCS bucket

### 📦 Installation

```bash
pip install --upgrade google-cloud-aiplatform google-genai
```

### 🌍 Environment Configuration

Update the following variables in your notebook:

* 🆔 `PROJECT_ID` → Your GCP Project ID
* 📍 `LOCATION` → Region (e.g., `asia-southeast1`)
* 📂 `GCS_URIS` → List of PDF file paths in GCS

---

## 🧪 Evaluation

### 📊 Part I: Response Quality Assessment

The chatbot was evaluated using **17 test queries**, categorized into:

* ✔️ **Fact-Check** — Verifying correctness
* 🚫 **Out-of-Bounds** — Detecting questions outside the documents
* ❓ **Ambiguity** — Handling unclear or underspecified queries

---

### 🎯 Part II: Retrieval Performance (Recall@10)

This evaluation measures:

* 📌 Whether the correct *Ground Truth* passage
* 🔎 Appears within the **Top 10 retrieved chunks**
* 🧠 Compares performance between embedding models

---

Built specifically for the **CPE curriculum at KMUTT**, ensuring accurate and document-grounded academic assistance 🎓✨