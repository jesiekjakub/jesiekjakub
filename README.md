<!-- Banner header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0:8B5CF6,100:3B82F6&height=200&section=header&text=Jakub+J%C4%99siek&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38" alt="header" />
</p>

<!-- Animated tagline -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=2800&pause=900&color=8B5CF6&center=true&vCenter=true&width=600&lines=Applied+ML+Engineer;Computer+Vision+%C2%B7+Time-Series;RAG+%C2%B7+NLP+%C2%B7+GenAI" alt="tagline" />
  </a>
</p>

<!-- Intro paragraph -->
<p align="center">
  <em>Applied ML engineer working across computer vision, time-series, NLP, RAG, GenAI, recommenders, and classification — projects span model design, prompt engineering, and end-to-end delivery from training to an interactive frontend.</em>
</p>

<p align="center">
  <em>Equally drawn to entrepreneurship and equity markets — an active investor with above-average returns — and most engaged when modern AI meets a real business case-study.</em>
</p>

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="100%">
      <h3>🌟 <a href="https://github.com/jesiekjakub/rnn-defect-detection">Time-Series Defect Detection with RNNs + Interactive Dashboard</a></h3>
      <ul>
        <li>Built two complementary deep-learning approaches to the same multi-label defect detection problem — a Bi-LSTM with per-class attention and a Seq2Seq autoencoder + supervised classifier — to compare architectural trade-offs head-to-head rather than committing to a single design.</li>
        <li>Designed an 11-view interactive dashboard (FastAPI + Vue 3 + Plotly) that exposes root-cause localization, attention explainability, threshold tuning, and side-by-side model comparison — so non-technical stakeholders can interrogate model behavior, not just consume predictions.</li>
        <li>Productionized the system end-to-end: Dockerized backend + frontend, cached analytics for sub-50ms interactive response, URL-encoded shareable views.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
        <img src="https://img.shields.io/badge/Bi--LSTM-EE4C2C?style=flat-square&logoColor=white" alt="Bi-LSTM" />
        <img src="https://img.shields.io/badge/Seq2Seq-EE4C2C?style=flat-square&logoColor=white" alt="Seq2Seq" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" />
        <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      </p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛰️ <a href="https://github.com/jesiekjakub/satellite-building-instance-segmentation">Aerial Building Instance Segmentation</a></h3>
      <ul>
        <li>Engineered high-resolution instance segmentation of structural assets in satellite imagery using a customized Mask R-CNN — replaced the default backbone with ResNet-18 and integrated CBAM attention to recover fine boundary detail at scale.</li>
        <li>Combined custom architectural modifications with strategic transfer learning — demonstrating fluency in both building models from primitives and using pretrained components where appropriate.</li>
        <li>Sourced training data from multiple disparate sources using modern techniques including LLM-managed web scraping — enabling a controlled comparison of two alternative modelling approaches on equivalent data, rather than being constrained by a single dataset.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
        <img src="https://img.shields.io/badge/Mask%20R--CNN-EE4C2C?style=flat-square&logoColor=white" alt="Mask R-CNN" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🧠 <a href="https://github.com/jesiekjakub/crack-detection">Weakly-Supervised Crack Segmentation</a></h3>
      <ul>
        <li>Eliminated the need for expensive pixel-level annotations by mining Grad-CAM++ attention from a dilated ResNet-34 classifier trained on cheap image-level labels — using only crack/no-crack filenames to bootstrap pixel-accurate masks.</li>
        <li>Built a two-stage pipeline: classifier-derived pseudo-masks supervise a lightweight U-Net that snaps coarse attention to true crack edges; an F1-optimized confidence gate prevents low-quality CAMs from contaminating training data.</li>
        <li>Improved Dice score by ~42% over the CAM-only baseline (0.4015 vs 0.2835) while maintaining a fully data-adaptive Otsu threshold — no manual tuning between runs.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
        <img src="https://img.shields.io/badge/U--Net-EE4C2C?style=flat-square&logoColor=white" alt="U-Net" />
        <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔭 Imminent Impactors — Research Collaboration</h3>
      <p>Adam Mickiewicz University (Poznań) initiative on classifying the vast majority of celestial objects posing no Earth impact threat — cutting expensive trajectory simulations down to what matters. After spotting methodological errors in the paper defining the synthetic training data, the team re-scoped: designed a corrected synthetic-data methodology and produced a usable dataset from scratch — questioning source assumptions out of one's depth, scrapping a plan when the foundation was wrong, and re-scoping under uncertainty.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
        <img src="https://img.shields.io/badge/Research-2C3E50?style=flat-square&logoColor=white" alt="Research" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🛠️ <a href="https://github.com/jesiekjakub/tournament-manager-nextjs">Tournament Manager</a></h3>
      <p>End-to-end tournament platform on Next.js + Prisma + PostgreSQL, built for race conditions and production traffic. Email-verified signups with callback double-verification, concurrent registration kept race-safe via DB unique constraints, a recursive interleave algorithm seeds brackets on a Vercel Cron schedule, and match results require two-player consensus. Ships as a Docker multi-stage build over the Next.js standalone output.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 <a href="https://github.com/jesiekjakub/wikipedia_recommending_system">Wikipedia Article Recommender</a></h3>
      <p>Content-based Wikipedia recommender: a Scrapy crawler builds the corpus, scikit-learn TF-IDF with NLTK POS-aware lemmatization drives cosine-similarity ranking, and three query strategies plus per-term contribution scores make every suggestion explainable.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Scrapy-60A839?style=flat-square&logo=scrapy&logoColor=white" alt="Scrapy" />
        <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🎲 <a href="https://github.com/jesiekjakub/boardgame-detecor">Boardgame Detector</a></h3>
      <p>Reads full board state from raw video — dice counts, score tokens, colour wheel — using only OpenCV and NumPy primitives (Hough transforms, colour segmentation, contour analysis) at real-time CPU rates across three lighting tiers.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
        <img src="https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white" alt="DVC" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏛️ <a href="https://github.com/jesiekjakub/DA6-Decision-Analysis">Decision Analysis Portfolio</a></h3>
      <p>Three multi-criteria decision-analysis case studies on European quality-of-life data — UTA, AHP, PROMETHEE, and ELECTRE Tri-B implemented from scratch with NumPy and PuLP, no off-the-shelf MCDA library.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
        <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
        <img src="https://img.shields.io/badge/PuLP-FFCC00?style=flat-square&logoColor=black" alt="PuLP" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>📈 <a href="https://github.com/jesiekjakub/EDA_dashboard">Student Habits — EDA Dashboard</a></h3>
      <p>Live deployed R Shiny dashboard with bslib theming and Plotly charts for exploring the study-habits dataset — reactive filters, three analytical tabs, full-screen toggles, containerised with Docker. Live at <a href="https://jakubjesiek.shinyapps.io/EDA_dashboard/">jakubjesiek.shinyapps.io</a>.</p>
      <p>
        <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R" />
        <img src="https://img.shields.io/badge/Shiny-1A1A1A?style=flat-square&logoColor=white" alt="Shiny" />
        <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🐖 <a href="https://github.com/jesiekjakub/farm_management">Farm Management</a></h3>
      <p>Single-binary pig-farm toolkit in C++17 (CMake, nlohmann/json, cpp-httplib) that embeds its own HTML/CSS/JS assets, shares one domain core between an interactive CLI and an HTTP server, and persists state via atomic write-then-rename.</p>
      <p>
        <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
        <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 <a href="https://github.com/jesiekjakub/students_performance_analysis">Student Habits vs. Academic Performance</a></h3>
      <p>Classical-ML study predicting ordinal grades from study-habit data: five scikit-learn classifiers benchmarked under cross-validation with a PCA variant, paired with a deployed Shiny companion dashboard.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
        <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
      </p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

**AI & ML**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge&logoColor=white" alt="NLTK" />
</p>

**GenAI & LLM**
<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/RAG-2E2E2E?style=for-the-badge&logoColor=white" alt="RAG" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge&logoColor=white" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Prompt%20Engineering-412991?style=for-the-badge&logoColor=white" alt="Prompt Engineering" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/browser--use-2D3748?style=for-the-badge&logoColor=white" alt="browser-use" />
</p>

**Engineering & Cloud**
<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Spark" />
  <img src="https://img.shields.io/badge/REST%20APIs-005571?style=for-the-badge&logoColor=white" alt="REST APIs" />
  <img src="https://img.shields.io/badge/DVC-945DD6?style=for-the-badge&logo=dvc&logoColor=white" alt="DVC" />
</p>

**Visualisation**
<p>
  <img src="https://img.shields.io/badge/R%20Shiny-2C8CBB?style=for-the-badge&logoColor=white" alt="R Shiny" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly" />
  <img src="https://img.shields.io/badge/matplotlib-11557C?style=for-the-badge&logoColor=white" alt="matplotlib" />
</p>

---

## 🤝 Connect

<p align="center">
  <a href="mailto:jesiekuba@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0:3B82F6,100:8B5CF6&height=120&section=footer" alt="footer" />
</p>
