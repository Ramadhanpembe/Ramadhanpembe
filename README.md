# Hi, I’m Ramadhan 👋

### Data Engineer & AI Automation · Data pipelines, document AI and n8n workflows

I turn messy, real-world data (PDFs, scanned documents, transactional records) into clean, reliable, analysis-ready datasets. I build Python pipelines and CLI tools, model data in SQL, and use LLMs and RAG to extract and retrieve information from unstructured documents. I also build business automations in n8n: AI support agents, scheduled reports and alerts, and document intake.

- 🔭 **Currently working on:** end-to-end batch and streaming data pipelines on GCP as part of the Data Engineering Zoomcamp
- 🌱 **Learning:** BigQuery, Airflow & Kestra, dbt, Spark, Kafka, Flink, Terraform
- 💬 **Ask me about:** n8n workflows and AI agents, Python data tooling, PDF/OCR extraction, SQL schema design, RAG with LlamaIndex
- 📫 **Reach me:** [Email](mailto:ramadhanpembe9@gmail.com) · [viniralabs.com](https://viniralabs.com) · [Book a 30-minute call](https://cal.com/ramadhanpembe)

---

## 🤖 AI Automation

| Project | What it does | Stack |
|---|---|---|
| **[Shop support agent](https://github.com/Ramadhanpembe/n8n-shop-support-agent)** | AI chat agent for an online shop: order status and tracking, return and shipping rules, handoff tickets for a person. Only shows an order when the order number and email match, and falls back to a safe reply if the AI step fails | n8n, AI Agent, Gemini, data tables, Gmail |
| **[Weekly sales report to Slack](https://github.com/Ramadhanpembe/n8n-weekly-sales-report)** | Monday report with week-on-week revenue, orders, regions and top products, alerts on revenue drops, CSV attached, and an error workflow that posts failures to Slack | n8n, Slack, JavaScript |
| **[Invoice intake](https://github.com/Ramadhanpembe/invoice-intake)** | Reads invoice and receipt PDFs with Claude and turns them into validated JSON, with totals, dates and required-field checks plus cost per run | Python, Claude, JSON Schema |

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| **[Pharma Doc Intelligence](https://github.com/Ramadhanpembe/pharma-doc-intelligence)** | Splits bundled pharmaceutical supplier PDFs into separate documents, classifies every page and answers questions with page citations. OCR for scanned pages, runs fully offline on local LLMs. Built in a Pfizer-sponsored externship | Python, OCR, LlamaIndex, FAISS, llama.cpp, Gradio |
| **Financial Report Parsing Framework** (private, built for work) | PDF engine that parses multi-page financial reports into normalized, structured Excel files, with a batch-processing CLI built for reliability | Python, CLI, Pandas/Polars |
| **[Market Forecasting (Jane Street, Kaggle)](https://github.com/Ramadhanpembe/jane-street-forecasting)** | Forecasts a market return from 79 anonymized features on non-stationary trading data. Outlier-filtered XGBoost + LightGBM + CatBoost ensemble, knowledge distillation and lag-feature networks, scored on held-out future dates | Python, LightGBM, XGBoost, CatBoost, Keras |
| **[AI-Generated Text Detection (Kaggle)](https://github.com/Ramadhanpembe/ai-essay-detector)** | Separates AI-written essays from student writing with a TF-IDF ensemble and a neural ensemble (FNet, BiLSTM, MLP). Best score 0.885 private AUC | Python, scikit-learn, LightGBM, TensorFlow/Keras |

> More pipeline projects (GCP, Airflow, dbt, Kafka, Flink, Terraform) are on the way as I work through the Zoomcamp.

---

## 🧰 Tech Stack

**Languages & databases**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)

**Data Engineering (actively learning)**

![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white)
![Kestra](https://img.shields.io/badge/Kestra-6047EC)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?logo=apachekafka&logoColor=white)
![Flink](https://img.shields.io/badge/Apache_Flink-E6526F?logo=apacheflink&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)

**Engineering & Tooling**

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316)

**Data Processing & Analytics**

![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?logo=polars&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8CBF)

**AI & Machine Learning**

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-8B5CF6)
![RAG](https://img.shields.io/badge/RAG-0A66C2)
![OCR](https://img.shields.io/badge/OCR-555555)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

---

## 🎓 Learning & Certifications

- 🔄 **Google Professional Data Engineer**: in progress
- 🔄 **Data Engineering Zoomcamp** (DataTalksClub): in progress
- ✅ **n8n Quickstart** (n8n)
- ✅ **Meta Data Analyst Professional Certificate** (Coursera)
- ✅ **TensorFlow Developer Certificate**
- ✅ **Advanced coursework in Data Science & AI** (IIT Madras, Zanzibar)

---

⭐ If you find any of my projects useful, a star is always appreciated.
