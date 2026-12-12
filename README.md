<h1 align="center">Satyam Kumar</h1>

<p align="center">
  <b>Data &amp; geospatial engineer</b>: I build reproducible data pipelines, and the APIs and web apps that sit on top of them.<br/>
  BTech CS (AI) · Newton School of Technology × Rishihood University · Sonipat, India
</p>

<p align="center">
  <a href="https://satyamkumar2610.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/satyam-kumar-a9886532b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:satyamkumarsingh2610@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Open%20to-Summer%202027%20internships-2EA44F?style=for-the-badge" alt="Open to Summer 2027 internships"/>
</p>

---

### About me

- I work on **data that has to stay correct over time**. For example, I harmonise 70+ years of Indian district boundary changes so that statistics stay comparable across decades.
- **End to end:** Python and PostGIS pipelines, FastAPI services, and Next.js/React frontends, with tests, CI and Docker.
- I've **shipped production websites for real clients**, including the Vice-Chancellor of Rishihood University and the Young Thinkers' Forum.
- **Looking for:** Software Engineering, Data Engineering or ML internships for **Summer 2027**.

---

### Featured projects

#### 🗺️ [I-ASCAP](https://github.com/Satyamkumar2610/I-ASCAP): Indian Agri-Spatial Comparative Analytics Platform · [Live ↗](https://i-ascap.vercel.app)
Compares district-level agricultural data over 60+ years, even though India's district map kept changing underneath it.
- A lineage-aware harmonisation engine apportions historical values onto modern boundaries across **928+ districts and 1M+ records**, with confidence scores on every estimate.
- Production API: Redis and LRU caching, rate limiting, OWASP headers, CI with Ruff, mypy and pytest. The whole stack starts with one `docker compose up`.

`Next.js` `FastAPI` `PostgreSQL + PostGIS` `GeoPandas` `Redis` `Docker` `GitHub Actions`

#### 🧬 [District Evolution Pipeline](https://github.com/Satyamkumar2610/DistrictDataDashboard): India's districts, 1951–2025
Gives every Indian district a stable identity, lineage and exact area crosswalk across 9 boundary maps.
- **804** canonical identities, **631** lineage edges, **1,358** measured territorial transfers and **609** reconciled events.
- Probabilistic record linkage (Fellegi–Sunter) and 25 executable data contracts. CI rebuilds twice and checks that all **61 outputs are byte-identical**.

`Python` `GeoPandas` `DuckDB-spatial` `splink` `pandera` `DVC` `pytest`

#### 🏛️ [Government Data Ingestion Platform](https://github.com/Satyamkumar2610/Scraper)
A fault-tolerant pipeline that loads agricultural datasets from Government of India APIs into PostgreSQL.
- Bronze and silver layers, with SHA-256 lineage on every record and schema-drift detection, and Alembic for migrations.
- Resumes after a crash without duplicates. Retries use exponential back-off on 429, 5xx and timeouts.

`Python` `PostgreSQL` `Alembic` `Docker` `CLI`

#### 🤝 [UniCollab](https://github.com/Satyamkumar2610/unicollab): team-formation platform for students · [Live ↗](https://unicollab-psi.vercel.app)
Students discover projects, form teams and collaborate. It has skill-based recommendations, real-time notifications and offline PWA support.

`React` `Node.js / Express` `MongoDB` `Socket.io` `JWT`

---

### More work

| Project | What it is | Stack |
|---|---|---|
| [MediScope](https://github.com/Satyamkumar2610/SectionD_G-17_MediScope) | ICU lab-data analytics on MIMIC-III: statistical testing, patient-risk clustering and a Tableau dashboard (team lead) | Python · Pandas · Tableau |
| [Crop Yield Prediction](https://github.com/Satyamkumar2610/yield_prediction) + [Farm Advisory Agent](https://github.com/AdarshVashith/GenAi-Capstone-2) | Ensemble yield model plus a LangGraph agent with RAG that generates farm advisories (team project) | scikit-learn · LangGraph · ChromaDB · Groq · Streamlit |
| [shobhitmathur.vercel.app](https://github.com/Satyamkumar2610/shobhitmathur) | Production website for Rishihood University's Vice-Chancellor: writings archive, SEO prerendering, serverless contact API | React · TypeScript · Vite · Vercel |
| [Young Thinkers' Forum](https://github.com/Satyamkumar2610/youngthinkersforum) | Platform for a youth policy forum, with a custom design system | Next.js · Tailwind · Framer Motion |
| [MausamTrekk](https://github.com/Satyamkumar2610/MausamTrekk) | Weather companion for trekkers: forecasts, auth and a Gemini help assistant | Next.js · Firebase |
| [EduTrack LMS](https://github.com/mausam-005/edutrack-lms) | Full-stack LMS with role-based access, quizzes and dashboards (contributor) | React · Express · TypeScript · MongoDB |

---

### Tech stack

| Area | Tools |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · SQL |
| **Data & geospatial** | PostgreSQL / PostGIS · DuckDB · GeoPandas · Shapely · Pandas · NumPy · DVC |
| **Backend & infra** | FastAPI · Node.js / Express · Redis · MongoDB · Docker · GitHub Actions |
| **Frontend** | Next.js · React · Tailwind CSS · MapLibre / Leaflet |
| **ML & AI** | scikit-learn · LangGraph / LangChain · RAG (ChromaDB) · Jupyter |

---

### Right now

- **I-ASCAP v2**: adding climate overlays to correlate rainfall and temperature with yield trends.
- **Sub-district boundary tracker**: closing the tehsil-level gap in India's public boundary data.
- **Learning**: advanced ML, computer networks, and formal verification for spatial data pipelines.

---

<p align="center">
  <i>I care most about systems that don't silently produce wrong answers. Happy to walk through any of these projects in depth.</i><br/><br/>
  📫 <a href="mailto:satyamkumarsingh2610@gmail.com">satyamkumarsingh2610@gmail.com</a> · <a href="https://www.linkedin.com/in/satyam-kumar-a9886532b/">LinkedIn</a>
</p>
