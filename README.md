<div align="center">

<img src="assets/banner.svg" alt="Amey Khodke — AI Engineering and Python Backend" width="100%"/>

# Engineering AI that works beyond the demo.

**Applied AI · Agentic AI · LLM Systems · Python Backend**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amey-khodke/) [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ameykhodke430@gmail.com) ![Open to work](https://img.shields.io/badge/Open%20to%20Work-2EA44F?style=for-the-badge) ![Class of 2027](https://img.shields.io/badge/Class%20of-2027-6366F1?style=for-the-badge)

[Featured Projects](#-featured-engineering-projects) · [Engineering Principles](#-how-i-engineer) · [Technical Stack](#-technical-stack) · [Experience](#-experience--recognition)

</div>

---

## 👋 Beyond the code

> **Ship it. Measure it. Then trust it.**

I'm Amey Khodke, a final-year Information Technology undergraduate at Sanjivani College of Engineering (CGPA: **8.9/10**), with internship experience at **Celebal Technologies** and **Godrej Infotech**.

I build AI applications that connect intelligent models with reliable backend systems — from retrieval and reasoning to tool execution, validation and observability. I'm particularly interested in making AI systems useful, measurable and safe to operate.

- **Building:** Agentic applications, MCP integrations, RAG pipelines and Python APIs.
- **Exploring:** LangGraph, stateful agent orchestration and reliable multi-step workflows.
- **Seeking:** Entry-level AI/ML, Applied AI, Generative AI, Agentic AI and Python Backend roles across India.

## 📊 Engineering by the numbers

<img src="assets/impact.svg" alt="Engineering impact and measured improvements" width="100%"/>

<div align="center">

| Retrieval accuracy | Retrieval latency | Academic CGPA | DSA practice |
| :---: | :---: | :---: | :---: |
| **65% → 85%** | **1.2s → 0.7s** | **8.9/10** | **174+ problems** |
| CivicLens Top-3 | CivicLens average | B.Tech IT | Problem solving |

</div>

*Retrieval figures are from project-level evaluations, not production-wide guarantees.*

---

## 🚀 Featured engineering projects

### 01 · [Twiggy Genie](https://github.com/AmeyKhodke/twiggy_genie)
**Agentic commerce assistant with MCP tools, preference memory and guardrails**

```mermaid
flowchart LR
    A[User request] --> B[Intent interpretation]
    B --> C[MCP tools]
    C --> D[Commerce validation]
    D --> E[Response or action]
    M[Preference memory] -.-> B
```

- Connects natural-language commerce requests with MCP tool execution.
- Enforces dietary, allergen, budget and restaurant availability constraints through commerce-service guardrails.
- Uses preference memory to personalize suggestions and treats external tool content as untrusted data.

`Python` · `FastMCP` · `Agentic AI` · `REST APIs` · `Postman`

[Explore repository →](https://github.com/AmeyKhodke/twiggy_genie)

---

### 02 · [MedAssist AI](https://github.com/AmeyKhodke/MedAssist_AI)
**An LLM-powered pharmacy assistant that validates before executing**

<img src="assets/pipeline.svg" alt="Extractor to Safety to Executor architecture" width="100%"/>

Transforms natural-language medicine orders into validated database operations. The model interprets requests, while a separate safety layer checks actions before execution.

- Gemini Vision prescription OCR and multilingual interaction.
- Persistent cross-session memory, inventory management and KPI monitoring.
- Langfuse tracing for visibility into LLM behavior, latency and errors.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react) ![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite) ![Langfuse](https://img.shields.io/badge/Langfuse-222222?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)

[Explore repository →](https://github.com/AmeyKhodke/MedAssist_AI)

---

### 03 · [CivicLens AI](https://github.com/AmeyKhodke/CIviclens_AI)
**Retrieval-augmented intelligence for governance and policy documents**

<img src="assets/rag-results.svg" alt="CivicLens retrieval evaluation: 65% to 85% accuracy and 1.2s to 0.7s latency" width="100%"/>

- Document intelligence, semantic search and meeting summarization.
- Tuned chunking and embeddings to improve Top-3 retrieval accuracy by 20 percentage points in project evaluations.
- Async FastAPI endpoints and role-based access controls.

`Python` · `FastAPI` · `FAISS` · `ChromaDB` · `Whisper` · `LLMs`

[Explore repository →](https://github.com/AmeyKhodke/CIviclens_AI)

---

<table>
<tr>
<td width="50%" valign="top">

### 04 · [DocuMind RAG](https://github.com/AmeyKhodke/DocuMind_RAG)
**Understanding retrieval from first principles**

- Custom RAG pipeline without LangChain
- Page-aware chunking and source metadata
- Retry logic and extractive compression
- Multilingual document Q&A

`Python` · `SentenceTransformers` · `ChromaDB` · `Streamlit`

</td>
<td width="50%" valign="top">

### 05 · [Smart Grid Analytics](https://github.com/AmeyKhodke/Celebal_Excellence_Internship_Data_Science)
**Turning energy data into actionable decisions**

- Time-series feature engineering
- K-Means consumer segmentation
- LightGBM and Random Forest forecasting
- Time-of-use tariff simulation

`Python` · `Pandas` · `LightGBM` · `Streamlit`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 06 · Human Activity Recognition
**Deep learning for video understanding**

CNN + LSTM architecture using UCF50, with OpenCV-based video inference and comparison against ConvLSTM2D.

`TensorFlow` · `Keras` · `OpenCV` · `Computer Vision`

</td>
</tr>
</table>

---

## 🧠 How I engineer

| Principle | Engineering practice | Example |
| :--- | :--- | :--- |
| 🛡️ **Trust through validation** | Separate model reasoning from action authorization. | MedAssist safety layer; Twiggy commerce guardrails |
| 📏 **Measure before optimizing** | Compare retrieval quality and latency against a baseline. | CivicLens retrieval evaluation |
| 🔨 **Understand the fundamentals** | Build core components before relying on abstractions. | DocuMind custom RAG |
| 🔍 **Design for debugging** | Trace model calls and test API boundaries. | Langfuse, Pytest, Postman |
| 🔌 **Keep interfaces explicit** | Separate tool contracts, business logic and persistence. | MCP integrations and FastAPI services |

<details>
<summary><b>Why separate LLM reasoning from execution?</b></summary>

A model can generate plausible but incorrect instructions. I prefer an explicit validation boundary that checks business constraints before allowing an operation to proceed. This also makes the system easier to test and debug.
</details>

<details>
<summary><b>Why build RAG without a framework?</b></summary>

Implementing chunking, embeddings, vector search and context assembly directly helped me understand where retrieval failures originate and what frameworks abstract away.
</details>

<details>
<summary><b>What makes an AI agent reliable?</b></summary>

Explicit tool contracts, constrained execution, validation of external data, appropriate memory and observable failures. A successful demo is only the starting point.
</details>

---

## 🛠️ Technical stack

<div align="center">

**Languages & Backend**

<img src="https://skillicons.dev/icons?i=py,java,cpp,js,fastapi,flask,nodejs,express&perline=8" alt="Languages and backend"/>

**Machine Learning & Data**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv,postgres,mysql,mongodb,sqlite&perline=8" alt="Machine learning and databases"/>

**Frontend & Engineering Tools**

<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,firebase,docker,git,github,linux,postman&perline=9" alt="Frontend and engineering tools"/>

</div>

| Domain | Technologies |
| :--- | :--- |
| **Generative & Agentic AI** | LLMs, RAG, MCP, FastMCP, prompt engineering, tool calling, FAISS, ChromaDB, Langfuse |
| **ML & Computer Vision** | PyTorch, TensorFlow, scikit-learn, LightGBM, CNNs, LSTMs, OpenCV |
| **Backend Engineering** | Python, FastAPI, Flask, REST APIs, SQL, PostgreSQL, SQLite, JWT, RBAC |
| **Data Engineering & Analytics** | Pandas, NumPy, feature engineering, forecasting, Power BI, Excel |
| **Testing & Observability** | Pytest, Postman, Git, retrieval benchmarking, LLM tracing |
| **Currently exploring** | LangGraph and stateful agent orchestration |

---

## 💼 Experience & recognition

| Organization | Role | Period |
| :--- | :--- | :--- |
| **Celebal Technologies** | Data Science Intern | Jun – Aug 2026 |
| **Godrej Infotech** | Data Analytics, Cloud & AI Trainee | Jan – Feb 2026 |
| **Sanjivani College of Engineering** | B.Tech Information Technology · CGPA 8.9 | Class of 2027 |

**Achievements & credentials**

- National Finalist — India Innovates Hackathon (Top 1000 of 4000+ teams).
- Fourth Place — Hackfusion 3.0, 36-hour hackathon; State Round Qualifier — Dipex 2025.
- Certified LLM Security Expert (CLLMSE), Google Data Analytics Professional Certificate, Postman API Fundamentals Student Expert.
- 174+ DSA problems solved; published *SwiftCafe: Canteen Food Service Automation* in IJIRSET.

---

## 📈 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=AmeyKhodke&theme=tokyonight&hide_border=true" alt="GitHub contribution streak"/>

</div>

---

<div align="center">

## 🤝 Let's build something meaningful.

I'm open to **AI/ML Engineering · Applied AI · Generative AI · Agentic AI · Python Backend Engineering** opportunities across India, subject to academic commitments.

[![Connect on LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amey-khodke/) [![Get in touch](https://img.shields.io/badge/Get%20in%20touch-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ameykhodke430@gmail.com)

*Curiosity drives the experiments. Engineering makes them useful.*

</div>
