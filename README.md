<div align="center">

# Hi, I'm Yanxi (Lucy) Lu

### Data Science · Analytics · Applied AI

MS in Applied Data Science at the **University of Chicago** · BA at **New York University**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-yanxilu2003-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yanxilu2003/)
![Location](https://img.shields.io/badge/Chicago%2C_IL-555?logo=googlemaps&logoColor=white)

</div>

---

## About me

I turn messy data into decisions. My work sits between **analytics and applied AI**: cleaning and modeling data,
evaluating LLM agents and retrieval systems, and explaining what the numbers mean to non-technical people.
I have interned in data science and analytics roles across retail, consulting, consumer tech and AI companies.

## Featured projects

### [Agentic Voice-to-Voice Shopping Assistant](https://github.com/lucylyx03/Agentic-Voice-to-Voice-AI-Assistant)
*Team project (5 people), Applied Generative AI at UChicago. My role: **Evaluation**.*
A voice shopping assistant for a kids' toys catalog: speech in, agentic RAG over a private catalog with an MCP tool server, spoken answer out.
I built the evaluation: a 48-case scenario suite, a retrieval ablation, ProofAgent runs and a voice WER study.

| Evaluation result | Value |
|---|---|
| Scenario suite pass rate | **95.8%** (46 / 48) |
| Retrieval, hybrid search | Recall@5 **0.777**, MRR@10 0.854, 0 filter violations |
| Speech recognition (80 clips, 5 speakers) | Overall WER **5.1%** |

`LangGraph` · `RAG` · `MCP` · `ElevenLabs` · `ProofAgent` · `Python`

### [Who Gets Disrupted by AI? An NLP Pipeline on 200K News Articles](https://github.com/lucylyx03/NLP-AI-Impact-News)
End-to-end NLP: cleaning, LDA topic modeling, entity extraction and a fine-tuned **RoBERTa** sentiment model, used to study which industries AI coverage is most positive or negative about.

| Result | Value |
|---|---|
| Corpus | 200,469 articles → 126,363 cleaned → 689,980 AI-impact sentences |
| RoBERTa on held-out test set | Accuracy **0.817**, macro F1 **0.776** |
| Finding | 6 of 7 industries net positive; **AI Policy & Regulation** is the only net negative one |

`spaCy` · `scikit-learn` · `Gensim` · `Hugging Face` · `pandas`

### [NLP-Driven Alpha Generation: Predicting Post-Earnings Stock Moves](https://github.com/lucylyx03/NLP-Alpha-Generation)
*Team project (4 people), Financial Machine Learning course.*
Tests whether the language of earnings calls predicts next-day stock moves beyond what the financial statements already show: six LLM-scored NLP signals, Factor Analysis on the financials, a 5-model by 4-feature-group bake-off, and a walk-forward long/short backtest.

| Result | Value |
|---|---|
| Data | 3,444 earnings events, 498 S&P 500 companies |
| Best model (MLP, all features), out-of-sample | AUC **0.528**, accuracy 0.531 |
| Walk-forward backtest | Sharpe **0.61**, cumulative return +2.56%, max drawdown -1.90% |
| Takeaway | A small real edge, consistent with an efficient market. No transaction costs, so not a standalone strategy |

`scikit-learn` · `Factor Analysis` · `Random Forest / Boosting / MLP` · `Backtesting` · `pandas`

### [Treasury Yield Curve Risk Framework: Regimes and Tail Events](https://github.com/lucylyx03/Treasury-Yield-Curve-Risk-Framework)
*Team project, Machine Learning final project (Group 6).*
Compresses nine U.S. Treasury yields into three systematic drivers with Factor Analysis, then labels each day's market regime with clustering and flags rare stress days with Isolation Forest.

| Result | Value |
|---|---|
| Data | Daily Treasury yields 2010 to 2024 (FRED), 9 maturities |
| Three factors | 69.8% of the variance, tested out of sample on 2020 to 2024 |
| Regimes and tail events | 4 market regimes; 26% of high-stress-regime days flagged as tail events |

`Factor Analysis` · `Agglomerative Clustering` · `Isolation Forest` · `scikit-learn` · `pandas`

## Skills

#### Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R" />
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge" alt="C#" />
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge" alt="MATLAB" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Stata-1A5F91?style=for-the-badge" alt="Stata" />
</p>

#### Data Science and ML

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge" alt="XGBoost" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white" alt="spaCy" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=black" alt="SciPy" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white" alt="Matplotlib" />
</p>

#### Statistics

<p>
  <img src="https://img.shields.io/badge/Hypothesis%20Testing-5B4B8A?style=for-the-badge" alt="Hypothesis Testing" />
  <img src="https://img.shields.io/badge/Regression-5B4B8A?style=for-the-badge" alt="Regression" />
  <img src="https://img.shields.io/badge/A%2FB%20Testing-5B4B8A?style=for-the-badge" alt="A/B Testing" />
  <img src="https://img.shields.io/badge/Experimental%20Design-5B4B8A?style=for-the-badge" alt="Experimental Design" />
  <img src="https://img.shields.io/badge/Forecasting-5B4B8A?style=for-the-badge" alt="Forecasting" />
</p>

#### Databases and Data Platforms

<p>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake" />
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks" />
  <img src="https://img.shields.io/badge/BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery" />
  <img src="https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Spark" />
</p>

#### Cloud and Pipelines

<p>
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge" alt="AWS" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge" alt="Azure" />
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge" alt="dbt" />
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow" />
</p>

#### BI and Visualization

<p>
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge" alt="Tableau" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge" alt="Power BI" />
  <img src="https://img.shields.io/badge/Looker-4285F4?style=for-the-badge&logo=looker&logoColor=white" alt="Looker" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel" />
</p>

#### Applied AI

<p>
  <img src="https://img.shields.io/badge/Generative%20AI-6E40C9?style=for-the-badge" alt="Generative AI" />
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/LLM%20Evaluation-6E40C9?style=for-the-badge" alt="LLM Evaluation" />
  <img src="https://img.shields.io/badge/AI%20Agents-6E40C9?style=for-the-badge" alt="AI Agents" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
</p>

#### Tools

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira" />
</p>

## Most Used Languages

<p align="center">
  <img src="assets/most_used_languages.png" width="460" alt="Most used languages, from most to least used" />
</p>

## Experience

| Role | Company | When |
|---|---|---|
| Data Scientist Intern | AutoZone | Summer 2026 |
| Data Science Intern | INNOVA AI TECH | 2025 |
| Data Analytics & AI Automation Reporting Intern | Beryl Consulting Group | 2024 – 2025 |
| Data Analyst Intern | Apple (Beats by Dr. Dre) | Summer 2024 |
| Business Analytics Intern | MathZoos | 2023 – 2024 |

## Education

- **University of Chicago**: MS in Applied Data Science, expected December 2026
- **New York University**: BA in Psychology, May 2025

## Let's connect

I am looking for data science and analytics roles. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/yanxilu2003/).
