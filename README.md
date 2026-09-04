<div align="center">

# Hi, I'm Momo 👋

### Data Science · Data Engineering · Analytics · AI Engineering

I build end-to-end data and AI projects that connect  
**data pipelines, analytics, machine learning, APIs, dashboards, cloud architecture, and deployment.**

[![GitHub](https://img.shields.io/badge/GitHub-momo840505-181717?style=for-the-badge&logo=github)](https://github.com/momo840505)

</div>

---

## 👩‍💻 About Me

- 🎓 Master of Data Science at **The University of Western Australia**
- 💼 Previous experience in product development and cross-functional business operations
- 🔍 Target roles: **Data Scientist, Data Engineer, Analytics Engineer, and AI Engineer**
- 🧩 Interested in transforming raw data into reliable pipelines, business insights, and usable applications
- 🚀 Currently strengthening my skills in **AWS, PySpark, dbt, MLOps, LLM evaluation, monitoring, and infrastructure as code**

---

## 🚀 Featured Projects

### 🧭 [Career Copilot Agent](https://github.com/momo840505/career-copilot-agent)

An evidence-grounded job-application copilot: a RAG pipeline plus a self-correcting LangGraph agent that analyzes skill gaps against a resume/portfolio and drafts citation-backed cover letters, with a human-in-the-loop review step.

**Highlights**

- RAG retrieval over resume and project evidence, with Pydantic schemas that enforce every claim cites a real evidence chunk
- LangGraph writer/critic self-correction loop with a bounded revision budget and human-in-the-loop review
- FastAPI backend with access-code gating, per-client history, and structured observability (`/metrics`)
- React dashboard for job-description input, skill-gap visualization, and cover-letter generation
- Deployed live on Render with Docker, plus a two-tier GitHub Actions CI (fast unit tests on every push, real-API eval gate on main)
- **Live demo:** [career-copilot-agent.onrender.com](https://career-copilot-agent.onrender.com)

**Tech:** Python · LangGraph · LangChain · OpenAI API · ChromaDB · FastAPI · React · SQLite · Docker · GitHub Actions

---

### 🛡️ [Cyber Risk Intelligence Lakehouse](https://github.com/momo840505/cyber-risk-intelligence-lakehouse)

An end-to-end cyber-risk data platform that combines vulnerability intelligence, lakehouse processing, analytics engineering, machine learning, explainability, API serving, monitoring, and infrastructure-as-code design.

**Highlights**

- PySpark Bronze, Silver, and Gold lakehouse pipeline
- dbt transformation and analytical data models
- Machine-learning exploitation-likelihood classifier, trained and validated to avoid label leakage
- SHAP explainability and MLflow experiment tracking
- FastAPI prediction and remediation endpoints
- Docker, Terraform, AWS architecture, and CI test workflows
- **Live demo:** [cyber-risk-intelligence-momo.streamlit.app](https://cyber-risk-intelligence-momo.streamlit.app)

**Tech:** PySpark · dbt · DuckDB · scikit-learn · SHAP · MLflow · FastAPI · Docker · Terraform · AWS

---

### 📈 [Retail Demand Forecasting](https://github.com/momo840505/retail-demand-forecasting)

A production-oriented retail forecasting system built from more than **3 million historical records**, with chronological validation, API serving, and an interactive dashboard.

**Highlights**

- Four-fold chronological backtesting with a 16-day forecast horizon
- XGBoost pooled RMSLE of **0.3877**
- XGBoost pooled WAPE of **12.78%**
- Approximately **24.5% WAPE improvement** over the best baseline
- FastAPI prediction service and responsive Streamlit dashboard
- Automated tests and GitHub Actions CI
- **Live demo:** [Streamlit dashboard](https://retail-demand-forecasting-momo.streamlit.app) · [API docs](https://retail-demand-forecasting-api-momo.onrender.com/docs) · [Tableau executive dashboard](https://public.tableau.com/app/profile/wei.ting.mo/viz/RetailDemandForecastingExecutiveOverview/RetailDemandForecastingExecutiveOverview) · [AWS Elastic Beanstalk API](http://retail-forecast-env.eba-vwkt2222.ap-southeast-2.elasticbeanstalk.com/docs)

**Tech:** Python · pandas · XGBoost · scikit-learn · FastAPI · Streamlit · pytest · GitHub Actions

---

### ✈️ [Flight Reliability Platform](https://github.com/momo840505/flight-reliability-platform)

An aviation analytics platform that transforms U.S. flight operations data into a validated dimensional warehouse and executive Power BI dashboard.

**Highlights**

- Processed **547,271 flight records**
- Data validation and transformation pipeline, with unit tests covering the core cleaning logic
- PostgreSQL star schema with fact and dimension tables
- SQL analytical views for delays, cancellations, airlines, airports, and routes
- Multi-page Power BI dashboard for operational analysis

**Tech:** Python · PostgreSQL · SQL · dimensional modelling · Power BI · pytest

---

### 🎮 [GameWise AI](https://github.com/momo840505/gamewise-ai)

A hybrid game discovery and recommendation application combining structured filters, lexical retrieval, semantic matching, ranking logic, and grounded AI-generated explanations.

**Highlights**

- Searchable catalogue of approximately **1,500 games**
- Hybrid retrieval and recommendation pipeline
- Structured filtering and query normalisation
- Grounded AI-generated recommendation explanations
- Automated retrieval evaluation scenarios
- Responsive Streamlit interface and test suite
- **Live demo:** [gamewise-ai.streamlit.app](https://gamewise-ai.streamlit.app)

**Tech:** Python · information retrieval · OpenAI API · Streamlit · pytest · GitHub Actions

---

### 💧 [Smart Hydro Alert](https://github.com/momo840505/smart-hydro-alert)

A full-stack IoT monitoring and alerting system that connects physical sensors, real-time messaging, backend services, persistence, notifications, and a web dashboard.

**Highlights**

- ESP32 sensor integration
- MQTT real-time communication
- FastAPI backend and MongoDB persistence
- API-key authentication and a restrictive CORS policy on state-changing endpoints
- WebSocket live updates
- Telegram alert notifications
- Six validated operating and alert scenarios
- **Live demo:** [smart-hydro-alert.onrender.com](https://smart-hydro-alert.onrender.com)

**Tech:** ESP32 · MQTT · FastAPI · MongoDB · React · WebSocket · Telegram API

---

## 🧰 Technology Stack

### Languages and Analytics

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-006600?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

### Data Engineering and Databases

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

### APIs, MLOps and Cloud

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## 🎯 Current Focus

- Building tested and observable data pipelines
- Developing retrieval-based AI applications with measurable evaluation
- Applying MLOps across training, versioning, deployment, and monitoring
- Designing cloud-ready data and machine-learning systems
- Connecting technical outputs to business and operational decisions

---

<div align="center">

### Thanks for visiting my profile

Explore the repositories above for architecture, implementation, testing, results, limitations, and future improvements.

</div>
