## Ahmed Souilah

Final-year computer engineering student at **ESPRIT**, Data Science track (Tunis).
I build **LLM-based systems and measure whether they actually work** — benchmarking,
retrieval, orchestrated agents, fine-tuning, and getting them into production.

Currently looking for a **six-month final-year internship (PFE) in applied AI**,
in Tunisia or in Europe.

---

### What I have built

| Project | What it does | Result |
|---|---|---|
| **[mlops-orchestrator](https://github.com/ahmedsouilah33/mlops-orchestrator)** | LangGraph orchestrator for a six-person MLOps platform: versioned inter-agent contract, human approval gates, checkpoint resumption, LLM supervisor constrained by rules | QLoRA fine-tuning of the supervisor: correct decisions **42% → 92.5%**, prompt injections resisted **17% → 89%** |
| **[content-agent](https://github.com/ahmedsouilah33/content-agent)** | Tool-calling agent writing social posts from a RAG, with Meta compliance rules enforced **in code** and a self-correction loop | 7 prompt versions with a changelog of every observed failure and its fix |
| **[FinancialBenchmark](https://github.com/ahmedsouilah33/FinancialBenchmark)** | Benchmark of 6 local SLMs (2–7B, via Ollama) on extraction, summarisation, classification and RAG over real Tunisian financial reports | Hand-built ground truth; RAG raised **39% → 80%** over three iterations; 108 tests |
| **[Medical-Assistant](https://github.com/ahmedsouilah33/Medical-Assistant)** | Reads prescriptions and lab results aloud for blind users: OCR in French, English and Arabic, then speech synthesis | Multi-mode OCR segmentation with plausibility selection; automatic language detection |

Every figure above comes from an evaluation I ran myself, on data I labelled myself.

---

### How I work

I don't ship a model because it runs. I build the evaluation first, classify the
failures, fix the cause, and measure again. That is where the 39 → 80 and the
42 → 92.5 come from — not from a better prompt, but from reading what went wrong.

---

### Stack

**AI** · PyTorch · scikit-learn · LightGBM · Transformers · QLoRA / PEFT · LangGraph · RAG · Qdrant · Ollama · Gemini · Groq
**Backend** · Python · FastAPI · Flask · Streamlit · PostgreSQL · Supabase
**MLOps** · MLflow · Docker · Docker Hub · Jenkins · GitHub Actions · pytest · Elasticsearch / Kibana
**Also** · TypeScript · Next.js · React · Angular · Java · Power BI

---

### Reach me

[LinkedIn](https://www.linkedin.com/in/ahmed-souilah-b0395a22b) · ahmed.souilah@esprit.tn
