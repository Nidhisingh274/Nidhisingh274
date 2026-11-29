<div align="center">

# Hi, I'm Nidhi Singh 👋

**AI Engineer • Agentic Systems • Production RAG • LLMOps & Guardrails**

*I build deterministic, evaluated, and cloud-deployed AI systems—not fragile prompt wrappers.*

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nidhisingh9)
[![Status](https://img.shields.io/badge/Open_to_Work-Immediate_Joiner-00C853?style=for-the-badge)](#)
![Profile Views](https://komarev.com/ghpvc/?username=Nidhisingh274&color=blueviolet&style=for-the-badge)

</div>

---

### ⚡ Proof of Work & Production Impact

| Focus Area | Measurable Outcome |
| :--- | :--- |
| **RAG Evaluation & Debugging** | Boosted verified **RAGAS faithfulness from `0.61` to `0.72` (+18%)** by diagnosing and fixing a retrieval pipeline bug |
| **Zero-to-One Shipped Apps** | Architected, hardened, and publicly deployed **MedGuide AI (`v1.0.0`)** after resolving **11 production edge-case issues** |
| **Cloud & LLMOps Execution** | Deployed containerized FastAPI + LangGraph systems on **Kubernetes** (health probes, rolling updates) with **Langfuse** tracing |
| **High-Stakes Data Integrity** | Validated **75,000+ clinical & diagnostic records/month** at **ICMR** (*Corona Warrior* awardee) with zero data loss |

---

### 🏗️ Production AI Architecture I Build

Every system I ship is designed around **hybrid retrieval**, **pre-execution safety guardrails**, and **automated observability**:

```mermaid
flowchart LR
    A["User Query"] --> B{"Safety Guardrails"}
    B -->|"Prompt Injection / Unsafe"| X["Block & Sanitize"]
    B -->|"Verified Safe"| C["LangGraph Agent Router"]
    C -->|"Structured Data"| D[("SQLite / MySQL")]
    C -->|"Unstructured Docs"| E[("ChromaDB / Pinecone / FAISS")]
    D & E --> F["Hybrid Context & Citation Engine"]
    F --> G["LLM Synthesis (Claude / OpenAI / Groq)"]
    G --> H["Grounded, Cited Output"]
    G -.-> I["Langfuse Tracing & RAGAS Eval"]
