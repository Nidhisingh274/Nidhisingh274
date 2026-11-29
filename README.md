<div align="center">

# Hi, I'm Nidhi Singh 👋

**AI Engineer • Agentic Workflows • Production RAG • LLMOps & Guardrails**

*Building deterministic, evaluated, and cloud-deployed AI systems from first principles.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nidhisingh9)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nidhisingh27496@gmail.com)
[![Availability](https://img.shields.io/badge/Status-Immediate_Joiner-00C853?style=for-the-badge)](#)
![Profile Views](https://komarev.com/ghpvc/?username=Nidhisingh274&color=blueviolet&style=for-the-badge)

</div>

---

### ⚡ Engineering Snapshot

| Metric | Production Proof |
| :--- | :--- |
| **+18% RAG Faithfulness** | Improved verified **RAGAS faithfulness from `0.61` to `0.72`** by diagnosing and fixing a retrieval pipeline bug |
| **2 End-to-End AI Systems** | Architected, hardened, and shipped **MedGuide AI** (`v1.0.0`) and an **Enterprise Health-Insurance RAG Assistant** |
| **75,000+ Records / Month** | Validated high-volume clinical & diagnostic pipelines at **ICMR** (*Corona Warrior* awardee) |
| **Full LLMOps & Cloud Stack** | Production deployment with **FastAPI, Docker, Kubernetes** (health probes, rolling updates), **Langfuse**, and **Guardrails** |

---

### 🏗️ How I Architect Production AI Systems

Rather than relying on fragile single-prompt wrappers, I design stateful agentic pipelines with strict pre-execution safety checks, hybrid retrieval, and continuous evaluation:

```mermaid
flowchart LR
    A[User Query] --> B{Input Guardrails}
    B -->|Prompt Injection / Unsafe| X[Block & Sanitize]
    B -->|Verified Safe| C[LangGraph Agent Router]
    C -->|Structured Queries| D[(SQLite / MySQL)]
    C -->|Semantic Search| E[(ChromaDB / Pinecone / FAISS)]
    D & E --> F[Context Reranking & Citation Engine]
    F --> G[LLM Synthesis: Claude / OpenAI / Groq]
    G --> H[Cited, Validated Response]
    G -.-> I[Langfuse Tracing & RAGAS Eval]
