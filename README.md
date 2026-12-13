# Mouaid Marzouki

Software engineering student at the Faculty of Sciences of Bizerte, Tunisia (graduating 2028). I build machine learning systems and the backends that serve them, with a focus on speech and language AI for Tunisian Darija.

**Looking for a machine learning engineering internship for June to August 2027.** Open to relocation and remote.

[Portfolio](https://mouaid.tech) · [LinkedIn](https://www.linkedin.com/in/mouaidmarzouki) · [Hugging Face](https://huggingface.co/mouaidMrz) · [Email](mailto:marzoukimouaid.mm@gmail.com)

## Featured work

### [TunCall](https://github.com/marzoukimouaid/tuncall): speech and language AI for Tunisian Darija support calls

Takes a recorded customer-support call and returns a structured record: who spoke, what was said, intent, entities, sentiment and a summary. [Live demo](https://tuncall.vercel.app)

- Fine-tuned **[MouaidASR](https://huggingface.co/mouaidMrz/mouaid-asr)** (Whisper large-v3-turbo with LoRA) on 128 hours of public Tunisian speech. It reaches **26.6% word error rate, against 37.2%** for the strongest public Darija model.
- Full call pipeline: speaker diarization, speech recognition, intent and entity models (Qwen3 4B, QLoRA), sentiment (MARBERTv2) and LLM-written summaries.
- Served with FastAPI, a PostgreSQL job queue, a GPU worker and a React dashboard on Docker Compose, tested in GitHub Actions CI and tracked with MLflow.

### [REVI](https://github.com/marzoukimouaid/REVI): AI pull request review platform

- Multi-agent LLM pipeline (LangChain, LangGraph) that reviews security, quality, performance and architecture, and returns structured findings, a verdict and a risk score for each pull request.
- Flask backend with GitHub OAuth, HMAC-verified webhooks and revocable JWTs, plus a React and TypeScript dashboard with live WebSocket updates.

### [JSONExtract](https://github.com/marzoukimouaid/invoice_ocr): invoice data to JSON

- Two extraction engines: Tesseract OCR with OpenCV preprocessing, or a vision LLM (Llama 3.2 Vision through Ollama).
- FastAPI backend, React frontend and SQLite storage.

## Experience

| Role | Company | Dates |
|---|---|---|
| Full-Stack Developer Intern | Axess Logistique, Tunis | Jun 2026 to Jul 2026 |
| Backend Developer Intern | INSAT Junior Enterprise, Tunis | Jul 2025 to Aug 2025 |
| AI & Backend Developer Intern | MajestEYE, Jendouba | Jun 2025 to Jul 2025 |

## Tech stack

| Area | Tools |
|---|---|
| Machine learning | PyTorch, Hugging Face Transformers, PEFT (LoRA, QLoRA), MLflow |
| LLM apps and agents | LangChain, LangGraph, Ollama, Qwen3, Llama |
| Speech and NLP | Whisper, pyannote, text classification, NER, sentiment analysis, OCR |
| Languages | Python, TypeScript, JavaScript, SQL |
| Backend | FastAPI, NestJS, Flask, REST, WebSocket, JWT, OAuth, RBAC |
| Data | PostgreSQL, MySQL, SQLite, Redis, SQLAlchemy, Prisma |
| Frontend | React, Next.js, Vite |
| DevOps | Docker, Docker Compose, Nginx, GitHub Actions, Vercel, pytest, Jest |

## Certifications

DataCamp: Data Scientist · Data Scientist Associate · Data Analyst Associate (2025)
