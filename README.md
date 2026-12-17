<h1 align="center">Hi, I'm Usman Sultan 👋</h1>

<p align="center">
  <b>Python &amp; Generative AI Developer</b> · LLM apps · RAG · AI automation (n8n)<br>
  Final-year BSIT student at NCBA&amp;E, Lahore · IT Support Assistant @ UMT · Microsoft Certified: Azure AI Fundamentals
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/usman-sultan-b16a53356/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Usman%20Sultan-0A66C2?style=flat-square"></a>
  <a href="https://usman-sultan7.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-usman--sultan7.github.io-19C3B1?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="mailto:usmansultanumt@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-usmansultanumt%40gmail.com-0F2742?style=flat-square&logo=gmail&logoColor=white"></a>
  <img alt="Open to work" src="https://img.shields.io/badge/Open%20to-AI%2FML%20%26%20Python%20internships-19C3B1?style=flat-square">
</p>

---

### About me

- 🔭 I build **LLM apps and RAG assistants** with Python, LangChain, the OpenAI API and Streamlit. Six of them are deployed on Streamlit Community Cloud (links below).
- ⚙️ I automate workflows with **n8n**: scheduled pipelines with retries and a separate error-handling workflow.
- 🛠️ For three years I've worked as an **IT Support Assistant** at the University of Management and Technology (UMT), Lahore: Windows, hardware and software troubleshooting, and networking basics. It taught me to build tools that fail safely and are easy for non-technical people to use.
- 🎯 I'm looking for **AI/ML, Generative AI or Python internships and junior roles** in Lahore or remote.

### Tech I use

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-0F2742?style=flat-square&logo=python&logoColor=white">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-0F2742?style=flat-square&logo=langchain&logoColor=white">
  <img alt="OpenAI API" src="https://img.shields.io/badge/OpenAI%20API-0F2742?style=flat-square&logo=openai&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-0F2742?style=flat-square&logo=streamlit&logoColor=white">
  <img alt="FAISS" src="https://img.shields.io/badge/FAISS-vector%20search-0F2742?style=flat-square">
  <img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-0F2742?style=flat-square&logo=pydantic&logoColor=white">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-0F2742?style=flat-square&logo=n8n&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-0F2742?style=flat-square&logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-0F2742?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-0F2742?style=flat-square&logo=git&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows%20support-0F2742?style=flat-square">
</p>

**Concepts I've applied in code:** RAG (chunking, embeddings, top-k retrieval, source display) · prompt templates and JSON-structured output · streaming responses · OpenAI Structured Outputs and function calling with Pydantic schemas · LLM response caching · bring-your-own-API-key apps

### Featured projects

| Project | What it does | Built with | Links |
|---|---|---|---|
| 🩺 **MediGuide AI** | Educational symptom-guidance assistant. It streams plain-language guidance, then shows a structured assessment with an urgency level (LOW to EMERGENCY), next steps and questions to ask a doctor. Safety disclaimers are always visible. | Python · LangChain · OpenAI · Streamlit | [Code](https://github.com/Usman-Sultan7/medical_ai_assistant) · [Live demo](https://medical-ai-assistant-2.streamlit.app/) |
| 🎓 **ThesisGuard AI** | RAG assistant for thesis-defense prep. Upload a PDF or Excel file and ask questions. Chunk size, overlap and top-k are adjustable, and a **Sources** panel shows the exact chunks used. | LangChain · FAISS · OpenAI · Streamlit | [Code](https://github.com/Usman-Sultan7/thesisguard-ai) · [Live demo](https://thesisguard-ai-1.streamlit.app/) |
| 🛡️ **SupportPearlz** | RAG customer-support assistant over a product knowledge base (manuals, warranty, shipping, FAQs). Each answer shows the source documents it came from, and the index rebuilds itself when a document changes. | LangChain (LCEL) · FAISS · OpenAI · Streamlit | [Code](https://github.com/Usman-Sultan7/Supportpearlz) · [Live demo](https://support-pearlz.streamlit.app/) |
| 📈 **FinWise AI** | Personal-finance assistant. Python calculates the ratios, then the LLM streams a structured budget analysis, action plan and savings strategy. Repeated requests are served from a response cache. | Python · LangChain · OpenAI · Streamlit | [Code](https://github.com/Usman-Sultan7/finwise_ai) · [Live demo](https://fin-wise-ai-3.streamlit.app/) |
| 🧠 **MarketMind AI** | Prototype research agent in plain Python. It produces typed research plans (OpenAI Structured Outputs + Pydantic), validates every tool call, feeds the results back to the model, tracks cost per run and ends with a human approval step. | Python · OpenAI · Pydantic · Streamlit | [Code](https://github.com/Usman-Sultan7/marketmind-ai) · [Live demo](https://marketmind-ai-1.streamlit.app/) |
| 📰 **n8n arXiv Research Monitor** | Runs every morning: arXiv API → XML to JSON → filter (last 7 days, agents / RAG / reasoning / benchmarks / hallucination) → Google Sheets, with 3 retries and an error-logging workflow. | n8n · REST API · Google Sheets | [Code](https://github.com/Usman-Sultan7/n8n-arxiv-research-monitor) |
| 🛍️ **ReviewPulse AI** | Paste customer reviews to get a satisfaction score, top pros and cons and a recommendation for the seller. You can ask follow-up questions in the same chat. | LangChain · OpenAI · Streamlit | [Code](https://github.com/Usman-Sultan7/ReviewPulse-AI) · [Live demo](https://review-pulse-ai.streamlit.app/) |

> The live demos run on Streamlit's free tier. They may need about 30 seconds to wake up, and they ask for **your own OpenAI API key**, which is kept only in your browser session.

<details>
<summary><b>Smaller AI/ML practice projects</b></summary>

Built as Projects 1–4 of the DecodeLabs AI Engineering internship (2026).

- [Rule-based chatbot](https://github.com/Usman-Sultan7/Task-1-Usman-Sultan): dictionary intent matching, input cleaning, a follow-up question and a fallback reply
- [Iris classifier](https://github.com/Usman-Sultan7/Task-2-UsmanSultan): scikit-learn StandardScaler + KNN (k = 5), confusion matrix and classification report
- [Tech-stack recommender](https://github.com/Usman-Sultan7/Task-3-UsmanSultan): TF-IDF + cosine similarity, top 3 matches
- [Image text recognition](https://github.com/Usman-Sultan7/image-text-recognition-ai): OpenCV grayscale preprocessing + Tesseract OCR

</details>

### Certifications & training

- **Microsoft Certified: Azure AI Fundamentals** (Microsoft, Oct 2026)
- **AWS Academy Graduate – Cloud Foundations** (training badge, Dec 2026)
- **AI & ML training** under the NAVTTC program (TecJoints, delivered by Corvit Networks)
- **Google IT Support Professional Certificate** (Coursera)

### GitHub stats

<p>
  <img height="165" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Usman-Sultan7&layout=compact&langs_count=6&hide_border=true&bg_color=0B1A2E&title_color=19C3B1&text_color=F2F5F8">
  <img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=Usman-Sultan7&show_icons=true&hide_rank=true&hide_border=true&bg_color=0B1A2E&title_color=19C3B1&text_color=F2F5F8&icon_color=19C3B1">
</p>

---

<p align="center"><i>If you're hiring for an AI/ML or Python intern or junior role, I'd love to talk: <a href="https://www.linkedin.com/in/usman-sultan-b16a53356/">LinkedIn</a>.</i></p>
