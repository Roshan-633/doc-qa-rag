# Decisions

## D-001 · 2026-12-03 · Rebuild the project from scratch
- Decision: Write a new project (doc-qa-rag) from scratch; make the old QA-chatbot repo private.
- Alternatives: Refactor the old code.
- Why: The old code was based on a public tutorial, so it was not my own work. A rebuild lets me design it myself and add evaluation and English/Japanese support.

## D-002 · 2026-12-03 · Environment: venv + pip, Python 3.13
- Decision: Use Python's built-in venv with pip, Python 3.13 (the same version as my other projects).
- Alternatives: conda, uv.
- Why: venv is built into Python, so there is nothing extra to install or explain. Docker and Colab also install with pip from requirements.txt, so one setup works everywhere. All the compiled libraries likely needed (faiss-cpu, PyMuPDF, fugashi, torch, numpy, pandas) have prebuilt Python 3.13 Windows wheels (checked on PyPI).

## D-003 · 2026-12-03 · Plain Python instead of LangChain (LangChain-ready)
- Decision: Build the pipeline with the libraries directly. Chunks use LangChain's document shape (page_content + metadata), and retriever/LLM/pipeline have clean interfaces, so a LangChain adapter can be added later if needed.
- Alternatives: Build on LangChain.
- Why: I can explain every line; I keep full control over page metadata and Japanese tokenization; fewer dependencies; easier to debug and test. LangChain does not help with the slowest parts of this project (eval set, grading, Japanese handling).

## D-004 · 2026-12-03 · Laptop is the main machine; Colab only for heavy jobs
- Decision: Develop and run everything on my laptop (CPU). Use free Colab GPU only for heavy jobs (large embedding models, local-LLM eval runs, OCR).
- Alternatives: Develop entirely in Colab.
- Why: The final app must run on a normal CPU machine, and Colab runtimes reset. Every results row records the hardware it ran on, because Colab GPU latency is not comparable to laptop CPU latency.