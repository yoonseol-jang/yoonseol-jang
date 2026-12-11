# 👋 Hi, I'm Yoonseol (Winter) Jang

I build predictive models, LLM agents, and data pipelines for financial and behavioral data. I'm an M.S. in Data Science student at NYU, working on mortgage risk modeling through a capstone with KKR. Previously, I developed LLM agents and data pipelines as a Data Trading Analyst Intern at Quantbot Technologies, and I'm returning to Quantbot as a Data Scientist Intern in Spring 2027.

## 🚀 About Me

- 🎓 **M.S. in Data Science** @ *New York University* (2027)
- 📚 **B.A. in Data Science** @ *UC Berkeley*
- 💼 **Career Interests:** Data Scientist · Quantitative Analyst · ML Engineer
- 🌍 **Location:** New York City, NY
- 📬 **Connect:** [LinkedIn](https://linkedin.com/in/yoonseol-jang) | [Email](mailto:y.seol0799@gmail.com)

---

## 📂 Featured Projects

[Currently Working On](#currently-working-on) · [LLM & NLP](#llm--nlp) · [Quantitative Modeling](#quantitative-modeling) · [ML & Statistics](#ml--statistics) · [Data Engineering](#data-engineering)

### Currently Working On

| Project | Description |
|---------|-------------|
| **KKR — Mortgage Prepayment & Credit Risk Modeling** <br> *NYU MSDS Capstone · In progress* <br> `Snowflake SQL` `Logistic Regression` `EM Algorithm` `Transition Matrices` | Building loan-level logistic-regression models of monthly prepayment for a non-QM mortgage portfolio, separating turnover from refinancing with an EM update, plus delinquency transition matrices validated across out-of-time folds. |
| **Anti-Collapse Criteria for Physics JEPA** <br>*In progress* <br> `PyTorch` `Self-Supervised Learning` `JEPA` `VICReg` | Designing criteria that keep a self-supervised JEPA encoder from collapsing on The Well's active-matter simulations, and evaluating the frozen encoders with linear and kNN probes on the physical parameters. |

### LLM & NLP

| Project | Description |
|---------|-------------|
| **Do Fine-Tuned LLMs Follow the Document or Their Memory?** <br> `Llama 3.2` `LoRA Fine-Tuning` `LLM Evaluation` `FinQA` | Fine-tuned Llama-3.2-3B with LoRA on FinQA and tested it on familiar financial reports with one number changed. Fine-tuning added 27–42 points on held-out companies, but answer-only models lost ~9.5 points when a familiar number changed. Models that wrote an executable calculation lost only 1–2 points. |
| **Infrastructure Disruption Detection from News** <br> `NLP` `Text Classification` `K-means` `AWS EC2` | Automated the identification of COVID-related infrastructure-project disruptions from news for a World Bank project. Combined text classification and clustering with an interactive monitoring dashboard. Combined four classifiers to flag delayed deals at 86% accuracy (0.72 F1), with human-in-the-loop review. |

### Quantitative Modeling

| Project | Description |
|---------|-------------|
| **[Portfolio Optimization with Transaction Costs](https://github.com/yoonseol-jang/convex-portfolio-optimization)** <br> `Convex Optimization` `CVaR` `CVXPY` `MPI` | Reformulated Max-Sharpe and CVaR optimization as convex programs, improving CVaR solver reliability from ~21% to 100% in backtests. Evaluated portfolio performance under transaction costs. Profiled the backtest and sped it up 5.28x with a NumPy + MPI rewrite. |
| **Natural Gas Price Forecasting** <br> `Time-Series Forecasting` `PCA` `SVR` `Backtesting` | Forecasted week-ahead Henry Hub prices from weather, production, storage, demand, and macroeconomic features built on Bloomberg and S&P Global data. Compared linear, Ridge, PCR, and SVR models in rolling out-of-sample backtests; linear SVR reduced RMSE 5% versus a last-observed-price baseline. |

### ML & Statistics

| Project | Description |
|---------|-------------|
| **[Book Recommendation System](https://github.com/yoonseol-jang/goodreads-recommendation-system)** <br> `PySpark` `ALS` `MinHash LSH` `GCP Dataproc` | Implemented a distributed recommendation pipeline for a dataset of 223M user–book interactions using PySpark on GCP Dataproc. On a reproducible 3% user sample, implicit ALS improved MAP by 76% over a popularity baseline. |
| **[Grocery Reorder Prediction (Instacart)](https://github.com/yoonseol-jang/instacart-reorder-prediction)** <br> `scikit-learn` `XGBoost` `Optuna` `Cross-Validation` | Compared four classifiers against a recency baseline using 37 shared features and user-grouped cross-validation, with random forest achieving held-out ROC-AUC of 0.91. Examined how item-level and basket-level metrics affect model selection. |
| **[Professor Rating Analysis (RateMyProfessor)](https://github.com/yoonseol-jang/ratemyprofessor-analysis)** <br> `Hypothesis Testing` `Bootstrap` `Logistic Regression` `Ridge Regression` | Examined rating differences and predictors across 70,000+ professor records using hypothesis tests and regression. Modeled average ratings and students' willingness to take a professor again using teaching tags and other observed characteristics. |

### Data Engineering

| Project | Description |
|---------|-------------|
| **[NYC Traffic Crash Analysis](https://github.com/yoonseol-jang/distributed-etl-urban-crash-analysis)** <br> `Java MapReduce` `Hive` `GCP Dataproc` `Negative Binomial` | Integrated collision, traffic, ride-hailing, and weather data using Hadoop and Hive on GCP Dataproc. Estimated associations between adverse weather and hourly crash counts through count regression, controlling for traffic volume and time of day. |

---

## ⚙️ Tech Stack

**Languages** · Python · SQL · R · Java · Bash

**ML & Analytics** · pandas · NumPy · scikit-learn · PyTorch · XGBoost · CVXPY · NLP · LLM Agents · RAG · Time-Series Forecasting

**Data & Systems** · Apache Spark · Hadoop · Hive · Snowflake · DuckDB · Parquet · SQL Server · GCP Dataproc · AWS EC2 · Git

**Market Data** · Bloomberg · S&P Global
