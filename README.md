<!-- ═══════════════ HEADER ═══════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Arsum%20Ullah&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Science%20%7C%20Machine%20Learning%20%7C%20Explainable%20AI%20%7C%20RAG&descAlignY=60&descSize=17" width="100%"/>

<a href="https://github.com/Shell-aurum">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00D4FF&center=true&vCenter=true&width=750&lines=Data+Science+student+%40+FAST+NUCES+Islamabad;Building+explainable+ML+%26+RAG+systems+%F0%9F%A4%96;Lab+Demonstrator+for+Data+Structures+%26+Algorithms+%E2%9A%A1;Turning+messy+data+into+trustworthy+decisions+%F0%9F%93%8A" alt="Typing SVG" />
</a>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=Shell-aurum&label=Profile%20Views&color=0e75b6&style=for-the-badge)
![Followers](https://img.shields.io/github/followers/Shell-aurum?style=for-the-badge&logo=github&color=2c5364)
![Repos](https://img.shields.io/badge/Public%20Repos-7-00d4ff?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 👨‍💻 About Me

```python
class ArsumUllah:
    def __init__(self):
        self.degree   = "B.S. Data Science, FAST NUCES Islamabad (2024-2028)"
        self.job      = "Lab Demonstrator, Data Structures & Algorithms"
        self.location = "Islamabad, Pakistan 🇵🇰"
        self.focus    = ["Explainable AI", "Predictive Maintenance",
                         "RAG & LLM Pipelines", "Applied Machine Learning"]
        self.studying = "ML Specialization (DeepLearning.AI x Stanford)"
        self.mindset  = "Audit the data before trusting the model"

    def say_hi(self):
        print("Open to internships, research & collaborations!")
```

- 🔬 Building **explainable ML** systems, validating SHAP/LIME explanations against known root causes
- 🤖 Designing **RAG pipelines** with Gemini + Pinecone and self-hosted automation (n8n, Docker)
- 🧑‍🏫 Teaching **30+ undergrads** trees, graphs, hash tables, DP and recursion in C++
- 🐞 I debug my own results: finding leakage and label noise took one model from **0.527 → 0.836 PR-AUC**

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**ML / AI**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02A676?style=for-the-badge)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

**Data & Analytics**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Tools & Platforms**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

</div>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 📡 [TeleXAI](https://github.com/Shell-aurum/TeleXAI)
**Explainable predictive maintenance for 5G networks**

Synthetic 5G telemetry simulator (15 towers, 60 days, 21,600 rows) with four injected failure modes and known ground-truth causes.

- 🧬 **95 engineered** time-series features
- 🏁 LightGBM vs XGBoost vs Random Forest, leakage-safe chronological split
- 📈 **0.836 PR-AUC · 0.769 recall** (LightGBM)
- 🔍 Found and fixed a leakage bug + label noise: PR-AUC **0.527 → 0.836**
- 🧠 Validating **SHAP / LIME** explanations against injected root causes

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/-LightGBM-02A676)
![SHAP](https://img.shields.io/badge/-SHAP%20%7C%20LIME-blueviolet)

</td>
<td width="50%" valign="top">

### 🤖 Autonomous AI Content Pipeline
**Self-hosted RAG pipeline that curates & publishes tech content**

End-to-end automation that curates, generates and publishes to LinkedIn and X on a schedule, with no manual curation.

- 🐳 Self-hosted with **Docker + n8n**
- 🧠 **RAG** with Gemini LLM + Pinecone vector DB
- 🔄 Scheduled API integrations, fully orchestrated

![n8n](https://img.shields.io/badge/-n8n-EA4B71?logo=n8n&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![Pinecone](https://img.shields.io/badge/-Pinecone-000000)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏠 [Islamabad Housing Price Prediction](https://github.com/Shell-aurum/Regression-Model-Trained-on-Housing-Data-Set-of-Islamabad)
**Regression on real Islamabad real-estate data**

- 🧹 EDA, feature engineering and outlier mitigation
- ⚖️ Benchmarked **Linear, Ridge and Lasso** regression
- 🎯 **R² = 0.78 · RMSE = 22.1M PKR** on the test set

![Scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?logo=pandas&logoColor=white)

</td>
<td width="50%" valign="top">

### 🎯 [Career Lens](https://github.com/Shell-aurum/Career-Lens)
**AI career guidance platform (team of 4)**

I directed the **AI engine integration** and wrote the functional requirements and **Figma prototypes** that kept the team aligned.

- 🔎 Semantic job matching with embeddings + ChromaDB
- 📄 ATS-style resume evaluation
- 💬 RAG career-coach chatbot (Django)

![Django](https://img.shields.io/badge/-Django-092E20?logo=django&logoColor=white)
![Figma](https://img.shields.io/badge/-Figma-F24E1E?logo=figma&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🎬 [Movies Data Manager](https://github.com/Shell-aurum/Movies-Data-Manager-Using-Data-Structures)
**IMDb-5000 search & recommendation engine, written with zero STL**

AVL tree index (O(log n) search) · custom hash table · weighted similarity graph for recommendations · BFS "six degrees" movie connections · custom queue and linked list, all in **C++17**.

![C++](https://img.shields.io/badge/-C++17-00599C?logo=cplusplus&logoColor=white)
![DSA](https://img.shields.io/badge/-AVL%20%7C%20Graph%20%7C%20Hashing%20%7C%20BFS-orange)

</td>
</tr>
</table>

---

## 📊 GitHub Dashboard

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=Shell-aurum&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&count_private=true&include_all_commits=true" />
<img height="180"
