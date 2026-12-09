<p align="center">
  <img src="banner.png" alt="Ana Condessa — Data Analytics | Business Intelligence" width="100%">
</p>

<h1 align="center">Hi, I'm Ana Condessa 👋</h1>

<p align="center">
  <b>Data Analyst · Data Analytics · Business Intelligence</b><br>
  Python · SQL · Power BI · AWS · Machine Learning · Applied AI
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/anapaulacondessa/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:anacondessa001@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/apcondessa?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repositories"></a>
</p>

---

## 💡 About Me

I'm a data analyst in career transition, bringing **10+ years of business, customer, and IT operations experience** into Data Analytics and BI.

Before data became my focus, I was already working with it every day: tracking KPIs in Customer Success, analyzing customer and product data to find patterns, improving onboarding flows, running CRM processes and satisfaction surveys, and monitoring distributed systems under SLA at **IBM**. What motivated me most was understanding *why* the numbers moved — so I decided to build the technical foundation to answer that question properly.

Today I'm studying in the **FIAP Data Analytics postgraduate program (2026–2027)** and continuously learning with **Alura**, applying everything in hands-on projects with Python, SQL, Power BI, and AWS.

📍 Belo Horizonte, Brazil · 🌎 Open to remote and international opportunities · 🗣️ Portuguese (native), English (fluent), Spanish (professional)

---

## 🚀 Featured Projects

### ⛽ 1. Fuel Prices in Brazil (2021–2025) — ANP
**Personal project · Python + SQL + Machine Learning**

An end-to-end analysis of 4.3 million retail fuel prices collected by ANP across all 27 Brazilian states.

- Built the same cleaning pipeline in **Python (pandas)** and **SQL (PostgreSQL)**, with automated tests checking that both give identical results
- Adjusted prices for inflation (IPCA): from 2021 to 2025, only diesel rose in real terms (**+5.6%**), while gasoline fell **14.7%** and ethanol **23.2%**
- Applied **time series ML**: anomaly detection (robust z-score + Isolation Forest) flagged 332 anomalous weeks matching known price shocks, and 12-week forecasts were validated with a rolling backtest
- Published an **interactive Streamlit dashboard**, with 85 automated tests and CI on GitHub Actions

`Python` `Pandas` `SQL` `PostgreSQL` `Scikit-learn` `Streamlit` `pytest`

🔗 [View project](https://github.com/apcondessa/ANP_analise_dados) · 📊 [Live dashboard](https://anp-combustiveis.streamlit.app/)

### 🛒 2. E-commerce Analytics — Olist
**FIAP Tech Challenge · Business Intelligence**

A business-oriented analysis of a Brazilian e-commerce marketplace.

- Processed **112,000+ sales records**: data cleaning, transformation, and exploratory analysis
- Built KPIs for **revenue, average ticket, repeat purchases, freight, delivery performance, and regional results**
- Modeled the data in a **star schema** (sales fact + 4 dimensions) and built a **5-page Power BI dashboard**
- Key findings: late deliveries cut review scores from **4.21 to 2.26**, repeat purchase rate is only **3.05%**, and the Southeast drives **64.76%** of revenue — translated into recommendations on delivery SLAs, retention, and margin

`Python` `Pandas` `Power BI` `DAX`

🔗 [View project](https://github.com/apcondessa/analise_exploratorias_dataset_olist)

### 🛍️ 3. Amazon Product Performance & Customer Insights
**FIAP Tech Challenge · Business Intelligence**

A portfolio and customer review analysis of 1,351 products from the Amazon Sales Dataset.

- Built an **11-page Power BI dashboard** with DAX measures and Power Query, plus the same pages as a **Streamlit app**
- Corrected review double-counting across product variants (18.2M unique reviews instead of 23.8M) and segmented products by engagement and rating
- Found 49 high-engagement products rated below 4.0 (30 of them in Electronics) and 81 well-rated "hidden gems", and turned them into pricing and marketing recommendations

`Power BI` `DAX` `Power Query` `Python` `Streamlit`

🔗 [View project](https://github.com/apcondessa/Analise_Amazon_fase_4_Fiap) · 📊 [Live dashboard](https://amazon-fase4-fiap.streamlit.app)

### 📈 4. The Data & AI Market in Brazil — Cloud Data Lake
**FIAP Tech Challenge · Big Data Analytics**

An end-to-end data project exploring Brazil's data and AI job market using industry survey data.

- Designed a cloud **Data Lake with Bronze, Silver, and Gold layers** (medallion architecture)
- Built the pipeline with **Amazon S3, AWS Glue, PySpark, and Spark SQL**, and queried curated data with **Amazon Athena**
- Cleaned, transformed, and explored the data to answer business questions about the market

`AWS S3` `AWS Glue` `PySpark` `Spark SQL` `Athena`

🔗 [View project](https://github.com/apcondessa/Mercado_de_Dados_Brasil)

### 🍷 5. Wine Quality Classification
**FIAP Tech Challenge · Machine Learning**

A classification model to predict wine quality from physicochemical attributes.

- Performed EDA, outlier analysis, and leakage-free preprocessing with scikit-learn pipelines
- Compared Logistic Regression, Random Forest, and Gradient Boosting with 5-fold cross-validation, focusing on F1 because only 13.9% of wines are high quality
- Selected **Random Forest** (F1 **0.68**, precision **0.74**, ROC-AUC **0.91** on the high-quality class) and explained the results in business terms

`Python` `Pandas` `Scikit-learn` `Random Forest`

🔗 [View project](https://github.com/apcondessa/Wine-quality-classification-desafio)

### 🤖 6. AI Planning Assistant
**DIO · Santander Open Academy · Final Project (2026)**

An AI-powered planning assistant that turns goals into action plans and weekly routines.

- Combined a **Notion** planner with custom **Claude** skills to clarify goals, break them into tasks, and review progress
- Designed the workflow from goal definition to weekly check-ins

`Generative AI` `Claude` `Notion` `Prompt design`

🔗 [View project](https://github.com/apcondessa/assistente-planejamento-ia)

### 🏆 Hackathons & Innovation Projects
Before moving into data, I joined innovation programs such as **Gama Academy, Startup Weekend, Mega Hack Women, and Hackathon Zenvia (Shawee)**:

- **Mais Tempo** (2020) — **Top 10** at Hackathon Zenvia; smarter automated customer service flows to reduce user waiting time · [Demo](https://youtu.be/emarbbyWSdQ)
- **DevPrev** (2020) — health-sector solution for the Mega Hack Women Vital Challenge · [Demo](https://www.youtube.com/watch?v=6En18QaK048)
- **Super Lucro & Propagou Eventos** (2019) — Gama Academy growth projects focused on generating pre-qualified leads

🔎 [Explore all my repositories](https://github.com/apcondessa?tab=repositories)

---

## 🎓 Education & Continuous Learning

| Program | Focus |
|---|---|
| 🎓 **FIAP** — Postgraduate in Data Analytics (Pós-Tech) · **2026–2027** | Python, SQL, Power BI, Big Data on AWS, Machine Learning, and business-oriented analysis through Tech Challenge projects |
| 🤖 **DIO** — Santander Open Academy Immersion · **2026** | Applied AI and planning automation; final project: AI Planning Assistant |
| 📚 **Alura** — Ongoing studies in Data & Analytics | Including *Classification with Machine Learning*; continuous practice in Python, data analysis, and BI |
| 🎓 **FGV** — Postgraduate in Business Administration (2016–2017) | Business strategy, management, and decision-making |
| 🚀 **Gama Academy** — Growth Hacking (2019) | Metrics, experimentation, and lead generation |
| 💻 **Centro Universitário Una** — Computer Networks Technology (2009–2011) | IT and infrastructure foundations |

---

## 💼 Experience That Supports My Data Work

- **Customer Success & Onboarding** (Zapper, Duotalk, Jivo, Platzi) — analyzed customer and operations data to find patterns and improvements, tracked adoption indicators, and redesigned onboarding flows to shorten integration and activation cycles
- **CRM & Marketing** (VMI Security, V4 Company, Obabox, Stockholm Precision Tools) — managed CRM data and satisfaction surveys, tracked campaign performance (Google/Meta Ads), and monitored KPIs, pricing, and marketplaces
- **IT Operations at IBM** — led a team monitoring distributed systems under SLA, handled problem and change management, and served as SME on a global project across Brazil, the US, and Argentina

This background lets me connect analysis to real business context: I know which questions stakeholders ask and how to communicate answers clearly.

---

## 🛠️ Tech Stack

**Data Analysis & Programming**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat&logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

**Business Intelligence & Visualization**<br>
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**Big Data & Cloud**<br>
![AWS S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat&logo=amazons3&logoColor=white)
![AWS Glue](https://img.shields.io/badge/AWS_Glue-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Athena](https://img.shields.io/badge/Amazon_Athena-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)

**Machine Learning & AI**<br>
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)

**Tools**<br>
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat&logo=notion&logoColor=white)

---

## 📊 What I Bring

- Translating business questions into analytical problems
- Data cleaning, exploration, and quality validation
- KPI definition and performance monitoring
- Dashboard development and data storytelling
- Customer behavior and operations analysis
- Clear communication with stakeholders in Portuguese, English, and Spanish

---

## 🎯 Current Focus

- Completing the **FIAP Data Analytics** program (2026–2027) and its Tech Challenge projects
- Building an end-to-end **SQL + Python** project on **Databricks** for the **FIAP Datathon**
- Deepening **SQL** (CTEs, window functions, data modeling) and advanced **DAX** through Alura and FIAP
- Preparing for the **Microsoft PL-300 (Power BI Data Analyst)** certification after the postgraduate program
- Looking for a **Data Analyst / BI Analyst** role

---

## 🤝 Let's Connect

I'm interested in teams where data, technology, and business strategy come together to solve real problems.

💼 [LinkedIn](https://www.linkedin.com/in/anapaulacondessa/) · 📧 [anacondessa001@gmail.com](mailto:anacondessa001@gmail.com) · 💻 [GitHub](https://github.com/apcondessa?tab=repositories)
