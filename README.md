<div align="center">

# Hi, I'm Nidhi Singh 👋

**AI Engineer | Agentic Workflows | Production RAG | LLMOps and Guardrails**

I build end to end AI systems from first principles, combining hybrid retrieval, deterministic guardrails, automated RAGAS evaluation, and Kubernetes deployment.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nidhisingh9)
[![Status](https://img.shields.io/badge/Open_to_Work-Immediate_Joiner-00C853?style=for-the-badge)](#)
![Profile Views](https://komarev.com/ghpvc/?username=Nidhisingh274&color=blueviolet&style=for-the-badge)

</div>

---

### Engineering Highlights

| Area | Measurable Impact |
| :--- | :--- |
| **RAG Evaluation** | Raised verified RAGAS faithfulness from `0.61` to `0.72` by isolating and fixing a retrieval pipeline bug |
| **Shipped Systems** | Built and publicly deployed MedGuide AI (`v1.0.0`) after resolving 11 production edge case bugs |
| **Cloud and LLMOps** | Deployed containerized FastAPI and LangGraph services on Kubernetes with health probes, rolling updates, and Langfuse tracing |
| **Clinical Data Scale** | Validated over 75,000 diagnostic records per month at ICMR (Corona Warrior awardee) with zero data loss |

---

### Production System Architecture

My RAG and agent pipelines separate input validation, structured SQL querying, semantic vector retrieval, and post generation evaluation:

```mermaid
flowchart LR
    A["User Query"] --> B{"Input Guardrails"}
    B -->|"Prompt Injection"| X["Block Request"]
    B -->|"Safe Query"| C["LangGraph Agent Router"]
    C -->|"Structured Tables"| D[("SQLite / MySQL")]
    C -->|"Unstructured Docs"| E[("ChromaDB / Pinecone / FAISS")]
    D & E --> F["Context Reranking and Citations"]
    F --> G["LLM Synthesis (Claude / OpenAI / Groq)"]
    G --> H["Grounded Response"]
    G -.-> I["Langfuse Tracing and RAGAS Eval"]
