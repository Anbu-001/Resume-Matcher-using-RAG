# Resume Matcher – RAG-Powered ATS Assistant

## Overview

Resume Matcher is an AI-driven assistant that screens resumes against job descriptions using a Retrieval-Augmented Generation (RAG) workflow. It parses PDF/DOCX files, extracts relevant text, builds vector embeddings, retrieves supporting context, and generates explainable match summaries through Groq LLMs. The project provides both command-line and FastAPI interfaces for automation and integration.

## Key Features

- **Document parsing** for resumes and job descriptions (PDF/DOCX).
- **Skill extraction and ATS scoring** to highlight matched/missing skills.
- **RAG pipeline** that stores embeddings and retrieves context via ChromaDB.
- **LLM reasoning** (Groq) for concise bullet-point explanations.
- **CLI, Streamlit, and FastAPI** entry points to suit different workflows.

## Project Structure

```
RM Bot/
├─ config/
│  └─ settings.py           # Paths, environment variables, model configuration
├─ data/
│  ├─ resumes/              # Source resume files (PDF/DOCX)
│  ├─ job_desc/             # Source job descriptions (PDF/DOCX)
│  └─ processed/
│     ├─ text/              # Parsed plain-text exports produced by the pipeline
│     └─ chroma/            # Persisted ChromaDB embeddings
├─ hr_a/
│  └─ hr.py                 # Core evaluator combining skills, ATS score, and reasoning
├─ modules/
│  ├─ embeddings/           # SentenceTransformer wrapper
│  ├─ job_matching/         # Skill extractor, ATS scoring, and RAG-enabled reasoning
│  ├─ pipelines/            # RAG preprocessing/embedding and analysis pipelines
│  ├─ vectordb/             # ChromaDB persistence layer
│  └─ api/                  # FastAPI application exposing analysis endpoints
├─ rm.py                    # CLI agent for local screening
├─ rmapp.py                 # Streamlit UI (optional front-end)
└─ requirements.txt         # Python dependencies
```

## Prerequisites

- Python 3.10+
- pip / virtualenv (recommended)
- Groq API key (`GROQ_API_KEY`)
- Optional: Hugging Face token (`HF_TOKEN`) for faster model downloads

## Installation & Setup

1. **Create and activate a virtual environment** (recommended):

   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   ```

2. **Install dependencies**:

   ```powershell
   pip install -r requirements.txt
   ```

3. **Configure environment variables** in a `.env` file placed at the project root:

   ```dotenv
   GROQ_API_KEY=your_groq_api_key
   # Optional overrides
   EXPLAIN_MATCH_JOB_SAMPLE="Example job description"
   EXPLAIN_MATCH_RESUME_SAMPLE="Example resume"
   HF_TOKEN=your_hf_token
   ```

4. **Place your documents**:

   - Add resume files (PDF/DOCX) to `data/resumes/`.
   - Add job description files (PDF/DOCX) to `data/job_desc/`.

