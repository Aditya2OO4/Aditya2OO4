# Hi, I'm Aditya Nalla

I build real-time voice agents and tools for evaluating language models in Python. Lately I've been testing how much quality I lose when I shrink a model to run on a laptop.

📍 Pune, India · Open to Backend, AI/ML and ML Infrastructure roles

[LinkedIn](https://www.linkedin.com/in/aditya-nalla-393709256/) · [Email](mailto:naditya1412@gmail.com)

---

## What I've built

### [llmops-toolkit](https://github.com/Aditya2OO4/llmops-toolkit)

An open-source Python package for monitoring and evaluating LLM-powered applications.

I built it to understand where requests slow down, which model calls cost the most and whether changes to prompts actually improve response quality.

- Request tracing across FastAPI, Celery and LLM calls
- Token usage, latency and cost tracking
- Response quality evaluation and regression detection
- Automated quality checks in CI

**Installation**

    pip install llmops-toolkit

**Load testing results**

| Metric | Result |
|---|---:|
| Throughput | 4,000 events/sec |
| P95 ingestion latency | 45 ms |
| Refused batches | 0 |
| Test duration | 60 seconds |
| Hardware | 4 vCPU, 16 GB RAM |

[Live Demo](https://aditya2oo4.github.io/llmops-toolkit/) · [PyPI](https://pypi.org/project/llmops-toolkit/) · [Benchmark Results](https://github.com/Aditya2OO4/llmops-toolkit/blob/main/docs/load-test.md)

### [LLM Quantization Benchmark](https://github.com/Aditya2OO4/llm-quantization-benchmark)

I implemented an INT4 and INT8 quantizer from scratch in NumPy to understand what happens under the hood when we compress language models.

One interesting finding was that reducing weight reconstruction error didn't necessarily improve model quality.

- Benchmarked TinyLlama 1.1B across seven GGUF quantization levels
- Implemented block-wise quantization and activation-aware calibration
- Evaluated perplexity, memory consumption and inference speed
- Investigated continuous batching and concurrent inference
- Built reproducible experiments with 122 tests

| Custom INT4 experiment | Perplexity increase vs FP16 |
|---|---:|
| Basic symmetric quantization | +5.15% |
| Signed anchoring | +3.50% |
| Per-block scale search | +3.76% |
| Activation-aware weighting | +2.57% |

[Source Code](https://github.com/Aditya2OO4/llm-quantization-benchmark) · [Experiments & Findings](https://github.com/Aditya2OO4/llm-quantization-benchmark#experiment-1b-making-my-int4-better-one-idea-at-a-time)

---

## Open Source Contributions

### FastAPI

Investigated an exception propagation issue in Server-Sent Events (SSE) that could prevent rollback logic from executing in yield-based dependencies.

Implemented a proposed fix with regression tests covering synchronous and asynchronous endpoints, exception chaining and nested exception groups.

[Discussion #16966](https://github.com/fastapi/fastapi/discussions/16966) · [Proposed Fix](https://github.com/Aditya2OO4/fastapi/commit/0883408cd46134248e5a0d0b53add28b1d11c522) · [Regression Tests](https://github.com/Aditya2OO4/fastapi/blob/0883408cd46134248e5a0d0b53add28b1d11c522/tests/test_sse_dependency_errors.py)

### SQLAlchemy

Investigated how connection-level `stream_results` and `yield_per` execution options affect PostgreSQL write operations.

Reproduced the behaviour across two PostgreSQL drivers, discussed it with the maintainers and submitted a documentation improvement.

[Discussion #13878](https://github.com/sqlalchemy/sqlalchemy/discussions/13878) · [Pull Request #13879](https://github.com/sqlalchemy/sqlalchemy/pull/13879)

---

## Other Projects

| Project | Description |
|---|---|
| [Novessa Pitchside](https://github.com/vishit18/Novessa-Pitchside) | Multi-agent football commentary and analysis built for the Microsoft × Premier League hackathon |
| [Football Possession Modelling](https://github.com/Aditya2OO4/Novessa-MTH27) | Frame-level possession classification using LightGBM and Hidden Markov Models |
| [Multi-Agent Research Assistant](https://github.com/Aditya2OO4/multi-agent-research) | Four-agent research workflow with planning, research, verification and report generation |
| [AI Document Assistant](https://github.com/Aditya2OO4/ai-document-assistant-rag) | Retrieval-augmented document question answering |

---

## Experience

**AI/ML Intern — Encegen AI Labs**  
April 2026 – November 2026

- Reduced time to first audio in a real-time voice AI pipeline to under one second.
- Debugged concurrency issues affecting caller interruptions.
- Rebuilt skill matching and parallelized resume scoring using Celery and Redis.
- Developed document extraction pipelines for handwritten and typed Marathi documents.
- Built FastAPI backend services with authentication and role-based access control.

---

## Tech Stack

**Languages**  
Python · SQL

**Backend & Infrastructure**  
FastAPI · Flask · PostgreSQL · SQLAlchemy · Redis · Celery · Docker · WebSockets

**AI & Machine Learning**  
PyTorch · NumPy · Scikit-learn · Hugging Face · llama.cpp · RAG · LangGraph

**Observability & Tooling**  
OpenTelemetry · Prometheus · Grafana · GitHub Actions · pytest

**Voice AI**  
Deepgram · Cartesia · Twilio · Groq

---

## Education

**B.E. in Computer Engineering**  
Zeal College of Engineering and Research, Pune  
2022 – 2026

---

## Currently exploring

- LLM evaluation and benchmarking
- Model quantization and inference optimization
- AI observability and infrastructure
- Real-time conversational AI

---

[LinkedIn](https://www.linkedin.com/in/aditya-nalla-393709256/) · [Email](mailto:naditya1412@gmail.com) · [PyPI](https://pypi.org/project/llmops-toolkit/)
