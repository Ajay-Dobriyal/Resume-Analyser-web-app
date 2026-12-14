<div align="center">
  <h1>AI Resume Analyzer</h1>
  <p><strong>Compare a resume with a role and surface useful next steps.</strong></p>
  <p>
    <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
    <img alt="RAG" src="https://img.shields.io/badge/RAG-635BFF?style=for-the-badge">
    <img alt="FAISS" src="https://img.shields.io/badge/FAISS-2563EB?style=for-the-badge">
  </p>
</div>

---

## Overview

Upload a resume PDF, add a job description, and review an AI-generated analysis. The FastAPI service extracts and chunks resume text, indexes it for retrieval, and uses that context when analyzing a role.

## Request flow

```text
Resume PDF  ->  Text extraction  ->  Chunking and retrieval  ->  Job description  ->  Analysis
```

## Start the application

Install the project dependencies in your Python environment, then run:

```bash
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000` to use the interface.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/` | Resume analyzer interface |
| `POST` | `/upload` | Upload and index a resume PDF |
| `POST` | `/analyze` | Analyze the indexed resume against a job description |

## Project structure

| Path | Purpose |
| --- | --- |
| `templates/` | Web interface |
| `api/` | FastAPI routes |
| `ingestion/`, `processing/` | PDF text extraction and chunking |
| `retrieval/`, `vectorstore/` | Context retrieval and vector storage |
| `llm/` | Answer generation |
