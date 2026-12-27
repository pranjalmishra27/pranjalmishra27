<h1 align="center">Hi 👋, I'm Pranjal Mishra</h1>
<h3 align="center">AI/ML Engineer · Agentic AI & Generative AI · Computer Vision · Competitive Programmer</h3>

<p align="center">
  <a href="https://github.com/pranjalmishra27">
    <img src="https://komarev.com/ghpvc/?username=pranjalmishra27&label=Profile%20Views&color=0e75b6&style=flat" alt="profile views" />
  </a>
</p>

<p align="center">
  <a href="https://pranjalportfolio-jet.vercel.app"><img src="https://img.shields.io/badge/Portfolio-pranjalportfolio--jet.vercel.app-f04d2f?style=for-the-badge&labelColor=191917" alt="Portfolio" /></a>
  <a href="https://pranjalmishra2601.vercel.app"><img src="https://img.shields.io/badge/Portfolio%20v1-pranjalmishra2601.vercel.app-c6f432?style=for-the-badge&labelColor=0c0c0d" alt="Portfolio v1" /></a>
  <a href="https://www.linkedin.com/in/pranjalmishra2601"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" /></a>
  <a href="mailto:pranjalmishra2601@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## About Me

- I build **Agentic AI** and **Generative AI** systems: LLM apps that retrieve, reason, critique their own output and act
- I also ship real-time **computer vision** for edge devices (ONNX, TensorRT, RK3566)
- B.Tech in Electronics & Communication Engineering at MMMUT Gorakhpur ('27) · Minor in Data Science · CGPA 8.46
- Currently exploring multi-agent workflows, graph-based retrieval, and LLM cost and latency optimisation
- Open to AI/ML internships, full-time roles and collaborations

---

## Featured Projects

### EduGraphAI — AI-Powered Educational Intelligence Platform
- Multimodal learning platform combining **RAG, Knowledge Graphs (Neo4j), OCR and Gemini** for document understanding and personalised learning
- Cited Q&A over textbooks and slides, an interactive concept graph, handwriting feedback, exam-pattern analysis and student score prediction
- Ensemble models (XGBoost, Random Forest, Gradient Boosting) reaching **93.7% accuracy** and **95.6% F1-score**
- FastAPI backend, LangChain + ChromaDB retrieval and graph-based reasoning

[Repository](https://github.com/pranjalmishra27/EduGraphAI) · [Live Demo](https://edugraphai0025.streamlit.app) · [API Docs](https://edugraphai.vercel.app/docs)

---

### Self-Healing RAG Pipeline (Agentic)
- Agentic RAG pipeline in **LangGraph**: query rewriter → retriever → generator → **critic**, with retry loops and fallback
- The critic scores grounding, completeness and hallucination risk, then approves the answer, retrieves again or rewrites the query
- Grounded answer accuracy **62% → 84%**, hallucination rate **20% → 12%**, query success rate **89%**
- Built with LangGraph, LangChain, OpenAI APIs, ChromaDB and FAISS

[Repository](https://github.com/pranjalmishra27/Self_Healing_RAG)

---

### LifeLink — Real-Time Emergency Response Network
- Connects citizens with ambulances, volunteers, blood donors, blood banks and pharmacies in real time
- An SOS captures the user's location, and MongoDB geospatial queries find nearby volunteers, who are offered the request live over **Socket.IO**
- ABO/Rh blood compatibility matching, and atomic stock locking so two people can't reserve the last unit of a medicine
- JWT auth with RBAC across 8 roles, an admin dashboard with a Leaflet map and analytics, and Jest + Supertest tests

[Repository](https://github.com/pranjalmishra27/LifeLink)

---

### LLM Cost Optimizer
- Drop-in proxy and Python library that **cuts LLM costs by changing one setting** (the base URL)
- Response caching, model cascades and routing, prompt compaction, hard budgets and a live spend dashboard
- Works with OpenAI, Anthropic (Claude) and any OpenAI-compatible provider, with zero required dependencies
- Case study: a 4-step support pipeline went from **$0.061 to $0.001 per ticket (−98%)**

[Repository](https://github.com/pranjalmishra27/LLM_Cost_optimization)

---

### More Projects

| Project | What it does | Highlights |
|---|---|---|
| [Face Attendance System](https://github.com/pranjalmishra27/Attendance_Project) | Real-time face recognition with ResNet anti-spoofing | F1 0.97 · −90% attendance time |
| [Grammar Scoring Engine](https://github.com/pranjalmishra27/-Grammar-Scoring-Engine) | Scores spoken-audio grammar with Whisper, Wav2Vec2 and CoLA features | Multi-model ensemble · LB RMSE 0.457 |
| [Physics Hybrid RAG](https://github.com/pranjalmishra27/Hybrid-RAG-Application-for-NCERT-Physics-PDF) | RAG over NCERT Physics | Vector + BM25 + Neo4j, RRF fusion, BGE reranker |
| [Multimodal Fashion Retrieval](https://github.com/pranjalmishra27/Multimodal-Fashion-Context-Retrieval-System) | Natural-language image search | CLIP + BLIP hybrid search |
| [PCB Quality Inspection](https://github.com/pranjalmishra27/Pcb-quality-inspection) | YOLOv8n defect detection | mAP@50 99.3% · precision 98.6% |
| [RL Microgrid Controller](https://github.com/pranjalmishra27/RL-Controller-for-Microgrid) | Solar microgrid energy management | DQN / PPO on Raspberry Pi |
| [ASL Sign Detection](https://github.com/pranjalmishra27/American-Sign-Language-Detection) | Real-time sign detection, 12 classes | Custom dataset · <50 ms per frame |
| [Grocery Sales Forecasting](https://github.com/pranjalmishra27/Grocery-Sales-Forecasting-with-External-Events) | Time-series forecasting | LightGBM / XGBoost / CatBoost ensemble + MLflow |
| [Medical Chatbot](https://github.com/pranjalmishra27/Medicalchatbot) | Hybrid medical assistant | Qwen2.5-3B + DistilGPT2 with safety guardrails |
| [Churn Prediction](https://github.com/pranjalmishra27/Churn_Prediction_Model) | Telco churn model | XGBoost + SMOTE · AUC 0.93 |

---

## 💼 Experience

### AI/ML Intern — GateX Innovation Pvt. Ltd.
📍 Gorakhpur (Hybrid) | Jan 2026 – Mar 2026

- Built a real-time **Smart Attendance System** using MobileFaceNet and ArcFace, achieving 96% accuracy with 30–40 ms latency (25–30 FPS) through ONNX and TensorRT optimisation, cutting attendance processing time by 90%
- Engineered and deployed an **OCR document processing system** on RK3566 using OpenCV and Google Cloud Vision API, achieving 94% accuracy at 300 ms latency and reducing manual data entry by 80%

### Amazon ML Summer School — Amazon
📍 Remote | Aug 2025

- Selected nationwide for Amazon's flagship ML programme, covering supervised and unsupervised learning, deep learning, generative AI / LLMs, causal inference and reinforcement learning, taught by Amazon scientists

### Finance Secretary — SwiftWings (Drone & IoT Club, MMMUT)
📍 Apr 2024 – Mar 2026

- Managed budgeting, resources and operations for SwiftWings '24 & '25, with 65+ teams and 300+ participants

---

## 🛠️ Tech Stack

### Agentic AI & Generative AI
![Agentic AI](https://img.shields.io/badge/Agentic-AI-darkgreen?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative-AI-purple?style=for-the-badge)
![LLMs](https://img.shields.io/badge/LLMs-black?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain)
![RAG](https://img.shields.io/badge/RAG-teal?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-orange?style=for-the-badge)
![FAISS](https://img.shields.io/badge/FAISS-blue?style=for-the-badge)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-grey?style=for-the-badge)
![NLP](https://img.shields.io/badge/NLP-brown?style=for-the-badge)

### AI / ML & Computer Vision
![PyTorch](https://img.shields.io/badge/PyTorch-red?style=for-the-badge&logo=pytorch)
![TensorFlow](https://img.shields.io/badge/TensorFlow-orange?style=for-the-badge&logo=tensorflow)
![Scikit-Learn](https://img.shields.io/badge/ScikitLearn-blue?style=for-the-badge&logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-green?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-green?style=for-the-badge&logo=opencv)
![YOLOv8](https://img.shields.io/badge/YOLOv8-darkgreen?style=for-the-badge)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### Languages
![Python](https://img.shields.io/badge/Python-yellow?style=for-the-badge&logo=python)
![C++](https://img.shields.io/badge/C++-blue?style=for-the-badge&logo=cplusplus)
![C](https://img.shields.io/badge/C-darkgrey?style=for-the-badge&logo=c)
![SQL](https://img.shields.io/badge/SQL-orange?style=for-the-badge&logo=mysql)

### Tools & Frameworks
![FastAPI](https://img.shields.io/badge/FastAPI-teal?style=for-the-badge&logo=fastapi)
![Docker](https://img.shields.io/badge/Docker-blue?style=for-the-badge&logo=docker)
![AWS](https://img.shields.io/badge/AWS-orange?style=for-the-badge&logo=amazonaws)
![Linux](https://img.shields.io/badge/Linux-black?style=for-the-badge&logo=linux)
![Git](https://img.shields.io/badge/Git-black?style=for-the-badge&logo=git)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![VS Code](https://img.shields.io/badge/VSCode-blue?style=for-the-badge&logo=visualstudiocode)

---

## 🏆 Achievements

- 🥉 3rd Place — IOmaTic AI/ML & IoT Hackathon, Technex '25, IIT BHU
- 🛰️ 2nd Place — URSC ISRO Rover Challenge (College Level Selection, 2024)
- 🌍 Global Rank 487 — CodeChef Starters 198 · 3★ (1612)
- 💻 600+ DSA problems solved · LeetCode 1850+ (Knight)
- 👨‍💻 Amazon ML Summer School 2025
- ♟️ 3rd Place — College Chess Tournament 2024

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=pranjalmishra27&theme=tokyonight" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=pranjalmishra27&theme=tokyonight" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=pranjalmishra27&theme=tokyonight" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=pranjalmishra27&theme=tokyonight" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=pranjalmishra27&theme=tokyonight&utcOffset=5.5" />
</p>

---

## 🏅 GitHub Achievements

<p align="center">
  <img src="https://github.githubassets.com/images/modules/profile/achievements/yolo-default.png" width="120" />
  <img src="https://github.githubassets.com/images/modules/profile/achievements/pull-shark-default.png" width="120" />
  <img src="https://github.githubassets.com/images/modules/profile/achievements/quickdraw-default.png" width="120" />
</p>

---

## 🌐 Connect With Me

<p align="left">
<a href="https://pranjalportfolio-jet.vercel.app" target="blank">🌐 Portfolio</a> ·
<a href="https://pranjalmishra2601.vercel.app" target="blank">Portfolio v1</a> ·
<a href="https://www.linkedin.com/in/pranjalmishra2601" target="blank">LinkedIn</a> ·
<a href="https://leetcode.com/u/pranjalmishra_01/" target="blank">LeetCode</a> ·
<a href="https://www.codechef.com/users/alive_glim_02" target="blank">CodeChef</a> ·
<a href="https://codeforces.com/profile/pranjalm_m27" target="blank">Codeforces</a>
</p>

---

## ⚡ Fun Fact

> I enjoy building AI agents that check their own work before they answer 🚀
