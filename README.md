<div align="center">

<img src="./midnight-burgundy-banner.svg" 
     alt="Pavan Sai Varma Konduru" 
     width="100%" />
### Software Developer | Python & Backend Engineering | Generative AI

**Building reliable software, evidence-grounded AI systems, and practical solutions.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/konduru-pavan-sai-varma/)
[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/KPavan22/)
[![HackerRank](https://img.shields.io/badge/HackerRank-Profile-008C45?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/profile/kpavan02468)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pavansaivarma54@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=K-Pavan-Sai-Varma&label=Profile%20Views&color=0d9488&style=flat)

**Current Focus:** Python · Backend Engineering · RAG Systems · Generative AI · React

</div>

---

## 🚀 Latest Project — PolicyLens

<div align="center">

<a href="https://github.com/K-Pavan-Sai-Varma/PolicyLens">
<img src="https://raw.githubusercontent.com/K-Pavan-Sai-Varma/PolicyLens/main/docs/assets/readme/banner.svg" alt="PolicyLens — Evidence-grounded HR policy intelligence" width="100%" />
</a>

### AI-Powered HR Policy Intelligence System

*Your Policies. Clear Answers. Verified Sources.*

[![Source Code](https://img.shields.io/badge/SOURCE_CODE-Explore_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/K-Pavan-Sai-Varma/PolicyLens)
[![Documentation](https://img.shields.io/badge/TECHNICAL_DOCUMENTATION-Architecture_%26_Evaluation-2563EB?style=for-the-badge&logo=readthedocs&logoColor=white)](https://github.com/K-Pavan-Sai-Varma/PolicyLens#readme)

![RAG](https://img.shields.io/badge/Architecture-RAG-7C3AED?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Vercel_Testing-0F766E?style=flat-square&logo=vercel)

</div>

PolicyLens is an end-to-end Retrieval-Augmented Generation application designed to simplify HR policy discovery through natural-language questions, evidence-grounded responses and traceable PDF citations. It combines table-aware document ingestion, semantic retrieval, controlled LLM generation and quota-aware cloud infrastructure.

### Engineering highlights

<div align="center">

| Document intelligence | Evidence coverage | Context optimization | Automated testing |
| :---: | :---: | :---: | :---: |
| **10 documents / 40 pages** | **81.48% → 100%** | **20.38% reduction** | **120 Python tests** |

</div>

- Designed a table-aware PDF ingestion pipeline with source metadata and page-level citations.
- Evaluated chunking, dense retrieval, BM25, hybrid ranking and reranking alternatives to select an efficient retrieval configuration.
- Implemented multi-turn clarification, structured response validation, LLM provider fallback and PostgreSQL-backed quota management.
- Documented business requirements, system architecture, experimental decisions, evaluation methodology and deployment workflows.

```mermaid
flowchart LR
    U[User] --> F[React UI] --> A[FastAPI]
    A --> R[Semantic retrieval]
    R <--> D[(ChromaDB)]
    R --> E[Evidence context]
    E --> L[LLM generation]
    L --> V[Citation validation]
    V --> F
    A <--> P[(PostgreSQL)]
    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#0F172A;
    classDef teal fill:#CCFBF1,stroke:#0D9488,color:#0F172A;
    classDef violet fill:#EDE9FE,stroke:#7C3AED,color:#0F172A;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#0F172A;
    class U,F,A,P blue;
    class R,D,E teal;
    class L violet;
    class V green;
```

**Tech Stack:** `Python` `FastAPI` `React` `RAG` `ChromaDB` `Sentence Transformers` `Groq` `Gemini` `PostgreSQL` `Vercel`

> Metrics are recorded development retrieval benchmarks and test results, not overall answer accuracy. PolicyLens uses synthetic HR policies; hosted inference is undergoing final verification.

---

## 📌 Pinned Projects

### MediSphere AI — Healthcare & Wellness Assistant

A deployed full-stack Generative AI application combining healthcare-focused conversational assistance, secure authentication, persistent chat history and cloud database integration.

- Built REST APIs using FastAPI with Pydantic validation and Swagger documentation.
- Implemented JWT authentication, Argon2 password hashing and user-owned conversations.
- Integrated Groq LLM with healthcare-specific prompts and safety guidance.
- Used PostgreSQL, SQLAlchemy and Alembic for persistence and schema management; deployed on Render with Neon.

**Tech Stack:** `Python` `FastAPI` `Groq API` `PostgreSQL` `SQLAlchemy` `JWT` `HTML` `CSS` `JavaScript` `Render` `Neon`

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Visit_Application-2EA44F?style=for-the-badge&logo=render&logoColor=white)](https://medisphere-ai-x8gg.onrender.com)
[![Source Code](https://img.shields.io/badge/SOURCE_CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/K-Pavan-Sai-Varma/MediSphere_AI)
[![API Docs](https://img.shields.io/badge/API_DOCS-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://medisphere-ai-x8gg.onrender.com/docs)

*Educational portfolio project, not a clinically validated medical service. Render free-tier cold starts may delay the first request.*

<table>
<tr>
<td width="50%" valign="top">
<h3>Healthcare Wellness Chatbot</h3>
<p>AI/ML healthcare wellness chatbot developed through the Infosys Springboard internship.</p>
<code>Python</code> <code>Flask</code> <code>SQLite</code> <code>ML Libraries</code> <code>Hugging Face</code>
</td>
<td width="50%" valign="top">
<h3>Air Quality Prediction</h3>
<p>Machine learning application for air quality prediction with a database-backed web interface.</p>
<code>Python</code> <code>Flask</code> <code>MySQL</code> <code>ML Libraries</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Todo REST API</h3>
<p>Backend application focused on CRUD operations, request validation and database integration.</p>
<code>Python</code> <code>FastAPI</code> <code>Pydantic</code> <code>SQLAlchemy</code> <code>SQLite</code>
</td>
<td width="50%" valign="top">
<h3>BuddyBot AI Chatbot</h3>
<p>Conversational chatbot exploring Python web development and LLM API integration.</p>
<code>Python</code> <code>Flask</code> <code>Groq API</code>
</td>
</tr>
</table>

---

## About Me

I'm a Computer Science Engineering graduate focused on **Python development, backend engineering and applied Generative AI**. I enjoy transforming requirements into working applications through structured problem-solving, API design, database integration, testing and cloud deployment.

My engineering interests include building maintainable software, designing document-grounded AI applications, evaluating technical trade-offs and improving application reliability. I continuously strengthen my programming fundamentals through Data Structures and Algorithms.

| Engineering area | Focus |
| --- | --- |
| Backend development | REST APIs, request validation, authentication and persistence |
| Generative AI | LLM integration, RAG, prompt engineering and evaluation |
| Software engineering | System design, SDLC, debugging and maintainability |
| Quality engineering | Functional testing, API testing and automated verification |
| Full-stack development | React, web interfaces and backend integration |
| Cloud deployment | Render, Vercel, Neon and deployment workflows |

## Technical Skills

### Languages & Web Development
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### Backend & Databases
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-2563EB?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Generative AI
![RAG](https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge)
![LLM](https://img.shields.io/badge/LLM_Integration-4F46E5?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-0D9488?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

### Development & Testing
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Testing](https://img.shields.io/badge/Automated_Testing-0F766E?style=for-the-badge)

### Cloud & Deployment
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)

**Core Concepts:** OOP · DSA · DBMS · SDLC Models · System Design

---

## Problem Solving & Continuous Learning

I practice Data Structures and Algorithms in Python to strengthen algorithmic thinking, complexity analysis and problem-solving fundamentals.

[![LeetCode](https://img.shields.io/badge/LeetCode-Practice-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/KPavan22/)
[![HackerRank](https://img.shields.io/badge/HackerRank-Practice-008C45?style=flat-square&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/profile/kpavan02468)

**Currently exploring:** RAG evaluation, React components and hooks, backend architecture, and reliable cloud deployment.

---

<div align="center">

### Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/konduru-pavan-sai-varma/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:pavansaivarma54@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  &nbsp;
  <a href="https://www.instagram.com/pavan_sai__varma/">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
</p>

**Understand the problem → Design the solution → Build → Test → Deploy → Improve**

*Building today. Solving tomorrow. Growing every day.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:321C2B,55:783C4C,100:A56863&height=100&section=footer" width="100%" alt="" />

</div>
