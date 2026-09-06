# Hi, I'm Momo 👋

I recently completed my Master of Data Science at the University of Western Australia.

I enjoy building projects that connect data, machine learning, AI and real applications. Most of my recent projects cover the full workflow, including data collection, data processing, model development, APIs, dashboards and deployment.

Recently, I have also been spending more time on IoT and AIoT systems, especially projects involving sensors, MQTT, backend services and real-time monitoring.

I am currently interested in opportunities related to:

* Data Engineering
* AI Engineering
* IoT / AIoT Engineering
* Applied Machine Learning

---

## Featured Projects

### 🤖 Career Copilot Agent

An AI job application assistant that compares a job description with a resume and project experience, retrieves relevant evidence and generates a grounded cover letter.

What I worked on:

* Built an agent workflow with LangGraph
* Added RAG to retrieve evidence from resumes and project documents
* Used structured outputs and validation for LLM responses
* Added a writer and critic loop for draft revision
* Added human approval before the final result
* Built a FastAPI backend and React frontend
* Added evaluation tests for citation quality and groundedness
* Containerised the application with Docker
* Deployed the project online

**Tech:** Python, LangGraph, OpenAI API, RAG, ChromaDB, FastAPI, React, Docker, GitHub Actions

[View repository](https://github.com/momo840505/career-copilot-agent)

---

### 🔐 Cyber Risk Intelligence Lakehouse

A data and AI project that collects public vulnerability data and turns it into a risk analysis pipeline.

The project combines data engineering, machine learning and an AI remediation assistant.

What I worked on:

* Collected vulnerability data from NVD, CISA KEV and EPSS
* Built Bronze, Silver and Gold data layers
* Used Spark and Python for data processing
* Built dbt models for analytics
* Trained a model to identify vulnerabilities more likely to be exploited
* Used SHAP and MLflow for model analysis and experiment tracking
* Built a FastAPI service and dashboard
* Added a RAG-based remediation assistant
* Created Terraform configuration for an AWS deployment architecture
* Added automated tests and CI workflows

**Tech:** Python, PySpark, dbt, DuckDB, scikit-learn, MLflow, SHAP, FastAPI, RAG, Docker, Terraform, AWS

[View repository](https://github.com/momo840505/cyber-risk-intelligence-lakehouse)

---

### 💧 Smart Hydro Alert

An IoT water monitoring system designed to detect unusual water usage and possible leaks.

This was originally developed as a university team project. I worked on the sensing logic and system integration, and I am continuing to improve the project as part of my IoT learning.

What the system includes:

* ESP32-based sensor device
* Water flow monitoring
* Human presence detection
* Water contact detection
* MQTT communication
* FastAPI backend
* MongoDB data storage
* WebSocket real-time updates
* Telegram alerts
* React dashboard
* Sensor simulator for testing
* Docker-based local environment

The alert logic combines multiple sensor readings instead of relying on a single sensor. This helps distinguish normal water usage from possible leaks or abnormal situations.

**Tech:** ESP32, MQTT, Python, FastAPI, MongoDB, WebSocket, React, Docker

[View repository](https://github.com/momo840505/smart-hydro-alert)

---

### 📈 Retail Demand Forecasting

An end-to-end demand forecasting project using more than 3 million historical retail records.

The main goal was not only to predict future demand, but also to turn the forecast into useful replenishment information.

What I worked on:

* Built a time-series feature engineering pipeline
* Used chronological backtesting instead of random train/test splitting
* Created lag and rolling features that avoid future-data leakage
* Compared several baseline forecasting methods
* Trained an XGBoost forecasting model
* Reached a pooled WAPE of 12.78%
* Improved WAPE by about 24.5% compared with the best baseline
* Added inventory and replenishment calculations
* Built a FastAPI prediction API
* Built a Streamlit application
* Created a Tableau dashboard
* Deployed the API to AWS Elastic Beanstalk
* Added automated tests and CI

**Tech:** Python, pandas, XGBoost, scikit-learn, FastAPI, Streamlit, Tableau, Docker, AWS

[View repository](https://github.com/momo840505/retail-demand-forecasting)

---

### ✈️ Flight Reliability Platform

A data engineering and analytics project built using U.S. flight performance data.

The project focuses on turning a large raw CSV dataset into a structured analytics pipeline and reporting system.

What I worked on:

* Processed more than 500,000 flight records
* Profiled and validated raw data
* Cleaned and transformed the dataset with Python
* Converted CSV data to Parquet
* Designed a PostgreSQL star schema
* Built fact and dimension tables
* Created SQL analytics views
* Added data validation checks
* Built a multi-page Power BI dashboard for airline, airport and route analysis

**Tech:** Python, pandas, PostgreSQL, SQL, Parquet, Power BI

[View repository](https://github.com/momo840505/flight-reliability-platform)

---

### 🎮 GameWise AI

A game search and recommendation project that combines traditional filtering with semantic search.

Instead of using embeddings alone, the system first applies hard constraints such as price, platform and review score, and then ranks the remaining games using semantic similarity and other signals.

What I worked on:

* Built structured query filtering
* Added sentence-transformer embeddings
* Designed a hybrid ranking method
* Added support for Traditional Chinese queries
* Added recommendation explanations
* Created evaluation scenarios for search behaviour
* Built automated tests
* Deployed the application with Streamlit

**Tech:** Python, sentence-transformers, semantic search, pandas, Streamlit

[View repository](https://github.com/momo840505/gamewise-ai)

---

## Tools and Technologies

### Data

* Python
* SQL
* PostgreSQL
* pandas
* PySpark
* dbt
* DuckDB
* Parquet

### Machine Learning

* scikit-learn
* XGBoost
* Time-series forecasting
* Feature engineering
* Model evaluation
* SHAP
* MLflow

### AI

* LLM applications
* RAG
* LangGraph
* Vector search
* Prompt and response evaluation
* FastAPI

### IoT

* ESP32
* MQTT
* Sensor data processing
* Real-time monitoring
* WebSocket
* IoT backend development

### Engineering

* Docker
* GitHub Actions
* Terraform
* AWS
* REST APIs
* Linux

### Visualisation

* Power BI
* Tableau
* Streamlit

---

## What I'm Learning Now

I am currently continuing to improve my knowledge in:

* IoT and edge computing
* MQTT device communication
* Modbus and industrial communication protocols
* IoT device monitoring
* Cloud-based data pipelines
* AI agents and tool calling
* Local LLM deployment
* MLOps and model monitoring

---

## Contact

* GitHub: [github.com/momo840505](https://github.com/momo840505)

Thanks for visiting my profile.
