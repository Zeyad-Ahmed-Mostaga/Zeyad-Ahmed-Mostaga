<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=250&section=header&text=Zeyad%20Ahmed&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=AI%20Engineer%20%7C%20GenAI%20%26%20LLM%20Systems%20%7C%20RAG%20Architect&descAlignY=55&descSize=20"/>

<a href="https://www.linkedin.com/in/zeyad-ahmed-ab9595250">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:ziada00700@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://github.com/Zeyad-Ahmed-Mostaga">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<img src="https://img.shields.io/badge/Cairo,%20Egypt-1DA1F2?style=for-the-badge&logo=googlemaps&logoColor=white"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=2A5298&center=true&vCenter=true&width=650&lines=Building+RAG+Pipelines+%26+Multi-Agent+LLM+Systems;Fine-Tuning+Transformers+with+LoRA%2FPEFT;Turning+GenAI+Research+into+Production+APIs;Teaching+1%2C200%2B+Students+Generative+AI"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e3c72,100:2a5298&height=3&width=1000"/>

## 🧠 About Me

```yaml
name: Zeyad Ahmed
role: AI Engineer — Generative AI & LLM Systems
focus:
  - Retrieval-Augmented Generation (RAG) Pipelines
  - Multi-Agent LLM Orchestration (LangChain / LangGraph)
  - Fine-Tuning Transformers (LoRA / PEFT)
  - Production-Ready AI APIs (FastAPI / Docker)
currently:
  - 🎓 Teaching 1,200+ students Generative AI @ EasyT.online
  - 🏗️ Building multi-agent AI platforms for real-world domains
  - 📚 Finishing B.Sc. in AI & Data Science (Beni-Suef National University)
fun_fact: I turn "it works on my machine" into "it works in production" 🚀
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e3c72,100:2a5298&height=3&width=1000"/>

## 🛠️ Tech Arsenal

<div align="center">

**AI / ML Core**
<br/>
<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn" />

**Generative AI & LLM Ecosystem**
<br/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ChromaDB-16A085?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Cohere-39594D?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge"/>
<img src="https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white"/>

**Backend & Deployment**
<br/>
<img src="https://skillicons.dev/icons?i=fastapi,docker,git,sqlite,nginx" />

**Automation & Data**
<br/>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"/>
<img src="https://skillicons.dev/icons?i=streamlit" />
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/XGBoost-025E73?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e3c72,100:2a5298&height=3&width=1000"/>

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### ⚖️ [Egyptian Smart Legal Advisor](https://github.com/Zeyad-Ahmed-Mostaga/egyptian-law-assistant)

**AI-powered legal consultation system** grounded in official Egyptian legal documents (Constitution, Civil Law, Criminal Procedures Law), built on a full RAG pipeline with real-time streaming.

`FastAPI` `LangChain` `Cohere` `Groq LLaMA 3.3 70B` `ChromaDB`

- 🔍 Cohere `embed-multilingual-v3.0` + `rerank-v3.0` for precise multilingual retrieval
- ⚡ Groq LLaMA 3.3 70B streaming answers via **Server-Sent Events**
- 🇪🇬 Full Arabic RTL support with `arabic-reshaper` + `python-bidi`
- 📚 Source-cited answers pulled from real legal PDFs (Constitution, Civil & Criminal Law)
- 🎨 Zero-dependency vanilla JS frontend, navy/gold legal-themed UI

<details>
<summary>🏗️ <b>View Architecture</b></summary>

```
User Browser (HTML/CSS/JS)
        ↕ HTTP/SSE
   FastAPI Backend
        ↕
Question → normalize_arabic
        ↓
   Cohere Embed (query)
        ↓
ChromaDB (top-10 retrieve)
        ↓
  Cohere Rerank (top-4)
        ↓
Groq LLaMA 3.3 70B (stream)
        ↓
 Streamed Answer + Sources
```
</details>

<details>
<summary>⚙️ <b>Key Config</b></summary>

| Parameter | Value |
|---|---|
| Chunk Size | 800 tokens |
| Chunk Overlap | 150 tokens |
| Top-K Retrieve | 10 |
| Top-N Rerank | 4 |
| Temperature | 0.2 |
| Max Tokens | 2048 |

</details>

📎 [**View Repository →**](https://github.com/Zeyad-Ahmed-Mostaga/egyptian-law-assistant)

</td>
<td width="50%" valign="top">

### 🐾 VetVision AI — Multi-Agent Veterinary Platform

**Dual-agent LangGraph platform** giving Egyptian vets & pet owners evidence-grounded answers via a 6-step RAG pipeline.

`LangGraph` `LangChain` `Qdrant` `FastAPI` `Docker` `Playwright`

- 🤖 ReAct agent w/ LLM failover (OpenRouter → Gemini) + Router→Tools clinical copilot
- 🎯 **0.9815 MRR** across 4 veterinary knowledge bases (HyDE + Jina v3 + Cohere rerank)
- 🗄️ Fault-tolerant hybrid Qdrant (cloud-primary / local-disk fallback)
- 🏥 Audit-safe EHR system with collision-checked Animal IDs
- 🌍 Bilingual (Arabic RTL + English) PDF reports via SSE streaming

📎 [**View Repository →**](https://github.com/Zeyad-Ahmed-Mostaga)

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 💬 AI Agent for Customer Service Automation

**Multi-agent LLM system** automating customer service, orders & scheduling via WhatsApp Business API.

`LangChain` `LangGraph` `n8n` `WhatsApp Business API`

- 🔄 End-to-end automation for order processing & confirmations
- 📅 Automated appointment scheduling with calendar updates
- 🧩 n8n workflows orchestrating the full customer journey

</td>
<td width="50%" valign="top">

### 📝 Arabic Text Summarization — T5Gemma + LoRA

**Fine-tuned Google's T5Gemma-2-270M** for Arabic summarization using parameter-efficient tuning.

`PyTorch` `LoRA/PEFT` `HuggingFace`

- ⚡ Trained only **0.75%** of parameters (~5.9M) on a single T4 GPU
- 📈 **+82% relative ROUGE-1/L improvement** over zero-shot baseline
- ✅ Validated via BERTScore + human evaluation

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 📉 Customer Churn Prediction & Analysis

**End-to-end churn pipeline** with PySpark + SMOTEENN preprocessing and multi-model benchmarking.

`PySpark` `XGBoost` `LightGBM` `Streamlit`

- 🏆 XGBoost: **96.4% accuracy / 86.2% F1-score**
- 📊 Interactive Streamlit dashboard for real-time predictions
- 📉 Full EDA + visualization with Matplotlib, Seaborn, Plotly

</td>
<td width="50%" valign="top">

### 🎓 AI Instructor @ EasyT.online

Designed & delivered **3 Generative AI courses** to 1,291+ learners.

`RAG` `Agentic Workflows` `n8n` `Prompt Engineering`

- ⭐ Ratings: 5.0 / 4.8 / 4.8
- 📚 Project-based curriculum for LangChain, LLMs & AI Automation Agents
- 🛠️ Hands-on modules translating advanced GenAI theory into practice

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e3c72,100:2a5298&height=3&width=1000"/>

## 📊 GitHub Analytics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Zeyad-Ahmed-Mostaga&show_icons=true&theme=tokyonight&hide_border=true&count_private=true"/>
<img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=Zeyad-Ahmed-Mostaga&theme=tokyonight&hide_border=true"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Zeyad-Ahmed-Mostaga&layout=compact&theme=tokyonight&hide_border=true"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Zeyad-Ahmed-Mostaga&theme=tokyo-night&hide_border=true"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e3c72,100:2a5298&height=3&width=1000"/>

## 🎓 Education & Certifications

<table>
<tr>
<td width="50%" valign="top">

**🏛️ B.Sc. in Computers & Artificial Intelligence**
Beni-Suef National University *(2022 – 2026)*
- Major: AI & Data Science
- GPA: 3.58/4.0 — 🥉 Ranked 3rd in department

</td>
<td width="50%" valign="top">

**📜 Certifications**
- ✅ Deep Learning Specialization — DeepLearning.AI
- ✅ Machine Learning Specialization — DeepLearning.AI
- ✅ AI & Data Science — Digital Egypt Pioneers Initiative
- ✅ Generative AI with LLMs / NLP in TensorFlow

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e3c72,100:2a5298&height=3&width=1000"/>

<div align="center">

## 📫 Let's Connect

<a href="https://www.linkedin.com/in/zeyad-ahmed-ab9595250">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:ziada00700@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-Say%20Hi-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<br/><br/>

⭐ **"Building AI systems that don't just demo well — they ship well."**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=120&section=footer"/>

</div>
